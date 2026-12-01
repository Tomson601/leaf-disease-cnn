# Grupowanie bez etykiet

Notebook: `notebooks/06_grupowanie`

## Pomysł

Usuwamy etykiety i sprawdzamy, czy zdjęcia same podzielą się na zdrowe i chore.
K-means dostaje tylko 14 standaryzowanych cech. Etykiety wracają dopiero na końcu, do oceny.

Jak działa k-means:

1. losuje k środków grup,
2. każde zdjęcie przypisuje do najbliższego środka,
3. przesuwa środki na średnią zdjęć w grupie,
4. powtarza kroki 2–3, aż przypisania przestaną się zmieniać.

Bierzemy k = 2, bo chcemy porównać grupy z dwiema klasami. K-means nie ma założenia o współliniowości, więc używa wszystkich 14 cech.

## Metoda łokcia

![Metoda łokcia](img/grupowanie_lokiec.png)

Nie ma wyraźnego łokcia: inercja spada szybko do k = 4, a potem coraz wolniej. Dane nie dzielą się „same” na kilka wyraźnych grup.

## Wynik dla k = 2

| grupa | chore | zdrowe | udział chorych |
| --- | --- | --- | --- |
| 0 | 13 376 | 5 222 | 71,9% |
| 1 | 18 145 | 6 848 | 72,6% |

W obu grupach jest ok. 72% chorych, czyli tyle samo co w całym zbiorze. Każda grupa dostaje etykietę tej klasy,
której jest w niej więcej, więc obie dostają „chory”. K-means działa więc jak model, który zawsze mówi „chory”.
ARI (zgodność grup z etykietami, 0 = jak losowo, 1 = idealnie) wynosi 0,001.

## Co znalazł k-means

![Grupy k-means a prawdziwe etykiety](img/grupowanie_pca.png)

Po lewej grupy z k-means, po prawej prawdziwe etykiety na tym samym wykresie PCA.
K-means tnie dane wzdłuż PC1, czyli według tekstury, a zdrowe i chore liście różnią się wzdłuż PC2, czyli kolorem.
Największe różnice w danych to nie stan zdrowia.

Grupy nie odpowiadają też gatunkom (ARI 0,02), choć truskawka prawie cała trafia do jednej grupy, a wiśnia i pomarańcza do drugiej.

## Więcej grup

| k | grupy z przewagą zdrowych | accuracy | ARI |
| --- | --- | --- | --- |
| 2 | 0 | 0,723 | 0,001 |
| 4 | 1 | 0,767 | 0,061 |
| 10 | 1 | 0,780 | 0,044 |
| 20 | 5 | 0,821 | 0,028 |
| 38 | 9 | 0,845 | 0,019 |

Przy większej liczbie grup pojawiają się grupy, w których przeważają zdrowe liście, i accuracy rośnie.
Nawet przy 38 grupach jest jednak niższe niż w regresji logistycznej (0,874 w walidacji krzyżowej).
To tylko sprawdzenie na train, model do porównania to k = 2.
