# Mod SlashClient (HUD)

**SlashClient** (dawniej „SlashClient HUD”) to mod, który launcher sam dodaje do gry. Daje własny HUD, edytor, zoom, freelook, mapy, czat z zakładkami, znajomych w grze, kosmetyki i wiele drobnych dodatków.

- [Na jakich wersjach działa](#na-jakich-wersjach-działa)
- [Okno SlashClient i edytor HUD](#okno-slashclient-i-edytor-hud)
- [Moduły](#moduły)
- [Interfejs gry](#interfejs-gry)
- [Dodatki](#dodatki)
- [Ekwipunek i skrzynie](#ekwipunek-i-skrzynie)
- [Klawisze](#klawisze)
- [Udostępnianie ustawień i układy dla serwerów](#udostępnianie-ustawień-i-układy-dla-serwerów)
- [Menu, lista serwerów i ekran ładowania](#menu-lista-serwerów-i-ekran-ładowania)
- [Paczki zasobów serwerów](#paczki-zasobów-serwerów)
- [Klipy i natychmiastowa powtórka](#klipy-i-natychmiastowa-powtórka)
- [Funkcje ryzykowne na serwerach](#funkcje-ryzykowne-na-serwerach)

Osobne strony: [Mapy i waypointy](Mapy-i-waypointy) · [Czat w grze](Czat-w-grze) · [SkyUp.pl](SkyUp) · [Mapa dungeonu](Mapa-dungeonu)

## Na jakich wersjach działa

Minecraft **1.20.1, 1.21.1, 1.21.4, 1.21.5, 1.21.6–1.21.8, 1.21.9–1.21.10, 1.21.11 i 26.1–26.3**.

- Działa w profilach **vanilla** i **Fabric**. Profil vanilla startuje wtedy przez ukryty Fabric, ale dalej nie wczytuje niczego z `mods/`.
- Jeśli profil Fabric nie ma Fabric API, launcher je pobierze i doda.
- Mod włączysz albo wyłączysz w ustawieniach profilu (**Mod SlashClient**).
- Działa razem z Sodium i innymi modami wydajności.
- Na 1.20.1 i 1.21.1 nie ma skrzydeł, pupili i ubrań na postaciach. Na 1.20.1 pasek akcji nie da się przesuwać.
- Funkcje SkyUp.pl (oprócz mapy dungeonu) działają na Minecrafcie **26.3**, bo na tej wersji gra się na SkyUp.

Wersję SlashClienta widać w F3 i w tytule okna gry.

## Okno SlashClient i edytor HUD

W grze naciśnij **Prawy Shift**. Otworzy się okno SlashClient z kafelkami.

- Po lewej są **kategorie**: Wszystkie, Informacje, Walka, Świat, Interfejs gry, Dodatki, SkyUp, Czat, Udostępnij.
- U góry jest **wyszukiwarka**.
- Każdy kafelek ma włącznik, a zębatka otwiera jego ustawienia. Za długie nazwy kafelków przesuwają się po najechaniu myszą.
- Moduły z klawiszem (przybliżenie, freelook, waypointy, mapy, klipy, emotki i inne) mają pole klawisza od razu w swoich ustawieniach, z ostrzeżeniem, gdy klawisz jest zajęty.
- **Edytuj układ** przechodzi do edytora, w którym przeciągasz moduły myszką.

W edytorze:

- Przeciągnij moduł, żeby go przesunąć. Moduły przyciągają się do siebie i do środka ekranu, z liniami pomocniczymi.
- Moduły leżące na sobie: najechany wyskakuje na wierzch, a ten pod spodem złapiesz drugim kliknięciem albo **Alt+klik**.
- **Cofnij** i **Ponów**: **Ctrl+Z** i **Ctrl+Y** (na Macu Cmd), do 50 kroków, też przyciskami na pasku edytora.
- **Prawy przycisk myszy** na module otwiera jego ustawienia.
- **Krzyżyk** przy module od razu go ukrywa.
- Scoreboard, pasek bossa, lista graczy, pasek akcji, tytuły i czat też przesuwasz tak jak moduły – zobacz [Interfejs gry](#interfejs-gry).

Typowe ustawienia modułu: **Rozmiar**, **Tło**, **Krycie tła**, **Ramka**, **Własne zaokrąglenie rogów**, **Własny kolor tekstu**, **Cień**. Wspólny kolor tekstu, cień, tło i **Zaokrąglenie rogów modułów** ustawisz w **Dodatki → Wygląd HUD**. Zaokrąglone rogi mają też klawisze (Keystrokes), scoreboard i lista graczy.

## Moduły

Moduły to informacje na ekranie. Włączasz je w oknie SlashClient.

### Informacje
- **FPS** (opcja: kolor zależny od FPS)
- **Ping** – mierzony pakietami do serwera, więc działa też za proxy
- **Współrzędne** (opcje: miejsca po przecinku, kierunek)
- **Prędkość**
- **Zegar** (opcje: sekundy, format 12-godzinny)
- **Serwer**, **Gracze online**
- **Pamięć**, **Procesor (CPU)**, **Karta graficzna (GPU)** – na Macu w wersjach 26.x GPU nie jest dostępne
- **TPS serwera** – żeby było widać, czy laguje serwer, czy Ty
- **Zużycie sieci** – pobieranie i wysyłanie w KB/s
- **Wykres FPS** – czasy ostatnich klatek i „1% low”
- **Znajomi online**
- **Czas sesji**
- **Teraz gra** – utwór, który właśnie leci, z okładką i paskiem postępu. Czyta muzykę prosto z komputera, nic nie trzeba łączyć: Spotify, muzyka w przeglądarce (np. YouTube) i inne odtwarzacze na Windowsie, Spotify i Muzyka na macOS, odtwarzacze na Linuksie. W rogu okładki widać, skąd gra muzyka; opcja **Tylko Spotify** pomija resztę.

### Walka
- **CPS**, **Combo**, **Zasięg ciosu**, **Siła ciosu** (czy cios był krytyczny)
- **Cel** – gracz albo mob, którego bijesz (długie nazwy są zmniejszane zamiast ucinane)
- **Pancerz**, **Efekty** (opcja: ikonki efektów)
- **Klawisze** (keystrokes)
- **Licznik przedmiotów**
- **Wytrzymałość w ręce** – poniżej 10% miga na czerwono
- **Amunicja** – strzały przy łuku i kuszy, fajerwerki przy elytrze
- **Zabójstwa i śmierci** w tej sesji, z K/D

### Świat
- **Kompas** – pasek u góry z kierunkami i waypointami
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
- Moduły **SkyUp** (zadania, ryby, SkyCase, garderoba, odliczanie XP) – zobacz [SkyUp.pl](SkyUp), a mapa dungeonu – [Mapa dungeonu](Mapa-dungeonu).

## Interfejs gry

Kategoria **Interfejs gry** zmienia części HUD-a samego Minecrafta:

| Część | Co ustawisz |
|---|---|
| **Tablica wyników** (scoreboard) | rozmiar, ukrycie czerwonych liczb, położenie |
| **Pasek bossa** | rozmiar, położenie |
| **Lista graczy (TAB)** | rozmiar, ping w milisekundach, ukrycie nagłówka i stopki serwera, limit wyświetlanych graczy, położenie |
| **Pasek akcji** | włącznik, rozmiar, położenie |
| **Tytuły na ekranie** | rozmiar, położenie |
| **Powiadomienia (toasty)** | położenie |
| **Czat** | przezroczystość tła, rozmiar (do 1,5×), położenie |
| **Twój nick na F5** | własny nick nad głową w widoku z trzeciej osoby |
| **Stackowanie serc** | dużo zdrowia mieści się w jednym rzędzie, kolejne warstwy w innych kolorach |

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
- **Freelook** – trzymaj **lewy Alt**, żeby rozglądać się bez obracania postaci.
- **Odległość kamery F5 (kółko)** – w widoku z trzeciej osoby oddalasz i przybliżasz kamerę kółkiem myszy (opcja **Tylko z wciśniętym klawiszem** – domyślnie **V**).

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
- **Nakładka poziomu światła**, waypointy i mapy – zobacz [Mapy i waypointy](Mapy-i-waypointy).

### Gracze
- **Logo przy nickach** – logo SlashClient przy graczach, którzy też grają przez SlashClient (w kolorze rangi).
- **Ping graczy nad głową (na serwerach)** – w kolorach z Taba (domyślnie wyłączony).
- **Pokazuj „Na żywo” nad graczami** – „● NA ŻYWO” nad streamującymi znajomymi (zobacz [Znajomi i czat](Znajomi-i-czat#streamy)).
- **Tagi klanów** przy nickach można wyłączyć w ustawieniach.
- **Ukrywanie nicku** – Twój nick w czacie, na TAB i nad głową zamienia się na „Ty”, „Gracz”, „Ukryty” albo „*****”. Dobre do nagrań i streamów.
- **Wskaźniki obrażeń** – liczba obrażeń nad mobem albo graczem.

### Pozostałe
- **Przełączany sprint** i **przełączane skradanie**.
- **Zrzut ekranu do schowka** – F2 kopiuje obraz i pokazuje podgląd w rogu.
- **Podpis na zrzutach ekranu** – współrzędne, wymiar, data i serwer w rogu zdjęcia z F2.
- **Licznik TNT** – ile sekund zostało do wybuchu.
- **Ostrzeżenie o zniszczeniu narzędzia** – gdy narzędzie ma mało wytrzymałości.
- **Lepszy ekran śmierci** – koordynaty miejsca śmierci z wymiarem (kliknięcie kopiuje), czas przeżycia i przycisk **Ustaw punkt** (waypoint).
- **Przycisk „Połącz ponownie”** na ekranie rozłączenia – zawsze jeden, także gdy podobny dodaje inny mod.
- **Automatyczne odnawianie sesji** – gra nie traci logowania po kilkunastu godzinach. Gdy serwer jednak wyrzuci z „Invalid session”, sesja odnawia się od razu i wystarczy połączyć się ponownie.
- **Trzymanie przycisków (klawisze)** – klawisze, które przełączają trzymanie lewego albo prawego przycisku. Kopanie i używanie przedmiotu trwa dalej, gdy zajrzysz do ekwipunku albo otworzysz pauzę na serwerze (w zwykłym świecie pauza zatrzymuje grę). Wyłączysz to w ustawieniach.
- **Kalkulator XP** – punkty do poziomu, poziom z punktów i koszt między poziomami, z przyciskiem **Mój poziom**.
- **Benchmark** – test FPS (więcej w [Launcher](Launcher#benchmark-fps)).
- **Emotki** – pod **N** (więcej w [Kosmetyki i rangi](Kosmetyki-i-rangi#emotki)).
- **Efekty zabójstwa**, **Kręgi pod stopami**, **Efekty ruchu**, **Skórki tarcz i broni** i **Spraye** – czy widzisz kosmetyki innych graczy (zobacz [Kosmetyki i rangi](Kosmetyki-i-rangi)).

Po crashu gry ustawienia gry i innych modów zapisują się tak jak przy zwykłym zamknięciu.

## Ekwipunek i skrzynie

- **Podgląd zawartości shulkerów** – zawartość jako siatka przedmiotów w podpowiedzi.
- **Wyszukiwarka w ekwipunku** – w ekwipunku i skrzyniach pasujące przedmioty są podświetlone, a reszta przyciemniona. **Podwójne kliknięcie** w pole przypina wyszukiwanie: kolejne skrzynie od razu szukają tego samego.
- **Sortowanie skrzyń i ekwipunku** – klawisz **R** albo przycisk przy tytule okna. Na wybranych serwerach jest wyłączone (domyślnie hypixel.net, listę zmienisz w ustawieniach). Sortowanie jest natychmiastowe; dla wymagających serwerów ustawisz **Odstęp między kliknięciami**.
- **Strzałki „włóż wszystko” i „weź wszystko”** obok sortowania – jednym kliknięciem przeniesiesz wszystko, co się zmieści, z ekwipunku do skrzyni albo odwrotnie (hotbar opcjonalnie).
- **Blokada slotów paska** – **K** blokuje slot w ręce (albo pod myszką w ekwipunku). Zablokowany slot nie wyrzuca przedmiotu i się nie zamienia.
- **Ochrona przed wyrzuceniem** – Q na cennym przedmiocie (narzędzie, broń, zbroja, rzeczy zaklęte lub rzadkie, shulker) wyrzuca go dopiero za drugim razem.
- **Mouse tweaks** – Shift z lewym przyciskiem przeciągnięty po slotach przenosi każdy z nich, a kółko myszy przenosi pojedyncze przedmioty.
- **Shift w craftingu tylko tyle, ile się zmieści** – wynik wyjęty z Shiftem trafia do ekwipunku w takiej ilości, żeby zostało miejsce na resztę z siatki. Po zamknięciu stołu nic nie wypada na ziemię.
- **Enter w oknach serwera** – w oknie z polem tekstowym (np. logowanie) Enter naciska przycisk pod polem.

W ekwipunku kreatywnym kółko myszy i przeciąganie z Shiftem nie ruszają przedmiotów.

## Klawisze

Wszystkie klawisze SlashClient ustawisz w oknie moda: **Dodatki → Klawisze** albo od razu w ustawieniach modułu. Kliknij klawisz i naciśnij nowy. **Esc** odpina klawisz, strzałka przywraca domyślny, a zajęte klawisze są na czerwono.

| Akcja | Domyślnie |
|---|---|
| Edytuj HUD (okno SlashClient) | **Prawy Shift** |
| Przybliżenie | **C** |
| Freelook (trzymaj) | **Lewy Alt** |
| Znajomi i czat | **O** |
| Waypointy | **B** |
| Emotki | **N** |
| Mapa na cały ekran (świat lub dungeon) | **M** |
| Mapa dungeonu: przybliż / oddal | **=** / **-** |
| Sortuj skrzynię / ekwipunek | **R** |
| Zablokuj slot paska | **K** |
| Odległość kamery (trzymaj + kółko w F5) | **V** |
| Natychmiastowa powtórka | **F6** |
| Zapisz klip | **F8** |
| Nakładka poziomu światła | **F9** |
| SkyUp: śledź zadanie pod myszką | **J** (albo środkowy przycisk myszy) |
| Fullbright wł./wył. | brak |
| Spray | brak |
| Trzymaj lewy / prawy przycisk (przełącz) | brak |
| Autoclicker (włącz/wyłącz) | brak |

## Udostępnianie ustawień i układy dla serwerów

Kategoria **Udostępnij**:

- **Kopiuj kod** – kopiuje Twoje ustawienia do schowka. Kod zawiera moduły, ich miejsca, dodatki i zakładki czatu. Wklej go znajomemu na czacie albo na Discordzie.
- **Wklej kod** – wczytuje ustawienia z kodu w schowku.
- **Domyślne** – przywraca ustawienia domyślne.
- **Układy dla serwerów** – układ zapisany dla serwera włącza się sam, gdy na niego wejdziesz. W singleplayerze i na innych serwerach wraca Twój zwykły układ.

Kod HUD skopiujesz i wkleisz też w launcherze, w ustawieniach profilu (**Kopiuj kod HUD** / **Wklej kod HUD**).

## Menu, lista serwerów i ekran ładowania

- **Menu główne SlashClient** – przyciski na środku, Twoje serwery, Twój skin, który patrzy za kursorem, i przycisk **Kosmetyki**. Jednym kliknięciem wrócisz do zwykłego menu Minecrafta.
- **Menu pauzy SlashClient** – przyciski po dwa w rzędzie: **Znajomi** i **Kosmetyki**, **Opcje** i **Opcje świata…** (na starszych wersjach **Otwórz w LAN**), a także zmiana konta. Też można przełączyć na zwykłe.
- **Zmiana konta bez restartu** – w menu gry wybierz inne konto z launchera.

**Własny wygląd listy serwerów:**

- karty z ikoną, opisem serwera w kolorach, liczbą graczy (po najechaniu – kto gra) i pingiem,
- wyszukiwarka – pisanie od razu szuka,
- twarze **znajomych**, którzy grają na serwerze (po najechaniu ich nicki),
- serwery partnerskie ze swoim tłem, złotą ramką, plakietką **Partner** i animowaną ikoną – także gdy dodasz je pod innym adresem; część jest przypięta na górze,
- skróty: **Enter** – dołącz, **Delete** – usuń, **Shift+↑/↓** – zmiana kolejności; serwery przeciągniesz też myszką.

Zwykłą listę z Minecrafta przywrócisz w ustawieniach (**Własny wygląd listy serwerów**).

**Własny ekran ładowania** przy dołączaniu do serwera i wchodzeniu do świata: ikona i nazwa serwera lub świata, panorama w tle, etap z paskiem postępu, pobieranie paczki zasobów serwera (bez czerwonego ekranu Mojang), przycisk **Anuluj** i podpowiedzi.

Oba menu, listę serwerów i ekran ładowania włączysz albo wyłączysz w **Dodatkach**.

## Paczki zasobów serwerów

W **Dodatki → Paczki zasobów serwerów** wybierzesz dla każdego serwera, co robić z jego paczką:

- **Pytaj** – jak w zwykłej grze,
- **Akceptuj automatycznie**,
- **Odrzuć** – serwer, który wymaga paczki, może Cię wyrzucić,
- **Ignoruj** – paczka się nie pobiera, a serwer słyszy, że się wczytała,
- **Na stałe** – paczka zapisuje się w Twoich resourcepackach i zostaje włączona: nie wczytuje się od nowa przy każdym wejściu i nie znika po wyjściu z serwera. Gdy serwer ma nowszą wersję, kopia się podmienia.

Opcję **Ustaw na stałe** masz też w zwykłym pytaniu gry o paczkę. Domyślny tryb dla pozostałych serwerów ustawisz w **Serwery spoza listy**.

Zamknięcie gry na serwerze z własną paczką nie wyłącza już Twoich paczek zasobów.

## Klipy i natychmiastowa powtórka

- **Klipy** – włącz w Dodatkach. Wtedy **F8** zapisuje ostatnie 10–60 sekund gry (długość ustawisz) razem z HUD-em jako plik wideo. Nie trzeba instalować OBS-a. Klipy znajdziesz w launcherze: profil → **Światy i zrzuty** → **Klipy** (tam też je przytniesz i udostępnisz linkiem).
- **Natychmiastowa powtórka** – włącz w Dodatkach. **F6** pokazuje ostatnie 15–60 sekund od razu w grze: przewijanie, klatka po klatce, zwolnienie, zaznaczenie fragmentu i zapis jako klip.

## Funkcje ryzykowne na serwerach

**Autoclicker**, **Auto tool** i **Uzupełnianie ręki** są domyślnie wyłączone. Przed pierwszym włączeniem mod ostrzeże Cię, że na wielu serwerach (np. z anticheatem) mogą być uznane za cheat i skończyć się banem. Sprawdź zasady serwera – włączasz na własne ryzyko.

- **Autoclicker** – klika sam lewym albo prawym przyciskiem. Bez przypisanego klawisza działa od razu po włączeniu; opcja **Lewy tylko, gdy mob jest w celowniku**.
- **Auto tool** – każdą część włączysz osobno:
  - **Narzędzie do kopania bloków** – także z ekwipunku, przy każdym bloku, który potrzebuje innego, i pod otwartym ekwipunkiem albo menu pauzy,
  - **Najmocniejsza broń przy uderzeniu moba**,
  - prawym kliknięciem: nożyce na owce, wiadro i miska na krowy, kozy i muuchomory, wiadro wody na ryby, aksolotle i kijanki, pędzel na pancernika i (po włączeniu) jedzenie dla zwierząt,
  - **Wracaj do poprzedniego slotu**.
- **Uzupełnianie ręki** – gdy skończy się stack w ręce, bierze kolejny z ekwipunku.

To samo dotyczy np. freelooka: jeśli serwer go zabrania, wyłącz go.

Dalej: [Mapy i waypointy](Mapy-i-waypointy) · [Czat w grze](Czat-w-grze) · [SkyUp.pl](SkyUp)
