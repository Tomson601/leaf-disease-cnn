Projekt korzysta ze zbioru **PlantVillage**: 54 306 zdjęć liści, 38 klas
(14 gatunków roślin, 26 chorób i 12 klas zdrowych liści).

**Źródło:** [mohanty/PlantVillage na Hugging Face](https://huggingface.co/datasets/mohanty/PlantVillage),
wersja `color` (zdjęcia kolorowe), z gotowym podziałem train/test 80/20.
Oryginalne wydanie: [Mendeley Data](https://data.mendeley.com/datasets/tywbtsjrjv/1), licencja CC0 1.0.

**Gdzie trafiają dane:** do katalogu `data/raw/`. Zbiór pobiera się automatycznie
przy pierwszym uruchomieniu notebooka `notebooks/01_eksploracja_danych`.
Dane przetworzone (podział na zbiory, zmniejszone zdjęcia) zapisujemy w `data/processed/`.

Katalog `data/` jest w `.gitignore`: danych nie trzymamy w repozytorium (ok. 830 MB).

**Cytowanie:**
Mohanty S. P., Hughes D. P., Salathé M. (2016). *Using Deep Learning for
Image-Based Plant Disease Detection.* Frontiers in Plant Science, 7:1419.