# Widok z miejsca – prototyp (Scena Gliwicka 120, Resursa Radom, DK Bielszowice)

Jedna strona HTML: plan sali 3D, w którym wybierasz fotel i widzisz scenę z wysokości oczu widza, razem z głowami osób siedzących przed nim. Do tego ocena widoku (strefa A/B/C) liczona z geometrii sali. Przełącznik u góry zmienia salę.

## Jak uruchomić

Otwórz `index.html` w przeglądarce (potrzebny internet: three.js 0.149 ładuje się z jsDelivr, fonty z Google Fonts).
Salę i fotel można podać w adresie:

- `index.html#gliwicka/r8-m6` – Gliwicka 120, rząd VIII, miejsce 6 (stary format `#r8-m6` też działa),
- `index.html#resursa/r14-m8` – Resursa, rząd XIV, miejsce 8. Ostatni rząd parteru to `r9p` („IX parter”), żeby nie mylił się z rzędem IX amfiteatru.
- `index.html#bielszowice/r5-m10` – DK Bielszowice, parter, rząd V, miejsce 10; balkon to `rb1`–`rb7` (np. `#bielszowice/rb1-m11`).

## Jak dodać salę

Każda sala to jeden obiekt w `VENUES` w skrypcie:

- `data`: wymiary w metrach (scena, portal, ściany, rzędy),
- `seats()`: lista foteli z numeracją,
- `plan(u)`: dodatkowe elementy rzutu 2D,
- `decor(k)`: elementy 3D charakterystyczne dla sali (schody, balustrady, ściany),
- teksty: źródła, tabela wymiarów, założenia, rzeczy do sprawdzenia.

Silnik (widok z fotela, głowy, strefy, plan, bilet) jest wspólny.

## Gliwicka 120: skąd są dane

- Wymiary: rysunki techniczne ze strony wynajmu Sceny Gliwicka 120 (rzut sali 1:150, przekrój 1:150, rzut sceny 1:100, widoki sceny 1:50).
- Liczba miejsc i numeracja: plan widowni z bileterii, 287 miejsc w rzędach I–XVII. Rząd XVII ma 9 miejsc tylko w prawym bloku, na tylnym podeście.
- Kontrola: zdjęcie widowni ze sceny. Model ustawiony w miejscu fotografa pokrywa się ze zdjęciem (rzędy, schody, ściany, poręcz).

## Resursa Obywatelska (Radom): skąd są dane

- Liczba miejsc i numeracja: plan krzeseł sali widowiskowej ze strony Resursy, 216 miejsc. Parter: rzędy I–VIII i „IX parter”, po 12 miejsc. Amfiteatr: rzędy IX–XVII po 15 miejsc. W rzędach IX–XIII środek (miejsca 6–10) zajmuje wejście pod widownią, w rzędzie XI nie ma miejsc 11 i 12.
- Wymiary: sala nie publikuje rysunków, więc są policzone z 3 zdjęć ze strony Resursy (Canon 600D, obiektyw 18 mm, czyli znany kąt widzenia). Za skalę służy szerokość fotela (przyjęte 52 cm). Pomocniczo: 358 m² z planu ewakuacji.
- Kontrola: model ustawiony w miejscach fotografa (ze sceny, z ostatniego rzędu, z przejścia na parterze) pokrywa się ze wszystkimi trzema zdjęciami.

Najważniejsze wymiary: scena ok. 0,9 m, 1. rząd ok. 1,8 m od krawędzi sceny, parter płaski z rzędami co ok. 0,78 m, front amfiteatru ok. 10 m od sceny, amfiteatr od ok. 1,0 m w górę po ok. 0,5 m na rząd (rzędy co ok. 0,95 m), otwór sceny ok. 8,9 m.

## Dom Kultury w Rudzie Śląskiej-Bielszowicach: skąd są dane

- Liczba miejsc i numeracja: plan sali widowiskowej ze strony domu kultury (2022), 349 miejsc. Parter: rzędy I–VIII na płaskiej podłodze (krzesła luzem) i rzędy IX–XI na podwyższeniu z tyłu; w rzędach IX i X środek zajmuje stanowisko akustyka, w rzędzie XI jest przerwa między miejscami 11 i 12. Balkon: rzędy I–VI po 21 miejsc i rząd VII z 17 miejscami.
- Wymiary: sala nie publikuje rysunków. Położenie aparatu i skala są policzone ze zdjęcia sceny zrobionego z przodu balkonu (rozstaw krzeseł w rzędach I–IV; zdjęcie ma wyprostowaną perspektywę, bez danych obiektywu). Za skalę służy rozstaw krzeseł (przyjęte 58 cm). Tył sali (podwyższenie, balkon) policzony ze zdjęcia sali ze sceny ze strony domu kultury.
- Kontrola: model ustawiony w miejscu fotografa pokrywa się z oboma zdjęciami: scena, stopnie, otwór sceny, ekran, głośniki, galerie boczne i rzędy I–IV na zdjęciu z balkonu; front balkonu, jego rzędy i podwyższenie na zdjęciu ze sceny.
- Zdjęcia nie są częścią repozytorium.

Najważniejsze wymiary: scena ok. 0,87 m (6 stopni przez całą szerokość), rząd I ok. 3,7 m od krawędzi sceny, rzędy parteru co ok. 1,0 m w łagodnym łuku, otwór sceny ok. 7,7 × 4,9 m, sala ok. 12,5 m szerokości zwężająca się przy scenie do ok. 8,7 m, podwyższenie ok. 0,45 m, przód balkonu ok. 3,5 m nad parterem i ok. 12,5 m od sceny, rzędy balkonu co ok. 0,88 m i ok. 25 cm wyżej każdy.

## Założenia

- Oczy widza 1,15 m nad podłogą rzędu, czubek głowy 12 cm wyżej.
- Widoczność liczona do stóp aktora stojącego 1 m za krawędzią sceny, przy pełnej sali.
- Strefy: A – głowa z przodu co najmniej 6 cm poniżej linii wzroku, dobra odległość, mały kąt; C – głowa zasłania, skrajny kąt lub duża odległość.
- Ceny i sprzedane miejsca są przykładowe.
- Resursa: miejsce nr 1 przyjęte po prawej stronie patrząc na scenę (plan krzeseł ma scenę na dole). Dostawki nie są w modelu.
- DK Bielszowice: miejsce nr 1 przyjęte po prawej stronie patrząc na scenę. Krzesła parteru stoją luzem, więc model obowiązuje tylko dla ustawienia ze zdjęcia (rzędy w łuku); ustawienie przy stolikach to inna sala. Balustrada balkonu jest liczona jako przeszkoda dla miejsc pod balkonem, a widzowie balkonu nie zasłaniają nikomu na parterze.

## Do sprawdzenia na miejscu

- Gliwicka 120: pierwszy stopień. Rząd II jest tylko ok. 11 cm wyżej od rzędu I (przekrój i zdjęcie), dalej ok. 28 cm na rząd. Rząd II wychodzi przez to najsłabszy.
- Resursa: jeden pomiar dalmierzem (np. krawędź sceny – front amfiteatru, w modelu ok. 10 m) potwierdzi albo przeskaluje cały model. Do tego wysokość pierwszego podestu i stopni amfiteatru oraz kierunek numeracji miejsc.
- Na parterze Resursy wszystkie miejsca wychodzą w strefie C: podłoga jest płaska, więc głowa z przodu zasłania dół sceny. To zgodne z geometrią, ale warto porównać z kilkoma zdjęciami z foteli.
- DK Bielszowice: wysokość sceny (w modelu ok. 87 cm), wysokość podwyższenia i przodu balkonu, odstęp między rzędami parteru i kierunek numeracji miejsc. Parter jest płaski, więc większość miejsc parteru wychodzi w strefie C.
- We wszystkich salach: 3–5 zdjęć z zapisanych miejsc do porównania z widokiem z modelu.
