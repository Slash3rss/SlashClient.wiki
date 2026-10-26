# Zgłaszanie błędów i logi

Coś nie działa w launcherze albo w grze? Zgłoś to na stronie: **<https://client.slash3rss.dev/zgloszenia>**. Dołącz log – wtedy dużo szybciej znajdziemy przyczynę.

## Najszybciej: przycisk „Zgłoś błąd” w launcherze

Gdy gra się wysypie, launcher zostawia otwartą **Konsolę** na ekranie **Graj** i pokazuje wyjaśnienie błędu. Kliknij **Zgłoś błąd**:

1. Launcher zapyta, czy udostępnić log. Po zgodzie wyśle go na stronę SlashClient.
2. Otworzy się strona zgłoszeń z nowym zgłoszeniem. Link do logu i wersja launchera są już wpisane.
3. Opisz, co się stało, i wyślij.

Przycisk **Zgłoś błąd** jest też w zakładce **Konsola**, nawet bez crasha.

## Jak napisać dobre zgłoszenie

- **Tytuł** – krótko, co nie działa, np. „Gra wyłącza się po wejściu na serwer”.
- **Opis** – co robiłeś, co się stało, a co powinno się stać? Czy dzieje się to za każdym razem?
- **Link do logu** – np. `client.slash3rss.dev/logi/…`.
- **Wersja launchera** – widać ją w **Ustawieniach**.

Żeby dodać zgłoszenie albo komentarz, zaloguj się na stronie, w [Twoim koncie](https://client.slash3rss.dev/konto). Czytać zgłoszenia może każdy. Zanim dodasz nowe, poszukaj – może ktoś już zgłosił to samo.

Każde zgłoszenie ma status: **Otwarte**, **Potwierdzone**, **Naprawione**, **Zamknięte** albo **Duplikat**.

## Udostępnianie logu

1. Otwórz ekran **Graj** → zakładka **Konsola**.
2. Jeśli problem był wcześniej, wybierz sesję z **historii** (po dacie i godzinie; sesje z crashem są oznaczone). Launcher pamięta 10 ostatnich sesji każdego profilu.
3. Kliknij **Udostępnij** i potwierdź w oknie launchera.

Link do logu trafi do schowka – wklej go w zgłoszeniu albo wyślij na Discordzie.

**Co warto wiedzieć:**

- Log jest trzymany na serwerze SlashClient przez **90 dni**.
- Każdy, kto ma link, zobaczy jego treść.
- Ścieżki z Twoją nazwą użytkownika i tokeny są ukrywane przed wysłaniem.
- Log może mieć najwyżej 4 MB.

Na stronie logu możesz pokazać **tylko błędy i ostrzeżenia**, skopiować link, pobrać log albo od razu przejść do zgłoszenia.

## Inne przydatne rzeczy

- **Kopiuj log** – kopiuje cały log do schowka.
- **Pokaż crash report** – otwiera plik crash reportu Minecrafta (jeśli gra go zapisała).
- Filtry **Wszystko / Ostrzeżenia / Błędy** w konsoli pomagają znaleźć problem.
- **Brakujące mody** – po crashu z brakującą zależnością launcher daje przycisk **Zainstaluj brakujące**.
- **Błąd w dodatkach SkyUp.pl** (np. zadania albo SkyCase źle czytają okno serwera) – otwórz to okno w grze i naciśnij **F7**. Mod zapisze zrzut okna do pliku (kliknięcie w wiadomość na czacie otwiera folder). Dołącz ten plik do zgłoszenia.
- **Problem po aktualizacji launchera** – w **Ustawieniach** możesz **wrócić do poprzedniej wersji**, zanim błąd zostanie naprawiony (zobacz [Powrót do poprzedniej wersji](Instalacja-i-pierwsze-uruchomienie#powrót-do-poprzedniej-wersji)).

Wiele częstych crashy launcher wyjaśnia sam – zobacz też [FAQ i rozwiązywanie problemów](FAQ).
