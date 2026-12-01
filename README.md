# plant-disease-classification

Projekt na zaliczenie (UPP, Informatyka i Inżynieria Danych).

**Temat:** Wykrywanie chorób roślin na podstawie zdjęć liści: regresja logistyczna i grupowanie bez etykiet.

Strona z opisem projektu: https://tomson601.github.io/plant-disease-classification/

## O co chodzi

Ze zdjęć liści liczymy 14 cech (kolor, przebarwienia, tekstura) i sprawdzamy, czy da się z nich rozpoznać,
czy liść jest zdrowy, czy chory. Porównujemy dwa podejścia:

- **regresja logistyczna** – uczy się na etykietach zdrowy/chory,
- **k-means** – dostaje te same cechy, ale bez etykiet; sprawdzamy, czy sam podzieli liście na zdrowe i chore.

## Dane

[PlantVillage](https://huggingface.co/datasets/mohanty/PlantVillage) (licencja CC0): 54 305 zdjęć liści,
14 gatunków, 38 klas. Korzystamy z podziału train/test przygotowanego przez autorów zbioru (80/20).

## Notebooki

| Notebook | Co robi |
| --- | --- |
| `01_eksploracja_danych` | pobranie danych, tabela zdjęć, pierwsze wykresy |
| `02_ekstrakcja_cech` | maska liścia i 14 cech dla każdego zdjęcia |
| `02b_kontrola_cech` | podejrzane wartości, nieudane maski, IQR |
| `03_eda` | analiza eksploracyjna (tylko train) |
| `04_przygotowanie` | braki, etykieta 0/1, logarytm, zapis danych do modeli |
| `05_regresja_logistyczna` | założenia (VIF, liniowość logitu), model, ilorazy szans |
| `06_grupowanie` | k-means bez etykiet |
| `07_porownanie` | ocena obu modeli na zbiorze testowym |

## Jak uruchomić

```bash
python -m venv venv
source venv/Scripts/activate      # Windows, Git Bash
pip install -r requirements.txt
```

Potem notebooki po kolei, od `01` do `07` (uruchamiane z folderu `notebooks/`).
Notebook 01 pobiera ok. 2 GB danych do `data/raw/`.

Podgląd strony: `zensical serve`.

## Autorzy

[Tomasz Jarko](https://github.com/Tomson601)
[Dawid Kowalewski](https://github.com/Bichlep)
