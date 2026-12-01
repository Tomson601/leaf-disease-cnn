# Dane

Notebook: `notebooks/01_eksploracja_danych`

## Skąd są dane

[PlantVillage](https://huggingface.co/datasets/mohanty/PlantVillage) to 54 305 zdjęć liści zrobionych przez zespół
z Penn State i opisanych przez ekspertów. Licencja CC0 ([oryginał na Mendeley Data](https://data.mendeley.com/datasets/tywbtsjrjv/1)).

Pobieramy z Hugging Face archiwum `data.zip` i dwa pliki z podziałem train/test przygotowanym przez autorów zbioru.

## Co jest w zbiorze

| | |
| --- | --- |
| Zdjęcia | 54 305, 256 × 256 px, RGB |
| Klasy | 38 (26 chorób, 12 zdrowych) |
| Gatunki | 14 |
| Podział | 43 596 train, 10 709 test (ok. 80/20) |

Autorzy podzielili zbiór tak, że zdjęcia jednego liścia są tylko w train albo tylko w test. Gdyby było inaczej,
model widziałby na teście prawie te same zdjęcia co w treningu i wynik byłby zawyżony.

## Liczebność klas

![Liczebność 38 klas](img/liczebnosc_klas.png)

Klasy są bardzo nierówne: Potato___healthy ma 152 zdjęcia, a Orange___Haunglongbing 5 507 (36 razy więcej).

## Zdrowe i chore

![Zdrowe a chore](img/zdrowe_chore.png)

Chorych liści jest 72,2%, prawie 3 razy więcej niż zdrowych. Trzeba o tym pamiętać przy ocenie modeli:
model, który zawsze mówi „chory”, miałby 72% trafności.

## Przykładowe zdjęcia

![Losowe zdjęcia](img/przyklady_losowe.png)

![Klasy pomidora](img/pomidor_klasy.png)

## Gatunek a stan zdrowia

Soja, borówka i malina mają w zbiorze tylko zdrowe liście, a pomarańcza i dynia tylko chore.
Gdyby model dostał gatunek jako cechę, nauczyłby się „soja = zdrowa” zamiast rozpoznawać objawy.
Dlatego **gatunku nie dajemy modelom**.
