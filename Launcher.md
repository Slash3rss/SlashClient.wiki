# Launcher

Launcher ma zakładki: **Graj**, **Serwery**, **Znajomi**, **Profile**, **Konta** i **Ustawienia**.

- [Ekran Graj](#ekran-graj)
- [Profile](#profile)
- [Wersje i mod loadery](#wersje-i-mod-loadery)
- [Mody, paczki zasobów, shadery i modpacki](#mody-paczki-zasobów-shadery-i-modpacki)
- [Pamięć RAM i wydajność](#pamięć-ram-i-wydajność)
- [Światy, zrzuty i klipy](#światy-zrzuty-i-klipy)
- [Konsola i historia logów](#konsola-i-historia-logów)
- [Statystyki](#statystyki)
- [Serwery](#serwery)
- [Konta Microsoft i offline](#konta-microsoft-i-offline)
- [Skiny](#skiny)
- [Import z innych launcherów](#import-z-innych-launcherów)
- [Ustawienia launchera](#ustawienia-launchera)

## Ekran Graj

Na dole wybierasz **profil** i **konto**, potem klikasz **GRAJ**. Postęp uruchamiania widać w karcie w rogu.

- Kafelek **Wróć do gry** przenosi Cię tam, gdzie grałeś ostatnio (serwer albo świat).
- Zakładka **Nowości** pokazuje wydania i snapshoty Minecrafta.
- Zakładka **Konsola** pokazuje log gry. Więcej w [Konsola i historia logów](#konsola-i-historia-logów).

**Kilka gier naraz:** możesz uruchomić kilka różnych profili jednocześnie. **ZATRZYMAJ** zatrzymuje tylko grę wybranego profilu. Ten sam profil działa tylko raz, bo dwie gry w jednym folderze psułyby sobie światy.

## Profile

Profil to osobna instalacja gry: własna wersja, mody, światy i ustawienia. Profile tworzysz w zakładce **Profile** przyciskiem **Nowy profil**.

W profilu są podzakładki: **Ustawienia**, **Mody i zasoby**, **Światy i zrzuty** i **Statystyki**.

W ustawieniach profilu ustawisz:

- **Nazwę** i **ikonę** (bloki z Minecrafta albo własny obrazek).
- **Konto** – ten profil zawsze gra wybranym kontem. Po wybraniu profilu na ekranie Graj konto przełącza się samo.
- **Wersję** gry i **mod loader** (zobacz niżej).
- **Mod SlashClient** – włącza albo wyłącza HUD w tym profilu. Są tu też przyciski **Kopiuj kod HUD** i **Wklej kod HUD** (przeniesiesz układ HUD-a między profilami).
- **Wspólne ustawienia gry z innymi profilami** – grafika, dźwięk, sterowanie i lista serwerów są wtedy takie same jak w innych profilach z tą opcją.
- **Pamięć RAM**, **szerokość i wysokość okna**.
- **Folder gry** – puste pole oznacza osobny folder profilu.
- **Wydajność (flagi JVM)**, **dodatkowe argumenty JVM** i **ścieżkę do Javy** (puste = automatycznie).

Na dole są przyciski: **Otwórz folder**, **Folder modów**, **Kopiuj profil**, **Eksportuj .mrpack** i **Usuń**.

Launcher liczy **czas gry** w każdym profilu.

## Wersje i mod loadery

- Możesz wybrać każdą wersję Minecrafta z oficjalnej listy Mojang. Zaznacz **Snapshoty** albo **Stare**, żeby zobaczyć też snapshoty i stare bety i alfy.
- Launcher sam pobiera właściwą wersję Javy.
- **Mod loadery:** Brak (vanilla), **Fabric**, **Quilt**, **NeoForge** i **Forge** (Forge od 1.13). Quilt nie wspiera wersji 26.x. Wersję loadera też możesz wybrać.

**Mod SlashClient** działa na Minecrafcie **1.20.1, 1.21.1, 1.21.4, 1.21.5, 1.21.6–1.21.8, 1.21.9–1.21.10, 1.21.11 i 26.1–26.3**, w profilach **vanilla** i **Fabric**. Na innych wersjach i loaderach gra uruchomi się bez HUD-a. Więcej w [Mod SlashClient](Mod-SlashClient).

Mod nie trafia do Twojego folderu `mods/`. Launcher dodaje go sam przy starcie gry. Profil vanilla dalej jest zwykłym vanilla i nie wczytuje niczego z `mods/`.

## Mody, paczki zasobów, shadery i modpacki

Podzakładka **Mody i zasoby** w profilu korzysta z **Modrinth**. Są tu karty **Mody**, **Paczki zasobów**, **Shadery** i **Modpacki**, każda z widokiem **Przeglądaj** i **Zainstalowane**.

- Mody instalują się razem z zależnościami.
- Przy instalacji możesz wybrać konkretną wersję. Zainstalowanemu modowi albo modpackowi wersję zmienisz przez **Zmień wersję…**
- **Tylko wersje zgodne z tym profilem** ukrywa mody, które nie pasują do wersji gry i loadera.
- **Sprawdź aktualizacje** i **Aktualizuj wszystko** aktualizują mody, paczki zasobów i shadery – także pliki dodane ręcznie. Wydania nie są „aktualizowane” do wersji beta i alfa.
- **Importuj .mrpack** instaluje modpack z pliku. Modpack z Modrinth dostaje swoją ikonę, a przy aktualizacji launcher usuwa pliki, których nowa wersja już nie ma.
- **Mody wydajności** – Sodium, Lithium, FerriteCore i inne, dobrane do loadera i wersji. Zaznacz i kliknij **Zainstaluj zaznaczone**. Wymagają mod loadera (np. Fabric).

Postęp instalacji widać w panelu w rogu. Po zakończeniu jest przycisk **Graj teraz**.

**Sprawdzanie modów przed startem:** zanim gra ruszy, launcher sprawdza mody. Ostrzeże o brakujących zależnościach (i zainstaluje je z Modrinth), złym loaderze, złej wersji gry, konfliktach i duplikatach. Gdy profil nie ma loadera, a w `mods/` są mody, launcher też o tym powie.

## Pamięć RAM i wydajność

- **Pamięć RAM** ustawisz w każdym profilu. Przycisk **Ustaw zalecane** dobiera ilość do Twojego komputera.
- Domyślną ilość RAM dla nowych profili (także importowanych i z modpacków) ustawisz w **Ustawieniach**.
- **Wydajność (flagi JVM)**:
  - **Zoptymalizowane G1 (zalecane)**,
  - **ZGC: najkrótsze przycięcia** (Java 21+, dużo RAM),
  - **Domyślne Minecrafta**.

### Benchmark FPS

Na karcie **Wydajność** w profilu (albo przy świecie) jest **Uruchom benchmark**. To około 30 sekund w Twoim świecie: kamera obraca się sama, a SlashClient mierzy każdą klatkę.

Wynik: średnie FPS, 1% i 0,1% low, przycięcia, obciążenie CPU i GPU, wykres czasów klatek i porównanie z poprzednim pomiarem. Pod wynikiem jest **Co poprawić** – porady i instalacja brakujących modów wydajności jednym kliknięciem.

Benchmark działa z modem SlashClient (profil Fabric albo vanilla w obsługiwanej wersji). Profil musi mieć świat.

## Światy, zrzuty i klipy

Podzakładka **Światy i zrzuty** ma karty:

- **Światy** – lista światów profilu, z benchmarkiem w danym świecie.
- **Kopie zapasowe** – kopie światów. Przywrócona kopia trafia obok oryginału i nigdy go nie nadpisuje.
- **Zrzuty ekranu**.
- **Klipy** – filmy nagrane w grze klawiszem **F8** (zobacz [Klipy](Mod-SlashClient#klipy)).

## Konsola i historia logów

Na ekranie **Graj**, w zakładce **Konsola**, widać log gry na żywo. Możesz go filtrować (**Wszystko**, **Ostrzeżenia**, **Błędy**), przeszukiwać, kopiować i **udostępnić** na stronie SlashClient.

- Każdy uruchomiony profil ma swój log.
- **Historia:** launcher zapisuje logi ostatnich 10 sesji każdego profilu. Wybierzesz sesję po dacie i godzinie. Sesje zakończone crashem są oznaczone.
- Po zamknięciu gry ekran wraca do **Nowości**. Po crashu konsola zostaje otwarta i pokazuje wyjaśnienie błędu, z przyciskami **Pokaż crash report**, **Kopiuj log** i **Zgłoś błąd**.

Więcej w [Zgłaszanie błędów i logi](Zgłaszanie-błędów-i-logi).

## Statystyki

Podzakładka **Statystyki** w profilu (albo przycisk **Statystyki** w zakładce Profile) pokazuje za ostatnie 7, 30, 90 dni albo za cały czas:

- czas gry według dni,
- najczęściej używane profile,
- serwery, na których grasz,
- pory grania,
- serię dni z grą.

## Serwery

Zakładka **Serwery** pokazuje serwery z [lista.slash3rss.dev](https://lista.slash3rss.dev) ze statusem na żywo: ping, liczba graczy i opis (MOTD). Możesz filtrować po trybie i sortować (najwięcej głosów, gracze online, nazwa).

**Dołącz** pyta, którym profilem chcesz zagrać. Profile pasujące do wersji serwera są oznaczone, a launcher zapamiętuje wybór.

## Konta Microsoft i offline

W zakładce **Konta** dodajesz i przełączasz konta.

- **Konto Microsoft** – kliknij **Zaloguj przez Microsoft**, otwórz stronę i wpisz kod (jest już w schowku). Launcher nie widzi Twojego hasła. Tokeny są zaszyfrowane w pęku kluczy systemu.
- **Konto offline** – tylko nick. Działa w trybie jednego gracza i na serwerach offline (np. SkyUp.pl).

Możesz mieć kilka kont i przypisać konto do profilu. Konto zmienisz też w grze, w menu pauzy, bez restartu.

Każde konto Microsoft podpina się samo do Twojego konta SlashClient (znajomi, kosmetyki). Więcej w [Znajomi i czat](Znajomi-i-czat).

## Skiny

Dla kont Microsoft, w zakładce **Konta**:

- **Podgląd 3D** skina z peleryną i kosmetykami. Możesz przełączyć animację (**Chodzenie**, **Elytra**) i pobrać skin jako PNG.
- **Zmień skin…** – wgraj plik PNG i wybierz model: **Steve (klasyczny)** albo **Alex (smukły)**. **Domyślny skin** przywraca skin Mojang.
- **Peleryny** – zakładki **SlashClient** i **Minecraft** (peleryny Minecraft, które masz na koncie).
- **Edytor skina** – ołówek, gumka, wiadro, pipeta, cofanie, warstwy, model Steve/Alex i podgląd 3D. Zapiszesz skin na koncie albo w bibliotece.
- **Biblioteka skinów** – **Zapisz obecny** wygląd albo **Dodaj z pliku…**, potem jednym kliknięciem **Ustaw na koncie**. Każdy zapis pamięta skin, model rąk i pelerynę.

Kosmetyki SlashClient też zmienisz tutaj – zobacz [Kosmetyki i rangi](Kosmetyki-i-rangi).

## Import z innych launcherów

W zakładce **Profile** kliknij **Importuj z innego launchera**. Obsługiwane są **Prism Launcher**, **MultiMC**, **CurseForge**, **Modrinth App** i **oficjalny launcher**. Jeśli launcher jest w nietypowym miejscu, wybierz **Inny folder…**

Zaznacz instancje i kliknij **Importuj zaznaczone**. Pliki są kopiowane – oryginały zostają bez zmian.

## Ustawienia launchera

- **Język** – polski albo angielski, zmiana bez restartu.
- **Pamięć RAM dla nowych profili**.
- **Chowaj launcher podczas gry**.
- **Pokazuj na Discordzie, w co grasz** – status „Gra w SlashClient” z wersją, loaderem i czasem gry.
- **Folder danych** i **wersja launchera**, przycisk **Sprawdź aktualizacje**.

Dalej: [Mod SlashClient (HUD)](Mod-SlashClient)
