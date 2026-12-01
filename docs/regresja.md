# Regresja logistyczna

Notebook: `notebooks/05_regresja_logistyczna`

## Dlaczego ten model

- Zadanie jest binarne (chory albo zdrowy), a regresja logistyczna to podstawowy model do takiego zadania.
- Zwraca prawdopodobieństwo choroby, więc można policzyć AUC i narysować krzywą ROC.
- Łatwo ją zinterpretować: z współczynników robimy ilorazy szans i widać, które cechy zwiększają szansę choroby.

Model liczy logit, czyli log(p / (1 − p)), jako sumę cech pomnożonych przez współczynniki,
a potem zamienia go na prawdopodobieństwo funkcją logistyczną.

## Założenia

| Założenie | Wynik |
| --- | --- |
| zmienna wynikowa binarna | tak, chory = 1, zdrowy = 0 |
| niezależne obserwacje | podział autorów trzyma zdjęcia jednego liścia po jednej stronie |
| duża próba | 43 591 zdjęć na 12 cech |
| brak silnej współliniowości | po usunięciu 2 cech wszystkie VIF < 5 |
| liniowość logitu | spełniona dla najważniejszych cech, dla kilku słabszych nie |

### Współliniowość (VIF)

VIF mówi, jak dobrze cechę da się przewidzieć z pozostałych. Przy VIF > 10 współczynniki są niestabilne.
Usuwaliśmy po kolei cechę z największym VIF:

1. `glcm_homogeneity` (VIF 26,5),
2. `v_std` (VIF 10,3).

Zostało 12 cech, największy VIF to 4,7 (`h_mean`).

### Liniowość logitu

![Liniowość logitu](img/regresja_liniowosc.png)

Każdą cechę dzielimy na 10 przedziałów i w każdym liczymy logit udziału chorych. Jeśli punkty układają się w linię, założenie jest spełnione.
Dla `h_mean`, `s_mean`, `pct_yellow`, `pct_brown` i `glcm_correlation` zależność jest mniej więcej liniowa.
Dla `v_mean`, `s_std`, `h_std` i `glcm_energy` wykres się wygina. To słabsze cechy, więc zostawiamy je w modelu,
ale ich współczynników nie interpretujemy zbyt mocno.

## Ustawienia i walidacja krzyżowa

Model to `Pipeline(StandardScaler(), LogisticRegression(class_weight="balanced", max_iter=1000))`.
Sprawdziliśmy go 5-krotną walidacją krzyżową na train (z wymieszaniem wierszy):

| accuracy | precision | recall | F1 | AUC |
| --- | --- | --- | --- | --- |
| 0,874 | 0,959 | 0,863 | 0,908 | 0,951 |

Wyniki w 5 częściach różnią się o mniej niż 0,02, więc model jest stabilny.

## Które cechy zwiększają szansę choroby

![Ilorazy szans](img/regresja_ilorazy_szans.png)

Cechy są standaryzowane, więc iloraz szans mówi, ile razy zmienia się szansa choroby, gdy cecha rośnie o 1 odchylenie standardowe.

| Cecha | Iloraz szans | Co to znaczy |
| --- | --- | --- |
| `h_std` | 5,6 | nierówny kolor liścia (plamy) mocno zwiększa szansę choroby |
| `pct_yellow` | 5,1 | żółknięcie |
| `glcm_correlation` | 2,5 | bardziej jednolita, „rozmyta” tekstura |
| `s_mean` | 2,0 | bardziej nasycony kolor |
| `pct_brown` | 1,7 | brązowe plamy |
| `h_mean` | 0,21 | bardziej zielony odcień to mniejsza szansa choroby |
| `s_std` | 0,28 | |
| `v_mean` | 0,43 | jaśniejszy liść |

`pct_green` ma iloraz 2,7, choć intuicyjnie więcej zieleni powinno oznaczać zdrowy liść. To efekt korelacji z `h_mean` i `pct_yellow`:
przy tym samym odcieniu i tej samej żółci model używa `pct_green` do poprawki. Pojedynczego współczynnika nie czytamy więc w oderwaniu od reszty.

Wynik na zbiorze testowym jest w rozdziale [Porównanie i wnioski](wyniki.md).
