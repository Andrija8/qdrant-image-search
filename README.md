# Qdrant Image Search - Dataset priprema

Ovaj deo projekta priprema dataset za osnovnu funkcionalnost pretrage slicnih slika.

Koristi se STL-10 dataset. U osnovnoj verziji koristi se 1000 slika:
- 10 klasa
- 100 slika po klasi

## Struktura

scripts/prepare_dataset.py - skripta za skidanje i pripremu dataseta  
data/metadata.csv - glavni metadata fajl  
data/metadata_sample.csv - mali test metadata fajl  
docs/podaci.md - opis podataka  

Slike se generisu lokalno u folderu:

data/images/stl10/

Taj folder se ne cuva na Git-u zato sto sadrzi slike.

## Pokretanje

Prvo napraviti virtuelno okruzenje:

py -m venv .venv

Zatim instalirati pakete:

.\.venv\Scripts\python.exe -m pip install -r requirements.txt

Zatim pokrenuti pripremu dataseta:

.\.venv\Scripts\python.exe scripts\prepare_dataset.py

Nakon toga treba da postoje:

data/images/stl10/
data/metadata.csv
data/metadata_sample.csv

## Najvaznije kolone u metadata.csv

id - jedinstveni identifikator slike  
image_path - relativna putanja do slike  
label - klasa slike  

Ove kolone koriste naredni delovi projekta:
- izdvajanje embedding vektora
- upis embeddinga i metapodataka u Qdrant
- pretraga najslicnijih slika
