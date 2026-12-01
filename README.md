# autoconsommation-batterie
# Autoconsommation et batterie sur un site tertiaire

Analyse d'une semaine de données (pas de 15 min) d'un bâtiment de bureaux
équipé de 150 kWc de panneaux solaires, et simulation d'une batterie
de 200 kWh / 100 kW pilotée par une stratégie à règles.

## Résultats
- Taux d'autoconsommation : 87 % sans batterie -> 95 % avec
- Gain : environ 40 € par semaine
- Sur l'autoconsommation seule, la batterie n'est pas rentable :
  il faudrait cumuler plusieurs usages (écrêtage, arbitrage, services système).

## Outils
Python, Pandas, NumPy, Matplotlib
