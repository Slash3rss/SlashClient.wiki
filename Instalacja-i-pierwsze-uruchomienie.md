# Instalacja i pierwsze uruchomienie

## Pobieranie

Wejdź na <https://client.slash3rss.dev> i kliknij **Pobierz**. Strona sama da Ci plik dla Twojego systemu:

| System | Plik |
|---|---|
| Windows (64-bit) | instalator `.exe` |
| macOS – Apple Silicon (M1 i nowsze) | `.dmg` |
| macOS – Intel | `.dmg` |
| Linux | `.AppImage` |

SlashClient działa tylko na komputerze. Na telefonie go nie zainstalujesz.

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

## Pierwsze uruchomienie

1. **Dodaj konto** w zakładce **Konta**:
   - **Konto Microsoft** – oficjalne logowanie, pozwala grać na serwerach premium. Kliknij **Zaloguj przez Microsoft**, otwórz stronę i wpisz kod (kod jest już w schowku). Hasło wpisujesz na stronie Microsoftu – launcher go nie widzi.
   - **Konto offline** – sam nick. Działa w trybie jednego gracza i na serwerach offline.
2. **Wybierz albo stwórz profil** w zakładce **Profile** (zobacz [Launcher](Launcher#profile)).
3. Na ekranie **Graj** wybierz profil i konto, kliknij **GRAJ**. Launcher sam pobierze grę i właściwą wersję Javy.

Po dodaniu konta Microsoft od razu masz też konto SlashClient – do znajomych i kosmetyków nie trzeba osobnego logowania. Więcej w [Znajomi i czat](Znajomi-i-czat).

## Aktualizacje launchera

Launcher sam sprawdza, czy jest nowa wersja.

- **Windows i Linux:** nowa wersja pobiera się w tle i instaluje przy ponownym uruchomieniu.
- **macOS:** nowa wersja też pobiera się w tle. Gdy jest gotowa, pojawi się pasek z przyciskiem **Uruchom ponownie**. Pobrany plik jest sprawdzany sumą kontrolną przed instalacją.
  - Jeśli uruchamiasz SlashClient z obrazu dysku albo z folderu bez prawa zapisu, zamiast tego zobaczysz przycisk **Pobierz**. Przenieś aplikację do folderu Aplikacje, a aktualizacje będą działać same.

Stan aktualizacji i przycisk **Sprawdź aktualizacje** znajdziesz w **Ustawieniach**. Tam też widać numer wersji launchera.

Mod SlashClient aktualizuje się razem z launcherem – nic nie musisz robić.

## Gdzie launcher trzyma pliki

| System | Folder |
|---|---|
| Windows | `%APPDATA%\SlashClient` |
| macOS | `~/Library/Application Support/SlashClient` |
| Linux | `~/.slashclient` |

Każdy profil ma własny folder gry (światy, mody, ustawienia) w `instances/`. Gra, biblioteki i Java są wspólne dla wszystkich profili. Ścieżkę folderu danych widać w **Ustawieniach**.

Dalej: [Launcher](Launcher) · [Mod SlashClient (HUD)](Mod-SlashClient)
