# Mod SlashClient (HUD)

**SlashClient** (dawniej „SlashClient HUD”) to mod, który launcher sam dodaje do gry. Daje własny HUD, edytor, zoom, freelook, mapy, czat z zakładkami, znajomych w grze, kosmetyki i wiele drobnych dodatków.

- [Na jakich wersjach działa](#na-jakich-wersjach-działa)
- [Okno SlashClient i edytor HUD](#okno-slashclient-i-edytor-hud)
- [Gotowe układy](#gotowe-układy)
- [Moduły](#moduły)
- [Interfejs gry](#interfejs-gry)
- [Dodatki](#dodatki)
- [Dźwięki](#dźwięki)
- [Wiki w grze](#wiki-w-grze)
- [Ekwipunek i skrzynie](#ekwipunek-i-skrzynie)
- [Klawisze](#klawisze)
- [Udostępnianie ustawień i układy dla serwerów](#udostępnianie-ustawień-i-układy-dla-serwerów)
- [Menu, lista serwerów i ekran ładowania](#menu-lista-serwerów-i-ekran-ładowania)
- [Paczki zasobów serwerów](#paczki-zasobów-serwerów)
- [Klipy i natychmiastowa powtórka](#klipy-i-natychmiastowa-powtórka)
- [Funkcje ryzykowne na serwerach](#funkcje-ryzykowne-na-serwerach)

Osobne strony: [Mapy i waypointy](Mapy-i-waypointy) · [Czat w grze](Czat-w-grze) · [SkyUp.pl](SkyUp) · [Mapa dungeonu](Mapa-dungeonu)

## Na jakich wersjach działa

Minecraft **1.20.1, 1.20.3–1.20.6, 1.21, 1.21.1, 1.21.4–1.21.11 i 26.1–26.4.1**.

- Działa w profilach **vanilla** i **Fabric**. Profil vanilla startuje wtedy przez ukryty Fabric, ale dalej nie wczytuje niczego z `mods/`.
- Jeśli profil Fabric nie ma Fabric API, launcher je pobierze i doda.
- Mod włączysz albo wyłączysz w ustawieniach profilu (**Mod SlashClient**).
- Działa razem z Sodium i innymi modami wydajności.
- Na wersjach od 1.20.1 do 1.21.1 nie ma skrzydeł, pupili i ubrań na postaciach. Na 1.20.1–1.20.4 nie przesuniesz paska akcji.
- Moduły SkyUp.pl działają od Minecrafta **26.3**. Mapa dungeonu i podświetlenie lootu działają też na starszych wersjach.

Wersję SlashClienta widać w F3 i w tytule okna gry, za nazwą profilu.

![HUD SlashClient w grze](images/hud-hud-w-grze.webp)

## Okno SlashClient i edytor HUD

W grze naciśnij **Prawy Shift**. Otworzy się edytor układu, a przycisk **Ustawienia** na środku otwiera okno SlashClient z kafelkami.

![Okno ustawień SlashClient](images/hud-ustawienia.webp)

- Po lewej są **kategorie**: Wszystkie, Informacje, Walka, Świat, Interfejs gry, Dodatki, SkyUp, Czat, Udostępnij.
- U góry jest **wyszukiwarka** – szuka po polsku i po angielsku, także bez polskich znaków.
- **Gwiazdka** na kafelku dodaje moduł do ulubionych, które są zawsze na początku. Możesz też wybrać kolejność **włączone najpierw**.
- **Wyłącz wszystkie** wyłącza moduły (pyta o zgodę i ma **Cofnij**). Czat, scoreboard i inne części gry zostają.
- Każdy kafelek ma włącznik, a zębatka otwiera jego ustawienia. Za długie nazwy kafelków przesuwają się po najechaniu myszą.
- Moduły z klawiszem (przybliżenie, freelook, waypointy, mapy, klipy, emotki i inne) mają pole klawisza od razu w swoich ustawieniach, z ostrzeżeniem, gdy klawisz jest zajęty.
- **Edytuj układ** przechodzi do edytora, w którym przeciągasz moduły myszką.

W edytorze:

![Edytor układu](images/hud-edytor-ukladu.webp)

- Przeciągnij moduł, żeby go przesunąć. Moduły przyciągają się do siebie i do środka ekranu, z liniami pomocniczymi.
- **Strzałki** albo **WSAD** przesuwają kliknięty moduł o piksel, a z **Shiftem** o 10.
- Moduły leżące na sobie: najechany wyskakuje na wierzch, a ten pod spodem złapiesz drugim kliknięciem albo **Alt+klik**.
- **Cofnij** i **Ponów**: **Ctrl+Z** i **Ctrl+Y** (na Macu Cmd), do 50 kroków, też przyciskami na pasku edytora.
- **Prawy przycisk myszy** na module otwiera jego ustawienia.
- **Krzyżyk** przy module od razu go ukrywa.
- **Zwijanie** – przy otwartym czacie kliknij górę modułu, a zwinie się do samej nazwy. Kolejne kliknięcie go rozwija.
- Scoreboard, pasek bossa, lista graczy, pasek akcji, tytuły i czat też przesuwasz tak jak moduły – zobacz [Interfejs gry](#interfejs-gry).

Typowe ustawienia modułu: **Rozmiar**, **Tło**, **Krycie tła**, **Ramka**, **Własne zaokrąglenie rogów**, **Własny kolor tekstu**, **Cień**.

**Kiedy moduł ma być widoczny**, też wybierasz w jego ustawieniach: zawsze, tylko w świecie jednoosobowym, tylko na serwerach albo na jednym serwerze. Moduł może się też chować przy otwartym czacie i przy otwartych oknach.

W **Dodatki → Wygląd HUD** ustawisz naraz dla wszystkich modułów: kolor tekstu, cień, kolor tła i obwódki, **Zaokrąglenie rogów modułów**, **czcionkę modułów** (Minecraft, SlashClient albo SlashClient pogrubiona) oraz **kolor akcentu** okien SlashClient. Zaokrąglone rogi mają też klawisze (Keystrokes), scoreboard i lista graczy.

## Gotowe układy

W kategorii **Udostępnij** jednym kliknięciem włączysz gotowy zestaw modułów:

![Gotowe układy i kody ustawień](images/hud-gotowe-uklady.webp)

| Układ | Co włącza |
|---|---|
| **Minimalny** | FPS, współrzędne i efekty |
| **PvP** | CPS, klawisze, cel i pancerz |
| **Survival i budowanie** | minimapa, kompas i biom |
| **Serwery partnerskie** | mapa dungeonu, łupy i zadania |
| **Streamer** | klawisze, muzyka, czas i czat |

Zmieniają się tylko moduły. **Wróć do mojego układu** albo **Ctrl+Z** przywraca poprzedni. Własny układ zapiszesz pod nazwą przyciskiem **Zapisz obecny** (do 12).

## Moduły

Moduły to informacje na ekranie. Włączasz je w oknie SlashClient.

### Informacje
- **FPS** (opcja: kolor zależny od FPS, z własnymi progami)
- **Ping** – mierzony pakietami do serwera, więc działa też za proxy – i **Wykres pingu**
- **Współrzędne** (opcje: miejsca po przecinku, kierunek, bez wysokości, w jednej linii)
- **Prędkość**
- **Zegar** (opcje: sekundy, format 12-godzinny, data)
- **Serwer**, **Gracze online**
- **Pamięć**, **Procesor (CPU)**, **Karta graficzna (GPU)** – na Macu w wersjach 26.x GPU nie jest dostępne
- **TPS serwera** – żeby było widać, czy laguje serwer, czy Ty
- **Zużycie sieci** – pobieranie i wysyłanie w KB/s
- **Wykres FPS** – czasy ostatnich klatek i „1% low”
- **Znajomi online**
- **Czas sesji**
- **Teraz gra** – utwór, który właśnie leci, z okładką i paskiem postępu. Czyta muzykę prosto z komputera, nic nie trzeba łączyć: Spotify, muzyka w przeglądarce (np. YouTube) i inne odtwarzacze na Windowsie, Spotify i Muzyka na macOS, odtwarzacze na Linuksie. W rogu okładki widać, skąd gra muzyka; opcja **Tylko Spotify** pomija resztę.

### Walka
- **CPS**, **Wskaźnik ataku** (pod celownikiem), **Combo**, **Zasięg ciosu**, **Siła ciosu** (czy cios był krytyczny)
- **Cel** – gracz albo mob, którego bijesz (długie nazwy są zmniejszane zamiast ucinane)
- **Pancerz** – także przedmiot w ręce i w drugiej ręce; wytrzymałość jako liczba, procent albo pasek
- **Efekty** (opcja: ikonki efektów)
- **Koniec wypitej mikstury** – powiadomienie, gdy kończy się mikstura, którą wypiłeś: w rogu, na banerze, nad paskiem przedmiotów albo na czacie, z dźwiękiem i ostrzeżeniem kilka sekund wcześniej
- **Klawisze** (keystrokes)
- **Licznik przedmiotów** – strzały, perły, totemy, złote jabłka, fajerwerki, mikstury i własne przedmioty
- **Wytrzymałość w ręce** – poniżej 10% miga na czerwono
- **Amunicja** – strzały przy łuku i kuszy, fajerwerki przy elytrze
- **Zabójstwa i śmierci** w tej sesji, z K/D

### Świat
- **Kompas** – pasek u góry z kierunkami i waypointami (opcja: strzałka do wybranego punktu albo miejsca śmierci)
- **Minimapa** – zobacz [Mapy i waypointy](Mapy-i-waypointy)
- **Współrzędne Netheru** – Twoja pozycja przeliczona na drugi wymiar (÷8 / ×8)
- **Niebo i pogoda** – ile do zmroku albo świtu, jaka pogoda
- **Lot elytrą** – prędkość, wysokość, kąt i ile zostało elytry
- **Informacje o bloku** (block info) – blok pod celownikiem i:
  - ikonka narzędzia i czas kopania, w jednym rzędzie najlepsze narzędzie („naj”) i najsłabsze, z którego coś wypadnie, oraz pasek postępu niszczenia,
  - wzrost roślin, miód i pszczoły w ulu (pszczoły w singleplayerze), poziom kompostownika i kotła, ładunki kotwicy odrodzenia, sygnał redstone, świece, ogórki morskie, zawartość ramek i półek i inne liczniki,
  - w ustawieniach modułu włączysz też współrzędne, światło, twardość, ID i stan bloku – i wyłączysz wszystko, czego nie chcesz.
- **Biom**, **Dzień i godzina**, **Poziom światła**, **Nasycenie**
- **Sprint/skradanie**

### Dodatki i inne
- **Ekwipunek** – zawartość plecaka na HUD.
- **Czat Twitch** i **Czat Kick** – zobacz [Czat w grze](Czat-w-grze#czat-twitch-i-kick).
- Moduły **SkyUp** (zadania, szamaństwo, plan tygodnia, boosty, ryby, SkyCase, garderoba i inne) – zobacz [SkyUp.pl](SkyUp), a moduły dungeonu – [Mapa dungeonu](Mapa-dungeonu).

## Interfejs gry

Kategoria **Interfejs gry** zmienia części HUD-a samego Minecrafta:

| Część | Co ustawisz |
|---|---|
| **Tablica wyników** (scoreboard) | rozmiar, ukrycie czerwonych liczb, położenie |
| **Pasek bossa** | rozmiar, położenie |
| **Lista graczy (TAB)** | rozmiar, ping w milisekundach, ukrycie nagłówka i stopki serwera, przezroczystość tła, limit wyświetlanych graczy, położenie |
| **Pasek akcji** | włącznik, rozmiar, położenie |
| **Tytuły na ekranie** | rozmiar, położenie |
| **Powiadomienia (toasty)** | położenie |
| **Czat** | przezroczystość tła, rozmiar (do 1,5×), położenie |
| **Twój nick na F5** | własny nick nad głową w widoku z trzeciej osoby |
| **Stackowanie serc** | dużo zdrowia mieści się w jednym rzędzie, kolejne warstwy w innych kolorach, z legendą w ustawieniach |
| **Jedzenie** | trzymając jedzenie, widzisz na pasku głodu, ile udek i nasycenia doda i ile serc odnowi; do tego głód i nasycenie w opisie przedmiotu, nasycenie na pasku i pasek zmęczenia. Każdą część wyłączysz |

Położenie zmieniasz w edytorze: przeciągnij ramkę części w nowe miejsce. W edytorze widać prawdziwą zawartość, a gdy jej nie ma – przykładową. Domyślnie wszystko jest tam, gdzie w zwykłym Minecrafcie. Tytuły zamknięte krzyżykiem włączysz tu z powrotem.

## Dodatki

### Przybliżenie (zoom)
Trzymaj **C**, żeby przybliżyć. Opcje:
- **Siła przybliżenia**,
- **Płynne przybliżenie**,
- **Przełączanie** – naciśnij zamiast trzymać,
- **Płynna kamera przy przybliżeniu**,
- **Zapamiętaj przybliżenie z kółka** – kółkiem myszy zmieniasz siłę zoomu.

### Freelook i kamera
- **Freelook** – trzymaj **lewy Alt**, żeby rozglądać się bez obracania postaci. Domyślnie wyłączony, bo niektóre serwery go zabraniają.
- **Odległość kamery F5 (kółko)** – w widoku z trzeciej osoby oddalasz i przybliżasz kamerę kółkiem myszy (opcja **Tylko z wciśniętym klawiszem** – domyślnie **V**).
- **Blokada rozglądania** – mysz przestaje obracać postacią, np. przy farmie z trzymanym przyciskiem. Może włączać się sama po powrocie z innego okna (Alt+Tab). Klawisz ustawisz sam.
- **Myszka przez VNC** – do grania przez zdalny pulpit (od 26.3), zobacz [Granie przez VNC](Słabszy-komputer-i-Raspberry-Pi#granie-przez-vnc).

### Celownik i znacznik trafienia
- 11 gotowych wyglądów celownika: plus, kropka, plus z kropką, X, T, X z kropką, okrąg, okrąg z kropką, kwadrat, narożniki, strzałka.
- **Własny** – narysuj celownik piksel po pikselu na siatce.
- Kolor, rozmiar, odstęp od środka i czarny obrys.
- **Znacznik trafienia** przy celowniku – kolor, rozmiar, czas, kształt, dźwięk i osobny kolor przy zabiciu; ciosy wręcz i własne strzały i trójzęby.

### Wygląd świata i postaci
- **Fullbright** – jasno wszędzie (osobny klawisz możesz ustawić w [Klawiszach](#klawisze)).
- **Niski ogień** – ogień zasłania mniej ekranu.
- **Obrys bloku** – własny kolor, krycie i grubość.
- **Niska tarcza** i **Przedmioty w ręce** – mniejsze i przesunięte, do ustawienia.
- **Ukryj własną zbroję** – osobno hełm, napierśnik, spodnie i buty (elytra osobno). Widać skin i kosmetyki. Tylko u Ciebie – inni widzą zbroję normalnie.
- **Własna pora dnia** – rano, południe, zachód albo noc, tylko u Ciebie.
- **Bez deszczu i śniegu** – tylko po Twojej stronie.
- **Ciemne okna gry** – ekwipunek, skrzynie, crafting i przyciski w ciemnym albo bardzo ciemnym kolorze.
- **Okna w wyglądzie bloków** – okno stołu, skrzyni czy pieca wygląda jak ten blok.
- **Nakładka poziomu światła**, waypointy i mapy – zobacz [Mapy i waypointy](Mapy-i-waypointy).

### Gracze
- **Logo przy nickach** – logo SlashClient przy graczach, którzy też grają przez SlashClient (w kolorze rangi).
- **Ping graczy nad głową (na serwerach)** – w kolorach z Taba (domyślnie wyłączony).
- **Pokazuj „Na żywo” nad graczami** – „● NA ŻYWO” nad streamującymi znajomymi (zobacz [Znajomi i czat](Znajomi-i-czat#streamy)).
- **Tagi klanów** przy nickach można wyłączyć w ustawieniach.
- **Ukrywanie nicku** – Twój nick w czacie, na TAB i nad głową zamienia się na „Ty”, „Gracz”, „Ukryty” albo „*****”. Dobre do nagrań i streamów.
- **Wskaźniki obrażeń** – liczba obrażeń nad mobem albo graczem (do 4 razy większa).
- **Kosmetyki innych graczy** – jeden przełącznik chowa wszystkie cudze kosmetyki. Twoje zostają.

### Pozostałe
- **Przełączany sprint** i **przełączane skradanie**.
- **Powiadomienia** – każdy rodzaj włączysz osobno. Status **Nie przeszkadzać** wycisza znajomych.
- **Zrzut ekranu do schowka** – F2 kopiuje obraz i pokazuje podgląd w rogu.
- **Podpis na zrzutach ekranu** – współrzędne, wymiar, data i serwer w rogu zdjęcia z F2.
- **Licznik TNT** – ile sekund zostało do wybuchu.
- **Ostrzeżenie o zniszczeniu narzędzia** – gdy narzędzie ma mało wytrzymałości.
- **Lepszy ekran śmierci** – koordynaty miejsca śmierci z wymiarem (kliknięcie kopiuje), czas przeżycia i przycisk **Ustaw punkt** (waypoint).
- **Przycisk „Połącz ponownie”** na ekranie rozłączenia – zawsze jeden, także gdy podobny dodaje inny mod.
- **Automatyczne odnawianie sesji** – gra nie traci logowania po kilkunastu godzinach. Gdy serwer jednak wyrzuci z „Invalid session”, sesja odnawia się od razu i wystarczy połączyć się ponownie.
- **Trzymanie przycisków (klawisze)** – klawisze, które przełączają trzymanie lewego albo prawego przycisku. Kopanie i używanie przedmiotu trwa dalej, gdy zajrzysz do ekwipunku albo otworzysz pauzę na serwerze (w zwykłym świecie pauza zatrzymuje grę). Wyłączysz to w ustawieniach. Opcja **Prawy przycisk stawia szybko** przyspiesza stawianie.
- **Kalkulator XP** – punkty do poziomu, poziom z punktów i koszt między poziomami, z przyciskiem **Mój poziom**.
- **Benchmark** – test FPS (więcej w [Launcher](Launcher#benchmark-fps)).
- **Emotki** – pod **N** (więcej w [Kosmetyki i rangi](Kosmetyki-i-rangi#emotki)).
- **Efekty zabójstwa**, **Kręgi pod stopami**, **Efekty ruchu**, **Skórki tarcz i broni** i **Spraye** – czy widzisz kosmetyki innych graczy (zobacz [Kosmetyki i rangi](Kosmetyki-i-rangi)).

Gdy w grze jest włączony **narrator**, SlashClient o tym przypomni – czyta czat na głos i mocno obniża FPS. Wyłączysz go skrótem **Ctrl+B**.

Po crashu gry ustawienia gry i innych modów zapisują się tak jak przy zwykłym zamknięciu.

## Dźwięki

Karta **Dodatki → Dźwięki SlashClient** ma wspólną głośność dla wszystkich dźwięków moda. Każdy moduł z dźwiękiem ma też własny suwak **Głośność**.

**Własny dźwięk:** przy wyborze dźwięku kliknij **Wybierz plik…** i wskaż plik **.ogg**, **.mp3** albo **.wav** (do 1 MB, gra najwyżej 30 sekund). Ustawi się tylko w tym miejscu. Więcej plików naraz wrzucisz przez **Otwórz folder dźwięków**. Własne dźwięki słyszysz tylko Ty.

## Wiki w grze

- **Minecraft Wiki** – wyszukiwarka i artykuły z tabelami i obrazkami, po polsku albo po angielsku. Otworzysz ją z kafelka w **Dodatkach**. Osobny klawisz **o tym przedmiocie** otwiera artykuł o tym, co trzymasz, na co patrzysz albo co masz pod myszką w ekwipunku.
- **Wiki SkyUp** – wiki serwera SkyUp.pl, w kategorii **SkyUp** (od 26.3).

Klawisze do wiki ustawisz sam (domyślnie brak). Wiki wczytuje launcher, więc działa tylko w grze uruchomionej z launchera SlashClient.

## Ekwipunek i skrzynie

- **Podgląd zawartości shulkerów** – zawartość jako siatka przedmiotów w podpowiedzi.
- **Wyszukiwarka w ekwipunku** – w ekwipunku i skrzyniach pasujące przedmioty są podświetlone, a reszta przyciemniona. **Podwójne kliknięcie** w pole przypina wyszukiwanie: kolejne skrzynie od razu szukają tego samego. Szuka też po zaklęciach, opisach i zawartości shulkerów, po polsku i po angielsku, także bez polskich znaków.
- **Kolory poziomów zaklęć** – szary poniżej połowy najwyższego poziomu, turkusowy od połowy, złoty przy najwyższym, różowy ponad najwyższym.
- **Szybki crafting** – kliknięcie przepisu w książce od razu go robi, z **Shiftem** cały stack. Działa też w przecinarce do kamienia. Domyślnie wyłączony; trzymany **Alt** tylko układa składniki.
- **Sortowanie skrzyń i ekwipunku** – klawisz **R** albo przycisk przy tytule okna. Na wybranych serwerach jest wyłączone (domyślnie hypixel.net, listę zmienisz w ustawieniach). Sortowanie jest natychmiastowe; dla wymagających serwerów ustawisz **Odstęp między kliknięciami**.
- **Strzałki „włóż wszystko” i „weź wszystko”** obok sortowania – jednym kliknięciem przeniesiesz wszystko, co się zmieści, z ekwipunku do skrzyni albo odwrotnie (hotbar opcjonalnie).
- **Blokada slotów paska** – **K** blokuje slot w ręce (albo pod myszką w ekwipunku). Zablokowany slot nie wyrzuca przedmiotu i się nie zamienia.
- **Ochrona przed wyrzuceniem** – Q na cennym przedmiocie (narzędzie, broń, zbroja, rzeczy zaklęte lub rzadkie, shulker) wyrzuca go dopiero za drugim razem.
- **Mouse tweaks** – Shift z lewym przyciskiem przeciągnięty po slotach przenosi każdy z nich, a kółko myszy przenosi pojedyncze przedmioty.
- **Shift w craftingu tylko tyle, ile się zmieści** – wynik wyjęty z Shiftem trafia do ekwipunku w takiej ilości, żeby zostało miejsce na resztę z siatki. Po zamknięciu stołu nic nie wypada na ziemię.
- **Enter w oknach serwera** – w oknie z polem tekstowym (np. logowanie) Enter naciska przycisk pod polem.

W ekwipunku kreatywnym kółko myszy i przeciąganie z Shiftem nie ruszają przedmiotów.

## Klawisze

Wszystkie klawisze SlashClient ustawisz w oknie moda: **Dodatki → Klawisze** albo od razu w ustawieniach modułu. W sterowaniu gry są w grupach SlashClient. Kliknij klawisz i naciśnij nowy. **Esc** odpina klawisz, strzałka przywraca domyślny, a zajęte klawisze są na czerwono.

![Okno Klawisze](images/hud-okno-klawiszy.webp)

**Presety klawiszy** (**Dodatki → Presety klawiszy**) zapisują wszystkie klawisze gry, SlashClient i innych modów pod nazwą, np. „PvP” i „Budowanie”. Wczytasz je jednym kliknięciem albo klawiszem **Następny preset klawiszy**.

| Akcja | Domyślnie |
|---|---|
| Edytuj HUD (okno SlashClient) | **Prawy Shift** |
| Przybliżenie | **C** |
| Freelook (trzymaj, po włączeniu) | **Lewy Alt** |
| Znajomi i czat | **O** |
| Waypointy | **B** |
| Emotki | **N** |
| Mapa na cały ekran (świat lub dungeon) | **M** |
| Mapa dungeonu: przybliż / oddal | **=** / **-** |
| Mapa dungeonu: widok prosty / szczegółowy | **H** (przed 26.3 brak) |
| Sortuj skrzynię / ekwipunek | **R** |
| Zablokuj slot paska | **K** |
| Odległość kamery (trzymaj + kółko w F5) | **V** |
| Natychmiastowa powtórka | **F6** |
| Zapisz klip | **F8** |
| Nakładka poziomu światła | **F9** |
| SkyUp: śledź zadanie pod myszką | **J** (albo środkowy przycisk myszy) |
| SkyUp: zadanie pod myszką wyżej / niżej | **↑** / **↓** |
| SkyUp: zrzut otwartego okna serwera | **F7** |
| Minecraft Wiki / o tym przedmiocie, SkyUp: wiki | brak |
| Fullbright wł./wył. | brak |
| Blokada rozglądania, Myszka przez VNC | brak |
| Szybki crafting: powtórz przepis / pauza | brak |
| Następny preset klawiszy | brak |
| Spray | brak |
| Trzymaj lewy / prawy przycisk (przełącz) | brak |
| Autoclicker (włącz/wyłącz) | brak |

Od Minecrafta 26.2 gra ma własny klawisz **Ekran znajomych** na **O**. SlashClient raz go odpina, żeby **O** otwierało znajomych SlashClient. Przypiszesz go z powrotem w sterowaniu gry.

## Udostępnianie ustawień i układy dla serwerów

Kategoria **Udostępnij**:

- **Kopiuj kod** – kopiuje Twoje ustawienia do schowka. Kod zawiera moduły, ich miejsca, dodatki i zakładki czatu. Wklej go znajomemu na czacie albo na Discordzie.
- **Wklej kod** – wczytuje ustawienia z kodu w schowku. Kod nie włącza autoclickera ani innych pomocników, za które serwery mogą banować.
- **Domyślne** – przywraca ustawienia domyślne.
- **Układy dla serwerów** – układ zapisany dla serwera włącza się sam, gdy na niego wejdziesz. W singleplayerze i na innych serwerach wraca Twój zwykły układ.

Kod HUD skopiujesz i wkleisz też w launcherze, w ustawieniach profilu (**Kopiuj kod HUD** / **Wklej kod HUD**).

## Menu, lista serwerów i ekran ładowania

![Menu główne SlashClient](images/hud-menu-glowne.webp)

- **Menu główne SlashClient** – przyciski na środku, Twoje serwery, Twój skin, który patrzy za kursorem, i przycisk **Kosmetyki**. Jednym kliknięciem wrócisz do zwykłego menu Minecrafta.
- **Menu pauzy SlashClient** – przyciski po dwa w rzędzie: **Znajomi** i **Kosmetyki**, **Opcje** i **Opcje świata…** (na starszych wersjach **Otwórz w LAN**), a także zmiana konta. Też można przełączyć na zwykłe.
- **Mody** – przycisk w obu menu, gdy masz Mod Menu.
- **Zmiana konta bez restartu** – w menu gry wybierz inne konto z launchera i potwierdź zmianę w oknie launchera.
- **Wygląd sezonowy** – na Halloween, 11 listopada, święta i Nowy Rok menu i ekran ładowania zmieniają kolory (zobacz [Motywy i wygląd sezonowy](Launcher#motywy-i-wygląd-sezonowy)).

**Własny wygląd listy serwerów:**

- karty z ikoną, opisem serwera w kolorach, liczbą graczy (po najechaniu – kto gra) i pingiem,
- wyszukiwarka – pisanie od razu szuka,
- twarze **znajomych**, którzy grają na serwerze (po najechaniu ich nicki),
- serwery partnerskie ze swoim tłem, złotą ramką, plakietką **Partner** i animowaną ikoną – także gdy dodasz je pod innym adresem; część jest przypięta na górze,
- skróty: **Enter** – dołącz, **Delete** – usuń, **Shift+↑/↓** – zmiana kolejności; serwery przeciągniesz też myszką.

Zwykłą listę z Minecrafta przywrócisz w ustawieniach (**Własny wygląd listy serwerów**).

**Własny ekran ładowania** przy dołączaniu do serwera i wchodzeniu do świata: ikona i nazwa serwera lub świata, panorama w tle, etap z paskiem postępu, pobieranie paczki zasobów serwera (bez czerwonego ekranu Mojang), przycisk **Anuluj** i podpowiedzi.

Ta sama panorama jest w tle wszystkich ekranów ładowania.

Oba menu, listę serwerów i ekran ładowania włączysz albo wyłączysz w **Dodatkach**.

## Paczki zasobów serwerów

W **Dodatki → Paczki zasobów serwerów** wybierzesz dla każdego serwera, co robić z jego paczką:

- **Pytaj** – jak w zwykłej grze,
- **Akceptuj automatycznie**,
- **Odrzuć** – serwer, który wymaga paczki, może Cię wyrzucić,
- **Ignoruj** – paczka się nie pobiera, a serwer słyszy, że się wczytała,
- **Na stałe** – paczka zapisuje się w Twoich resourcepackach i zostaje włączona: nie wczytuje się od nowa przy każdym wejściu i nie znika po wyjściu z serwera. Gdy serwer ma nowszą wersję, kopia się podmienia.

Opcję **Ustaw na stałe** masz też w zwykłym pytaniu gry o paczkę. Domyślny tryb dla pozostałych serwerów ustawisz w **Serwery spoza listy**.

Paczka serwera za duża dla karty graficznej (np. na Raspberry Pi) nie jest odrzucana – SlashClient zmniejsza jej największe tekstury.

## Klipy i natychmiastowa powtórka

- **Klipy** – włącz w Dodatkach. Wtedy **F8** zapisuje ostatnie 10–60 sekund gry (długość ustawisz) razem z HUD-em jako plik wideo. Nie trzeba instalować OBS-a. Wybierzesz rozdzielczość (od 480p do 1440p albo jak okno) i 20, 30 lub 60 klatek na sekundę. Launcher zamienia klip w tle na **WebM**, który Discord odtwarza od razu w czacie. Nazwa klipu na czacie gry otwiera plik. Klipy znajdziesz w launcherze: profil → **Światy i zrzuty** → **Klipy** (tam też je przytniesz i udostępnisz linkiem).
- **Natychmiastowa powtórka** – włącz w Dodatkach. **F6** pokazuje ostatnie 15–60 sekund od razu w grze: przewijanie, klatka po klatce, zwolnienie, zaznaczenie fragmentu i zapis jako klip.

## Funkcje ryzykowne na serwerach

**Autoclicker**, **Auto tool** i **Uzupełnianie ręki** są domyślnie wyłączone. Przed pierwszym włączeniem mod ostrzeże Cię, że na wielu serwerach (np. z anticheatem) mogą być uznane za cheat i skończyć się banem. Sprawdź zasady serwera – włączasz na własne ryzyko.

- **Autoclicker** – klika sam lewym albo prawym przyciskiem, od 1 do 20 razy na sekundę. Nigdy nie bije graczy.
  - **Przytrzymanie** klika, dopóki trzymasz przycisk myszy; **Przełącznik** włącza i wyłącza klikanie klawiszem,
  - lewy klika we wszystko albo tylko w moby, opcjonalnie dopiero przy pełnej sile ciosu,
  - **Z otwartym oknem** – bije dalej moby, klika sloty w oknach skrzyń albo nic,
  - w dungeonie i na Boss Arenie na serwerach partnerskich sam odpoczywa.
- **Auto tool** – każdą część włączysz osobno:
  - **Narzędzie do kopania bloków** – także z ekwipunku, przy każdym bloku, który potrzebuje innego, i pod otwartym ekwipunkiem albo menu pauzy,
  - wybór narzędzia do liści, pajęczyny, bambusa oraz dyni i arbuza,
  - **Najmocniejsza broń przy uderzeniu moba** – albo preferowana: miecz lub siekiera. W walce broń zostaje w ręce,
  - prawym kliknięciem: nożyce na owce, wiadro i miska na krowy, kozy i muuchomory, wiadro wody na ryby, aksolotle i kijanki, pędzel na pancernika i (po włączeniu) jedzenie dla zwierząt.
- **Uzupełnianie ręki** – gdy skończy się stack w ręce, bierze kolejny z ekwipunku, a po włączeniu opcji także z innego slotu paska.

To samo dotyczy np. freelooka: jeśli serwer go zabrania, wyłącz go.

Dalej: [Mapy i waypointy](Mapy-i-waypointy) · [Czat w grze](Czat-w-grze) · [SkyUp.pl](SkyUp)
