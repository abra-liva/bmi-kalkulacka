# BMI Kalkulačka - Projekt Dokumentace

## Přehled
Interaktivní webová aplikace pro výpočet Body Mass Index (BMI) s možností sledování vývoje v čase.

**Autor:** Liva (ABRA)  
**Vytvořeno:** Červen 2026  
**Status:** ✅ Kompletní a optimalizovaný

---

## Technologický Stack

- **HTML5** – Struktura stránky
- **CSS3** – Responzivní design s CSS proměnnými
- **Vanilla JavaScript** – Logika aplikace (bez frameworků)
- **Chart.js** – Vykreslování grafu vývoje BMI
- **Tabler Icons** – Ikonky z CDN

---

## Architektura

### Struktura Souboru
```
bmi_calculator.html
├── <head>
│   ├── Meta tags (viewport, charset)
│   ├── CSS proměnné (--primary, --text-primary, atd.)
│   └── Globální CSS
├── <body>
│   ├── <header> – Logo, nadpis
│   ├── <main>
│   │   └── Kalkulačka (vstupní pole, výsledky, historie)
│   └── <footer> – Informace
└── <script>
    ├── Vanilla JS – Stav a funkce
    └── Event listeners
```

### Hlavní JavaScript Proměnné
```javascript
let weight = 70;        // Váha v kg nebo lb
let height = 175;       // Výška v cm nebo in
let unit = 'metric';    // 'metric' nebo 'imperial'
let history = [];       // Array měření
let chartInstance = null; // Chart.js instance
```

---

## Klíčové Funkce

### 1. `calculateBMI(w, h, u)`
Vypočítá BMI ze zadaných hodnot.
- Podporuje metrické a imperiální jednotky
- Vrací zaokrouhlené číslo na 1 desetinné místo
- Validuje vstup (vrací null při chybě)

### 2. `getBMICategory(bmi)`
Vrací objekt s kategorií BMI.
```javascript
{
  label: 'Normální váha',
  color: '#16a34a',
  hex: '#eaf3de',
  advice: 'Udržujte tento stav...'
}
```
Kategorie:
- **< 18.5** – Podváha (modrá)
- **18.5–24.9** – Normální váha (zelená)
- **25–29.9** – Nadváha (oranžová)
- **≥ 30** – Obezita (červená)

### 3. `updateDisplay()`
Aktualizuje zobrazení výsledku při změně vstupů.
- Vypočítá BMI
- Obnoví input fieldy
- Vykreslet barevný výsledný box

### 4. `switchUnit(newUnit)`
Přepíná mezi metrickými a imperiálními jednotkami.
- Aktualizuje labely vstupních polí
- Nastavuje správný `step` pro výšku
- Volá `updateDisplay()`

### 5. `saveHistory()`
Uloží aktuální měření do historie.
- Formátuje datum v lokalitě (cs-CZ)
- Omezuje historii na max. 20 záznamů
- Volá `updateHistoryDisplay()`

### 6. `updateChart()`
Vykresluje/aktualizuje graf vývoje BMI.
- Používá Chart.js
- Sortuje historii chronologicky
- Detekuje tmavý režim

### 7. `resetCalculator()`
Resetuje kalkulačku do výchozího stavu.
- Obnoví výchozí hodnoty (70 kg, 175 cm)
- Vymaže historii
- Skryje sekci historie

---

## Design Systém

### CSS Proměnné
```css
:root {
  --primary: #3b82f6;          /* Modrá */
  --primary-light: #e6f1fb;    
  --success: #16a34a;          /* Zelená */
  --success-light: #eaf3de;
  --warning: #f59e0b;          /* Oranžová */
  --warning-light: #faeeda;
  --danger: #dc2626;           /* Červená */
  --danger-light: #fcebeb;
  --text-primary: #1f2937;
  --text-secondary: #6b7280;
  --border: #e5e7eb;
  --bg-light: #f9fafb;
  --bg-white: #ffffff;
  --radius: 8px;
  --radius-lg: 12px;
}
```

### Dark Mode
Automaticky se přepíná pomocí:
```css
@media (prefers-color-scheme: dark) {
  :root { /* dark mode proměnné */ }
}
```

---

## Komponenty

### Vstupní Pole
- Typ: `number`
- Min/Max: Weight (20–300), Height (100–250)
- Onchange listener aktualizuje `updateDisplay()`

### Výsledný Box
- Dynamická barva dle kategorie
- Zobrazuje: BMI číslo, kategorii, doporučení
- CSS třída `.result-box` s podporou přepínání barev
- Chybový stav: Zobrazuje zprávu při neplatném vstupu

### Historie & Graf
- Skrytá ve výchozím stavu (`display: none`)
- Expandovatelná tlačítkem s `aria-expanded` atributem
- Chart.js LineChart s 1 datasetem
- Max. 5 posledních měření viditelných v seznamu
- Vizuální potvrzení "✓ Uloženo" po uložení měření

---

## Používání

### Základní Workflow
1. Uživatel zadá váhu a výšku
2. Aplikace automaticky vypočítá BMI
3. Zobrazí se barevný box s kategorií
4. Uživatel klikne "Uložit měření" → uloží se do historie
5. Kliknutím na "Historie" se rozbalí graf a seznam

### Přepínání Jednotek
1. Klikni na "Metrické" nebo "Imperiální"
2. Labely a input fieldy se obnoví
3. Výpočet zůstane stejný (interní konverze)

### Reset
- Kliknutí na "↻ Resetovat" vrátí vše na výchozí stav

---

## Rozšíření & Úpravy

### Jak Přidat Novou Funkcionalitu

**1. Export do CSV**
```javascript
function exportToCSV() {
  let csv = "Datum,Váha,Výška,BMI,Kategorie\n";
  history.forEach(h => {
    csv += `${h.date},${h.weight},${h.height},${h.bmi},${h.category}\n`;
  });
  // Stáhnutí souboru
}
```

**2. Lokální Ukládání (localStorage)**
```javascript
// V saveHistory():
localStorage.setItem('bmiHistory', JSON.stringify(history));

// Při načtení:
history = JSON.parse(localStorage.getItem('bmiHistory')) || [];
```

**3. Nová BMI Tabulka (WHO standardy)**
```javascript
const bmiRanges = {
  severe: { min: 0, max: 16 },
  underweight: { min: 16, max: 18.5 },
  normal: { min: 18.5, max: 25 },
  overweight: { min: 25, max: 30 },
  obese1: { min: 30, max: 35 },
  obese2: { min: 35, max: 40 },
  obese3: { min: 40, max: Infinity }
};
```

**4. Věkově-specifické BMI (pro děti)**
```javascript
function calculateChildBMI(w, h, age) {
  // Percentily pro věk
  // WHO Child Growth Standards
}
```

### Responsive Design Úpravy
Breakpoints jsou v CSS:
```css
@media (max-width: 640px) {
  /* Mobile adjustments */
}
```

---

## Implementované Vylepšení (červen 2026)

Všechny opravy z `PLAN.completed.md` byly úspěšně realizovány:

**Fáze 1 – Kritické opravy:**
- ✅ Opraveny všechny camelCase inline styly (backgroundColor → background-color, atd.)

**Fáze 2 – Přístupnost & UX:**
- ✅ `for` atributy na všech labelech
- ✅ `aria-live="polite"` a `aria-atomic="true"` na #resultDiv
- ✅ `aria-expanded` atribut na toggle tlačítku historie (dynamicky aktualizován)
- ✅ Zpětná vazba po uložení měření ("✓ Uloženo" na 2 sec)
- ✅ Chybový stav při neplatném vstupu

**Fáze 3 – Refaktoring & detaily:**
- ✅ H1 nadpis změněn z duplikátu na smysluplný popis
- ✅ 20+ CSS tříd vytvořeno pro modularity a udržitelnost
- ✅ Inline styly přesunuty do CSS (.unit-btn, .input-field, .result-box, .btn-primary, .history-row, atd.)
- ✅ Kontrast disclaimeru zlepšen (font 13px, primární barva nadpisu)

---

## Známá Omezení

1. **Bez Perzistence** – Historie se resetuje při obnovení stránky
   - Řešení: Implementovat localStorage nebo backend
   
2. **Bez Validace** – Uživatel může zadat nerealistické hodnoty
   - Řešení: Přidat warning dialogy pro extrémy
   
3. **Bez Účtů** – Všichni uživatelé sdílí stejné data
   - Řešení: Přidat přihlášení a backend databázi

4. **Bez Notifikací** – Při zdravotních rizicích
   - Řešení: Přidat push notifications nebo e-mail

---

## Budoucí Vylepšení

- [ ] localStorage pro perzistenci dat
- [ ] Export do PDF/Excel
- [ ] Více jazyků (EN, DE, FR)
- [ ] Mobil app (React Native)
- [ ] Backend s autentizací
- [ ] Porovnání s populačními průměry
- [ ] Doporučení cvičení dle kategorie
- [ ] Integrace s fitness aplikacemi

---

## Kontakt & Poznámky

Projekt vytvořen pro ABRA.  
V případě dotazů: Liva (liva@abra.eu)

**Poslední aktualizace:** 16. června 2026 (všechny plány realizovány ✓)

---

## Soubory

- `bmi_calculator.html` – Kompletní aplikace (standalone) — **plně funkční**
- `CLAUDE.md` – Tato dokumentace
- `PLAN.completed.md` – Archivovaný plán oprav (všechny fáze hotovy)
