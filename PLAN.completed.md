# Plán oprav BMI Kalkulačky

**Vytvořeno:** Červen 2026  
**Zdroj:** Design critique `bmi_calculator.html`  
**Priorita:** Seřazeno od kritického po minoritní

---

## 🔴 Fáze 1 – Kritické opravy (musí být opraveno před nasazením)

### 1.1 Opravit camelCase inline styly → kebab-case

**Problém:** HTML inline styly vyžadují kebab-case (`background-color`), ne camelCase (`backgroundColor`). Všechny camelCase styly se v prohlížeči ignorují — výsledkový box, tlačítka a části layoutu se renderují bez stylů.

**Postup:**
- Projít všechny `style="..."` atributy v `<body>`
- Přepsat každý camelCase klíč na kebab-case:
  - `backgroundColor` → `background-color`
  - `marginBottom` → `margin-bottom`
  - `fontSize` → `font-size`
  - `fontWeight` → `font-weight`
  - `borderRadius` → `border-radius`
  - `paddingLeft` → `padding-left`
  - `gridTemplateColumns` → `grid-template-columns`
  - `justifyContent` → `justify-content`
  - `alignItems` → `align-items`
  - `lineHeight` → `line-height`

**Doporučení navíc:** Přesunout opakující se inline styly do pojmenovaných CSS tříd (`.input-label`, `.result-box`, `.btn`, `.btn-primary`, `.btn-secondary`, `.history-row`). Kód bude udržitelnější.

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 1–2 hod

---

## 🟡 Fáze 2 – Střední priority (přístupnost a UX)

### 2.1 Propojit labely se vstupy (`for` atribut)

**Problém:** `<label>` elementy nemají atribut `for` — nejsou programově propojeny se vstupy. Kliknutí na label neaktivuje input, screen readery nepoznají, k čemu label patří.

**Postup:**
```html
<!-- Místo: -->
<label id="weightLabel" style="...">Váha (kg)</label>
<input id="weightInput" ...>

<!-- Psát: -->
<label id="weightLabel" for="weightInput" style="...">Váha (kg)</label>
<input id="weightInput" ...>
```
Totéž pro `heightLabel` → `heightInput`.

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 5 min

---

### 2.2 Přidat `aria-live` region pro výsledky

**Problém:** `#resultDiv` se dynamicky mění, ale screen readery změnu neoznámí — uživatelé s odečítačem obrazovky neuslyší nové BMI.

**Postup:**
```html
<!-- Přidat atribut do existujícího divu: -->
<div id="resultDiv" aria-live="polite" aria-atomic="true"></div>
```

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 5 min

---

### 2.3 `aria-expanded` pro toggle tlačítko historie

**Problém:** Tlačítko pro rozbalení historie nemá `aria-expanded` — screen readery nevědí, zda je sekce otevřená nebo zavřená.

**Postup:**
```html
<!-- Přidat atribut: -->
<button id="historyToggleBtn" onclick="toggleHistory()" aria-expanded="false" ...>

<!-- V toggleHistory() aktualizovat: -->
const btn = document.getElementById('historyToggleBtn');
btn.setAttribute('aria-expanded', content.style.display !== 'none');
```

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 15 min

---

### 2.4 Zpětná vazba po uložení měření

**Problém:** Po kliknutí "Uložit měření" nenastane žádná viditelná reakce — uživatel neví, zda se akce provedla.

**Postup:**
```javascript
function saveHistory() {
    // ... stávající logika ...
    if (bmi && category) {
        // ... uložení ...
        
        // Vizuální potvrzení:
        const btn = event.currentTarget;
        const original = btn.textContent;
        btn.textContent = '✓ Uloženo';
        btn.disabled = true;
        setTimeout(() => {
            btn.textContent = original;
            btn.disabled = false;
        }, 2000);
    }
}
```

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 20 min

---

### 2.5 Zobrazit chybový stav při neplatném vstupu

**Problém:** Při zadání 0 nebo prázdné hodnoty se `resultDiv` tiše smaže — uživatel neví proč.

**Postup:** Místo prázdného `innerHTML` zobrazit inline chybovou zprávu:
```javascript
} else {
    resultDiv.innerHTML = `
        <div style="border: 1px solid var(--border); border-radius: var(--radius); padding: 1rem; color: var(--text-secondary); font-size: 14px;">
            Zadejte platné hodnoty váhy a výšky.
        </div>
    `;
}
```

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 15 min

---

## 🟢 Fáze 3 – Minoritní / refaktoring (kvalita kódu)

### 3.1 Odebrat duplicitu v headeru

**Problém:** Logo říká "BMI Kalkulačka" a H1 říká "Kalkulátor BMI" — stejná informace dvakrát.

**Doporučení:** Změnit H1 na popis účelu nebo ho nahradit podtitulem:
- Možnost A: `<h1>Zjistěte svůj BMI</h1>`
- Možnost B: Odebrat H1 zcela, podtitul přesunout výš

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 5 min

---

### 3.2 Přesunout inline styly do CSS tříd

**Problém:** Interní části kalkulačky jsou nastylované výhradně inline — špatná udržitelnost, nelze přepsat v dark mode přes CSS proměnné.

**Postup:** Vytvořit třídy v `<style>`:
- `.unit-btn` – tlačítka metrické/imperiální
- `.unit-btn.active` – aktivní stav
- `.input-label` – label nad inputem
- `.result-box` – výsledkový box (s přepisem barvy přes CSS proměnné)
- `.btn` + `.btn-primary` + `.btn-secondary` – akční tlačítka
- `.history-row` – řádky v historii

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 1–2 hod

---

### 3.3 Zlepšit kontrast disclaimeru

**Problém:** Disclaimer (12px, `--text-secondary`) je na hranici AA kontrastu pro malý text. Při 12px je text velmi obtížně čitelný.

**Doporučení:**
- Zvětšit font na 13px
- Použít `--text-primary` pro první řádek (nadpis disclaimeru)

**Soubory:** `bmi_calculator.html`  
**Odhadovaný čas:** 5 min

---

## Souhrn

| Fáze | Počet úkolů | Odhadovaný čas | Dopad |
|------|-------------|----------------|-------|
| 🔴 Kritické | 1 | 1–2 hod | Opraví vizuální rendering celé aplikace |
| 🟡 Střední | 4 | ~1 hod | Přístupnost + UX feedback |
| 🟢 Minoritní | 3 | 2–3 hod | Čistota kódu, menší vizuální detaily |
| **Celkem** | **8** | **~5 hod** | |

**Doporučené pořadí práce:**
1. Fáze 1.1 (camelCase) — bez tohoto nemá smysl testovat vizuál
2. Fáze 2.1 + 2.2 (for atributy + aria-live) — rychlé, vysoký dopad na a11y
3. Fáze 2.4 (feedback po uložení) — uživatelský zážitek
4. Fáze 2.3 + 2.5 — přístupnost
5. Fáze 3 — refaktoring, lze i postupně
