# B – Balíček obchod

E-shop poroste, proto výpočty dopravy uložíme do balíčku `obchod`.

## Úkol

1. Ze složky `obchod` udělejte balíček: přidejte do ní soubor `__init__.py` (může být prázdný).
2. V souboru `obchod/doprava.py` napište funkci

   `cenaDopravy(hmotnost: float) -> int`

   Vrátí cenu dopravy v Kč podle hmotnosti zásilky v kg:

   | Hmotnost | Cena |
   |---|---|
   | do 2 kg včetně | 79 Kč |
   | do 10 kg včetně | 129 Kč |
   | více než 10 kg | 199 Kč |

   ```python
   print(cenaDopravy(2))     # 79
   print(cenaDopravy(2.1))   # 129
   ```

Složku `__pycache__`, kterou Python vytvoří, do gitu nepřidávejte.
