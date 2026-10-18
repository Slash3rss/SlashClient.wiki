# Mapa dungeonu (SkyUp.pl)

Moduł **Mapa dungeonu** pomaga w dungeonach na serwerze **SkyUp.pl**. Pokazuje z góry to, co już widziałeś, moby, spawnery i łupy w pokojach. Jest w oknie SlashClient (**Prawy Shift**), w kategorii **SkyUp**.

Mapa jest w modzie od wersji **0.9.10**.

## Kiedy się włącza

Mapa włącza się sama, gdy wejdziesz do dungeonu – rozpoznaje go po pasku bossa „Dungeon poz. …”. Po wyjściu z dungeonu mapa znika. Poza dungeonem jej nie zobaczysz.

Położenie i rozmiar mapy zmienisz w edytorze HUD, tak jak każdy inny moduł.

## Co jest na mapie

- **Podłoga i ściany**, które już widziałeś. Pokój startowy jest zielony.
- **Ty** – strzałka albo Twoja główka (opcja **Twoja główka zamiast strzałki**).
- **Inni gracze** – ich twarze.
- **Moby** – główki z ramką w kolorze klasy:

  | Ramka | Klasa |
  |---|---|
  | żółta | zwykły mob |
  | pomarańczowa | elita |
  | czerwona, większa | mini boss |

  NPC ze skinem gracza mają swoją twarz.
- **Spawnery**.
- **Łupy** jako kropki: skrzynki, beczki, dzbanki, doniczki i łupkowe rudy.
- U góry napis **Dungeon · poziom N**, a pod nim **postęp do następnego poziomu** – fioletowy pasek z procentami (z paska bossa).

## Pokoje

Nad każdym dungeonem serwer buduje mapkę z terakoty: czarne ściany, a żółte przejścia w ścianach to drzwi. Mod czyta tę mapkę, więc pokoje na mapie zgadzają się z prawdziwym podziałem dungeonu. Do pokoju liczy się cała jego wysokość, także łupy wyżej i niżej.

- **Wyczyszczone pokoje** robią się zielone i pokazują czas do respawnu mobów. Czas jest brany z hologramu spawnera („Posiłki za”). Liczba pozostałych mobów też jest z hologramu.
- **Pokoje bez spawnera** mają niebieską ramkę.
- Opcja **Cały układ z mapki nad dungeonem** od razu rysuje wszystkie pokoje, a te jeszcze nieodkryte przyciemnia. Domyślnie jest wyłączona – mapa pokazuje tylko to, co już widziałeś.

## Liczniki łupów

Pod mapą są liczniki dla pokoju, w którym stoisz, np. `3/5` (zebrane/wszystkie): skrzynki, beczki, dzbanki, doniczki i łupkowe rudy.

- Otwarte, zniszczone i wykopane łupy się liczą.
- Gdy coś się odnowi, wraca do puli.
- W ustawieniach wybierzesz, co liczyć, także które rudy (węgiel, żelazo, miedź, złoto, redstone, lazuryt, szmaragd, diament).

## Mapa na cały ekran

Naciśnij **M**, żeby zobaczyć mapę całego dungeonu z licznikami łupów z całości.

- **Przeciągnij** myszką – przesuwasz mapę.
- **Kółko myszy** – przybliżasz.
- **Prawy przycisk** – pokazuje całą mapę.
- **✕**, **M** albo **Esc** – zamyka.

## Klawisze

| Klawisz | Co robi |
|---|---|
| **M** | mapa na cały ekran |
| **=** | przybliż mapę |
| **-** | oddal mapę |

Zmienisz je w **Dodatki → Klawisze** (zobacz [Klawisze](Mod-SlashClient#klawisze)).

## Ustawienia mapy

| Ustawienie | Co robi |
|---|---|
| Cały układ z mapki nad dungeonem | rysuje od razu wszystkie pokoje, nieodkryte przyciemnione (domyślnie wył.) |
| Kolory bloków podłogi | podłoga w kolorach bloków zamiast prostego wyglądu |
| Napis „Dungeon · poziom” | pokazuje albo ukrywa tytuł |
| Postęp do następnego poziomu | fioletowy pasek z procentami |
| Kształt | kwadrat albo koło |
| Przybliżenie | jak blisko jest mapa (też klawisze = i -) |
| Śledź gracza | Ty zawsze na środku mapy |
| Twoja główka zamiast strzałki | |
| Pokazuj innych graczy | |
| Pokazuj moby i NPC | |
| Pokazuj spawnery | |
| Łupy na mapie (kropki) | |
| Liczniki łupów pokoju pod mapą | |
| Skrzynki, Beczki, Dzbanki, Doniczki, Łupkowe rudy | co liczyć; przy rudach wybierasz też rodzaje |
| Wyczyszczone pokoje | zielone, z czasem do respawnu |
| Pokoje bez spawnera | niebieska ramka |
| Stała wysokość mapy, Wysokość | mapa czytana na jednej wysokości zamiast przy Twoich stopach |

Dalej: [Mod SlashClient (HUD)](Mod-SlashClient)
