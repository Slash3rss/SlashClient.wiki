# Czat w grze

Kategoria **Czat** w oknie SlashClient (**Prawy Shift**) zmienia czat Minecrafta: zakładki, osobne okienka, kopiowanie, oznaczenia i czaty ze streamów.

Szukasz rozmów ze znajomymi ze SlashClienta? Zobacz [Znajomi i czat](Znajomi-i-czat).

![Czat z zakładkami](images/hud-czat.webp)

## Zakładki czatu

**Zakładki czatu** to osobne karty nad czatem dla wybranych wiadomości. Pierwsza karta, **Wszystko**, pokazuje cały czat.

Każda zakładka ma ustawienia:

- **Nazwa**.
- **Co wyłapywać** – słowa po przecinku (`{nick}` to Twój nick) albo wyrażenie regularne (przełącznik **Tekst** / **Regex**).
- **Bez** – linie z tym tekstem do zakładki nie trafiają. Puste pierwsze pole i coś w „Bez” to „wszystko oprócz”.
- **Dźwięk oznaczenia** – dźwięk z listy, własny plik (**Wybierz plik…**) albo bez dźwięku. Głośność ustawisz suwakiem (zobacz [Dźwięki](Mod-SlashClient#dźwięki)).
- **Pole do pisania** i **Prefiks odpowiedzi** – dla wyciągniętych okienek (zobacz niżej).

Kolejność zakładek zmienisz strzałkami. **Kopiuj zakładki** daje kod, który ktoś inny wklei u siebie przyciskiem **Wklej zakładki**.

Zakładka z oznaczeniami (`{nick}`) nie łapie Twoich własnych wiadomości.

## Okienka czatu

Zakładkę możesz **wyciągnąć** z paska jako osobne okienko i postawić w dowolnym miejscu ekranu.

- Okienko od razu pokazuje wcześniejsze pasujące wiadomości, nie tylko nowe.
- **Prawy dolny róg** (przy otwartym czacie) – przeciągnij, żeby zmienić szerokość i liczbę linii.
- **Kliknięcie w nagłówek** zwija okienko do samego nagłówka. Kolejne kliknięcie je rozwija.
- **Kółko myszy** przewija wiadomości w okienku.
- W okienkach działają dymki i kliknięcia w wiadomościach (np. „[Odpowiedz]” wpisuje komendę), a wiadomość skopiujesz prawym przyciskiem.
- **Pole do pisania** – okienko może mieć własne pole. Z **Prefiksem odpowiedzi** (np. `/msg Steve`, `/g` albo `@`) wiadomość od razu idzie tam, gdzie trzeba.
- **Przypnij z powrotem do czatu** zwraca zakładkę na pasek.
- Okienka widać też z F3, a z F1 chowają się w całości.

Wiadomości z wyciągniętych zakładek zostają też w **Wszystko**. Kto woli mieć je tylko w okienkach, włączy **Wyciągnięte zakładki tylko w swoich oknach (bez „Wszystko”)**.

## Kopiowanie wiadomości

**Kopiowanie prawym klikiem** kopiuje wiadomość z czatu. W ustawieniach wybierzesz:

- **Format** – zwykły tekst, kody §, kody & albo JSON,
- **Godzina na początku** – bez, GG:MM albo GG:MM:SS,
- **Bez nadawcy (sama treść)**,
- **Powiadomienie** po skopiowaniu – bez, krótkie albo z tekstem.

Klikalne wiadomości (linki, komendy) działają dalej.

## Inne ustawienia czatu

- **Dłuższa historia** – do 16 000 linii (domyślnie 1000 zamiast 100).
- **Zachowaj czat po wyjściu z serwera** – wiadomości nie znikają po rozłączeniu (domyślnie włączone).
- **Łączenie powtórzeń** – takie same wiadomości łączą się w jedną z licznikiem ×3.
- **Wyszukiwarka czatu**.
- **Oznaczenia (dźwięk i @)** – dźwięk i czerwona plakietka „@”, gdy ktoś napisze Twój nick.
- **Godzina w czacie** przy każdej wiadomości, także przy tych, które już są w historii.
- **Klikalne koordynaty w czacie** – kliknięcie zapisuje je jako waypoint (zobacz [Mapy i waypointy](Mapy-i-waypointy#waypointy)).

Przezroczystość tła, rozmiar (do 1,5×) i położenie czatu zmienisz w kategorii **Interfejs gry** i w edytorze HUD.

## Czat Twitch i Kick

Moduły **Czat Twitch** i **Czat Kick** pokazują na ekranie czat wybranego kanału – tylko do odczytu, bez logowania.

- **Kanał** – nazwa kanału albo link.
- **Liczba linii**, **Szerokość**.
- **Odznaki** ([MOD], [SUB], [VIP]) i **Kolory nicków**.
- **Wiadomości znikają (jak czat gry)**.
- Na Kicku, gdy wyszukiwanie czatu jest zablokowane, możesz wpisać **ID czatu** ręcznie.

Dalej: [Znajomi i czat](Znajomi-i-czat) · [Mod SlashClient (HUD)](Mod-SlashClient)
