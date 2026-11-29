# Wykrywanie chorób roślin na podstawie zdjęć liści

**Porównanie klasycznych modeli uczenia nadzorowanego, sieci CNN i grupowania bez etykiet**

## Cel projektu

Choroby liści obniżają plony, a wczesne rozpoznanie pozwala szybciej zareagować.
Sprawdzamy, czy chorobę rośliny da się skutecznie rozpoznać ze zwykłego zdjęcia.

Ze zdjęć budujemy tabelę cech o konkretnym znaczeniu: kolor, plamy, tekstura i kształt liścia.
Na niej trenujemy klasyczne modele uczenia nadzorowanego. Wyniki porównujemy z siecią CNN,
uczoną bezpośrednio na zdjęciach, oraz z grupowaniem bez etykiet, które sprawdza,
czy zdjęcia same układają się w grupy zgodne z predefiniowanym klasami.

## Dane

Zbiór **PlantVillage**: 54 305 zdjęć liści, 38 klas, 14 gatunków roślin,
26 klas chorób i 12 klas zdrowych liści. Szczegóły w rozdziale [Dane](dane.md).

## Metody

| Metoda | Zadanie | Rozdział |
| --- | --- | --- |
| Regresja logistyczna | zdrowy czy chory liść | [Regresja logistyczna](modele/regresja-logistyczna.md) |
| Random Forest, SVM, kNN | 38 klas (gatunek + choroba) | [Random Forest, SVM, kNN](modele/klasyczne.md) |
| Sieć CNN (transfer learning) | 38 klas, model porównawczy | [CNN](modele/cnn.md) |
| K-means, grupowanie hierarchiczne | grupy bez etykiet | [Grupowanie bez etykiet](grupowanie.md) |

## Przebieg projektu

1. [Dane](dane.md): źródło, struktura zbioru, pierwsze obserwacje
2. [Ekstrakcja cech](cechy.md): zamiana zdjęć na tabelę liczb
3. [Analiza eksploracyjna](eda.md): statystyki, rozkłady, korelacje, wartości odstające
4. [Przygotowanie danych](przygotowanie.md): braki, standaryzacja, podział train/test
5. Modele: [regresja logistyczna](modele/regresja-logistyczna.md), [RF, SVM, kNN](modele/klasyczne.md), [CNN](modele/cnn.md)
6. [Grupowanie bez etykiet](grupowanie.md)
7. [Wyniki](wyniki.md): porównanie wszystkich modeli
8. [Interpretacja](interpretacja.md): które cechy liścia zdradzają chorobę
9. [Wnioski](wnioski.md): przydatność w praktyce i ograniczenia

## Autorzy

- [Tomasz Jarko](https://github.com/Tomson601)
- [Dawid Kowalewski](https://github.com/Bichlep)

Kod źródłowy: [github.com/Tomson601/plant-disease-classification](https://github.com/Tomson601/plant-disease-classification)