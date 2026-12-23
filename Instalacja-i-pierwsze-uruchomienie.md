# Instalacja i pierwsze uruchomienie

## Pobieranie

Wejdź na <https://slashclient.pl> i kliknij **Pobierz**. Strona sama da Ci plik dla Twojego systemu:

| System | Plik |
|---|---|
| Windows 10 i 11 (64-bit) | [instalator `.exe`](https://slashclient.pl/pobierz/windows) |
| macOS 12 lub nowszy – Apple Silicon (M1 i nowsze) | [`.dmg`](https://slashclient.pl/pobierz/mac) |
| macOS 12 lub nowszy – Intel | [`.dmg`](https://slashclient.pl/pobierz/mac-intel) |
| Linux (x64) | [`.AppImage`](https://slashclient.pl/pobierz/linux) |
| Linux na ARM (np. Raspberry Pi 5, Asahi Linux) | [`.AppImage` dla ARM](https://slashclient.pl/pobierz/linux-arm) |

Linki zawsze prowadzą do najnowszej wersji.

Launcher i grę zainstalujesz tylko na komputerze. Na telefonie masz za to **aplikację SlashClient** ze znajomymi i czatem – zobacz [Aplikacja na telefon](Znajomi-i-czat#aplikacja-na-telefon).

## Windows

1. Uruchom pobrany `.exe`.
2. Możesz wybrać folder instalacji. Instalator doda skrót na pulpicie.
3. Uruchom **SlashClient** ze skrótu albo z menu Start.

Jeśli Windows pokaże okno „System Windows ochronił ten komputer”, kliknij **Więcej informacji** → **Uruchom mimo to**.

## macOS

1. Otwórz `.dmg` i przeciągnij **SlashClient** do folderu **Aplikacje**.
2. Uruchamiaj aplikację z folderu Aplikacje, nie prosto z obrazu dysku.

SlashClient nie jest jeszcze podpisany przez Apple. Przy pierwszym uruchomieniu macOS może napisać, że nie może sprawdzić aplikacji. Wtedy:

1. Kliknij SlashClient **prawym przyciskiem** (albo z Ctrl) w folderze Aplikacje.
2. Wybierz **Otwórz** i potwierdź.

Wystarczy zrobić to raz. Jeśli to nie pomaga, wejdź w **Ustawienia systemowe → Prywatność i ochrona** i kliknij **Otwórz mimo to** przy SlashClient.

## Linux

1. Nadaj plikowi prawo uruchamiania: prawy klik → Właściwości → „Zezwól na uruchamianie” albo w terminalu:
   ```bash
   chmod +x SlashClient-*.AppImage
   ```
2. Uruchom plik dwuklikiem.
3. Launcher zaproponuje instalację: przeniesie się do folderu `~/Applications`, doda się do menu aplikacji z ikoną i dalej będzie się sam aktualizował. Ten sam przycisk (**Zainstaluj w Aplikacjach**) jest w **Ustawieniach**, a obok **Dodaj skrót na pulpit**.

Masz Raspberry Pi albo inną płytkę ARM? Zobacz [Słabszy komputer i Raspberry Pi](Słabszy-komputer-i-Raspberry-Pi).

## Pierwsze uruchomienie

Przy pierwszym uruchomieniu launcher otwiera **kreator** z kilkoma krokami:

1. **Język** – polski albo angielski.
2. **Konto Minecraft** – Microsoft albo offline.
3. **Import** z innych launcherów (gdy jakieś znajdzie).
4. **Pierwszy profil** – wersja gry, **Fabric + SlashClient HUD** albo czysta gra, mody poprawiające wydajność, pamięć i [tryb dla słabszych komputerów](Słabszy-komputer-i-Raspberry-Pi) (kreator sam podpowiada, co wybrać).
5. **Wygoda** – animacje, chowanie launchera podczas gry, status na Discordzie, rozmiar okna, a na Linuksie skrót na pulpicie.
6. **Znajomi i kosmetyki** – logowanie do konta SlashClient.

![Kreator pierwszego uruchomienia](images/launcher-kreator.webp)

Każdy krok możesz pominąć, a kreator uruchomisz ponownie w **Ustawieniach** (**Uruchom kreator ponownie**).

Bez kreatora zrobisz to samo ręcznie:

1. **Dodaj konto** w zakładce **Konta**:
   - **Konto Microsoft** – oficjalne logowanie, pozwala grać na serwerach premium. Kliknij **Zaloguj przez Microsoft**, otwórz stronę i wpisz kod. Kod jest już skopiowany do schowka – launcher pokazuje to w wyraźnej ramce z trzema krokami. Hasło wpisujesz na stronie Microsoftu – launcher go nie widzi.
   - **Konto offline** – sam nick. Działa w trybie jednego gracza i na serwerach offline. Też może mieć [własny skin](Launcher#skin-na-koncie-offline).
2. **Wybierz albo stwórz profil** w zakładce **Profile** (zobacz [Launcher](Launcher#profile)). Masz już gry w innym launcherze? Zaimportuj je – zobacz [Import z innych launcherów](Launcher#import-z-innych-launcherów).
3. Na ekranie **Graj** wybierz profil i konto, kliknij **GRAJ**. Launcher sam pobierze grę i właściwą wersję Javy.

Po dodaniu konta Microsoft od razu masz też konto SlashClient – do znajomych i kosmetyków nie trzeba osobnego logowania. Więcej w [Znajomi i czat](Znajomi-i-czat).

## Aktualizacje launchera

Launcher sam sprawdza, czy jest nowa wersja, i pobiera ją w tle.

- **Windows:** launcher sprawdza podpis cyfrowy nowej wersji, podmienia swoje pliki i uruchamia się ponownie – bez instalatora (przy domyślnej instalacji; gdy zainstalowałeś go w folderze wymagającym uprawnień administratora, aktualizuje go instalator).
- **Linux:** nowa wersja instaluje się przy ponownym uruchomieniu.
- **macOS:** gdy nowa wersja jest gotowa, pojawi się pasek z przyciskiem **Uruchom ponownie**. Pobrany plik jest sprawdzany sumą kontrolną przed instalacją.
  - Jeśli uruchamiasz SlashClient z obrazu dysku albo z folderu bez prawa zapisu, launcher powie, czemu nie może się zaktualizować, i da przycisk **Przenieś do Aplikacji** (albo **Pobierz**).
- Gdy pobieranie stoi przez minutę, przerywa się i pojawia się **Spróbuj ponownie**.

**Włączona gra nie zamyka się razem z launcherem** – także przy aktualizacji. **Zainstaluj aktualizację** przy włączonej grze czeka, aż ją zamkniesz.

Stan aktualizacji, numer wersji i przycisk **Sprawdź aktualizacje** znajdziesz w **Ustawieniach**, w sekcji **Wersja launchera**.

Mod SlashClient aktualizuje się razem z launcherem – nic nie musisz robić.

### Kanał beta

W **Ustawienia → Wersja launchera → Kanał aktualizacji** wybierasz:

- **Stabilny** – zwykłe wydania (domyślnie),
- **Beta** – wcześniejsze wersje z nowościami przed wydaniem. Mogą mieć błędy.

Po powrocie na **Stabilny** launcher czeka na następne zwykłe wydanie.

### Co nowego i historia zmian

- Po aktualizacji launcher pokazuje okno **Co nowego w SlashClient X** (wyłączysz je w Ustawieniach: **Pokazuj „Co nowego” po aktualizacjach**).
- Na ekranie **Graj** zakładka **Nowości w launcherze** pokazuje wydania SlashClient z opisem zmian. Kropka oznacza wydanie, którego jeszcze nie widziałeś, a przy nowszej wersji jest przycisk **Aktualizuj**.
- **Historia zmian** jest w Ustawieniach (sekcja **Wersja launchera**) i na stronie: <https://slashclient.pl/zmiany>.

### Powrót do poprzedniej wersji

Gdy aktualizacja coś zepsuje, w **Ustawieniach** kliknij **Wróć do poprzedniej wersji** i wybierz jedno z ostatnich wydań. Launcher wcześniej zapisuje kopię profili i ustawień, ostrzega przy wersjach ze znanym problemem aktualizacji i wstrzymuje automatyczne aktualizacje do czasu nowszego wydania. Włączysz je wcześniej przełącznikiem **Automatyczne aktualizacje**, który pojawia się wtedy w Ustawieniach.

## Gdzie launcher trzyma pliki

| System | Folder |
|---|---|
| Windows | `%APPDATA%\SlashClient` |
| macOS | `~/Library/Application Support/SlashClient` |
| Linux | `~/.slashclient` |

Każdy profil ma własny folder gry (światy, mody, ustawienia) w `instances/`. Gra, biblioteki i Java są wspólne dla wszystkich profili. Ścieżkę folderu danych widać w **Ustawieniach**.

Szczegóły błędów launchera (nie gry) są w pliku `logs/launcher.log` w folderze danych.

Launcher trzyma kopię listy profili. Jeśli lista kiedyś zniknie, w zakładce **Profile** kliknij **Odzyskaj profile** – zobaczysz znalezione foldery (wersja, loader, mody, światy) i przywrócisz zaznaczone.

Dalej: [Launcher](Launcher) · [Mod SlashClient (HUD)](Mod-SlashClient)
