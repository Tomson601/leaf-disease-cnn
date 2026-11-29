# Dane

## Źródło

Zbiór [PlantVillage](https://huggingface.co/datasets/mohanty/PlantVillage) to 54 305 zdjęć liści
zebranych przez zespół Penn State i opisanych przez ekspertów.
Oryginał jest na licencji CC0 ([Mendeley Data](https://data.mendeley.com/datasets/tywbtsjrjv/1)).

## Jak pobieramy dane

Notebook `notebooks/01_eksploracja_danych` pobiera `data.zip` oraz gotowy podział autorów
(`color_train.txt`, `color_test.txt`)

## Struktura zbioru

| | |
| --- | --- |
| Zdjęcia | 54 305, 256 × 256 px, RGB |
| Klasy | 38 (26 chorób, 12 zdrowych) |
| Gatunki | 14 |
| Podział | 80% train / 20% test, zdjęcia jednego liścia tylko po jednej stronie |

## Liczebność klas

![Liczebność 38 klas](img/liczebnosc_klas.png)

Klasy są bardzo nierówne: Potato___healthy ma 152 zdjęcia, a Orange___Haunglongbing 5 507 (36×).

## Zdrowe i chore liście

![Zdrowe a chore](img/zdrowe_chore.png)

Chore liście to 72.2% zbioru.

## Przykładowe zdjęcia

![Losowe zdjęcia](img/przyklady_losowe.png)
![Klasy pomidora](img/pomidor_klasy.png)

## Gatunek a stan zdrowia

Soja, borówka i malina mają w zbiorze tylko liście zdrowe, a pomarańcza i dynia tylko chore.
Gdyby gatunek był cechą wejściową, model nauczyłby się skrótu „gatunek = stan zdrowia”
zamiast rozpoznawać objawy. **Dlatego gatunku nie podajemy modelom.**

## Wnioski

- Zbiór jest duży i spójny: wszystkie zdjęcia mają ten sam rozmiar, więc nie trzeba ich ujednolicać.
- Silna nierównowaga klas.
