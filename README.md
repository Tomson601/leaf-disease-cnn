# leaf-disease-cnn  
## Tytuł projektu:  
"Rozpoznawanie chorób roślin na podstawie zdjęć liści: porównanie klasyfikacji z wykorzystaniem sieci CNN i grupowania bez etykiet."  

## Cel projektu:  
Porównać dwie metody analizy tych samych zdjęć liści.  
Pierwsza to klasyfikacja z etykietami: sieć CNN uczy się rozpoznawać gatunek rośliny i chorobę.  
Druga to grupowanie po usunięciu etykiet: sprawdzamy, czy zdjęcia same układają się w grupy zgodne z prawdziwymi klasami.  
Najlepszy klasyfikator zastosujemy w prostym interfejsie przeglądarkowym.  

## Dane:  
Projekt korzysta ze zbioru **PlantVillage**:  
54 306 zdjęć liści  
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
├── docs/           # raport i prezentacja
├── models/         # zapisane i wytrenowane modele
├── notebooks/      # eksperymenty i rozwój modeli
├── results/        # wyniki: figures/ – wykresy, metrics/ – tabele
├── src/            # kod wspólny dla notebooków: dane, modele, trening, ewaluacja
└── requirements.txt
```

## Jak uruchomić aplikację?  


## Autorzy:
[Tomasz Jarko](https://github.com/Tomson601)  
[Dawid Kowalewski](https://github.com/Bichlep) 
