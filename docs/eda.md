# Analiza eksploracyjna

Notebook: `notebooks/03_eda`

Analizujemy tylko **zbiór treningowy**: 43 591 zdjęć (31 521 chorych i 12 070 zdrowych), bez braków danych.
Zbiór testowy zostawiamy na koniec, żeby nasze decyzje nie były dopasowane do testu.

## Rozkłady cech

![Rozkłady cech: zdrowe a chore](img/eda_rozklady.png)

Zdrowe liście mają wyższy odcień (są bardziej zielone) i niższe nasycenie. Chore mają więcej żółci i brązu.
Rozkłady `pct_yellow` i `pct_brown` są mocno skośne (skośność 3,5 i 5,0): u większości liści wartość jest bliska zera.

## Które cechy odróżniają zdrowe od chorych

Używamy d Cohena: różnicy średnich podzielonej przez odchylenie standardowe. Umownie 0,2 to mały efekt, 0,5 średni, 0,8 duży.

![Siła efektu (d Cohena)](img/eda_sila_efektu.png)

| Siła różnicy | Cechy (d Cohena) |
| --- | --- |
| duża (\|d\| ≥ 0,8) | `h_mean` (−1,26), `glcm_correlation` (1,02), `s_mean` (0,99) |
| średnia (0,5–0,8) | `pct_yellow` (0,64), `glcm_contrast` (−0,52), `pct_brown` (0,52) |
| mała (< 0,2) | `pct_dark`, `glcm_energy`, `v_mean`, `v_std` |

![Najsilniejsze cechy](img/eda_boxploty_top.png)

Jasność liścia prawie nie zależy od choroby.

## Czy to nie jest różnica między gatunkami?

![Dwie najlepsze cechy w podziale na gatunki](img/eda_gatunki.png)

`h_mean` jest wyższy u zdrowych w każdym z 9 gatunków, które mają i zdrowe, i chore liście (u pomidora tylko trochę).
`glcm_correlation` jest wyższy u chorych prawie wszędzie, ale u kukurydzy odwrotnie. Żadna cecha nie wystarczy sama, model musi łączyć kilka.

## Korelacje

![Macierz korelacji](img/eda_korelacje.png)

Cechy tekstury częściowo się dublują: `glcm_homogeneity` z `glcm_energy` (r = 0,89) i `glcm_contrast` z `glcm_homogeneity` (r = −0,86).
Dla regresji logistycznej to problem, dlatego przed modelem sprawdzamy VIF.

## Wartości odstające

Według reguły IQR najwięcej wartości odstających mają `pct_brown` (16%) i `pct_yellow` (14%).
To skutek skośnych rozkładów, czyli prawdziwe, mocno chore liście, a nie błędy. Nie usuwamy ich, tylko logarytmujemy te dwie cechy.

## PCA

![PCA](img/eda_pca.png)

PCA rzutuje 14 cech na 2 osie. PC1 to głównie tekstura, PC2 głównie kolor.
Zdrowe liście są niżej na PC2, ale w środku mocno nachodzą na chore, więc prosty model rozdzieli je tylko częściowo.

## Wnioski

- Najwięcej o chorobie mówią **odcień, nasycenie i tekstura**, a jasność prawie nic.
- Cechy tekstury częściowo się dublują, więc przed regresją trzeba usunąć nadmiarowe.
- Największa zmienność w danych (PC1) to tekstura, a nie stan zdrowia. To ważne dla grupowania bez etykiet.
