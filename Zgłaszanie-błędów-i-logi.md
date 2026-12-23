# Zgłaszanie błędów i logi

Coś nie działa w launcherze albo w grze? Zgłoś to na stronie: **<https://slashclient.pl/zgloszenia>**. Dołącz log – wtedy dużo szybciej znajdziemy przyczynę.

**Zgłoszenia są prywatne** – widzisz je tylko Ty i zespół SlashClient. Publiczne zostały tylko starsze zgłoszenia, sprzed tej zmiany.

## Najszybciej: przycisk „Zgłoś błąd” w launcherze

Gdy gra się wysypie, launcher zostawia otwartą **Konsolę** na ekranie **Graj** i pokazuje wyjaśnienie błędu. Kliknij **Zgłoś błąd**:

1. Launcher zapyta, czy udostępnić log. Po zgodzie wyśle go na stronę SlashClient.
2. Otworzy się strona zgłoszeń z nowym zgłoszeniem. Link do logu i wersja launchera są już wpisane.
3. Opisz, co się stało, i wyślij.

Gra działa, ale coś jest nie tak? Wejdź na [stronę zgłoszeń](https://slashclient.pl/zgloszenia), kliknij **Nowe zgłoszenie** i wklej link do logu (zobacz [niżej](#udostępnianie-logu)).

## Jak napisać dobre zgłoszenie

- **Tytuł** – krótko, co nie działa, np. „Gra wyłącza się po wejściu na serwer”.
- **Opis** – co robiłeś, co się stało, a co powinno się stać? Czy dzieje się to za każdym razem?
- **Link do logu** – np. `slashclient.pl/logi/…`.
- **Wersja launchera** – widać ją w **Ustawieniach**.

Żeby dodać zgłoszenie i zobaczyć swoje, zaloguj się kontem SlashClient.

## Co dzieje się ze zgłoszeniem

- **Odpowiedzi** są na stronie zgłoszenia. Odpowiedź od nas ma plakietkę **Zespół**. Dopóki zgłoszenie jest otwarte, możesz odpisać.
- **Ticket na Discordzie** – każde zgłoszenie dostaje też prywatny ticket. Zobaczysz go, gdy masz Discorda podpiętego do konta SlashClient i jesteś na [naszym serwerze](https://dc.slashclient.pl). Możesz odpisywać w dowolnym z tych miejsc. Pliki wysłane w tickecie zostają na Discordzie, a strona pokazuje tylko ich nazwy.
- **Zamknięcie** – swoje zgłoszenie możesz sam zamknąć, a dopóki nikt nie odpowiedział, także usunąć.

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
- Log może mieć najwyżej 4 MB (bez konta SlashClient – 1 MB).
- Log może zawierać Twój nick i nazwy serwerów.

Na stronie logu możesz pokazać **tylko błędy i ostrzeżenia**, skopiować link, pobrać log albo od razu przejść do zgłoszenia.

## Inne przydatne rzeczy

- **Kopiuj log** – kopiuje cały log do schowka.
- **Pokaż crash report** – otwiera plik crash reportu Minecrafta (jeśli gra go zapisała).
- Filtry **Wszystko / Ostrzeżenia / Błędy** w konsoli pomagają znaleźć problem.
- **Brakujące mody** – po crashu z brakującą zależnością launcher daje przycisk **Zainstaluj brakujące**.
- **Błąd w dodatkach SkyUp.pl** (np. zadania albo SkyCase źle czytają okno serwera) – otwórz to okno w grze i naciśnij **F7**. Mod zapisze zrzut okna do pliku w `config/slashclient-skyup/zrzuty` (kliknięcie w wiadomość na czacie otwiera folder). Dołącz ten plik do zgłoszenia.
- **Błąd samego launchera** – szczegóły są w pliku `logs/launcher.log` w folderze danych (ścieżkę widać w Ustawieniach).
- **Problem po aktualizacji launchera** – w **Ustawieniach** możesz **wrócić do poprzedniej wersji**, zanim błąd zostanie naprawiony (zobacz [Powrót do poprzedniej wersji](Instalacja-i-pierwsze-uruchomienie#powrót-do-poprzedniej-wersji)).

Wiele częstych crashy launcher wyjaśnia sam – zobacz też [FAQ i rozwiązywanie problemów](FAQ).
