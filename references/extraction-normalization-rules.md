# Extraction & Normalization Rules — Referenz

---

## 1. Waehrungs-Normalisierung

**Standard-Waehrung:** CHF (Schweizer Franken)

| Eingabe-Muster | Normalisierung |
|----------------|---------------|
| "CHF 8'500", "8500 CHF", "8500.-" | `{ "value": 8500, "currency": "CHF" }` |
| "8500 Franken", "achttausendfuenfhundert" | `{ "value": 8500, "currency": "CHF" }` |
| "EUR 7'200", "7200 Euro" | `{ "value": 7200, "currency": "EUR" }` (Anmerkung: Umrechnung optional) |
| "100k", "100'000" | `{ "value": 100000, "currency": "CHF" }` |
| "1.2 Mio", "1,2 Millionen" | `{ "value": 1200000, "currency": "CHF" }` |

**Regeln:**
- Schweizer Tausender-Trennung (Apostroph): "8'500" → 8500
- Deutsche Tausender-Trennung (Punkt): "8.500" → 8500
- Dezimal-Komma: "8,5" → 8.5
- Dezimal-Punkt: "8.5" → 8.5 (nur bei max. 2 Nachkommastellen)
- Fehlende Waehrung: Default CHF

---

## 2. Zeitraum-Normalisierung

**Standard-Basis:** Monatlich

| Eingabe-Muster | Normalisierung (monatlich) |
|----------------|---------------------------|
| "8'500 pro Monat" | 8500 |
| "102'000 pro Jahr", "102k p.a." | 8500 (÷ 12) |
| "2'100 pro Woche" | 9100 (× 52 ÷ 12) |
| "200 pro Tag" | 4333 (× 260 ÷ 12, Arbeitstage) |

**Regeln:**
- Budget-Werte: Immer monatlich normalisieren
- Versicherungspraemien: Immer jaehrlich normalisieren
- Sparziele: Immer Gesamtbetrag + monatlicher Beitrag

---

## 3. Datum-Normalisierung

**Format:** ISO-8601 (YYYY-MM-DD)

| Eingabe-Muster | Normalisierung |
|----------------|---------------|
| "2030" | "2030-01-01" |
| "in 5 Jahren" | "<aktuelles Jahr + 5>-01-01" |
| "naechstes Jahr" | "<aktuelles Jahr + 1>-01-01" |
| "mit 65" (Nutzer ist 40) | "<aktuelles Jahr + 25>-01-01" |
| "Fruehling 2028" | "2028-04-01" |
| "Ende 2029" | "2029-12-31" |

---

## 4. Kategorien-Mapping

### Sparziel-Kategorien

| Eingabe-Muster | Kategorie |
|----------------|-----------|
| Eigenheim, Haus, Wohnung, Immobilie, Hauskauf | `property` |
| Pension, Rente, Fruehpensionierung, Altersvorsorge | `retirement` |
| Ausbildung, Studium, Kinder-Ausbildung, Uni | `education` |
| Notgroschen, Notfallreserve, Polster, Reserve | `emergency` |
| FIRE, finanzielle Freiheit, finanzielle Unabhaengigkeit | `fire` |
| Reise, Weltreise, Sabbatical | `travel` |
| Alles andere | `other` |

### Schulden-Typen

| Eingabe-Muster | Typ |
|----------------|-----|
| Hypothek, Hypo, Immobilienkredit | `mortgage` |
| Konsumkredit, Privatkredit, Kleinkredit | `consumer_loan` |
| Leasing, Autoleasing | `leasing` |
| Kreditkarte, Kreditkartenschuld | `credit_card` |
| Alles andere | `other` |

### Versicherungs-Typen

| Eingabe-Muster | Typ |
|----------------|-----|
| Krankenversicherung, KVG, Grundversicherung | `health` |
| Haftpflicht, Privathaftpflicht | `liability` |
| Hausrat, Hausratversicherung | `household` |
| Rechtsschutz, Rechtsschutzversicherung | `legal` |
| Lebensversicherung, Risiko-LV, Todesfallkapital | `life` |
| IV-Zusatz, Erwerbsunfaehigkeit, Disability | `disability` |
| Unfallversicherung, UVG, UVG-Zusatz | `accident` |
| Alles andere | `other` |

### Risikokategorien

| Eingabe-Muster | Kategorie |
|----------------|-----------|
| konservativ, sicherheitsorientiert, defensiv | `conservative` |
| ausgewogen, balanced, moderat | `balanced` |
| wachstumsorientiert, growth, dynamisch | `growth` |
| aggressiv, risikofreudig, offensiv | `aggressive` |

---

## 5. Prioritaeten-Mapping

| Eingabe-Muster | Prioritaet (1-5) |
|----------------|------------------|
| "hoechste Prioritaet", "Prio 1", "am wichtigsten" | 1 |
| "sehr wichtig", "Prio 2", "hoch" | 2 |
| "mittel", "Prio 3", "wichtig aber nicht dringend" | 3 |
| "nice-to-have", "Prio 4", "waere schoen" | 4 |
| "niedrig", "Prio 5", "irgendwann" | 5 |

---

## 6. Flexibilitaets-Mapping

| Eingabe-Muster | Wert |
|----------------|------|
| "fix", "fest", "nicht verhandelbar", "muss" | `fix` |
| "flexibel", "anpassbar", "ungefaehr", "circa" | `flexible` |
