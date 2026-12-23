# Launcher

Launcher ma zakładki: **Graj**, **Profile**, **Mody**, **Serwery**, **Znajomi**, **Konta**, **Osiągnięcia**, **Wiki** i **Ustawienia**. W prawym górnym rogu, na każdej zakładce, są Twoje Iskry z przyciskiem [**Sklep**](Osiągnięcia-i-Iskry#iskry-i-sklep) i przycisk z paletą – [motywy](#motywy-i-wygląd-sezonowy).

- [Ekran Graj](#ekran-graj)
- [Profile](#profile)
- [Wersje i mod loadery](#wersje-i-mod-loadery)
- [Mody, paczki zasobów, shadery i modpacki](#mody-paczki-zasobów-shadery-i-modpacki)
- [Zainstalowane mody](#zainstalowane-mody)
- [Migawki, configi i przenoszenie profilu](#migawki-configi-i-przenoszenie-profilu)
- [Udostępnianie i synchronizacja profilu](#udostępnianie-i-synchronizacja-profilu)
- [Pamięć RAM, Java i wydajność](#pamięć-ram-java-i-wydajność)
- [Światy, zrzuty i klipy](#światy-zrzuty-i-klipy)
- [Konsola i historia logów](#konsola-i-historia-logów)
- [Statystyki i podsumowanie sesji](#statystyki-i-podsumowanie-sesji)
- [Serwery](#serwery)
- [Konta Microsoft i offline](#konta-microsoft-i-offline)
- [Skiny](#skiny)
- [Import z innych launcherów](#import-z-innych-launcherów)
- [Motywy i wygląd sezonowy](#motywy-i-wygląd-sezonowy)
- [Discord, menu Start i skróty](#discord-menu-start-i-skróty)
- [Wiki](#wiki)
- [Ustawienia launchera](#ustawienia-launchera)

## Ekran Graj

![Ekran Graj](images/launcher-graj.webp)

Na dole wybierasz **profil** i **konto**, potem klikasz **GRAJ**. Postęp uruchamiania widać w karcie w rogu.

- Kafelek **Wróć do gry** przenosi Cię tam, gdzie grałeś ostatnio (serwer – z jego ikonką – albo świat).
- **Nowości z Minecrafta** – wydania i snapshoty Minecrafta od Mojang.
- **Nowości w launcherze** – wydania SlashClient z opisem zmian (zobacz [Co nowego i historia zmian](Instalacja-i-pierwsze-uruchomienie#co-nowego-i-historia-zmian)).
- **Konsola** – log gry. Więcej w [Konsola i historia logów](#konsola-i-historia-logów).

Launcher pamięta ostatnio wybraną zakładkę nowości. Gdy nie uda się ich pobrać, jest przycisk **Spróbuj ponownie**.

**Kilka gier naraz:** możesz uruchomić kilka różnych profili jednocześnie, także w tej samej wersji gry. **ZATRZYMAJ** zatrzymuje tylko grę wybranego profilu. Ten sam profil działa tylko raz, bo dwie gry w jednym folderze psułyby sobie światy.

Zamknięcie launchera nie wyłącza włączonej gry. Tytuł okna gry zaczyna się od nazwy profilu, więc kilka gier łatwo odróżnisz na pasku zadań.

Gdy wszystko jest już zainstalowane, gra uruchomi się także **bez internetu**.

## Profile

Profil to osobna instalacja gry: własna wersja, mody, światy i ustawienia. Wszystkie są w zakładce **Profile**.

![Ustawienia profilu](images/launcher-profile.webp)

### Nowy profil

Przycisk **Nowy profil** otwiera kreator:

1. **Gra** – wersja Minecrafta (**Wszystkie wersje** pokazuje też starsze i snapshoty) i rodzaj gry: **Fabric + SlashClient HUD** (zalecane), **Czysta gra (vanilla)** albo **Inny loader modów**.
2. **Wydajność** – pamięć RAM, mody poprawiające wydajność i tryb dla słabszych komputerów.
3. **Nazwa**.

**Pusty profil** pomija kreator i tworzy profil z domyślnymi ustawieniami.

![Kreator nowego profilu](images/launcher-nowy-profil.webp)

### Ustawienia profilu

W profilu są podzakładki: **Ustawienia**, **Mody i zasoby**, **Światy i zrzuty** i **Configi**. Lista profili zostaje na ekranie, gdy przewijasz ustawienia profilu.

W ustawieniach profilu ustawisz:

- **Nazwę** i **ikonę** – bloki z Minecrafta, własny obrazek albo logo modpacka. Każda użyta ikona trafia do **Twoje ikony**, więc wybierzesz ją też w innych profilach.
- **Konto** – ten profil zawsze gra wybranym kontem. Po wybraniu profilu na ekranie Graj konto przełącza się samo.
- **Wersję** gry i **mod loader** (zobacz niżej).
- **Mod SlashClient** – włącza albo wyłącza mod w tym profilu. Są tu też przyciski **Kopiuj kod HUD** i **Wklej kod HUD** (przeniesiesz układ HUD-a między profilami).
- **Wspólne ustawienia gry z innymi profilami** – grafika, dźwięk, sterowanie i lista serwerów są wtedy takie same jak w innych profilach z tą opcją. Klawisze modów się nie gubią, gdy zagrasz na profilu bez tych modów. Przy kilku kontach Minecraft zaznaczysz konta, które mają mieć **własny zestaw** ustawień.
- **Wspólny folder paczek zasobów** – te same paczki we wszystkich profilach z tą opcją. Które są włączone, wybierasz w każdym profilu osobno. Po wyłączeniu wracają własne paczki profilu.
- **Pamięć RAM**, **szerokość i wysokość okna**.
- **Folder gry** – puste pole oznacza osobny folder profilu.
- **Wydajność (flagi JVM)**, **dodatkowe argumenty JVM** i **Javę** (zobacz [Pamięć RAM, Java i wydajność](#pamięć-ram-java-i-wydajność)).
- **Tryb dla słabszych komputerów** – zobacz [Słabszy komputer i Raspberry Pi](Słabszy-komputer-i-Raspberry-Pi).
- **Konflikty klawiszy** – karta pokazuje akcje gry i modów na tym samym klawiszu i naprawia je jednym kliknięciem.

Po zmianie ustawień u dołu okna pojawia się pasek **Masz niezapisane zmiany** z przyciskami **Cofnij** i **Zapisz**.

Na dole formularza są przyciski: **Otwórz folder**, **Folder modów**, **Kopiuj profil**, **Eksportuj profil**, **Udostępnij kodem** i **Usuń**.

**Usuwanie profilu** może też przenieść folder gry do kosza (widać jego rozmiar). Dotyczy tylko folderów launchera – foldery zaimportowane z innych launcherów zostają na dysku.

**Prawy przycisk myszy** na profilu na liście otwiera szybkie menu: graj, wróć na ostatni serwer, zmień nazwę, przenieś wyżej lub niżej, mody, światy, foldery, migawka, kopia, eksport, udostępnianie i usuwanie.

Launcher liczy **czas gry** w każdym profilu.

## Wersje i mod loadery

- Możesz wybrać każdą wersję Minecrafta z oficjalnej listy Mojang. Zaznacz **Snapshoty** albo **Stare**, żeby zobaczyć też snapshoty i stare bety i alfy.
- Launcher sam pobiera właściwą wersję Javy.
- **Mod loadery:** Brak (vanilla), **Fabric**, **Quilt**, **NeoForge** i **Forge** (Forge od 1.13). Quilt nie wspiera wersji 26.x. Wersję loadera też możesz wybrać.

**Mod SlashClient** działa na Minecrafcie **1.20.1, 1.20.3–1.20.6, 1.21, 1.21.1, 1.21.4–1.21.11 i 26.1–26.4.1**, w profilach **vanilla** i **Fabric**. Na innych wersjach i loaderach gra uruchomi się bez niego. Więcej w [Mod SlashClient](Mod-SlashClient).

Mod nie trafia do Twojego folderu `mods/`. Launcher dodaje go sam przy starcie gry. Profil vanilla dalej jest zwykłym vanilla i nie wczytuje niczego z `mods/`.

## Mody, paczki zasobów, shadery i modpacki

![Zakładka Mody](images/launcher-odkrywaj.webp)

Zakładka **Mody** w menu (i podzakładka **Mody i zasoby** w profilu) ma karty **Mody**, **Paczki zasobów**, **Shadery**, **Modpacki** i **Datapacki**, każda z widokiem **Przeglądaj** i **Zainstalowane**. Profil, do którego instalujesz, wybierasz obok tytułu. Modpack od razu tworzy nowy profil.

- **Modrinth** albo **CurseForge** – przełącznik nad wyszukiwarką.
- Kliknij ikonę albo nazwę, żeby zobaczyć **szczegóły**: opis, autora, pobrania i galerię zrzutów ekranu (z podglądem na cały ekran).
- Mody instalują się razem z zależnościami. Zależności, które profil już ma, nie pobierają się drugi raz.
- Przy instalacji możesz wybrać konkretną wersję. Zainstalowanemu modowi albo modpackowi wersję zmienisz przez **Zmień wersję…**
- **Tylko wersje zgodne z tym profilem** ukrywa mody, które nie pasują do wersji gry i loadera.
- **Paczki zasobów** mają podgląd: przed instalacją zobaczysz tekstury bloków i przedmiotów obok tych z vanilli.
- **Datapacki** instalują się do wybranego świata. Lista datapacków każdego świata jest przy nim.
- **Importuj modpack** instaluje modpack z pliku (`.mrpack` albo `.zip` z CurseForge). Modpack dostaje swoją ikonę, także animowane logo z CurseForge.
- **Shadery** wymagają moda Iris – launcher o tym przypomina.
- **Popularne wśród znajomych** – przy modach widać, ilu Twoich znajomych ich używa (zobacz [Znajomi i czat](Znajomi-i-czat#popularne-wśród-znajomych)).
- **Mody wydajności** – Sodium, Lithium, FerriteCore i inne, dobrane do loadera i wersji. Zaznacz i kliknij **Zainstaluj zaznaczone**. Wymagają mod loadera (np. Fabric).

Postęp instalacji widać w panelu w rogu. Po zakończeniu jest przycisk **Graj teraz**.

### Pliki do pobrania ręcznie z CurseForge

Niektórzy autorzy nie pozwalają pobierać swoich plików poza CurseForge. Wtedy launcher pokazuje okno **Zablokowane mody** z linkami do pobrania (prosto do pliku) i sumą SHA-1.

- Launcher obserwuje foldery (domyślnie **Pobrane**, więcej dodasz w **Obserwowanych folderach**). Pobrane pliki wykrywa sam i kopiuje do profilu.
- Pliki możesz też przeciągnąć na okno.
- Po instalacji takiego modpacka zamiast **Graj teraz** jest **Pobierz brakujące**. Gdy wrzucisz wszystkie pliki, powiadomienie ma przycisk **Graj teraz**.

### Sprawdzanie modów przed startem

Zanim gra ruszy, launcher sprawdza mody. Ostrzeże o brakujących zależnościach, złym loaderze, złej wersji gry, konfliktach i duplikatach. Gdy profil nie ma loadera, a w `mods/` są mody, launcher też o tym powie.

- Przy brakujących zależnościach kliknij **Zainstaluj brakujące i uruchom** (z Modrinth, a gdy ich tam nie ma – z CurseForge).
- Po crashu z brakującym modem jest przycisk **Zainstaluj brakujące**.

## Zainstalowane mody

W widoku **Zainstalowane**:

- **Wyszukiwarka** filtruje po nazwie, pliku i wersji (bez znaczenia wielkość liter i polskie znaki – „zrodla” znajdzie „Źródła”).
- **Zaznaczanie wielu naraz** – pola wyboru, Shift+klik, Ctrl+A, a potem wspólne włączanie, wyłączanie, aktualizacja i usuwanie.
- **Sprawdź aktualizacje** i **Aktualizuj wszystko** aktualizują mody, paczki zasobów i shadery – także pliki dodane ręcznie. Wydania nie są „aktualizowane” do wersji beta i alfa.
- **Zależności** – czego mod wymaga i komu jest potrzebny. Przed wyłączeniem moda, którego potrzebują inne, launcher ostrzega.
- **Sprzątanie bibliotek** – po usunięciu moda launcher proponuje usunąć niepotrzebne już biblioteki. Usunięte pliki przywrócisz przyciskiem **Cofnij**, a potem trafiają do kosza.
- Aktualizacja usuwa starą wersję moda dopiero wtedy, gdy nowa się pobierze. Wyłączone mody zostają wyłączone.
- Przy aktualizacji modpacka launcher usuwa pliki, których nowa wersja już nie ma. Twoje światy, ustawienia gry i lista serwerów zostają.

## Migawki, configi i przenoszenie profilu

- **Migawki profilu** – przed aktualizacją modpacka launcher sam zapisuje mody i configi (także foldery `kubejs`, `scripts` i `defaultconfigs`), a **Przywróć** cofa je jednym kliknięciem. Migawkę zrobisz też ręcznie (**Zrób migawkę**). Ostatnie 5 zostaje.
- **Configi** – podzakładka z plikami z `config/`: podświetlanie składni, sprawdzanie błędów (JSON, JSON5, TOML) i **Przywróć domyślne** (plik trafia do kosza, a mod tworzy go od nowa).
- **Przenieś na inną wersję Minecrafta** – wybierz wersję i kliknij **Sprawdź mody**. Launcher sprawdza na Modrinth i CurseForge, które mody mają wersję na docelową wersję gry, robi migawkę i kopie zapasowe światów, a potem przenosi profil (**Przenieś profil**). Mody, które nie są jeszcze gotowe, czekają wyłączone na liście – **Sprawdź ponownie** sprawdzi je później.

## Udostępnianie i synchronizacja profilu

- **Eksportuj profil** – plik `.mrpack` z wyborem, co zabrać (mody, ustawienia, światy…). Importowany profil dostaje unikalną nazwę.
- **Udostępnij kodem** – daje kod w stylu `ABCD-EFGH`. Znajomy wpisuje go w **Importuj profil** i dostaje ten sam modpack z configami. Launcher sprawdza przedtem pliki i argumenty Javy: te, w których mogą być hasła albo tokeny, są oznaczone i domyślnie odznaczone. Cudzych argumentów Javy udostępniony profil nie przenosi. Kod działa 30 dni.
- **Profil na koncie** – włącz **Synchronizuj z kontem**, a mody, ustawienia, configi i układ HUD zapiszą się na Twoim koncie SlashClient. Na drugim komputerze pobierzesz profil w **Importuj profil**. Światy nie są wysyłane, a profil widzisz tylko Ty. Gdy obie kopie się zmieniły, kliknij **Wybierz wersję** i zdecyduj, którą zostawić (przed pobraniem robi się migawka).

## Pamięć RAM, Java i wydajność

- **Pamięć RAM** ustawisz w każdym profilu. Przycisk **Ustaw zalecane** dobiera ilość do Twojego komputera.
- **Modpacki dostają zalecaną pamięć** – według liczby modów, a z CurseForge też tyle, ile zalecają autorzy paczki. Jeśli ustawiłeś więcej, zostaje Twoja ilość.
- Pamięć dla nowych profili ustawisz w **Ustawieniach**. **Ustawiaj zalecaną ilość** daje nowym profilom i modpackom zalecaną pamięć.
- **Java** – **Mojang (domyślna)**, **Eclipse Temurin**, **GraalVM Community** albo **Azul Zulu**. Launcher sam ją pobierze. Możesz też podać **własną ścieżkę do Javy**. **Porównaj w benchmarku** pokaże różnicę FPS.
- **Wydajność (flagi JVM)**:
  - **Zoptymalizowane G1 (zalecane)**,
  - **ZGC: najkrótsze przycięcia** (Java 21+, dużo RAM),
  - **Domyślne Minecrafta**.

### Benchmark FPS

Na karcie **Wydajność** w profilu jest **Uruchom benchmark**. Wybierasz, gdzie mierzyć:

- **Scena testowa SlashClient** – osobny świat, który za każdym razem wygląda tak samo, i przelot kamery przez 7 scen: las, panorama, wioska, woda, stworzenia, cząsteczki i noc (około półtorej minuty). Teren wczytuje się przed pomiarem.
- **Twój świat** – kamera obraca się w miejscu.

Obok wybierzesz tryb: **W oknie**, **Pełny ekran** albo **Okno pełnoekranowe**. Ustawienia gry zostają bez zmian.

Wynik: średnie FPS, 1% i 0,1% low, przycięcia, obciążenie CPU i GPU, wykres czasów klatek, wynik każdej sceny osobno i porównanie z poprzednim pomiarem – w grze i w launcherze. Pod wynikiem jest **Co poprawić** – porady i instalacja brakujących modów wydajności jednym kliknięciem.

**Udostępnij** przy wyniku kopiuje link do strony z wynikiem, scenami i nazwami podzespołów (procesor, karta graficzna, RAM, system, Java). Konto nie jest potrzebne.

Benchmark działa z modem SlashClient (profil Fabric albo vanilla w obsługiwanej wersji).

## Światy, zrzuty i klipy

Podzakładka **Światy i zrzuty** ma karty:

- **Światy** – lista światów profilu, z benchmarkiem w danym świecie i datapackami. **Eksport świata** do `.zip` wyślesz znajomemu jednym plikiem, a **Importuj świat** sam znajdzie świat w paczce i nada mu wolną nazwę.
- **Kopie zapasowe** – kopie światów. Przywrócona kopia trafia obok oryginału i nigdy go nie nadpisuje.
- **Zrzuty ekranu**.
- **Klipy** – filmy nagrane w grze klawiszem **F8** (zobacz [Klipy](Mod-SlashClient#klipy-i-natychmiastowa-powtórka)). **Nożyczki** przy klipie przycinają go (początek i koniec). Klipy WebM przeciągniesz z listy prosto do Discorda, a starsze klipy AVI zamienisz na WebM jednym przyciskiem.

**Udostępnij linkiem** przy zrzucie albo klipie daje link na stronie SlashClient, z podglądem na Discordzie. Swoje linki znajdziesz w oknie **Moje linki**. Wygasają po 30 dniach.

## Konsola i historia logów

Na ekranie **Graj**, w zakładce **Konsola**, widać log gry na żywo. **Otwórz w osobnym oknie** przenosi konsolę do własnego okna; w **Ustawienia → Ogólne** możesz włączyć, żeby otwierało się samo przy starcie gry.

![Konsola](images/launcher-konsola.webp)

Log możesz filtrować (**Wszystko**, **Ostrzeżenia**, **Błędy**), przeszukiwać, kopiować i **udostępnić** na stronie SlashClient.

- Każdy uruchomiony profil ma swój log.
- **Historia:** launcher zapisuje logi ostatnich 10 sesji każdego profilu. Wybierzesz sesję po dacie i godzinie. Sesje zakończone crashem są oznaczone.
- Po zamknięciu gry ekran wraca do ostatnio wybranej zakładki nowości. Po crashu konsola zostaje otwarta i pokazuje wyjaśnienie błędu, z przyciskami **Pokaż crash report**, **Kopiuj log** i **Zgłoś błąd**.

Więcej w [Zgłaszanie błędów i logi](Zgłaszanie-błędów-i-logi).

## Statystyki i podsumowanie sesji

Przycisk **Statystyki** w zakładce Profile pokazuje za ostatnie 7, 30, 90 dni albo za cały czas:

- czas gry według dni,
- najczęściej używane profile,
- serwery, na których grasz,
- pory grania,
- serię dni z grą,
- ostatnie sesje – **Wszystkie sesje** otwiera do 300 ostatnich podsumowań, po miesiącach, z filtrem profilu i serwera, sumami i usuwaniem pojedynczych.

![Statystyki](images/launcher-statystyki.webp)

**Podsumowanie sesji** pojawia się po zamknięciu gry: czas, gdzie grałeś, zabójstwa, śmierci, bloki, przebyty dystans, FPS, screeny i zdobyte Iskry. Wyłączysz je w **Ustawieniach** (**Pokazuj podsumowanie sesji po zamknięciu gry**).

## Serwery

Zakładka **Serwery** pokazuje serwery z [lista.slash3rss.dev](https://lista.slash3rss.dev) ze statusem na żywo: ping, liczba graczy i opis (MOTD). Możesz filtrować po trybie i sortować (najwięcej głosów, gracze online, nazwa).

- Kliknij kartę serwera, żeby otworzyć jego **stronę**: baner, IP, opis, tryby i wersje, gracze teraz i wykres z 24 h / 7 dni / 30 dni, głosy, opinie, strona i Discord oraz **Graj**.
- **Głosowanie jednym kliknięciem** – bez captchy, głos idzie z Twoim nickiem Minecraft potwierdzonym przez Mojang (jeden głos dziennie na serwer).
- Przy serwerach widać, ilu Twoich znajomych na nich gra (**Popularne wśród znajomych**).
- Gdy Twój komputer nie dostaje odpowiedzi od serwera (zapora, antywirus, sieć), a lista widzi go jako działający, zamiast „Offline” jest liczba graczy i „bez pingu”. Po najechaniu widać powód.

**Dołącz** pyta, którym profilem chcesz zagrać. Profile pasujące do wersji serwera są oznaczone, a launcher zapamiętuje wybór.

## Konta Microsoft i offline

W zakładce **Konta** dodajesz i przełączasz konta.

- **Konto Microsoft** – kliknij **Zaloguj przez Microsoft**, otwórz stronę i wpisz kod (jest już w schowku). Launcher nie widzi Twojego hasła. Tokeny są zaszyfrowane w pęku kluczy systemu.
- **Konto offline** – tylko nick. Działa w trybie jednego gracza i na serwerach offline.

Możesz mieć kilka kont i przypisać konto do profilu. Konto zmienisz też w grze, bez restartu – launcher zapyta wtedy w swoim oknie, czy na pewno. Gra sama odnawia sesję, więc nie traci logowania po wielu godzinach.

Każde konto Microsoft podpina się samo do Twojego konta SlashClient (znajomi, kosmetyki). Więcej w [Znajomi i czat](Znajomi-i-czat).

## Skiny

W zakładce **Konta**:

- **Podgląd 3D** skina z peleryną i kosmetykami. Możesz przełączyć animację (**Chodzenie**, **Elytra**) i pobrać skin jako PNG.
- **Zmień skin…** – wgraj plik PNG i wybierz model: **Steve (klasyczny)** albo **Alex (smukły)**. **Domyślny skin** przywraca skin Mojang (konto Microsoft).
- **Przeciągnij plik PNG** z pulpitu na postać, żeby od razu go przymierzyć.
- **Peleryny** – zakładki **SlashClient** i **Minecraft** (peleryny Minecraft, które masz na koncie).
- **Edytor skina** – ołówek, gumka, wiadro, pipeta, cofanie, warstwy, model Steve/Alex i podgląd 3D. Zapiszesz skin na koncie albo w bibliotece.
- **Biblioteka skinów** – **Zapisz obecny** wygląd albo **Dodaj z pliku…**, potem jednym kliknięciem **Ustaw na koncie**. Każdy zapis pamięta skin, model rąk i pelerynę, a każdy ustawiony skin trafia do biblioteki sam.

![Edytor skina](images/launcher-edytor-skina.webp)

### Skin na koncie offline

Konto offline też może mieć skin. W zakładce **Konta**, w ramce **Skin dla graczy SlashClient**, kliknij **Wybierz plik PNG** albo **Z biblioteki skinów**, wybierz model rąk i kliknij **Zapisz skin**.

- Widzą go gracze z SlashClient na tym samym serwerze, razem z Twoimi kosmetykami.
- Musisz być zalogowany do konta SlashClient.
- Skin działa tylko na serwerze, na którym grasz z tego launchera, więc nikt nie podszyje się pod Ciebie gdzie indziej.
- Skiny graczy offline możesz wyłączyć w ustawieniach moda.

Kosmetyki SlashClient też zmienisz tutaj – zobacz [Kosmetyki i rangi](Kosmetyki-i-rangi).

## Import z innych launcherów

W zakładce **Profile** kliknij **Importuj z innego launchera**. Obsługiwane są **Prism Launcher**, **MultiMC**, **CurseForge**, **Modrinth App**, **Dawn**, **Feather Client** i **oficjalny launcher**. Jeśli launcher jest w nietypowym miejscu, wybierz **Inny folder…**

Zaznacz instancje i kliknij **Importuj zaznaczone**. Pliki są kopiowane – oryginały zostają bez zmian.

- Z **Dawn** przenosi się każdy profil (wersja, Fabric, mody, światy, ustawienia).
- Z **Feathera** – profil dla każdej wersji (światy i ustawienia ze wspólnego `.minecraft` oraz Twoje mody).
- Mody klienta Dawn i Feather zostają w ich launcherze, bo tylko tam działają.

## Wiki

Zakładka **Wiki** ma przełącznik:

- **minecraft.wiki** – przepisy, moby i bloki bez otwierania przeglądarki (wyszukiwanie po angielskich nazwach).
- **SkyUp.pl** – wiki serwera SkyUp.pl: spis artykułów w kategoriach, tabele, obrazki i wyszukiwanie w treści.
- **SlashClient** – opis funkcji launchera, moda, kosmetyków i konta, po polsku i angielsku. To samo jest na stronie: <https://slashclient.pl/wiki>.

Minecraft Wiki i wiki SkyUp przeczytasz też [w grze](Mod-SlashClient#wiki-w-grze).

## Motywy i wygląd sezonowy

Przycisk z paletą w prawym górnym rogu (albo **Ustawienia → Wygląd → Motyw**) otwiera wybór motywu:

- **9 motywów:** Niebieski, Fiolet, Szmaragd, Morski, Czerwień, Złoto, Róż, Czarny (czysta czerń, dobra na ekrany OLED) i **Jasny**.
- **Własny kolor** – wybierz dowolny kolor, a launcher dobierze do niego resztę.
- **Motywy świąteczne** – Halloween, 11 listopada, święta i Nowy Rok włączysz ręcznie w dowolny dzień.

![Wybór motywu](images/launcher-motyw.webp)

**Wygląd sezonowy** włącza się sam w launcherze i w grze:

| Kiedy | Wygląd |
|---|---|
| 25 października – 2 listopada | Halloween |
| 8–12 listopada | biało-czerwony na Święto Niepodległości |
| 6–26 grudnia | świąteczny, ze śniegiem i choinką |
| 30 grudnia – 2 stycznia | sylwestrowy, z fajerwerkami |

Wyłączysz go w **Ustawienia → Wygląd** (**Wygląd sezonowy**) – wtedy także w grze – albo w samej grze, w ustawieniach menu głównego.

## Discord, menu Start i skróty

- **Status na Discordzie** – w co grasz, z wersją, loaderem, czasem i ikoną serwera. Na serwerach partnerskich widać też np. dungeon albo pracę. Przy dwóch grach status pokazuje tę, w której właśnie grasz.
- **„Dołącz do gry”** pod statusem – znajomi z SlashClient od razu dołączą na Twój serwer. Pozostali zobaczą stronę z pobraniem launchera i adresem serwera. Wyłączysz to w Ustawieniach.
- **Menu Start i pasek zadań (Windows)** – ostatnio grane profile i serwery. Kliknij ikonę launchera prawym przyciskiem i graj.
- **Licznik na ikonie** – liczba nieprzeczytanych wiadomości i zaproszeń na pasku zadań (na Macu w Docku).

## Ustawienia launchera

Ustawienia są podzielone na sekcje. Pasek u góry przewija do wybranej.

![Ustawienia launchera](images/launcher-ustawienia.webp)

**Ogólne**
- **Język** – polski albo angielski, zmiana bez restartu.
- **Okno launchera przy uruchomieniu** – gotowe rozmiary, **Zapamiętaj ostatni rozmiar i miejsce**, **Zmaksymalizowane** albo **Pełny ekran**.
- **Chowaj launcher podczas gry**.
- **Pokazuj podsumowanie sesji po zamknięciu gry**.
- **Otwieraj okno konsoli przy starcie gry**.
- **Uruchom kreator ponownie** i ścieżka **folderu danych**.

**Wygląd**
- **Motyw** i **Wygląd sezonowy** (zobacz [wyżej](#motywy-i-wygląd-sezonowy)).
- **Ogranicz animacje (dla słabszych komputerów)** – bez płynnych przejść, nieruchome tło i postacie.

**Gra i Java**
- **Pamięć RAM dla nowych profili** i **Ustawiaj zalecaną ilość**.
- **Java dla profili**.
- **Limit prędkości pobierania** (domyślnie bez limitu) – żeby instalacja modpacka nie zajmowała całego łącza.
- **Uruchamiaj grę na dedykowanej karcie graficznej** – na laptopach gra startuje na karcie NVIDIA/AMD zamiast zintegrowanej (Windows i Linux).
- **Zamieniaj nowe klipy na WebM** i **Rozmiar klipów WebM** – do 10 MB dla Discorda albo wysoka jakość.

**Powiadomienia i Discord**
- **Powiadomienia systemowe, gdy launcher jest w tle** i osobno **Dźwięk powiadomień systemowych**.
- **Liczba nieprzeczytanych na ikonie launchera**.
- **Pokazuj na Discordzie, w co grasz** i **Przycisk „Dołącz do gry” na Discordzie**.

**Wersja launchera**
- **Sprawdź aktualizacje**, **Kanał aktualizacji**, **Historia zmian** i **Wróć do poprzedniej wersji** (zobacz [Aktualizacje launchera](Instalacja-i-pierwsze-uruchomienie#aktualizacje-launchera)).

**Miejsce na dysku**
- **Sprzątanie miejsca** – ile zajmują assety, biblioteki, Javy, wersje, logi i kopie. Usuwa tylko to, czego na pewno nic nie używa (do kosza, po potwierdzeniu).

**O programie**
- **Wesprzyj projekt** – historia płatności (zobacz [Kosmetyki i rangi](Kosmetyki-i-rangi#wsparcie-projektu)).
- **Informacje prawne** – regulamin i polityka prywatności.

Dalej: [Mod SlashClient (HUD)](Mod-SlashClient)
