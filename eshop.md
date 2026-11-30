# A – Vlastní modul eshop

Pro e-shop s firemním oblečením napište vlastní modul `eshop.py` s výpočty cen. Modul budou používat další programy, proto po importu nesmí nic vypisovat.

## Požadavky na modul

1. Na **prvním řádku** souboru je docstring modulu, který stručně popisuje jeho obsah.
2. Konstanta `SAZBA_DPH` s hodnotou `0.21`.
3. Modul `statistics` importujte s aliasem `stat`.

## Funkce

1. `cenaVcetneDph(cena: float, sazbaDph: float = SAZBA_DPH) -> float`

   Vrátí cenu včetně DPH zaokrouhlenou na 2 desetinná místa. Když sazbu nepředáme, použije konstantu `SAZBA_DPH`.

   ```python
   print(cenaVcetneDph(250))         # 302.5
   print(cenaVcetneDph(250, 0.12))   # 280.0
   ```

2. `jeSkladem(pocetKusu: int) -> bool`

   Vrátí `True`, když je na skladě aspoň jeden kus, jinak `False`.

3. `prumernaCena(ceny: list[float]) -> float`

   Vrátí průměr cen ze seznamu. Použijte funkci `mean` z modulu `statistics` (přes alias `stat`).

   ```python
   print(prumernaCena([250, 690, 180]))   # 373.3333333333333
   ```

## Zkouška modulu

Napište funkci `main() -> None`, která funkce modulu vyzkouší: zavolá je a výsledky vypíše. Co přesně vypíše, je na vás.

Na konec souboru přidejte `main guard`, který zavolá `main()`. Zkouška tak proběhne **jen** při spuštění `python eshop.py`, ne při `import eshop`.
