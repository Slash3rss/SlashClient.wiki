# SkyUp.pl

SlashClient ma dodatki do serwera **SkyUp.pl**. Znajdziesz je w oknie SlashClient (**Prawy Shift**), w kategorii **SkyUp**.

- [Zadania SkyUp](#zadania-skyup)
- [Szamaństwo](#szamaństwo)
- [Plan tygodnia](#plan-tygodnia)
- [Boosty i umiejętności](#boosty-i-umiejętności)
- [Czas do poziomu](#czas-do-poziomu)
- [Licznik dropu SkyCase](#licznik-dropu-skycase)
- [Garderoba SkyUp](#garderoba-skyup)
- [Kalkulator XP SkyUp](#kalkulator-xp-skyup)
- [Licznik ryb i atlas ryb](#licznik-ryb-i-atlas-ryb)
- [Wiki SkyUp w grze](#wiki-skyup-w-grze)
- [Paczka SkyUp w resourcepackach](#paczka-skyup-w-resourcepackach)
- [Poza grą](#poza-grą)

Mapa, drużyna, exp i podsumowanie dungeonu mają osobną stronę: [Mapa dungeonu](Mapa-dungeonu).

**Wersja gry:** dodatki z tej strony działają od Minecrafta **26.3**. Moduły pokazują się tylko na SkyUp.pl i tylko wtedy, gdy mają co pokazać.

Możesz zacząć od gotowego układu **Serwery partnerskie** (zobacz [Gotowe układy](Mod-SlashClient#gotowe-układy)). Gdy gra jest po angielsku, moduły też są po angielsku.

## Zadania SkyUp

Moduł **Zadania SkyUp** śledzi zadania z wyspy i pokazuje ich postęp na HUD-zie.

### Jak zacząć

1. Otwórz na serwerze okno **Wyzwań** i wejdź w kategorię (np. Nowicjusz). Mod sam czyta z niego zadania i postęp.
2. Najedź na zadanie i wciśnij **J** albo **środkowy przycisk myszy**, żeby je śledzić. Tak samo przestaniesz śledzić.
3. Najedź na kategorię, żeby śledzić **całą kategorię** – działa od razu, także gdy jej jeszcze nie otwierałeś. Możesz śledzić kilka kategorii naraz.

### Co pokazuje moduł

- **Przedmioty w ekwipunku** liczy na żywo (także te z twardą spacją w nazwie, np. „Stojak na zbroję”).
- **Kolejność** ustawisz strzałkami **↑** i **↓** na zadaniu w oknie Wyzwań albo w ustawieniach modułu. Zadania bliskie ukończenia przesuwają się wyżej same (możesz to wyłączyć).
- Resztę – wykopane, postawione, stworzone, zjedzone i wyłowione – **szacuje** do następnego otwarcia Wyzwań. Szacowany postęp ma znak „~”. Shift w craftingu liczy wszystkie stworzone przedmioty, a stawianie bloku w tym samym miejscu liczy się raz na 3 minuty.
- Ostatni znany postęp jest zapisany na dysku, osobno dla każdego konta.
- **Gotowe do oddania** zadania mają zieloną plakietkę **Oddaj!** i są na samej górze, bez listy wymagań. W oknie Wyzwań mają zieloną ramkę albo tło, a oddane – szare.
- **Oddane** zadanie znika ze śledzenia od razu, a ukończona kategoria przestaje być śledzona razem ze swoimi zadaniami.
- **Zadanie codzienne** śledzi się samo, jest na górze listy i pokazuje, ile czasu zostało do końca dnia. Co jakiś czas przypomina o sobie zielonym banerem z wybranym dźwiękiem.
- **Bonus codzienny** – złoty baner przypomina o nim, dopóki nie odbierzesz dzisiejszej nagrody (domyślnie co godzinę).
- **„Wymaga: …”** robi się zielone, gdy wymagane zadanie jest już ukończone.
- Zadania na „dowolny” przedmiot albo „w każdym kolorze” pokazują postęp i to, czego brakuje.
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
| Zadania bliskie ukończenia wyżej | same przesuwają się na górę |
| Ukryj gotowe do ukończenia | chowa zadania z „Oddaj!” |
| Pokaż nagrody | nagroda pod zadaniem |
| Śledź wszystkie nieukończone | śledzi wszystko bez zaznaczania |
| Automatycznie śledź zadanie dzienne | zadanie dnia śledzi się samo |
| Ile zadań zostało w kategorii | licznik przy kategorii |
| Przypomnienie po wejściu na serwer | podpowiedź, żeby otworzyć Wyzwania |
| Przypominaj o śledzonym zadaniu codziennym co | odstęp przypomnień (0 = nie) |
| Dźwięk przypomnienia | dźwięk albo bez dźwięku |
| Przepis szamaństwa pod mobem do przyzwania | przepis w zadaniach „Przyzwij” |
| Przewijaj za długie wiersze | przewijanie zamiast „…” |

## Szamaństwo

Moduł **Szamaństwo SkyUp** śledzi moby do przyzwania. W oknie Szamaństwa najedź na moba i wciśnij **J** albo **środkowy przycisk myszy**.

- Pokazuje różdżkę, przedmiot w drugiej ręce, potrzebny poziom, rodzaj ogniska (zwykłe albo dusz) i materiały z tym, ile już masz.
- Przepisy, do których masz wszystko, świecą w oknie na zielono.

## Plan tygodnia

Moduł **Plan tygodnia SkyUp** pokazuje najbliższe eventy, zawody wędkarskie i Boss Arenę: za ile, o której albo jedno i drugie. W trakcie eventu widać, który z nich trwa.

Przed startem dostaniesz powiadomienie z dźwiękiem – osobno dla każdego rodzaju.

## Boosty i umiejętności

Moduł **Boosty i umiejętności** pokazuje baner z ikonką i dźwiękiem, gdy:

- **boost się kończy** (ile minut wcześniej, ustawisz sam) i gdy się skończył,
- **umiejętność pracy się kończy** – baner odlicza ostatnie sekundy – i gdy się skończyła,
- **umiejętność znów jest gotowa**.

Każdy baner wyłączysz osobno i każdy może mieć inny dźwięk. Koniec boosta i gotowa umiejętność mogą też przyjść jako powiadomienie systemowe, gdy gra jest w tle.

## Czas do poziomu

Moduł **Czas do poziomu** pokazuje, za ile wbijesz kolejny poziom postaci i każdej pracy. Liczy to z tempa zdobywania expa z ostatnich minut. Gdy exp przestaje wpadać, linia znika.

## Licznik dropu SkyCase

**Licznik dropu SkyCase** liczy Twoje wygrane ze skrzyń SkyCase – w tej sesji i łącznie – z procentem dla każdej nagrody, także tych, które jeszcze nie wypadły. Liczą się tylko Twoje wygrane.

- **Moduł na HUD** – **Pokazuj**: ostatnie dropy (nazwy, ikony albo jedno i drugie), najczęstsze albo podsumowanie; **Ile nagród**.
- **Okno „Drop ze SkyCase”** (kafelek w kategorii SkyUp) – każda skrzynia z listą nagród, ich modelami i kolorowymi nazwami.
- Mod zna 9 skrzyń: Elementium, Platinum, Górniczy, Drwalski, Farmerski, Łowiecki, Budowlany, Rybacki i Czarodziejski. **Otwarcie podglądu skrzyni na serwerze aktualizuje jej listę nagród**, a nowa skrzynia dodaje się sama.
- **Sumuj ilości** – „4x Diament” liczy się jako 4 diamenty.
- **Powiadomienie o nowym dropie** – „Nowy drop!” przy pierwszym wylosowaniu nagrody.
- **Dodaj z logów** – gdy jakieś otwarcie się nie policzyło, wklej linie z wygranymi z `logs/latest.log` w folderze gry. Te same linie drugi raz nie zostaną dodane.
- **Resetuj** czyści licznik (z potwierdzeniem).

## Garderoba SkyUp

Moduł **Garderoba SkyUp** pokazuje założony hełm, klatę, spodnie, buty i czapkę pracowniczą – z wyglądem z paczki serwera – oraz stan przełączników garderoby (czy jest włączona i czy ją widzisz). Odświeża się przy każdym otwarciu garderoby na serwerze.

Opcje: **Nazwy przy przedmiotach** i **Stan przełączników garderoby**.

**Kapelusz pracusia** pokazuje w opisie, jakie czapki są w środku i ile XP zostało każdej z nich.

## Kalkulator XP SkyUp

Kafelek **Kalkulator XP SkyUp** otwiera okno z:

- **Asystentem mendingu** – wpisujesz liczbę generatorów, poziom Unbreaking i czas między rzutami,
- **butelkowaniem** z 50% podatkiem – ile butelek wyjdzie, jaki poziom zostanie i ile XP zabierze podatek,
- gotową komendą `/schowajexp` – **Kopiuj** albo **Do czatu**,
- **Odliczaniem sesji AFK** (Start, Pauza, Reset). Odliczanie widać na HUD-zie w module **Odliczanie butelkowania XP (SkyUp)**.

Zwykły kalkulator XP (bez podatku SkyUp) jest w kategorii **Dodatki**.

## Licznik ryb i atlas ryb

Moduł **Licznik ryb SkyUp** liczy ryby z tego łowienia, z sesji gry i łącznie. Pokazuje się po złowieniu ryby i chowa po przerwie. Kto woli go cały czas, wyłącza **Tylko podczas łowienia**.

- **Pokaż wagę** i **Pokaż wartość (SC)**.
- **Podział na kategorie** – rozmiar, gatunek, jakość albo bez podziału.
- **Koniec łowienia po przerwie** – po jakim czasie bez ryby łowienie się kończy.

**Atlas ryb** to album kart wszystkich 72 gatunków:

- złowione gatunki mają swój wygląd, liczbę sztuk i Twoje rekordy wagi i ceny,
- niezłowione są szare, z ukrytą nazwą,
- karta otwiera gatunek z ciekawostką i listą każdej wyłowionej sztuki.

Gatunki wczytasz, przeglądając u Wędkarza okno „Moje okazy”.

## Wiki SkyUp w grze

Kafelek **Wiki SkyUp** (albo własny klawisz **SkyUp: wiki**) otwiera wiki serwera w oknie gry: kategorie, wyszukiwarkę i artykuły z tabelami i obrazkami. Działa w grze uruchomionej z launchera.

## Paczka SkyUp w resourcepackach

Gdy SkyUp przyśle swoją paczkę zasobów, mod zapisuje ją jako **SkyUp.zip** w Twoich resourcepackach i aktualizuje, gdy serwer ma nowszą. Gdy ją włączysz (albo zaznaczysz **Ustaw na stałe** w pytaniu o paczkę), SkyUp nie pyta o nią i przy kolejnych wejściach nic się nie pobiera ani nie wczytuje od nowa.

Więcej o paczkach serwerów: [Paczki zasobów serwerów](Mod-SlashClient#paczki-zasobów-serwerów).

## Poza grą

- **Wiki SkyUp.pl w launcherze** – zakładka **Wiki** → przełącznik **SkyUp.pl** (zobacz [Launcher](Launcher#wiki)).
- **Osiągnięcia SkyUp.pl** (m.in. za czas gry na serwerze) i **10 peleryn w stylu SkyUp** jako nagrody (zobacz [Osiągnięcia i Iskry](Osiągnięcia-i-Iskry)).
- **Status z sektorem** („Gra na SkyUp.pl · S3 (Wyspy)”) u znajomych i na Discordzie. Discord pokazuje też pracę z poziomem albo dungeon.

Znalazłeś błąd w odczycie okna serwera? **F7** na otwartym oknie SkyUp zapisuje jego zrzut do pliku w `config/slashclient-skyup/zrzuty`, który możesz dołączyć do [zgłoszenia](Zgłaszanie-błędów-i-logi).

Dalej: [Mapa dungeonu](Mapa-dungeonu) · [Mod SlashClient (HUD)](Mod-SlashClient)
