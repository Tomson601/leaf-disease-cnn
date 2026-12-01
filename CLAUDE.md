# Projekt: wykrywanie chorób roślin (UPP)

Projekt zaliczeniowy na Uniwersytecie Przyrodniczym w Poznaniu (Informatyka i Inżynieria Danych).
Autorzy: Tomasz Jarko (GitHub: Tomson601) i Dawid Kowalewski (GitHub: Bichlep).

**Temat:** Wykrywanie chorób roślin na podstawie zdjęć liści: regresja logistyczna i grupowanie bez etykiet.

**Plan pracy:** https://claude.ai/artifact/5PznxmuF1i3tbFNRcy1jXD

## Jak ze mną pracować

- Odpowiadaj po polsku, krótko, bez długich wstępów.
- Uczymy się na tym projekcie: kod piszesz, ale wyjaśniaj, co robi i dlaczego. Na prezentacji musimy umieć
  wytłumaczyć każdą linię.
- **Kod i strona mają być proste**, tak jak napisaliby je studenci: polskie nazwy zmiennych, pętle zamiast
  sprytnych konstrukcji, bez wielopoziomowych funkcji pomocniczych, krótkie komentarze. Strona: prosty język,
  krótkie zdania, konkretne liczby.
- Notebooki numerowane według etapów (`01_`, `02_`, …); kontrole jako `02b_` itd. Uruchamiane z folderu
  `notebooks/` (ścieżki zaczynają się od `../`).
- Rysunki zapisuj do `docs/img/`, tabele z wynikami do `results/metrics/`, modele do `models/`.
- Etap gotowy = notebook + rozdział w `docs/*.md`.
- Pracujemy bezpośrednio na `main` (bez gałęzi i pull requestów).

## Środowisko

- Windows, VS Code, Git Bash, venv w `venv/` (nie `.venv`).
- `requirements.txt`: numpy, pandas, matplotlib, seaborn, scikit-image, scikit-learn, statsmodels,
  ipykernel, ipywidgets, huggingface_hub, pillow, zensical. **Bez** biblioteki `datasets`.
- Dokumentacja: Zensical (Markdown w `docs/`, menu w `zensical.toml`), publikacja na GitHub Pages
  przez GitHub Actions (`.github/workflows/docs.yml`). Podgląd: `zensical serve`. Folder `site/` jest poza gitem.
- Strona: https://tomson601.github.io/plant-disease-classification/

## Wymagania prowadzącej (dr Oliwia Brazil)

Uczenie nadzorowane na danych rolniczych: 1) wybór tematu i danych z uzasadnieniem, 2) EDA (statystyki,
rozkłady, braki, wartości odstające) i przygotowanie danych (braki, kodowanie kategorii, standaryzacja),
3) dobór modelu z uzasadnieniem, 4) podział train/test, trening, sprawdzenie założeń, 5) miary jakości
(accuracy, precision, recall, F1, AUC), porównanie modeli, 6) predykcja i interpretacja (najważniejsze cechy,
macierz pomyłek), 7) wnioski i ograniczenia, 8) dokumentacja, 9) prezentacja. Dodatkowo (ustnie):
porównanie klasyfikacji z grupowaniem bez etykiet.

## Dane

- PlantVillage (licencja CC0): 54 305 zdjęć 256 × 256 RGB, 38 klas, 14 gatunków, 26 chorób, 12 klas zdrowych.
- Pobierane w notebooku 01 przez `huggingface_hub` z repo `mohanty/PlantVillage`: `data.zip` oraz
  `splits/color_train.txt` i `splits/color_test.txt` (podział autorów 80/20, zdjęcia jednego liścia po jednej stronie).
  `load_dataset` nie działa: zbiór ma tylko skrypt ładujący, a `datasets` 4 go nie uruchamia.
- Cache Hugging Face w `data/raw/hf/`, zdjęcia w `data/raw/plantvillage/extracted/raw/{color,segmented}/`.
- `data/` i `models/` są poza gitem.

## Notebooki

| Plik | Co robi |
| --- | --- |
| `01_eksploracja_danych` | pobranie, rozpakowanie color + segmented, indeks `data/raw/plantvillage_color_index.csv` |
| `02_ekstrakcja_cech` | maska liścia + 14 cech → `data/processed/features.csv` |
| `02b_kontrola_cech` | nieudane maski, skrajne wartości, IQR |
| `03_eda` | EDA na zbiorze treningowym |
| `04_przygotowanie` | filtr, `chory` 0/1, log, zapis `data/processed/dane_modele.csv` |
| `05_regresja_logistyczna` | VIF, liniowość logitu, CV, ilorazy szans → `models/regresja.joblib` |
| `06_grupowanie` | k-means k = 2 bez etykiet → `models/kmeans.joblib` |
| `07_porownanie` | ocena obu modeli na teście |

Kolumny `features.csv`: `sciezka, klasa, gatunek, stan, zdrowy, split, mask_ok` + 14 cech.

## Ważne decyzje (nie zmieniaj bez pytania)

- **Dwa modele:** regresja logistyczna (nadzorowana) i k-means (bez etykiet), oba na zadaniu **zdrowy/chory**,
  te same cechy i ten sam podział. CNN, Random Forest, SVM, kNN i 38 klas wypadły z projektu.
- **Maska liścia** z wersji `segmented` (tło usunięte przez autorów); cechy z oryginalnego zdjęcia kolorowego.
  Dopasowanie nazw: bez `_final_masked`, folder klasy tylko litery i cyfry, w segmented także klucz bez przedrostka
  `<id>___`. Maska: nie-czarne piksele → `binary_fill_holes` → `remove_small_objects(max_size=500)`. Maski zapasowej nie ma.
- **Progi kolorów** (HSV, 0–1) dobrane z histogramów pomidora: zielony 0,18 < H ≤ 0,45, S > 0,10, V > 0,15;
  żółty 0,11 < H ≤ 0,18, S > 0,25, V > 0,30; brązowy H ≤ 0,11 lub > 0,9, S > 0,2, 0,1 < V ≤ 0,7; ciemny V ≤ 0,2.
- **Usuwamy tylko 8 zdjęć z nieudaną maską** (4 bez pasującego pliku segmented — podobne nazwy mają inny rozmiar,
  4 z maską < 2% zdjęcia).
- **Gatunek NIE jest cechą wejściową:** Soybean, Blueberry, Raspberry mają tylko zdrowe liście, Orange i Squash
  tylko chore.
- **Cech kształtu nie liczymy:** mierzyłyby kadrowanie zdjęcia, nie kształt liścia.
- `pct_yellow`, `pct_brown` → log(x + 0,001) w notebooku 04. Standaryzacja w `Pipeline`, dopasowana tylko na train.
- Regresja: `class_weight="balanced"`, VIF usuwa `glcm_homogeneity` i `v_std` → 12 cech. K-means: wszystkie 14 cech.
- EDA i walidacja tylko na train (CV: `StratifiedKFold(shuffle=True)`, bo wiersze są ułożone klasami); test tylko w 07.

## Wyniki (zbiór testowy)

- Regresja logistyczna: accuracy 0,869, precision 0,949, recall 0,864, F1 0,904, AUC 0,945, recall zdrowych 0,883.
- K-means k = 2: obie grupy po ~72% chorych → to samo co „zawsze chory” (accuracy 0,719, ARI ≈ 0).
  Dzieli dane wzdłuż PC1 (tekstura), a zdrowe/chore różnią się wzdłuż PC2 (kolor).
- Najważniejsze cechy (ilorazy szans): `h_std` 5,6, `pct_yellow` 5,1, `h_mean` 0,21.
- Najtrudniejsze: dynia (mączniak), zdrowa borówka, mozaika pomidora, Target Spot, przędziorek.

## Stan i następny krok

- Zrobione: notebooki 01–07 i wszystkie rozdziały strony.
- Zostało: prezentacja (10–15 slajdów), ewentualnie poprawki po uwagach prowadzącej.
- Role: Tomasz – cechy i regresja; Dawid – grupowanie; razem EDA, porównanie, wnioski, prezentacja.
