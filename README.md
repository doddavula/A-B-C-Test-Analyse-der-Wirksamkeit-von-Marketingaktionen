# A/B/C-Test – Analyse der Wirksamkeit von Marketingaktionen #
## 1. Projektübersicht

In diesem Projekt analysiere ich die Wirksamkeit von drei verschiedenen Marketingaktionen (Promotion 1, 2 und 3).

Ziel ist es, die Umsatzperformance der drei Marketingaktionen zu vergleichen und mithilfe statistischer Tests zu untersuchen, ob signifikante Unterschiede bestehen.

## 2. Verwendete Technologien

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook


## 3. Datensatz

Der Datensatz enthält 548 Beobachtungen mit Informationen zu:

- Marktgröße
- Standort-ID
- Alter des Geschäfts
- Marketingpromotion
- Kalenderwoche
- Umsatz (in Tausend USD)

**Datenquelle:** [Marketing Campaign A/B Test – Kaggle](https://www.kaggle.com/datasets/chebotinaa/fast-food-marketing-campaign-ab-test)

## 4. Datenaufbereitung

Folgende Schritte wurden durchgeführt:

- Datensatz geladen und untersucht
- Datentypen überprüft
- Fehlende Werte kontrolliert
- Doppelte Datensätze überprüft
- Verteilung der drei Marketingaktionen analysiert

**Ergebnis:**
- 548 Datensätze
- Keine fehlenden Werte
- Keine doppelten Datensätze

## 5. Explorative Datenanalyse (EDA)

Die durchschnittlichen Umsätze der drei Marketingaktionen wurden berechnet.

| Marketingaktion | Anzahl | Durchschnittlicher Umsatz (Tsd. USD) |
|---|---:|---:|
| Promotion 1 | 172 | 58,10 |
| Promotion 2 | 188 | 47,33 |
| Promotion 3 | 188 | 55,36 |

### Visualisierungen

- Boxplot zur Analyse der Umsatzverteilung
- Balkendiagramm zum Vergleich der durchschnittlichen Umsätze

## 6. Statistische Analyse

### 6.1 One-Way-ANOVA-Test

Mit dem ANOVA-Test wurde untersucht, ob sich die durchschnittlichen Umsätze der drei Marketingaktionen statistisch signifikant unterscheiden.

**Ergebnisse:**

- F-Statistik: 21,953
- p-Wert: kleiner als 0,05
- Ergebnis: Statistisch signifikanter Unterschied

### 6.2 Tukey-HSD-Test

Der Tukey-HSD-Test wurde durchgeführt, um festzustellen, zwischen welchen Marketingaktionen signifikante Unterschiede bestehen.

| Vergleich | Ergebnis |
|---|---|
| Promotion 1 vs. 2 | Signifikanter Unterschied |
| Promotion 1 vs. 3 | Kein signifikanter Unterschied |
| Promotion 2 vs. 3 | Signifikanter Unterschied |

### 6.3 Effektstärke – Eta-Squared (η²)

Die Effektstärke wurde berechnet, um den Einfluss der Marketingaktion auf die Umsatzunterschiede zu bewerten.

- Eta-Squared (η²): 0,0746
- Erklärte Varianz: 7,46 %
- Effektstärke: Mittel

## 7. Geschäftliche Erkenntnisse

- Promotion 1 erzielte den höchsten durchschnittlichen Umsatz.
- Promotion 3 erzielte ebenfalls signifikant höhere Umsätze als Promotion 2.
- Zwischen Promotion 1 und Promotion 3 wurde kein signifikanter Unterschied festgestellt.
- Promotion 2 erzielte den niedrigsten durchschnittlichen Umsatz.

**Fazit:**

Die Ergebnisse zeigen, dass Promotion 1 und Promotion 3 eine bessere Umsatzperformance als Promotion 2 aufweisen. Promotion 1 erzielte den höchsten durchschnittlichen Umsatz, unterscheidet sich jedoch statistisch nicht signifikant von Promotion 3.

## 8. Projektstruktur

```text
Marketing_Promotion_Analysis/
│
├── data/
│   └── WA_Marketing-Campaign.csv
│
├── notebooks/
│   └── 01_Datenanalyse.ipynb
│
├── visualizations/
│   └── promotion_comparison.png
│
└── README.md

## 9. Fazit

In diesem Projekt habe ich praktische Erfahrungen in der explorativen Datenanalyse und statistischen Auswertung gesammelt.

Dabei habe ich Python und Pandas zur Datenanalyse sowie ANOVA, Tukey HSD und Eta-Squared zur statistischen Bewertung eingesetzt.

Die Ergebnisse wurden mit Diagrammen visualisiert und in geschäftliche Erkenntnisse umgewandelt.
