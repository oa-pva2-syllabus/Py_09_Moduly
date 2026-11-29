# C – Standardní knihovna

Sklad a marketingové oddělení e-shopu potřebují pár pomocných výpočtů. Napište je do souboru `logistika.py` s využitím modulů standardní knihovny.

## Importy

Na začátku souboru použijte přesně tyto tři způsoby importu:

- modul `math` celý: `import math`,
- z modulu `random` jen funkci `choice`,
- z modulu `statistics` jen funkci `median`.

Nepoužívejte `import *`.

## Funkce

1. `pocetKrabic(pocetKusu: int, kusuVKrabici: int) -> int`

   Sklad balí zboží do krabic. Vrátí, kolik krabic je potřeba – i neúplná krabice se počítá celá. Použijte `math.ceil`.

   ```python
   print(pocetKrabic(100, 12))   # 9
   print(pocetKrabic(24, 12))    # 2
   ```

2. `vylosujVyherce(zakaznici: list[str]) -> str`

   Marketing losuje výherce věrnostní soutěže. Vrátí náhodně vybrané jméno ze seznamu zákazníků.

   ```python
   print(vylosujVyherce(["Novák", "Svobodová", "Dvořák"]))   # např. Svobodová
   ```

3. `medianTrzeb(trzby: list[float]) -> float`

   Vrátí medián denních tržeb.

   ```python
   print(medianTrzeb([12500, 8900, 15300]))   # 12500
   print(medianTrzeb([100, 200, 300, 400]))   # 250.0
   ```

Pozor: svůj soubor nepojmenovávejte `random.py`, `math.py` ani `statistics.py`.
