# Przygotowanie danych

Notebook: `notebooks/04_przygotowanie`

## Braki danych

Braki są tylko w 8 wierszach, w których nie udało się zrobić maski liścia. W takim wierszu brakuje wszystkich cech,
więc nie ma czego uzupełniać. Usuwamy te 8 zdjęć i zostaje 54 297 (43 591 train i 10 706 test).

## Etykieta

Przewidujemy, czy liść jest chory: **chory = 1, zdrowy = 0**. Klasą pozytywną jest choroba, bo to ją chcemy wykryć.

Zmiennych kategorycznych nie kodujemy, bo żadnej nie dajemy modelom. Jedyną kandydatką był gatunek,
ale pominęliśmy go celowo (patrz [Dane](dane.md)). Wszystkie 14 cech to liczby.

## Logarytm dla skośnych cech

![Przed i po logarytmie](img/przygotowanie_log.png)

`pct_yellow` i `pct_brown` mają u większości liści wartość prawie 0 i długi ogon w prawo.
Zamieniamy je na log(x + 0,001). Dodajemy 0,001, bo log(0) nie istnieje.

## Zbalansowanie klas

| | zdrowy | chory |
| --- | --- | --- |
| train | 27,7% | 72,3% |
| test | 28,1% | 71,9% |

Proporcje w train i test są prawie takie same. Chorych jest jednak prawie 3 razy więcej, dlatego:

- w regresji logistycznej używamy `class_weight="balanced"`, czyli błąd na zdrowym liściu waży więcej,
- oprócz accuracy patrzymy na precision, recall, F1, AUC i recall zdrowych.

## Standaryzacja

Standaryzacja odejmuje od cechy średnią i dzieli ją przez odchylenie standardowe. Potrzebuje jej regresja logistyczna
(żeby współczynniki dało się porównać) i k-means (bo liczy odległości).

Średnią i odchylenie liczymy **tylko na train**, a potem tych samych liczb używamy dla testu. Gdybyśmy liczyli je na całości,
do modelu przeciekłaby informacja o zbiorze testowym. W kodzie robi to `Pipeline(StandardScaler(), model)`.

## Wynik

Plik `data/processed/dane_modele.csv` z 54 297 wierszami. Oba modele korzystają z tego samego pliku i tego samego podziału.
