# Wykrywanie chorób roślin na podstawie zdjęć liści

**Regresja logistyczna i grupowanie bez etykiet**

## O projekcie

Choroby liści obniżają plony. Chcieliśmy sprawdzić, czy ze zwykłego zdjęcia liścia da się rozpoznać, czy roślina jest chora.

Ze zdjęć liczymy 14 cech: kolor, przebarwienia i teksturę liścia. Na tych samych cechach porównujemy dwa podejścia:

| Metoda | Jak się uczy | Rozdział |
| --- | --- | --- |
| Regresja logistyczna | z etykietami zdrowy/chory (uczenie nadzorowane) | [Regresja logistyczna](regresja.md) |
| K-means | bez etykiet, sam szuka grup | [Grupowanie bez etykiet](grupowanie.md) |

## Wynik w skrócie

Regresja logistyczna rozpoznaje stan liścia w 87% przypadków (AUC 0,95).
K-means bez etykiet nie odróżnia zdrowych liści od chorych, tylko dzieli zdjęcia według tekstury.
Szczegóły w rozdziale [Porównanie i wnioski](wyniki.md).

## Dane

Zbiór **PlantVillage**: 54 305 zdjęć liści, 14 gatunków roślin, 38 klas. Więcej w rozdziale [Dane](dane.md).

## Kolejne kroki

1. [Dane](dane.md): skąd są, jak wyglądają
2. [Ekstrakcja cech](cechy.md): zamiana zdjęć na tabelę liczb
3. [Analiza eksploracyjna](eda.md): rozkłady, korelacje, wartości odstające
4. [Przygotowanie danych](przygotowanie.md): braki, etykieta, logarytm, standaryzacja
5. [Regresja logistyczna](regresja.md): założenia, model, ilorazy szans
6. [Grupowanie bez etykiet](grupowanie.md): k-means
7. [Porównanie i wnioski](wyniki.md): wyniki na zbiorze testowym

## Autorzy

- [Tomasz Jarko](https://github.com/Tomson601)
- [Dawid Kowalewski](https://github.com/Bichlep)

Kod: [github.com/Tomson601/plant-disease-classification](https://github.com/Tomson601/plant-disease-classification)
