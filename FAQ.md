# FAQ i rozwiązywanie problemów

## Częste pytania

### Ile kosztuje SlashClient?
Nic. Launcher, mod, znajomi i kosmetyki są darmowe.

### Czy dostanę bana za SlashClient?
HUD pokazuje tylko to, co gra i tak wie, i nie daje przewagi jak cheaty. Serwery mają jednak własne zasady. Jeśli serwer zabrania np. freelooka, wyłącz go w ustawieniach moda (**Prawy Shift**). **Autoclicker**, **auto tool** i **uzupełnianie ręki** są domyślnie wyłączone – na wielu serwerach są zakazane.

### Na jakich wersjach działa mod SlashClient?
Minecraft 1.20.1, 1.21.1, 1.21.4, 1.21.5, 1.21.6–1.21.8, 1.21.9–1.21.10, 1.21.11 i 26.1–26.3, w profilu vanilla albo Fabric. Inne wersje launcher też uruchomi, ale bez HUD-a.

### Czy działa z Sodium i innymi modami?
Tak. Mod SlashClient działa razem z modami wydajności. Możesz je zainstalować jednym kliknięciem – zobacz [Mody wydajności](Launcher#mody-paczki-zasobów-shadery-i-modpacki).

### Czy moje konto jest bezpieczne?
Do Microsoftu logujesz się na jego stronie – launcher nie widzi hasła. Konto SlashClient potwierdza Mojang, więc Twój token Minecrafta nie trafia na serwer SlashClient. Wiadomości do znajomych są szyfrowane i serwer nie może ich przeczytać.

### Kto widzi moją pelerynę?
Gracze z SlashClient, na każdym serwerze. Pozostali widzą Twój zwykły wygląd.

### Czy mogę grać na koncie offline?
Tak, w trybie jednego gracza i na serwerach offline (np. SkyUp.pl). Kosmetyki działają tylko dla kont potwierdzonych przez Mojang.

### Czy launcher zmienia mój folder `mods/`?
Nie. Mod SlashClient jest dodawany przy starcie gry, a Twój folder `mods/` zostaje nietknięty.

### Jak przenieść ustawienia HUD-a do innego profilu albo do znajomego?
Użyj kodu: w grze **Prawy Shift → Udostępnij → Kopiuj kod**, albo w launcherze w ustawieniach profilu **Kopiuj kod HUD**. Zobacz [Udostępnianie ustawień](Mod-SlashClient#udostępnianie-ustawień).

### Jak zaktualizować launcher?
Robi to sam. Na Windowsie i Linuksie nowa wersja instaluje się przy ponownym uruchomieniu, a na Macu kliknij **Uruchom ponownie** na pasku. Zobacz [Aktualizacje launchera](Instalacja-i-pierwsze-uruchomienie#aktualizacje-launchera).

## Problemy

### macOS mówi, że nie może sprawdzić aplikacji
SlashClient nie jest jeszcze podpisany przez Apple. Kliknij aplikację prawym przyciskiem, wybierz **Otwórz** i potwierdź. Wystarczy raz.

### Na Macu aktualizacje się nie instalują, widzę tylko „Pobierz”
Uruchamiasz SlashClient z obrazu dysku albo z folderu bez prawa zapisu. Przenieś aplikację do folderu **Aplikacje** i uruchamiaj ją stamtąd.

### Nie widzę HUD-a w grze
- Sprawdź, czy profil ma włączony **Mod SlashClient** w ustawieniach profilu.
- Sprawdź wersję gry – musi być na liście obsługiwanych (wyżej).
- Mod loader profilu musi być **Brak (vanilla)** albo **Fabric**. Z Forge, NeoForge i Quilt HUD się nie wczytuje.

### Znajomi w grze piszą „Uruchom grę z launchera SlashClient”
Znajomi, czat i kosmetyki w grze działają tylko w grze uruchomionej z launchera, gdy jesteś zalogowany w zakładce **Znajomi**. Nie zamykaj launchera w czasie gry.

### Gra się wysypuje
Po crashu launcher pokazuje w **Konsoli** wyjaśnienie. Najczęstsze przyczyny:

| Co pisze launcher | Co zrobić |
|---|---|
| **Grze zabrakło pamięci RAM** | zwiększ **Pamięć RAM** w ustawieniach profilu albo kliknij **Ustaw zalecane** |
| **Mod loader nie obsługuje tej wersji Javy** | wyczyść pole **Ścieżka do Javy**, żeby launcher sam dobrał Javę, albo zmień wersję loadera |
| **Mody nie pasują do siebie** / **Mod nie działa z tą wersją gry** | zaktualizuj albo usuń wskazany mod; użyj **Tylko wersje zgodne z tym profilem** |
| **Ten sam mod jest zainstalowany dwa razy** | usuń jeden z plików w **Folderze modów** |
| **Uszkodzony plik** / **Niepełna instalacja gry** | uruchom grę jeszcze raz – launcher pobierze brakujące pliki |
| **Problem ze sterownikami grafiki** | zaktualizuj sterowniki karty graficznej |

Jeśli to nie pomaga – [zgłoś błąd z logiem](Zgłaszanie-błędów-i-logi).

### Gra ma mało FPS
Uruchom **benchmark** (profil → **Wydajność**). Pod wynikiem jest **Co poprawić** – porady i instalacja brakujących modów wydajności. Jeśli FPS trzyma VSync albo limit klatek, wyłącz je w opcjach grafiki. Zobacz [Benchmark FPS](Launcher#benchmark-fps).

### Mapa dungeonu się nie pokazuje
Mapa działa tylko na **SkyUp.pl**, w dungeonie (gdy widać pasek bossa „Dungeon poz. …”). Sprawdź też, czy moduł **Mapa dungeonu** jest włączony w kategorii **SkyUp**. Zobacz [Mapa dungeonu](Mapa-dungeonu).

### Starsza wersja Minecrafta na Macu z Apple Silicon działa wolno
Wersje sprzed 1.19 działają na Macach M1 i nowszych przez Rosettę (Java x64), więc mogą być wolniejsze.

### Mojego problemu tu nie ma
Zgłoś go na <https://client.slash3rss.dev/zgloszenia> – zobacz [Zgłaszanie błędów i logi](Zgłaszanie-błędów-i-logi).
