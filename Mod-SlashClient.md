# Mod SlashClient (HUD)

**SlashClient** (dawniej „SlashClient HUD”) to mod, który launcher sam dodaje do gry. Daje własny HUD, edytor, zoom, freelook, czat z zakładkami, znajomych w grze, kosmetyki i wiele drobnych dodatków.

- [Na jakich wersjach działa](#na-jakich-wersjach-działa)
- [Okno SlashClient i edytor HUD](#okno-slashclient-i-edytor-hud)
- [Moduły](#moduły)
- [Interfejs gry](#interfejs-gry)
- [Dodatki](#dodatki)
- [Czat](#czat)
- [Klawisze](#klawisze)
- [Udostępnianie ustawień](#udostępnianie-ustawień)
- [Menu SlashClient](#menu-slashclient)
- [Klipy](#klipy)
- [Funkcje ryzykowne na serwerach](#funkcje-ryzykowne-na-serwerach)

## Na jakich wersjach działa

Minecraft **1.20.1, 1.21.1, 1.21.4, 1.21.5, 1.21.6–1.21.8, 1.21.9–1.21.10, 1.21.11 i 26.1–26.3**.

- Działa w profilach **vanilla** i **Fabric**. Profil vanilla startuje wtedy przez ukryty Fabric, ale dalej nie wczytuje niczego z `mods/`.
- Jeśli profil Fabric nie ma Fabric API, launcher je pobierze i doda.
- Mod włączysz albo wyłączysz w ustawieniach profilu (**Mod SlashClient**).
- Działa razem z Sodium i innymi modami wydajności.
- Na 1.20.1 i 1.21.1 nie ma skrzydeł i pupili na postaciach. Na 1.20.1 pasek akcji nie da się przesuwać.

## Okno SlashClient i edytor HUD

W grze naciśnij **Prawy Shift**. Otworzy się okno SlashClient z kafelkami.

- Po lewej są **kategorie**: Wszystkie, Informacje, Walka, Świat, Interfejs gry, Dodatki, SkyUp, Czat, Udostępnij.
- U góry jest **wyszukiwarka**.
- Każdy kafelek ma włącznik, a zębatka otwiera jego ustawienia.
- **Edytuj układ** przechodzi do edytora, w którym przeciągasz moduły myszką.

W edytorze:

- Przeciągnij moduł, żeby go przesunąć. Moduły przyciągają się do siebie i do środka ekranu, z liniami pomocniczymi.
- **Prawy przycisk myszy** na module otwiera jego ustawienia.
- **Krzyżyk** przy module od razu go ukrywa.
- Scoreboard, pasek bossa, lista graczy, pasek akcji i tytuły też przesuwasz tak jak moduły – zobacz [Interfejs gry](#interfejs-gry).

Typowe ustawienia modułu: **Rozmiar**, **Tło**, **Krycie tła**, **Ramka**, **Własny kolor tekstu**, **Cień**. Wspólny kolor tekstu, cień i tło pod wszystkimi modułami ustawisz w **Dodatki → Wygląd HUD**.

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

### Walka
- **CPS**, **Combo**, **Zasięg ciosu**, **Siła ciosu** (czy cios był krytyczny)
- **Cel** – gracz albo mob, którego bijesz
- **Pancerz**, **Efekty** (opcja: ikonki efektów)
- **Klawisze** (keystrokes)
- **Licznik przedmiotów**
- **Wytrzymałość w ręce** – poniżej 10% miga na czerwono
- **Amunicja** – strzały przy łuku i kuszy, fajerwerki przy elytrze
- **Zabójstwa i śmierci** w tej sesji, z K/D

### Świat
- **Kompas** – pasek u góry z kierunkami i waypointami
- **Niebo i pogoda** – ile do zmroku albo świtu, jaka pogoda
- **Lot elytrą** – prędkość, wysokość, kąt i ile zostało elytry
- **Informacje o bloku** – blok pod celownikiem, właściwe narzędzie i czas kopania
- **Biom**, **Dzień i godzina**, **Poziom światła**, **Nasycenie**
- **Sprint/skradanie**

### SkyUp
- **Mapa dungeonu** – zobacz [Mapa dungeonu (SkyUp.pl)](Mapa-dungeonu).

## Interfejs gry

Kategoria **Interfejs gry** zmienia części HUD-a samego Minecrafta:

| Część | Co ustawisz |
|---|---|
| **Tablica wyników** (scoreboard) | rozmiar, ukrycie czerwonych liczb, położenie |
| **Pasek bossa** | rozmiar, położenie |
| **Lista graczy (TAB)** | rozmiar, ping w milisekundach, położenie |
| **Pasek akcji** | włącznik, rozmiar, położenie |
| **Tytuły na ekranie** | rozmiar, położenie |
| **Twój nick na F5** | własny nick nad głową w widoku z trzeciej osoby |
| **Stackowanie serc** | dużo zdrowia mieści się w jednym rzędzie, kolejne warstwy w innych kolorach |

Położenie zmieniasz w edytorze: przeciągnij ramkę części w nowe miejsce. W edytorze widać prawdziwą zawartość, a gdy jej nie ma – przykładową. Domyślnie wszystko jest tam, gdzie w zwykłym Minecrafcie.

## Dodatki

### Przybliżenie (zoom)
Trzymaj **C**, żeby przybliżyć. Opcje:
- **Siła przybliżenia**,
- **Płynne przybliżenie**,
- **Przełączanie** – naciśnij zamiast trzymać,
- **Płynna kamera przy przybliżeniu**,
- **Zapamiętaj przybliżenie z kółka** – kółkiem myszy zmieniasz siłę zoomu.

### Freelook
Trzymaj **lewy Alt**, żeby rozglądać się bez obracania postaci.

### Celownik
- 11 gotowych wyglądów: plus, kropka, plus z kropką, X, T, X z kropką, okrąg, okrąg z kropką, kwadrat, narożniki, strzałka.
- **Własny** – narysuj celownik piksel po pikselu na siatce.
- Kolor, rozmiar, odstęp od środka i czarny obrys.

### Waypointy
Klawisz **B** otwiera listę waypointów w tym świecie. **Dodaj tutaj** zapisuje miejsce, w którym stoisz. Waypointy widać w świecie i na kompasie.

### Pozostałe
- **Fullbright** – jasno wszędzie (osobny klawisz możesz ustawić w [Klawiszach](#klawisze)).
- **Niski ogień** – ogień zasłania mniej ekranu.
- **Własna pora dnia** – rano, południe, zachód albo noc, tylko u Ciebie.
- **Przełączany sprint** i **przełączane skradanie**.
- **Zrzut ekranu do schowka** – F2 kopiuje obraz i pokazuje podgląd w rogu.
- **Mouse tweaks** – Shift + przeciąganie przenosi każdy mijany slot, a kółko myszy przenosi pojedyncze przedmioty.
- **Ochrona przed wyrzuceniem** – Q na cennym przedmiocie (narzędzie, broń, zbroja, rzeczy zaklęte lub rzadkie, shulker) wyrzuca go dopiero za drugim razem.
- **Wskaźniki obrażeń** – liczba obrażeń nad mobem albo graczem.
- **Licznik TNT** – ile sekund zostało do wybuchu.
- **Ostrzeżenie o zniszczeniu narzędzia** – gdy narzędzie ma mało wytrzymałości.
- **Ukrywanie nicku** – Twój nick w czacie, na TAB i nad głową zamienia się na „Ty”, „Gracz”, „Ukryty” albo „*****”. Dobre do nagrań i streamów.
- **Przycisk „Połącz ponownie”** na ekranie rozłączenia.
- **Logo przy nickach** – logo SlashClient przy graczach, którzy też grają przez SlashClient.
- **Benchmark** – test FPS (więcej w [Launcher](Launcher#benchmark-fps)).
- **Emotki** – koło emotek pod **N** (więcej w [Kosmetyki i rangi](Kosmetyki-i-rangi#emotki)).

## Czat

Kategoria **Czat**:

- **Zakładki czatu** – osobne karty dla wybranych wiadomości. W polu „Co wyłapywać” wpisz słowa po przecinku (`{nick}` to Twój nick) albo wyrażenie regularne (**Regex**). Pole **Bez** wyklucza linie. Zakładkę możesz wyciągnąć jako osobne okno w dowolne miejsce ekranu.
- **Łączenie powtórzeń** – takie same wiadomości łączą się w jedną z licznikiem ×3.
- **Kopiowanie prawym klikiem** wiadomości.
- **Wyszukiwarka czatu**.
- **Oznaczenia (dźwięk i @)** – dźwięk i plakietka, gdy ktoś napisze Twój nick.
- **Godzina w czacie** przy każdej wiadomości.

## Klawisze

Wszystkie klawisze SlashClient ustawisz w oknie moda: **Dodatki → Klawisze**. Kliknij klawisz i naciśnij nowy. **Esc** odpina klawisz, strzałka przywraca domyślny, a zajęte klawisze są na czerwono.

| Akcja | Domyślnie |
|---|---|
| Edytuj HUD (okno SlashClient) | **Prawy Shift** |
| Przybliżenie | **C** |
| Freelook (trzymaj) | **Lewy Alt** |
| Znajomi i czat | **O** |
| Waypointy | **B** |
| Emotki | **N** |
| Zapisz klip | **F8** |
| Mapa dungeonu na cały ekran | **M** |
| Mapa dungeonu: przybliż / oddal | **=** / **-** |
| Fullbright wł./wył. | brak |
| Trzymaj lewy / prawy przycisk (przełącz) | brak |
| Autoclicker (włącz/wyłącz) | brak |

## Udostępnianie ustawień

Kategoria **Udostępnij**:

- **Kopiuj kod** – kopiuje Twoje ustawienia do schowka. Kod zawiera moduły, ich miejsca, dodatki i zakładki czatu. Wklej go znajomemu na czacie albo na Discordzie.
- **Wklej kod** – wczytuje ustawienia z kodu w schowku.
- **Domyślne** – przywraca ustawienia domyślne.

To samo zrobisz w launcherze, w ustawieniach profilu (**Kopiuj kod HUD** / **Wklej kod HUD**).

## Menu SlashClient

- **Menu główne SlashClient** – przyciski na środku, Twoje serwery, Twój skin, który patrzy za kursorem, i przycisk **Kosmetyki**. Jednym kliknięciem wrócisz do zwykłego menu Minecrafta.
- **Menu pauzy SlashClient** – z przyciskami **Kosmetyki** i zmianą konta. Też można przełączyć na zwykłe.
- **Zmiana konta bez restartu** – w menu gry wybierz inne konto z launchera.

Oba menu włączysz albo wyłączysz w **Dodatkach**.

Na liście serwerów w grze serwery partnerskie mają własne tło i złotą ramkę z plakietką **Partner**. Część z nich jest przypięta na górze listy.

## Klipy

Włącz **Klipy (F8)** w Dodatkach. Wtedy **F8** zapisuje ostatnie 10–60 sekund gry (długość ustawisz) razem z HUD-em jako plik wideo. Nie trzeba instalować OBS-a. Klipy znajdziesz w launcherze: profil → **Światy i zrzuty** → **Klipy**.

## Funkcje ryzykowne na serwerach

**Autoclicker**, **auto tool** i **uzupełnianie ręki** są domyślnie wyłączone. Przed pierwszym włączeniem mod ostrzeże Cię, że na wielu serwerach (np. z anticheatem) mogą być uznane za cheat i skończyć się banem. Sprawdź zasady serwera – włączasz na własne ryzyko.

To samo dotyczy np. freelooka: jeśli serwer go zabrania, wyłącz go.

Dalej: [Mapa dungeonu (SkyUp.pl)](Mapa-dungeonu) · [Znajomi i czat](Znajomi-i-czat)
