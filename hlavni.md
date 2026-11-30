# D – Hlavní program

V souboru `hlavni.py` použijte své moduly z úkolů A–C.

## Importy

- `import eshop`
- `from eshop import jeSkladem`
- `from obchod.doprava import cenaDopravy`
- modul `logistika` importujte libovolným způsobem kromě `import *`

## Struktura programu

- Všechny výpisy patří do funkce `main() -> None`.
- Na konci souboru je `main guard`, který zavolá `main()`. Při `import hlavni` se tak nic nevypíše.

## Výstup

Funkce `main()` vypíše **přesně** těchto pět řádků. Všechny hodnoty spočítejte voláním funkcí z modulů, průměrnou cenu zaokrouhlete na 2 desetinná místa.

```text
Cena trička s DPH: 302.5 Kč
Průměrná cena: 373.33 Kč
Mikina skladem: False
Doprava za 3 kg: 129 Kč
Krabic pro 100 kusů: 9
```

| Řádek | Výpočet |
|---|---|
| Cena trička s DPH | tričko stojí 250 Kč bez DPH |
| Průměrná cena | ceny 250, 690 a 180 Kč |
| Mikina skladem | mikin je na skladě 0 kusů |
| Doprava za 3 kg | zásilka váží 3 kg |
| Krabic pro 100 kusů | 100 kusů, 12 kusů v krabici |
