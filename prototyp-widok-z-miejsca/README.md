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

## Użycie poza bileterią (np. skaner biletów)

- Pliki: wszystko jest w `index.html` (HTML, CSS i JS, bez builda). Biblioteka: three.js 0.149.0 z jsDelivr (`build/three.min.js`, globalny `THREE`). Fotele i widzowie to `InstancedMesh`, plan 2D to SVG.
- Układ sali nie pochodzi z tekstu `plany_sal`. Każda sala to obiekt `VENUES[klucz]` (`gliwicka`, `resursa`, `bielszowice`): `seats()` generuje miejsca z liczb przepisanych z planów sal, a `data` trzyma geometrię w metrach (scena, rzędy, wysokości podłóg, balkon). Tekst planu daje listę i numerację miejsc, ale nie geometrię, więc do modelu 3D sala i tak potrzebuje `data`. Przy łączeniu z `plany_sal` trzeba dopasować numerację; tu miejsce nr 1 jest po prawej stronie patrząc na scenę.
- Miejsce: obiekt `{key, n, sec, label, x, zb, floor, …}`. `key` to rząd (`"5"`, balkon w Bielszowicach `"b1"`–`"b7"`, w Resursie ostatni rząd parteru `"9p"`), `n` to numer, `sec` to sekcja (`"parter"`, `"balkon"`). Identyfikator: `r{key}-m{n}`, w adresie `#sala/r{key}-m{n}`, np. `#bielszowice/rb1-m11`.
- Bez podanego stanu sprzedane miejsca są przykładowe (losowe). Stan z zewnątrz ustawia `window.widokZMiejsca` (opis niżej); wtedy plan i model pokazują wypełnianie sali.

### Stan miejsc z zewnątrz: `window.widokZMiejsca`

Stany: `weszlo` (na fotelu siedzi widz, fotel zielony), `czeka` (ma bilet, jeszcze nie wszedł: fotel pomarańczowy, pusty), `brak` (bez biletu). Przyjmowane są też `weszło` i `wolne` (= `brak`).

```js
// cały stan sali naraz (miejsca, których nie ma na liście, dostają "brak")
widokZMiejsca.ustawStanMiejsc([
  {sektor: "PARTER", rzad: "I", miejsce: 9, stan: "weszlo"},   // rząd rzymsko albo liczbą (1)
  {sektor: "BALKON", rzad: 2, miejsce: 3, stan: "czeka"},
  {id: "r5-m10", stan: "weszlo"}                                // albo identyfikator miejsca
], {sala: "bielszowice"});
// → {stan:true, weszlo, czeka, brak, miejsc, nieznane:[wpisy, których nie udało się dopasować]}

widokZMiejsca.ustawStanMiejsc([{id: "r1-m9", stan: "weszlo"}], {resetuj: false}); // tylko zmiany
widokZMiejsca.ustawStanMiejsc({"r1-m9": "weszlo", "rb1-m11": "czeka"});           // obiekt id → stan
```

#### Animacja wejść: `animuj: true`

```js
widokZMiejsca.ustawStanMiejsc(lista, {sala: "bielszowice", animuj: true});
// → jak wyżej, plus animowane: liczba widzów, którzy właśnie idą na miejsce
```

- Animowane są tylko miejsca, które od **poprzedniego** wywołania zmieniły się na `weszlo`. Pierwsze wywołanie po wczytaniu strony albo po zmianie sali (także przez `sala` w opcjach) tylko ustawia stan, bez animacji.
- Widz pojawia się w drzwiach swojego sektora, idzie przejściem do rzędu, bokiem między fotelami do swojego miejsca i siada; potem jest zwykłym siedzącym widzem. Pod idącym jest zielone kółko, żeby było go widać także z daleka. Przejście trwa ok. 15–30 s (miejsca tuż przy drzwiach krócej, żeby nikt nie szedł nienaturalnie wolno).
- Kilka wejść naraz rusza co 0,5–1 s. W drodze i w kolejce jest najwyżej 40 osób; nadmiar siada od razu.
- Bez animacji, gdy w systemie włączone jest ograniczenie ruchu (`prefers-reduced-motion`), gdy karta jest w tle, albo gdy w widoku wybrano „Komplet” lub „Pusta sala” zamiast „Weszli”. Po powrocie karty z tła wszyscy w drodze od razu siedzą. Jeśli miejsce w kolejnym wywołaniu przestaje być `weszlo`, idący znika.
- Działa w widoku z miejsca i w widoku z góry. Idący to osobne instancje (`InstancedMesh`), więc koszt jest stały. Gdy nikt nie idzie, strona nic nie rysuje; gdy ruszają się tylko idący, rysuje ok. 30 klatek na sekundę.
- `wejsciaWToku()`: ile osób jest jeszcze w drodze albo w kolejce (także do teleportu).

**Moneta i „ka-ching”.** Gdy widz usiądzie, nad jego głową wyskakuje kręcąca się złota moneta i znika z iskierkami (ok. 1,2 s), a strona gra dźwięk kasy „ka-ching”. Moneta to prosty model w 3D, a dźwięk powstaje w przeglądarce (Web Audio), bez plików i bez cudzych nagrań. Brzmi jak stara mechaniczna kasa: stuk klawisza i zapadki, mosiężny dzwonek i wysuwana szuflada z brzękiem monet; wysokość zmienia się lekko przy każdym odtworzeniu. Kilka monet w odstępie poniżej 0,25 s daje jeden dźwięk.

```js
widokZMiejsca.ustawStanMiejsc(lista, {animuj: true});                  // moneta i dźwięk (domyślnie)
widokZMiejsca.ustawStanMiejsc(lista, {animuj: true, dzwiek: false});   // moneta bez dźwięku
widokZMiejsca.ustawStanMiejsc(lista, {animuj: true, moneta: false});   // bez monety i bez dźwięku
widokZMiejsca.dzwiek();        // → "gra" | "zablokowany" | "wylaczony"
widokZMiejsca.dzwiek(false);   // wycisza (dzwiek(true) włącza z powrotem)
```

- Przeglądarka pozwala grać dźwięk dopiero po dotknięciu strony. Gdy strona jest w ramce, ramka potrzebuje `allow="autoplay"`: `<iframe src="…" allow="autoplay">`. Wtedy wystarczy, że obsługa dotknie stronę skanera (np. przycisk skanowania). Sprawdzone w Chromium: bez `allow` dźwięk jest zablokowany, z `allow` gra.
- Gdy dźwięk jest zablokowany, w widoku pojawia się przycisk „Włącz dźwięk”; jedno dotknięcie go odblokowuje. Potem ten sam przycisk (ikona głośnika) wycisza i włącza dźwięk. Przycisk widać dopiero wtedy, gdy ktoś użył animacji z dźwiękiem. Safari na iPhonie może wymagać dotknięcia w samej ramce, więc tam ten przycisk jest potrzebny.
- Bez animacji (ograniczenie ruchu, karta w tle, nadmiar ponad 40 osób) nie ma ani monety, ani dźwięku.

**Neonowe przełączniki (np. na ekranie artysty).** Gdy działa animacja wejść (`animuj: true` albo „Symulacja wejść”), po prawej stronie widoku 3D pojawiają się dwa przełączniki w kształcie neonów:

- **„$”**: świeci, to nad siadającym widzem wyskakuje moneta i gra „ka-ching”; zgaszony, to widzowie siadają bez monety i bez dźwięku. Zapalenie „$” włącza też dźwięk (i odblokowuje go, bo to dotknięcie strony). Przycisk z głośnikiem zostaje do samego wyciszenia dźwięku, gdy moneta ma zostać; przy zgaszonym „$” jest schowany.
- **Idący człowiek**: świeci, to widzowie idą na miejsca; zgaszony, to „teleportują się”: na fotelu błyska krótki słup zielonego światła (ok. 0,8 s) i widz od razu siedzi. Kilka osób naraz pojawia się co ok. 0,3–0,5 s. Zgaszenie w trakcie przenosi od razu na miejsca wszystkich, którzy są w drodze.

Ustawienie pamięta przeglądarka (`localStorage`, klucz `widokZMiejsca.efekty`), więc zostaje po odświeżeniu ekranu artysty. Każda zmiana trafia też do strony nadrzędnej jako `{typ: "widok-z-miejsca-efekty", monety, chodzenie}`. Z zewnątrz:

```js
widokZMiejsca.efekty();                                   // → {monety: true, chodzenie: true}
widokZMiejsca.efekty({monety: false});                    // bez monet i dźwięku
widokZMiejsca.efekty({chodzenie: false});                 // teleport zamiast chodzenia
widokZMiejsca.przelaczniki(false);                        // schowa neony (np. w panelu organizatora)
widokZMiejsca.przelaczniki(true);                         // pokaże je od razu, jeszcze przed pierwszym wejściem
widokZMiejsca.przelaczniki(null);                         // wraca do domyślnego: widać je, gdy działa animacja wejść
```

Opcje `moneta` i `dzwiek` w `ustawStanMiejsc` dalej działają; moneta pojawia się tylko wtedy, gdy pozwalają na nią i opcja, i „$”.

**Symulacja wejść.** Przycisk „Symulacja wejść” w widoku 3D pokazuje animację bez skanera. Bilety biorą się z przykładowej sprzedaży, a widzowie wchodzą po kolei, co 1–3 s, czasem po kilka osób naraz. Drugie kliknięcie zatrzymuje symulację; zatrzymuje ją też zmiana sali.

Trasy są w danych sali (`VENUES[klucz].ruch`): dla każdego sektora lista przejść `{x, start: [[x, y, z], …], brzeg?, rzedy?}`. `start` to droga od drzwi do początku przejścia; dalej trasa schodzi albo wchodzi przejściem `x` przez kolejne rzędy. Widz wybiera przejście najbliższe swojemu miejscu. Drzwi i przejścia są oszacowane (lista „Do sprawdzenia na miejscu”):

- Gliwicka 120 (wg informacji od bileterii): widzowie wychodzą spod widowni korytarzem wzdłuż lewej ściany. Korytarz jest płaski, na poziomie posadzki; wylot jest przy rzędzie XII (potwierdzone przez bileterię; tam lewy blok poszerza się do ściany), a dalej korytarz biegnie obok podestów rzędów XI–I, za balustradą, do posadzki przed sceną. Stamtąd do rzędów idzie się przejściem środkowym ze stopniami. Drzwi w lewej ścianie przy scenie są tylko ewakuacyjne, drzwi pośrodku tylnej ściany prowadzą do garderoby, a po prawej stronie drzwi nie ma. Opcja `rzedy: ["12"]` (przejście tylko dla podanych rzędów) jest w silniku, ale żadna sala jej teraz nie używa.
- Resursa: wejście przejściem pod amfiteatrem od tyłu sali; parter idzie przejściem środkowym, amfiteatr bocznymi schodami od parteru.
- DK Bielszowice: parter wchodzi drzwiami w tylnych narożnikach (na poziomie podwyższenia) i przejściami przy ścianach bocznych, balkon drzwiami w tylnych narożnikach balkonu. Balustrada podwyższenia ma w modelu przerwy przy ścianach, tam gdzie schodzi się na parter.

Inne funkcje:

- `listaMiejsc()`: wszystkie miejsca bieżącej sali `{id, sektor, rzad, miejsce, etykieta, stan}`, do zbudowania mapowania z `plany_sal`;
- `podsumowanie()`: liczniki jak wyżej;
- `pokazSale(klucz, id?)`, `sala()`, `sale()`: zmiana sali (kasuje podany stan, bo dotyczy jednej sali);
- `wybierzMiejsce(id | {sektor, rzad, miejsce})`: przechodzi do widoku z tego miejsca;
- `widokZGory(true|false)`: cała sala z góry (np. na ekran artysty);
- `wyczyscStan()`: wraca do przykładowych danych.

Dopasowanie `{sektor, rzad, miejsce}`: wielkość liter i polskie znaki nie mają znaczenia. Sektor jest potrzebny tylko tam, gdzie ten sam rząd występuje dwa razy: w Bielszowicach `parter` / `balkon`, w Resursie `parter` / `amfiteatr` (rząd IX). W Gliwickiej 120 sektor jest pomijany. Wpis bez jednoznacznego dopasowania trafia do `nieznane` i nie zmienia sali.

Gdy strona jest w ramce (`iframe`), te same funkcje działają przez `postMessage`. Po wczytaniu strona wysyła do rodzica `{typ: "widok-z-miejsca-gotowe", sala}`. Wywołanie wygląda tak:

```js
ramka.contentWindow.postMessage({typ: "widok-z-miejsca", metoda: "ustawStanMiejsc",
  args: [lista, {sala: "bielszowice"}], id: 1}, "*");
// odpowiedź: {typ: "widok-z-miejsca-odpowiedz", id: 1, wynik, blad}
// z animacją wejść: args: [lista, {sala: "bielszowice", animuj: true}]
```

Strona przyjmuje te wiadomości od każdej strony, która ją osadzi; zmieniają one tylko to, co pokazuje widok, nic nie zapisują. Do panelu organizatora warto i tak ograniczyć osadzanie do własnej domeny.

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
- Wejścia do animacji wejść: którymi drzwiami widzowie naprawdę wchodzą i którymi przejściami idą. Gliwicka 120 (wejście wg informacji od bileterii: płaski korytarz spod widowni): jak wygląda balustrada nad korytarzem (wylot korytarza przy rzędzie XII jest potwierdzony). Resursa: czy amfiteatr ma też wejścia od góry. DK Bielszowice: gdzie są drzwi na parter i na balkon i czy przy ścianach parteru jest przejście (w modelu skrajne krzesła stoją ok. 20–50 cm od ściany).
- We wszystkich salach: 3–5 zdjęć z zapisanych miejsc do porównania z widokiem z modelu.
