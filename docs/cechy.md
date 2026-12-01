# Ekstrakcja cech

Notebooki: `notebooks/02_ekstrakcja_cech` i `notebooks/02b_kontrola_cech`

Regresja logistyczna i k-means nie umieją pracować na samych zdjęciach, potrzebują tabeli liczb.
Każde zdjęcie zamieniamy więc na wiersz z 14 cechami. Wynik zapisujemy w `data/processed/features.csv`.

## Cechy

| Grupa | Cecha | Co mierzy |
| --- | --- | --- |
| Kolor | `h_mean`, `h_std` | średni odcień liścia i jak bardzo się zmienia |
| | `s_mean`, `s_std` | nasycenie koloru |
| | `v_mean`, `v_std` | jasność |
| Przebarwienia | `pct_green` | jaka część liścia jest zielona |
| | `pct_yellow` | jaka część jest żółta (żółknięcie) |
| | `pct_brown` | jaka część jest brązowa (plamy, zasychanie) |
| | `pct_dark` | jaka część jest bardzo ciemna |
| Tekstura (GLCM) | `glcm_contrast`, `glcm_homogeneity` | jak bardzo różnią się sąsiednie piksele |
| | `glcm_energy`, `glcm_correlation` | jak regularny jest wzór na liściu |

Kolor liczymy w przestrzeni HSV: H to odcień, S nasycenie, V jasność. Łatwiej w niej opisać „żółty” czy „brązowy” niż w RGB.

Kształtu liścia nie liczymy. Na wielu zdjęciach (zwłaszcza kukurydzy) liść wypełnia cały kadr,
więc kształt maski mówiłby o tym, jak zrobiono zdjęcie, a nie o liściu.

## Maska liścia

![Przykłady masek](img/maska_przyklady.png)

Cechy liczymy tylko z pikseli liścia, bez tła. Do tego potrzebna jest maska, czyli informacja, gdzie na zdjęciu jest liść.
Bierzemy ją z wersji `segmented` zbioru, w której autorzy zamalowali tło na czarno. Kolory liczymy z oryginalnego zdjęcia.

Najtrudniejsze było dopasowanie plików: nazwy w wersji segmented mają dopisek `_final_masked`,
a w niektórych klasach (np. Corn___Common_rust_) na początku nie ma identyfikatora, który jest w zdjęciu kolorowym.

Maski nie udało się zrobić dla **8 zdjęć**: 4 nie mają pasującego pliku w wersji segmented, a w 4 maska jest prawie pusta.
Te zdjęcia usuwamy w [przygotowaniu danych](przygotowanie.md).

## Progi kolorów

![Rozkład H, S, V pikseli liścia](img/hsv_zdrowe_chore.png)

Progi dobraliśmy z histogramów pikseli zdrowych i chorych liści pomidora (po 50 zdjęć):

| Kolor | Warunek (H, S, V w skali 0–1) |
| --- | --- |
| zielony | 0,18 < H ≤ 0,45, S > 0,10, V > 0,15 |
| żółty | 0,11 < H ≤ 0,18, S > 0,25, V > 0,30 |
| brązowy | H ≤ 0,11 lub H > 0,9, S > 0,2, 0,1 < V ≤ 0,7 |
| ciemny | V ≤ 0,2 |

U zdrowych liści 90% pikseli ma odcień między 0,20 a 0,32, a nasycenie zaczyna się już od ok. 0,12.
Dlatego próg nasycenia dla zieleni jest niski (0,10). Chore liście mają więcej pikseli o odcieniu poniżej 0,2, czyli żółtych i brązowych.

## Tekstura

GLCM to tabela, która liczy, jak często obok piksela o danej jasności leży piksel o innej jasności.
Z niej biblioteka scikit-image liczy cztery liczby: kontrast, jednorodność, energię i korelację.
Tło dostaje osobny poziom jasności i wyrzucamy je z tabeli, żeby krawędź liść–tło nie liczyła się jako tekstura.

## Pierwsze obserwacje

| | zieleń | żółć | brąz | kontrast GLCM |
| --- | --- | --- | --- | --- |
| zdrowe | 90,1% | 0,2% | 0,1% | 11,9 |
| chore | 81,0% | 8,3% | 3,4% | 8,1 |

- Żółć i brąz wyraźnie odróżniają chore liście od zdrowych.
- Niektóre choroby pomidora (mozaika, przędziorek, Target Spot) kolorem przypominają zdrowy liść.
  Różnią się teksturą: zdrowy pomidor ma najwyższy kontrast (22,4), bo widać na nim wyraźne nerwy.

## Kontrola skrajnych wartości

![Najwięcej brązu](img/odstajace_braz.png)

Zdjęcia z największą ilością brązu i żółci to prawdziwe, mocno chore albo uschnięte liście, a maska jest na nich poprawna. Zostają w danych.

![Najwięcej cech odstających naraz](img/odstajace_wielokrotne.png)

Wśród zdjęć, które odstają w wielu cechach naraz, są pojedyncze truskawki, w których wersja segmented nie usunęła tła.
Takich przypadków jest mało, więc ich nie usuwamy, ale to ograniczenie naszej maski.
