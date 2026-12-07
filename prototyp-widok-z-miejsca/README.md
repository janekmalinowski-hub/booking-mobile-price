# Widok z miejsca – prototyp (Scena Gliwicka 120)

Jedna strona HTML: plan sali 3D, w którym wybierasz fotel i widzisz scenę z wysokości oczu widza, razem z głowami osób siedzących przed nim. Do tego ocena widoku (strefa A/B/C) liczona z geometrii sali.

## Jak uruchomić

Otwórz `index.html` w przeglądarce (potrzebny internet: three.js 0.149 ładuje się z jsDelivr, fonty z Google Fonts).
Konkretny fotel można podać w adresie, np. `index.html#r8-m6` (rząd VIII, miejsce 6).

## Skąd są dane

- Wymiary: rysunki techniczne ze strony wynajmu Sceny Gliwicka 120 (rzut sali 1:150, przekrój 1:150, rzut sceny 1:100, widoki sceny 1:50).
- Liczba miejsc i numeracja: plan widowni z bileterii, 287 miejsc w rzędach I–XVII. Rząd XVII ma 9 miejsc tylko w prawym bloku, na tylnym podeście.
- Kontrola: zdjęcie widowni ze sceny. Model ustawiony w miejscu fotografa pokrywa się ze zdjęciem (rzędy, schody, ściany, poręcz).

Wszystkie liczby są w obiekcie `HALL` na początku skryptu. Ten sam format można wypełnić dla innej sali.

## Założenia

- Oczy widza 1,15 m nad podłogą rzędu, czubek głowy 12 cm wyżej.
- Widoczność liczona do stóp aktora stojącego 1 m za krawędzią sceny, przy pełnej sali.
- Strefy: A – głowa z przodu co najmniej 6 cm poniżej linii wzroku, dobra odległość, mały kąt; C – głowa zasłania, skrajny kąt lub duża odległość.
- Numeracja jak w bileterii; ceny i sprzedane miejsca są przykładowe.

## Do sprawdzenia na miejscu

- Pierwszy stopień: rząd II jest tylko ok. 11 cm wyżej od rzędu I (przekrój i zdjęcie), dalej ok. 28 cm na rząd. Rząd II wychodzi przez to najsłabszy.
- Wysokość kilku stopni (dalmierz) i 3–5 zdjęć z zapisanych miejsc do porównania z widokiem z modelu.
