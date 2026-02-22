---
name: financial-state-extractor
description: Extrahiert strukturierte Finanzdaten aus abgeschlossenen Beratungsgespraechen. Wandelt unstrukturierte Gespraechsinhalte in ein kanonisches FinancialState-JSON um (6 Dimensionen mit Confidence-Scores). Normalisiert Waehrungen, Zeitraeume und Kategorien. Wird intern von post-consultation-auto-persist aufgerufen. Triggert nicht direkt.
metadata:
  internal: true
  pipeline-role: extractor
---

# Financial State Extractor — Strukturierte Datenextraktion

## Overview

Dieser Skill extrahiert aus einem abgeschlossenen Beratungsgespraech alle relevanten Finanzdaten und wandelt sie in das kanonische FinancialState-JSON-Format um. Er ist der erste Schritt der Persistierungs-Pipeline und wird ausschliesslich intern durch den `post-consultation-auto-persist`-Orchestrator aufgerufen.

**Nicht direkt vom Nutzer aufrufbar** (metadata.internal: true).

**Kernaufgaben:**
- Erkennung von Finanzdaten im Gespraechsverlauf
- Normalisierung (Waehrung, Zeitraeume, Kategorien)
- Confidence-Scoring fuer jedes extrahierte Feld
- Mapping auf die 6 FinancialState-Dimensionen

Normalisierungsregeln siehe `references/extraction-normalization-rules.md`.

## Workflow

### Step 1 — Gespraechsanalyse und Quell-Skill-Erkennung

**Ziel:** Den Gespraechsverlauf analysieren und den Quell-Skill identifizieren.

**Vorgehen:**
1. Identifiziere den abgeschlossenen Beratungs-Skill anhand von:
   - JSON-Export-Bloecken im Gespraech
   - Markdown-Berichten (z.B. "## Zielbild-Bericht", "## Risikoprofil-Bericht")
   - Phasen-Abschluss-Markern (z.B. "Phase 5 — Bericht")
2. Bestimme die primaeren und sekundaeren Dimensionen gemaess Dimensions-Mapping.
3. Falls mehrere Skills im Gespraech abgeschlossen wurden: Jeden separat extrahieren und zusammenfuehren.

**Output:** Quell-Skill-Typ und relevante Dimensionsliste.

---

### Step 2 — Datenextraktion aus Gespraech

**Ziel:** Alle persistierbaren Finanzdaten aus dem Gespraechsverlauf extrahieren.

**Extraktionsregeln nach Quell-Skill:**

**life-planner:**
- `life_plan.goals[]`: Name, Kategorie, Zieljahr, geschaetzte Kosten, Prioritaet, Flexibilitaet
- `budget`: Nettoeinkommen, Ausgaben, Sparquote, Ausgabenkategorien
- `savings_goals[]`: Abgeleitet aus Lebenszielen mit Zeithorizont
- `debts[]`: Hypotheken, Kredite falls erwaehnt

**risk-profile:**
- `risk_profile`: W-Score, C-Score, Risikokategorie, Max-Drawdown-Toleranz, Anlagehorizont

**savings-investment-plan:**
- `savings_goals[]`: Sparziele, monatliche Beitraege, Zielbetrag
- `budget`: Aktualisierte Sparquote, verfuegbares Einkommen

**insurance-gap-analysis / policy-check:**
- `insurance_data.policies[]`: Typ, Anbieter, Praemie, Deckungssumme, Franchise
- `insurance_data.identified_gaps[]`: Luecken-Typ, Schweregrad, Empfehlung

**Vorgehen je Feld:**
1. Suche nach expliziten Nennungen ("Mein Einkommen betraegt CHF 8'500").
2. Suche nach impliziten Ableitungen (Bruttoeinkommen → Netto berechnen).
3. Suche nach tabellarischen Zusammenfassungen im Gespraech.
4. Priorisiere die aktuellste Nennung (spaeter im Gespraech = aktueller).

---

### Step 3 — Normalisierung und Confidence-Scoring

**Ziel:** Alle extrahierten Werte normalisieren und mit Confidence-Scores versehen.

**Normalisierungsregeln (Details in Referenzdatei):**

| Regel | Eingabe-Beispiel | Normalisierter Wert |
|-------|-----------------|---------------------|
| Waehrung → CHF | "8500 Franken", "EUR 7'200" | `{ "value": 8500, "currency": "CHF" }` |
| Monatlich ↔ Jaehrlich | "100k pro Jahr" | `{ "value": 8333, "currency": "CHF" }` (monatlich) |
| Prozent | "etwa 20%", "ein Fuenftel" | `{ "value": 20.0 }` |
| Datum | "in 5 Jahren", "2030" | `{ "value": "2031-01-01" }` (ISO-8601) |
| Prioritaet | "sehr wichtig", "Prio 1" | `{ "value": 1 }` |
| Risikokategorie | "eher konservativ" | `{ "value": "conservative" }` |

**Confidence-Scoring:**

| Quelle | Confidence |
|--------|-----------|
| Explizite Nennung durch Nutzer | 0.95 |
| Bestaetigung einer Zusammenfassung | 0.90 |
| Abgeleitet aus anderen Angaben | 0.75 |
| Geschaetzt oder aus Kontext inferiert | 0.55 |
| Aus vorherigem Gespraech uebernommen, nicht bestaetigt | 0.40 |

---

### Step 4 — FinancialState JSON zusammenbauen

**Ziel:** Das vollstaendige FinancialState-Objekt nach Schema erstellen.

**Vorgehen:**
1. Fuelle alle primaeren Dimensionsfelder mit extrahierten und normalisierten Werten.
2. Setze `schema_version: "1.0"`.
3. Setze `extracted_at` auf aktuellen Zeitstempel.
4. Setze `source_skill` auf den identifizierten Quell-Skill.
5. Setze `confidence_threshold` auf 0.7 (Standard).
6. Felder ohne Daten: Nicht ins JSON aufnehmen (keine Null-Werte fuer fehlende Dimensionen).

**Validierung vor Output:**
- Mindestens eine Dimension muss Felder mit `confidence >= 0.7` enthalten.
- Wenn keine Dimension den Schwellenwert erreicht: Fehler melden an Orchestrator.

**Output:** Vollstaendiges `FinancialState JSON` zur Weitergabe an `db-diff-planner`.
