# SkyUp.pl

SlashClient ma dodatki do serwera **SkyUp.pl**. Znajdziesz je w oknie SlashClient (**Prawy Shift**), w kategorii **SkyUp**.

- [Zadania SkyUp](#zadania-skyup)
- [Licznik dropu SkyCase](#licznik-dropu-skycase)
- [Garderoba SkyUp](#garderoba-skyup)
- [Kalkulator XP SkyUp](#kalkulator-xp-skyup)
- [Licznik ryb SkyUp](#licznik-ryb-skyup)
- [Paczka SkyUp w resourcepackach](#paczka-skyup-w-resourcepackach)
- [Poza grą](#poza-grą)

Mapa i podświetlenie lootu w dungeonach mają osobną stronę: [Mapa dungeonu](Mapa-dungeonu).

**Wersja gry:** dodatki z tej strony działają na Minecrafcie **26.3** – na tej wersji gra się na SkyUp. Mapa dungeonu też.

## Zadania SkyUp

Moduł **Zadania SkyUp** śledzi zadania z wyspy i pokazuje ich postęp na HUD-zie.

### Jak zacząć

1. Otwórz na serwerze okno **Wyzwań** i wejdź w kategorię (np. Nowicjusz). Mod sam czyta z niego zadania i postęp.
2. Najedź na zadanie i wciśnij **J** albo **środkowy przycisk myszy**, żeby je śledzić. Tak samo przestaniesz śledzić.
3. Najedź na kategorię, żeby śledzić **całą kategorię** – działa od razu, także gdy jej jeszcze nie otwierałeś. Możesz śledzić kilka kategorii naraz.

### Co pokazuje moduł

- **Przedmioty w ekwipunku** liczy na żywo (także te z twardą spacją w nazwie, np. „Stojak na zbroję”).
- Resztę – wykopane, postawione, stworzone, zjedzone i wyłowione – **szacuje** do następnego otwarcia Wyzwań. Szacowany postęp ma znak „~”. Shift w craftingu liczy wszystkie stworzone przedmioty, a stawianie bloku w tym samym miejscu liczy się raz na 3 minuty.
- Ostatni znany postęp jest zapisany na dysku, osobno dla każdego konta.
- **Gotowe do oddania** zadania mają zieloną plakietkę **Oddaj!** i są na samej górze, bez listy wymagań. W oknie Wyzwań mają zieloną ramkę, a oddane – szarą.
- **Oddane** zadanie znika ze śledzenia od razu, a ukończona kategoria przestaje być śledzona razem ze swoimi zadaniami.
- **Zadanie codzienne** jest na górze listy. Gdy je śledzisz, co jakiś czas przypomina, ile zostało – z wybranym dźwiękiem (te same co w zakładkach czatu).
- **Modernizacja** liczy zużyte punkty ulepszeń z okna generatora i pokazuje np. „~7/10 pkt” (otwórz generator, żeby odświeżyć).
- **Zadania z inkubatorami** biorą poziom z okna inkubatora, a jego rodzaj rozpoznają według tabeli z wiki SkyUp.
- **Zadania „Przyzwij”** pokazują przepis szamaństwa z wiki: różdżkę, drugą rękę, poziom i brakujące materiały. Udane przyzwanie dolicza się samo.
- Za długie wiersze przewijają się w tę i z powrotem zamiast kończyć się „…”.

### Ustawienia

| Ustawienie | Co robi |
|---|---|
| Najwięcej zadań na ekranie | ile zadań pokazuje moduł |
| Szerokość | szerokość modułu |
| Tryb zwarty | mniej miejsca na zadanie |
| Ukryj gotowe do ukończenia | chowa zadania z „Oddaj!” |
| Pokaż nagrody | nagroda pod zadaniem |
| Śledź wszystkie nieukończone | śledzi wszystko bez zaznaczania |
| Ile zadań zostało w kategorii | licznik przy kategorii |
| Przypomnienie po wejściu na serwer | podpowiedź, żeby otworzyć Wyzwania |
| Przypominaj o śledzonym zadaniu codziennym co | odstęp przypomnień (0 = nie) |
| Dźwięk przypomnienia | dźwięk albo bez dźwięku |
| Przepis szamaństwa pod mobem do przyzwania | przepis w zadaniach „Przyzwij” |
| Przewijaj za długie wiersze | przewijanie zamiast „…” |

## Licznik dropu SkyCase

**Licznik dropu SkyCase** liczy Twoje wygrane ze skrzyń SkyCase – w tej sesji i łącznie – z procentem dla każdej nagrody, także tych, które jeszcze nie wypadły. Liczą się tylko Twoje wygrane.

- **Moduł na HUD** – **Pokazuj**: ostatnie dropy, najczęstsze albo podsumowanie; **Ile nagród**.
- **Okno „Drop ze SkyCase”** (kafelek w kategorii SkyUp) – każda skrzynia z listą nagród, ich modelami i kolorowymi nazwami.
- Mod zna 9 skrzyń: Elementium, Platinum, Górniczy, Drwalski, Farmerski, Łowiecki, Budowlany, Rybacki i Czarodziejski. **Otwarcie podglądu skrzyni na serwerze aktualizuje jej listę nagród**, a nowa skrzynia dodaje się sama.
- **Sumuj ilości** – „4x Diament” liczy się jako 4 diamenty.
- **Powiadomienie o nowym dropie** – „Nowy drop!” przy pierwszym wylosowaniu nagrody.
- **Dodaj z logów** – gdy jakieś otwarcie się nie policzyło, wklej linie z wygranymi z `logs/latest.log` w folderze gry. Te same linie drugi raz nie zostaną dodane.
- **Resetuj** czyści licznik (z potwierdzeniem).

## Garderoba SkyUp

Moduł **Garderoba SkyUp** pokazuje założony hełm, klatę, spodnie, buty i czapkę pracowniczą – z wyglądem z paczki serwera – oraz stan przełączników garderoby (czy jest włączona i czy ją widzisz). Odświeża się przy każdym otwarciu garderoby na serwerze.

Opcje: **Nazwy przy przedmiotach** i **Stan przełączników garderoby**.

## Kalkulator XP SkyUp

Kafelek **Kalkulator XP SkyUp** otwiera okno z:

- **Asystentem mendingu**,
- **butelkowaniem** z 50% podatkiem – ile butelek wyjdzie, jaki poziom zostanie i ile XP zabierze podatek,
- gotową komendą `/schowajexp` – **Kopiuj** albo **Do czatu**,
- **Odliczaniem sesji AFK** (Start, Pauza, Reset). Odliczanie widać na HUD-zie w module **Odliczanie butelkowania XP (SkyUp)**.

Zwykły kalkulator XP (bez podatku SkyUp) jest w kategorii **Dodatki**.

## Licznik ryb SkyUp

Moduł **Licznik ryb SkyUp** liczy wyłowione ryby w sesji i łącznie.

- **Pokaż wagę** i **Pokaż wartość (SC)**.
- **Podział na kategorie** – rozmiar, gatunek, jakość albo bez podziału.

## Paczka SkyUp w resourcepackach

Gdy SkyUp przyśle swoją paczkę zasobów, mod zapisuje ją jako **SkyUp.zip** w Twoich resourcepackach i aktualizuje, gdy serwer ma nowszą. Gdy ją włączysz (albo zaznaczysz **Ustaw na stałe** w pytaniu o paczkę), SkyUp nie pyta o nią i przy kolejnych wejściach nic się nie pobiera ani nie wczytuje od nowa.

Więcej o paczkach serwerów: [Paczki zasobów serwerów](Mod-SlashClient#paczki-zasobów-serwerów).

## Poza grą

- **Wiki SkyUp.pl w launcherze** – zakładka **Wiki** → przełącznik **SkyUp.pl** (zobacz [Launcher](Launcher#wiki)).
- **Osiągnięcia SkyUp.pl** (m.in. za czas gry na serwerze) i **10 peleryn w stylu SkyUp** jako nagrody (zobacz [Osiągnięcia i Iskry](Osiągnięcia-i-Iskry)).
- **Status z sektorem** („Gra na SkyUp.pl · S3 (Wyspy)”) u znajomych i na Discordzie.

Znalazłeś błąd w odczycie okna serwera? **F7** na otwartym oknie SkyUp zapisuje jego zrzut do pliku, który możesz dołączyć do [zgłoszenia](Zgłaszanie-błędów-i-logi).

Dalej: [Mapa dungeonu](Mapa-dungeonu) · [Mod SlashClient (HUD)](Mod-SlashClient)
