# plant-disease-classification 
## Tytuł projektu:  
**"Wykrywanie chorób roślin na podstawie zdjęć liści: porównanie klasycznych modeli uczenia nadzorowanego, sieci CNN i grupowania bez etykiet"**  

## Cel projektu:  
Ze zdjęć liści budujemy tabelę cech o konkretnym znaczeniu (kolor, plamy, tekstura, kształt)
i na niej trenujemy klasyczne modele uczenia nadzorowanego, które rozpoznają chorobę rośliny.
Wyniki porównujemy z siecią CNN uczoną bezpośrednio na zdjęciach oraz z grupowaniem
bez etykiet, które sprawdza, czy zdjęcia same układają się w grupy zgodne z prawdziwymi klasami.  

## Metody  
- **Regresja**
- **Random Forest, SVM, kNN**
- **CNN**
- **Grupowanie**

## Dane:  
Projekt korzysta ze zbioru **PlantVillage**:  
-> 54 306 zdjęć liści  
-> 14 gatunków roślin  
-> 26 chorób  

**Źródło danych:**  
[mohanty/PlantVillage na Hugging Face](https://huggingface.co/datasets/mohanty/PlantVillage)  
-> wersja `color`  
-> gotowy podział na train/test 80/20  
-> licencja CC0 1.0  

## Struktura repozytorium:  
```
├── app/            # interfejs aplikacji webowej
├── data/           # raw/ – pobrane, processed/ – przygotowane
├── docs/           # pliki do strony GitHub Pages
├── models/         # zapisane i wytrenowane modele
├── notebooks/      # eksperymenty i rozwój modeli
├── results/        # wyniki: figures/ – wykresy, metrics/ – tabele
├── src/            # kod wspólny dla notebooków: dane, modele, trening, ewaluacja
└── requirements.txt
```

## Jak uruchomić aplikację?  
TODO

## Autorzy:
[Tomasz Jarko](https://github.com/Tomson601)  
[Dawid Kowalewski](https://github.com/Bichlep) 
