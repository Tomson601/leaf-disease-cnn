# Porównanie i wnioski

Notebook: `notebooks/07_porownanie`

Oba modele zostały wytrenowane na train. Tutaj pierwszy raz używamy zbioru testowego: 10 706 zdjęć (7 693 chorych i 3 013 zdrowych).

## Miary jakości

| Model | accuracy | precision | recall | F1 | recall zdrowych | AUC |
| --- | --- | --- | --- | --- | --- | --- |
| regresja logistyczna | 0,869 | 0,949 | 0,864 | 0,904 | 0,883 | 0,945 |
| k-means (k = 2) | 0,719 | 0,719 | 1,000 | 0,836 | 0,000 | – |
| zawsze „chory” | 0,719 | 0,719 | 1,000 | 0,836 | 0,000 | – |

- **precision** – ile liści uznanych za chore naprawdę jest chorych,
- **recall** – ile chorych liści model znalazł,
- **recall zdrowych** – ile zdrowych liści model uznał za zdrowe,
- **AUC** – jak dobrze model układa chore liście przed zdrowymi (0,5 = losowo). K-means nie daje prawdopodobieństwa, więc AUC nie ma.

Ostatni wiersz to punkt odniesienia: model, który niczego się nie nauczył. K-means wypada dokładnie tak samo.

## Macierze pomyłek

![Macierze pomyłek](img/porownanie_macierze.png)

Regresja logistyczna:

- z 7 693 chorych liści rozpoznała 6 644, a 1 049 uznała za zdrowe,
- z 3 013 zdrowych rozpoznała 2 659, a 354 uznała za chore.

K-means wszystkie liście uznał za chore.

## Krzywa ROC

![Krzywa ROC](img/porownanie_roc.png)

AUC = 0,945. Wynik na teście jest prawie taki sam jak w walidacji krzyżowej (0,951), więc model się nie przeuczył.

## Gdzie regresja się myli

| Gatunek | zdjęć w teście | accuracy |
| --- | --- | --- |
| dynia (Squash) | 378 | 0,34 |
| borówka (Blueberry) | 324 | 0,53 |
| jabłoń (Apple) | 611 | 0,82 |
| pomidor (Tomato) | 3 638 | 0,84 |
| kukurydza, winorośl, soja | 794, 756, 972 | 0,97–0,98 |

Najtrudniejsza jest dynia: mączniak prawdziwy to biały nalot, a nasze cechy szukają żółci i brązu.
Z chorób najczęściej mylone są mozaika pomidora (83% błędów), Target Spot (54%) i przędziorek (49%).
To choroby, które kolorem przypominają zdrowy liść.

## Wnioski

1. **Regresja logistyczna działa dobrze**: 87% trafności i AUC 0,95 na zbiorze testowym, na samych 12 prostych cechach.
2. **Grupowanie bez etykiet nie odróżnia zdrowych od chorych.** Największe różnice w danych to tekstura i sposób zrobienia zdjęcia, a nie choroba.
   Do rozpoznania choroby potrzebne są etykiety.
3. **Najważniejsze objawy**: nierówny kolor liścia, żółknięcie i niższy, mniej zielony odcień. Jasność prawie nic nie mówi.
4. **Choroby bez przebarwień** (mączniak, mozaika, przędziorek) są dla tych cech trudne.

## Ograniczenia

- Zdjęcia PlantVillage są robione w laboratorium: jeden liść na jednolitym tle. Na zdjęciu z pola wynik byłby pewnie gorszy.
- Progi kolorów dobraliśmy na pomidorze, a stosujemy do wszystkich gatunków.
- Maska z wersji segmented czasem zawiera tło (pojedyncze truskawki).
- Dla kilku słabszych cech założenie o liniowości logitu nie jest spełnione.
- Model mówi tylko „zdrowy albo chory”, nie mówi, jaka to choroba.

## Co można poprawić

- dodać cechy, które wykrywają biały nalot (np. udział bardzo jasnych pikseli o niskim nasyceniu),
- spróbować modelu nieliniowego (np. Random Forest), który poradzi sobie z cechami nieliniowymi,
- sprawdzić model na własnych zdjęciach z telefonu.
