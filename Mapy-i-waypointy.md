# Mapy i waypointy

Mod SlashClient ma minimapę, mapę świata na cały ekran i waypointy (punkty nawigacyjne). Włączysz je w oknie SlashClient (**Prawy Shift**), w kategorii **Świat**.

Szukasz mapy dungeonu na SkyUp.pl? Zobacz [Mapa dungeonu](Mapa-dungeonu).

- [Minimapa](#minimapa)
- [Jaskinie, biomy i siatka](#jaskinie-biomy-i-siatka)
- [Gracze, moby i znajomi na mapach](#gracze-moby-i-znajomi-na-mapach)
- [Mapa świata](#mapa-świata)
- [Waypointy](#waypointy)
- [Nakładka poziomu światła](#nakładka-poziomu-światła)
- [Klawisze](#klawisze)

## Minimapa

![Minimapa](images/hud-minimapa.webp)

Moduł **Minimapa** pokazuje teren wokół Ciebie i Twoje punkty. Działa też w Netherze i Endzie.

- Kwadratowa albo okrągła.
- **Obracaj z graczem** albo północ zawsze u góry.
- **Rozmiar minimapy** i **Przybliżenie (piksele na blok)**.
- **Współrzędne i kierunek pod mapą**.
- **Punkty na mapie** – Twoje waypointy.

Położenie zmienisz w edytorze HUD, tak jak każdy moduł.

## Jaskinie, biomy i siatka

Te opcje działają na minimapie i mapie świata:

- **Jaskinie** – pod ziemią mapa pokazuje korytarze na Twojej wysokości zamiast powierzchni. Ustawisz też **Zawsze** albo **Wyłączone**.
- **Cieniowanie** – rzeźba terenu albo wygląd jak na mapie w grze.
- **Ciemniej w nocy**.
- **Ślad przejścia** – kropki tam, gdzie szedłeś. Znikają po czasie z opcji **Długość śladu** (1–30 minut, domyślnie 5).

Na mapie świata przyciskami u góry włączysz też **Siatkę** chunków i regionów oraz **Biomy** – kolory biomów z nazwą pod kursorem.

![Mapa świata z siatką i biomami](images/hud-mapa-biomy.webp)

## Gracze, moby i znajomi na mapach

Na minimapie i mapie świata widać:

- **innych graczy** – ich głowy (na mapie świata z nickiem),
- **moby** – ich twarze, wrogie w czerwonej, pozostałe w zielonej ramce.

Każdy rodzaj wyłączysz w ustawieniach (**Gracze na mapach**, **Wrogie moby na mapach**, **Pozostałe moby na mapach**).

**Znajomi na minimapie** – znajomych ze SlashClienta widać na mapie także z daleka, ale tylko wtedy, gdy sami udostępnią swoją pozycję. Swoją pozycję udostępniasz przełącznikiem **Udostępniaj znajomym moją pozycję** (domyślnie wyłączone). Opcja **Nicki pod głowami** dopisuje nicki.

## Mapa świata

Naciśnij **M**, żeby otworzyć **mapę świata** na cały ekran. Mapa pokazuje teren, który już widziałeś – także z poprzednich wejść na ten serwer lub świat (opcja **Zapamiętuj mapę na dysku**, domyślnie włączona).

![Mapa świata](images/hud-mapa-swiata.webp)

- **Przeciągnij** – przesuwasz mapę.
- **Kółko myszy** – przybliżasz.
- **Prawy przycisk** – dodaje nowy punkt.
- **Kliknięcie na punkt** – edycja.
- **Ctrl + kliknięcie** – teleport w to miejsce. Działa tylko tam, gdzie możesz używać `/tp`.
- **Spacja** albo **Do mnie** – wraca do Twojej pozycji.
- **M** albo **Esc** – zamyka.

W dungeonie na SkyUp.pl **M** otwiera zamiast tego mapę dungeonu.

## Waypointy

Klawisz **B** otwiera listę waypointów. **Dodaj tutaj** zapisuje miejsce, w którym stoisz. Waypointy widać w świecie, na kompasie i na mapach.

- Waypointy zapisują się **dla każdego serwera osobno**. Różne adresy tego samego serwera (np. `SkyUp.pl:25565` i `skyup.pl`) to ten sam serwer, a na serwerze z trybami każdy tryb może mieć swoje punkty (**Rozdzielaj waypointy według trybu**).
- W singleplayerze zmiana nazwy świata nie gubi punktów.
- **Przenieś…** – przeniesiesz punkty z innego serwera albo świata.
- **Klikalne koordynaty w czacie** – współrzędne w wiadomości („123 64 -456”) zapiszesz jako waypoint jednym kliknięciem.

### Punkt śmierci

Opcja **Punkt śmierci** zostawia waypoint w miejscu ostatniej śmierci, z odległością. Na **lepszym ekranie śmierci** przycisk **Ustaw punkt** zapisuje to miejsce, a kliknięcie w koordynaty kopiuje je do schowka.

### Udostępnianie punktów znajomym

Punkt (albo miejsce, w którym stoisz – **Tutaj**) wyślesz wybranym znajomym ze SlashClienta. Pojawi się u nich w grze. Jeśli są w innym świecie albo na innym serwerze, punkt czeka w **Odebranych** na liście waypointów (**B**) – tam klikną **Dodaj do punktów**.

## Nakładka poziomu światła

Klawisz **F9** włącza **nakładkę poziomu światła**: krzyżyki na blokach, na których mogą się pojawić moby – czerwone zawsze, żółte nocą.

Nakładka pokazuje też ziemię uprawną: **zielona** – rośliny urosną, **niebieska** – jest dla nich za ciemno. Zasięg ustawisz w ustawieniach.

## Klawisze

| Klawisz | Co robi |
|---|---|
| **B** | waypointy |
| **M** | mapa świata (w dungeonie: mapa dungeonu) |
| **F9** | nakładka poziomu światła |

Zmienisz je w ustawieniach modułu albo w **Dodatki → Klawisze** (zobacz [Klawisze](Mod-SlashClient#klawisze)).

Dalej: [Czat w grze](Czat-w-grze) · [Mod SlashClient (HUD)](Mod-SlashClient)
