# FAQ i rozwiązywanie problemów

## Częste pytania

### Ile kosztuje SlashClient?
Nic. Launcher, mod, znajomi i większość kosmetyków są darmowe. Część kosmetyków kupisz za Iskry, które zdobywasz graniem (zobacz [Osiągnięcia i Iskry](Osiągnięcia-i-Iskry)). Projekt możesz dobrowolnie wesprzeć – zobacz [Wsparcie projektu](Kosmetyki-i-rangi#wsparcie-projektu).

### Czy dostanę bana za SlashClient?
HUD pokazuje tylko to, co gra i tak wie, i nie daje przewagi jak cheaty. Serwery mają jednak własne zasady. Jeśli serwer zabrania np. freelooka, wyłącz go w ustawieniach moda (**Prawy Shift**). **Autoclicker**, **auto tool** i **uzupełnianie ręki** są domyślnie wyłączone – na wielu serwerach są zakazane. Sortowanie skrzyń jest domyślnie wyłączone na hypixel.net, a listę takich serwerów zmienisz w ustawieniach sortowania.

### Na jakich wersjach działa mod SlashClient?
Minecraft 1.20.1, 1.21.1, 1.21.4, 1.21.5, 1.21.6–1.21.8, 1.21.9–1.21.10, 1.21.11 i 26.1–26.3, w profilu vanilla albo Fabric. Inne wersje launcher też uruchomi, ale bez moda. Dodatki do SkyUp.pl (także mapa dungeonu) działają na 26.3.

### Czy działa z Sodium i innymi modami?
Tak. Mod SlashClient działa razem z modami wydajności. Możesz je zainstalować jednym kliknięciem – zobacz [Mody wydajności](Launcher#odkrywaj-mody-paczki-zasobów-shadery-i-modpacki).

### Czy moje konto jest bezpieczne?
Do Microsoftu logujesz się na jego stronie – launcher nie widzi hasła. Konto SlashClient potwierdza Mojang, więc Twój token Minecrafta nie trafia na serwer SlashClient. Wiadomości do znajomych są szyfrowane i serwer nie może ich przeczytać (oprócz czatów społeczności, które widzą moderatorzy).

### Kto widzi moją pelerynę?
Gracze z SlashClient, na każdym serwerze. Pozostali widzą Twój zwykły wygląd.

### Czy mogę grać na koncie offline?
Tak, w trybie jednego gracza i na serwerach offline (np. SkyUp.pl). Kosmetyki działają tylko dla kont potwierdzonych przez Mojang.

### Czy launcher zmienia mój folder `mods/`?
Nie. Mod SlashClient jest dodawany przy starcie gry, a Twój folder `mods/` zostaje nietknięty.

### Jak przenieść ustawienia HUD-a do innego profilu albo do znajomego?
Użyj kodu: w grze **Prawy Shift → Udostępnij → Kopiuj kod**, albo w launcherze w ustawieniach profilu **Kopiuj kod HUD**. Zobacz [Udostępnianie ustawień](Mod-SlashClient#udostępnianie-ustawień-i-układy-dla-serwerów). Cały profil z modami przekażesz przyciskiem **Udostępnij kodem** – zobacz [Udostępnianie i synchronizacja profilu](Launcher#udostępnianie-i-synchronizacja-profilu).

### Jak mieć ten sam profil na dwóch komputerach?
Włącz **Synchronizuj z kontem** w ustawieniach profilu, a na drugim komputerze pobierz go w **Importuj profil**. Zobacz [Udostępnianie i synchronizacja profilu](Launcher#udostępnianie-i-synchronizacja-profilu).

### Jak zaktualizować launcher?
Robi to sam. Na Windowsie launcher podmienia pliki i uruchamia się ponownie, na Linuksie nowa wersja instaluje się przy ponownym uruchomieniu, a na Macu kliknij **Uruchom ponownie** na pasku. Zobacz [Aktualizacje launchera](Instalacja-i-pierwsze-uruchomienie#aktualizacje-launchera).

### Czy zamknięcie launchera wyłączy grę?
Nie. Włączona gra działa dalej, także gdy launcher zamyka się przy aktualizacji. Znajomi i czat w grze potrzebują jednak włączonego launchera.

### Czy jest SlashClient na telefon?
Gry na telefonie nie uruchomisz, ale jest aplikacja ze znajomymi, czatem, klanem, społecznościami i osiągnięciami – zobacz [Aplikacja na telefon](Znajomi-i-czat#aplikacja-na-telefon).

## Problemy

### macOS mówi, że nie może sprawdzić aplikacji
SlashClient nie jest jeszcze podpisany przez Apple. Kliknij aplikację prawym przyciskiem, wybierz **Otwórz** i potwierdź. Wystarczy raz.

### Na Macu aktualizacje się nie instalują
- Widzisz **Przenieś do Aplikacji** albo **Pobierz**? Uruchamiasz SlashClient z obrazu dysku albo z folderu bez prawa zapisu. Przenieś aplikację do folderu **Aplikacje** i uruchamiaj ją stamtąd.
- Pobieranie stoi albo pojawia się błąd? Kliknij **Spróbuj ponownie**. Jeśli to nie pomaga, pobierz najnowszą wersję ze strony – kolejne aktualizacje pójdą już same.

### Po aktualizacji coś przestało działać
W **Ustawieniach** kliknij **Wróć do poprzedniej wersji** i [zgłoś błąd](Zgłaszanie-błędów-i-logi). Zobacz [Powrót do poprzedniej wersji](Instalacja-i-pierwsze-uruchomienie#powrót-do-poprzedniej-wersji).

### Zniknęły mi profile
Kliknij **Odzyskaj profile** w zakładce **Profile**. Launcher pokaże znalezione foldery profili (wersja, loader, mody, światy) i przywróci zaznaczone.

### Nie widzę HUD-a w grze
- Sprawdź, czy profil ma włączony **Mod SlashClient** w ustawieniach profilu.
- Sprawdź wersję gry – musi być na liście obsługiwanych (wyżej).
- Mod loader profilu musi być **Brak (vanilla)** albo **Fabric**. Z Forge, NeoForge i Quilt mod się nie wczytuje.

### Znajomi w grze piszą „Uruchom grę z launchera SlashClient”
Znajomi, czat i kosmetyki w grze działają tylko w grze uruchomionej z launchera, gdy jesteś zalogowany w zakładce **Znajomi**. Nie zamykaj launchera w czasie gry.

### Widzę „Wiadomość zaszyfrowana dla innego urządzenia”
Wiadomości są szyfrowane dla każdego urządzenia osobno. Przekaż historię ze starego launchera albo wpisz hasło czatu – zobacz [Historia czatu na nowym urządzeniu](Znajomi-i-czat#historia-czatu-na-nowym-urządzeniu).

### Modpack z CurseForge chce, żebym pobrał pliki ręcznie
Autorzy niektórych modów nie pozwalają pobierać ich poza CurseForge. Kliknij **Pobierz brakujące**, pobierz pliki z linków, a launcher sam je wykryje w folderze Pobrane i skopiuje do profilu. Zobacz [Pliki do pobrania ręcznie z CurseForge](Launcher#pliki-do-pobrania-ręcznie-z-curseforge).

### Zniknęły mi paczki zasobów
W wersji 0.9.48 zamknięcie gry na serwerze z własną paczką czasem wyłączało Twoje paczki. Od 0.9.49 już tak nie jest – włącz je raz w ustawieniach gry (**Opcje → Paczki zasobów**).

### Gra się wysypuje
Po crashu launcher pokazuje w **Konsoli** wyjaśnienie. Najczęstsze przyczyny:

| Co pisze launcher | Co zrobić |
|---|---|
| **Grze zabrakło pamięci RAM** | zwiększ **Pamięć RAM** w ustawieniach profilu albo kliknij **Ustaw zalecane** |
| **Mod loader nie obsługuje tej wersji Javy** | wybierz Javę **Mojang (domyślna)** albo wyczyść pole **Ścieżka do Javy**, żeby launcher sam dobrał Javę, albo zmień wersję loadera |
| **Mody nie pasują do siebie** / **Mod nie działa z tą wersją gry** | zaktualizuj albo usuń wskazany mod; użyj **Tylko wersje zgodne z tym profilem** |
| **Ten sam mod jest zainstalowany dwa razy** | usuń jeden z plików w **Folderze modów** |
| **Uszkodzony plik** / **Niepełna instalacja gry** | uruchom grę jeszcze raz – launcher pobierze brakujące pliki |
| **Problem ze sterownikami grafiki** | zaktualizuj sterowniki karty graficznej |

Gdy brakuje zależności moda, launcher daje przycisk **Zainstaluj brakujące**. Jeśli po aktualizacji modpacka coś się zepsuło, cofnij ją **migawką** – zobacz [Migawki, configi i przenoszenie profilu](Launcher#migawki-configi-i-przenoszenie-profilu).

Jeśli to nie pomaga – [zgłoś błąd z logiem](Zgłaszanie-błędów-i-logi).

### Gra ma mało FPS
- Uruchom **benchmark** (profil → **Wydajność**). Pod wynikiem jest **Co poprawić** – porady i instalacja brakujących modów wydajności. Zobacz [Benchmark FPS](Launcher#benchmark-fps).
- Na laptopie włącz **Uruchamiaj grę na dedykowanej karcie graficznej** w Ustawieniach launchera (Windows i Linux).
- Jeśli FPS trzyma VSync albo limit klatek, wyłącz je w opcjach grafiki.

### Launcher działa wolno na słabszym komputerze
Włącz **Ogranicz animacje (dla słabszych komputerów)** w Ustawieniach – bez płynnych przejść i animowanego tła.

### Mapa dungeonu się nie pokazuje
Mapa działa tylko na **SkyUp.pl**, w dungeonie (gdy widać pasek bossa „Dungeon poz. …”). Sprawdź też, czy moduł **Mapa dungeonu** jest włączony w kategorii **SkyUp**. Zobacz [Mapa dungeonu](Mapa-dungeonu).

### Zadania SkyUp nie pokazują postępu
Zadania działają na Minecrafcie **26.3**. Otwórz na serwerze okno **Wyzwań** i wejdź w kategorię – mod wczyta z niego zadania i postęp. Szacowany postęp ma „~” i odświeża się przy kolejnym otwarciu Wyzwań. Zobacz [Zadania SkyUp](SkyUp#zadania-skyup).

### Starsza wersja Minecrafta na Macu z Apple Silicon działa wolno
Wersje sprzed 1.19 działają na Macach M1 i nowszych przez Rosettę (Java x64), więc mogą być wolniejsze.

### Mojego problemu tu nie ma
Zgłoś go na <https://client.slash3rss.dev/zgloszenia> – zobacz [Zgłaszanie błędów i logi](Zgłaszanie-błędów-i-logi).
