# Mapa dungeonu (SkyUp.pl)

Moduł **Mapa dungeonu** pomaga w dungeonach na serwerze **SkyUp.pl**. Pokazuje z góry to, co już widziałeś, moby i łupy w pokojach. Jest w oknie SlashClient (**Prawy Shift**), w kategorii **SkyUp**. Obok jest **Podświetlenie lootu w dungeonie** – zobacz [niżej](#podświetlenie-lootu-w-dungeonie).

- [Kiedy się włącza](#kiedy-się-włącza)
- [Dwa widoki mapy](#dwa-widoki-mapy)
- [Co jest na mapie](#co-jest-na-mapie)
- [Pokoje](#pokoje)
- [Liczniki łupów](#liczniki-łupów)
- [Mapa na cały ekran](#mapa-na-cały-ekran)
- [Świecące bossy](#świecące-bossy)
- [Drużyna dungeonu](#drużyna-dungeonu)
- [Exp i podsumowanie dungeonu](#exp-i-podsumowanie-dungeonu)
- [Podświetlenie lootu w dungeonie](#podświetlenie-lootu-w-dungeonie)
- [Klawisze](#klawisze)
- [Ustawienia mapy](#ustawienia-mapy)

Mapa i podświetlenie lootu działają na wszystkich wersjach gry z modem. Pozostałe moduły z tej strony działają od Minecrafta **26.3**. Inne dodatki do SkyUp.pl opisuje strona [SkyUp.pl](SkyUp).

## Kiedy się włącza

Mapa włącza się sama, gdy wejdziesz do dungeonu – rozpoznaje go po pasku bossa „Dungeon poz. …”. Po wyjściu z dungeonu mapa znika. Poza dungeonem jej nie zobaczysz.

Położenie mapy zmienisz w edytorze HUD, tak jak każdy inny moduł, a rozmiar suwakiem **Rozmiar mapy** (do 400 px).

## Dwa widoki mapy

Klawisz **H** przełącza (na wersjach przed 26.3 ustaw go sam):

- **Widok szczegółowy** – teren, ściany i wszystko, co widziałeś.
- **Widok prosty** – każdy pokój to kafelek w kolorze stanu, z drzwiami, ikoną łupu i główkami najmocniejszych mobów. Pokój z mini bossem jest czerwony. Pokoje widać na ich miejscach, zanim do nich wejdziesz.

W obu widokach mapa pamięta moby i liczniki spawnerów z dalszych pokoi.

## Co jest na mapie

- **Podłoga i ściany**, które już widziałeś. Mapa pamięta duży obszar (1024×1024 bloki), więc teren jest tam, gdzie moby.
- **Pokój startowy** – zaznaczony. Gdy jest poza widokiem, strzałka na brzegu mapy pokazuje, w którą stronę iść.
- **Ty** – strzałka albo Twoja główka (opcja **Twoja główka zamiast strzałki**). Przy **Śledź gracza** mapa przesuwa się za Tobą płynnie.
- **Inni gracze** – ich twarze.
- **Moby** – w kolorze klasy (rozpoznawanej po kolorze nazwy):

  | Ramka | Klasa |
  |---|---|
  | żółta | zwykły mob |
  | pomarańczowa | elita |
  | czerwona, większa | mini boss |
  | fioletowa | minion |

  Wygląd każdej klasy wybierzesz osobno: **Główka**, **Kropka** albo **Ukryte**. NPC ze skinem gracza mają swoją twarz.
- **Łupy** jako kropki: skrzynki, beczki, dzbanki, doniczki, łupkowe rudy i starożytne zgliszcza (brązowa kropka).
- U góry napis **Dungeon · poziom N**, a pod nim **postęp do następnego poziomu** – fioletowy pasek z procentami (z paska bossa).
- **Exp dungeonu na bossbarze** – pasek bossa pokazuje exp jako liczbę, np. „90/225 xp”.

Mapa nie pokazuje spawnerów.

## Pokoje

Nad każdym dungeonem serwer buduje mapkę z terakoty: czarne ściany, a żółte przejścia w ścianach to drzwi. Mod czyta tę mapkę, więc pokoje na mapie zgadzają się z prawdziwym podziałem dungeonu. Do pokoju liczy się cała jego wysokość – moby, łupy i hologramy na wzniesieniach i w dołach też – i nigdy nic zza ściany.

- **Wyczyszczone pokoje** robią się zielone. Pokoje ze spawnerem pokazują czas do respawnu mobów, brany z hologramu („Posiłki za”). Liczba pozostałych mobów też jest z hologramu („Pozostałe moby”). W pokoju z kilkoma spawnerami każdy ma swój licznik, a pokój jest wyczyszczony dopiero, gdy wszystkie są puste.
- **Pokoje bez spawnera** mają niebieską ramkę i nie mają timera.
- **Pokój startowy** nie ma timera ani liczonego lootu.
- Opcja **Cały układ z mapki nad dungeonem** od razu rysuje wszystkie pokoje, a te jeszcze nieodkryte przyciemnia. Domyślnie jest wyłączona – mapa pokazuje tylko to, co już widziałeś.

Teren mapa odkrywa w zasięgu ustawionym suwakiem **Zasięg odczytu terenu** (32–128 bloków, domyślnie 96). Najbliższa okolica odświeża się co pół sekundy, dalsza doczytuje się w tle, bez spadku FPS.

## Liczniki łupów

Liczniki dotyczą pokoju, w którym stoisz, np. `3/5` (zebrane/wszystkie): skrzynki, beczki, dzbanki, doniczki, łupkowe rudy i starożytne zgliszcza. Mogą być pod mapą, nad nią, na niej albo **osobno** – jako moduł **Liczniki łupów dungeonu**, który postawisz, gdzie chcesz.

- Otwarte, zniszczone i wykopane łupy się liczą. Podwójna skrzynia liczy się jako jedna.
- Gdy coś się odnowi, wraca do puli.
- W ustawieniach wybierzesz, co liczyć, także które rudy (węgiel, żelazo, miedź, złoto, redstone, lazuryt, szmaragd, diament) i starożytne zgliszcza.

## Mapa na cały ekran

Naciśnij **M**, żeby zobaczyć mapę całego dungeonu z licznikami łupów z całości. (Poza dungeonem **M** otwiera [mapę świata](Mapy-i-waypointy#mapa-świata).)

- **Przeciągnij** myszką – przesuwasz mapę.
- **Kółko myszy** – przybliżasz.
- **Prawy przycisk** – pokazuje całą mapę.
- **Tab** – przełącza widok.
- **✕**, **M** albo **Esc** – zamyka.

## Świecące bossy

Mini bossy mają czerwoną poświatę widoczną przez ściany, więc od razu widać, czy boss jeszcze żyje. **Elity** mogą świecić na pomarańczowo. W polu **Świecą tylko moby o nazwach** wpiszesz nazwy po przecinku, żeby świeciły tylko one.

## Drużyna dungeonu

Moduł **Drużyna dungeonu SkyUp** pokazuje skład drużyny z `/dng`: główki, lidera, zdrowie, odległość i zaproszonych. W dungeonie członkowie drużyny mogą świecić przez ściany. Gdy moduł nie zna jeszcze składu, wpisz `/dng druzyna info`.

## Exp i podsumowanie dungeonu

- **Exp w dungeonie** – na żywo: exp dungeonu, postaci i każdej pracy oraz czas do następnego poziomu dungeonu.
- **Podsumowanie dungeonu** – karta po wyjściu: poziom, czas, pokoje, pokonane spawnery, łupy, rudy, zabite moby, elity i mini bossy, zdobyte przedmioty i exp z nowymi poziomami. Liczą się tylko przedmioty naprawdę zdobyte.
- **Historia przejść** jest w ustawieniach podsumowania. Kliknij przejście, żeby zobaczyć je całe. Trafia tam też przejście przerwane wyjściem z serwera.

## Podświetlenie lootu w dungeonie

Kafelek **Podświetlenie lootu w dungeonie** obrysowuje w świecie nieotwarte skrzynie, beczki, dzbanki, doniczki i rudy (także starożytne zgliszcza) – każdy rodzaj w swoim kolorze.

- **Drop na ziemi (poświata)** – przedmioty leżące na ziemi świecą w kolorze przedmiotu: przedmioty serwera w kolorze swojej nazwy, rudy, sztabki, diamenty, kości i inne w kolorze swojej tekstury (**Kolory według przedmiotu**) albo w jednym kolorze.
- **Przez ściany** – obrysy widać przez bloki.
- **Delikatne wypełnienie**, **Lekkie pulsowanie**.
- **Limit odległości** i **Odległość (bloki)**.
- Kolor każdego rodzaju łupów.

## Klawisze

| Klawisz | Co robi |
|---|---|
| **M** | mapa na cały ekran |
| **=** | przybliż mapę |
| **-** | oddal mapę |
| **H** | widok prosty albo szczegółowy |

Zmienisz je w **Dodatki → Klawisze** (zobacz [Klawisze](Mod-SlashClient#klawisze)).

## Ustawienia mapy

| Ustawienie | Co robi |
|---|---|
| Styl mapy | szczegółowa albo prosta (też klawisz H) |
| Rozmiar mapy | do 400 px |
| Zasięg odczytu terenu (bloki) | jak daleko mapa odkrywa teren (32–128, domyślnie 96) |
| Cały układ z mapki nad dungeonem | rysuje od razu wszystkie pokoje, nieodkryte przyciemnione (domyślnie wył.) |
| Kolory bloków podłogi | podłoga w kolorach bloków zamiast prostego wyglądu |
| Napis „Dungeon · poziom” | pokazuje albo ukrywa tytuł |
| Postęp do następnego poziomu | fioletowy pasek z procentami |
| Pokój startowy: znacznik i strzałka do niego | |
| Kształt | kwadrat albo koło |
| Przybliżenie | jak blisko jest mapa (też klawisze = i -) |
| Śledź gracza | Ty zawsze na środku mapy |
| Twoja główka zamiast strzałki | |
| Pokazuj innych graczy | |
| Pokazuj moby i NPC | wygląd osobno dla: zwykłych mobów, elit, mini bossów, minionów oraz innych mobów i NPC |
| Łupy na mapie (kropki) | |
| Liczniki łupów pokoju, Miejsce liczników | pod mapą, nad nią, na niej albo osobno |
| Skrzynki, Beczki, Dzbanki, Doniczki, Łupkowe rudy i starożytne zgliszcza | co liczyć; przy rudach wybierasz też rodzaje |
| Wyczyszczone pokoje | zielone, z czasem do respawnu |
| Pokoje bez spawnera | niebieska ramka |
| Exp dungeonu na bossbarze | exp jako liczba na pasku bossa |
| Mini bossy świecą, Elity świecą, Świecą tylko moby o nazwach | poświata przez ściany |
| Stała wysokość mapy, Wysokość | mapa czytana na jednej wysokości zamiast przy Twoich stopach |

Dalej: [SkyUp.pl](SkyUp) · [Mod SlashClient (HUD)](Mod-SlashClient)
