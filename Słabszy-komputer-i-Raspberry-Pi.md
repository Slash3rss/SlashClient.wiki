# Słabszy komputer i Raspberry Pi

SlashClient ma gotowe ustawienia dla słabszego sprzętu. Launcher sam podpowiada, które pasują do Twojego komputera.

- [Tryb dla słabszych komputerów](#tryb-dla-słabszych-komputerów)
- [Raspberry Pi](#raspberry-pi)
- [Inne płytki ARM](#inne-płytki-arm)
- [Granie przez VNC](#granie-przez-vnc)
- [Co jeszcze pomaga](#co-jeszcze-pomaga)

## Tryb dla słabszych komputerów

Wybierzesz go w kreatorze nowego profilu albo w ustawieniach profilu (**Tryb dla słabszych komputerów**):

| Tryb | Co ustawia |
|---|---|
| **Lekki – słabszy laptop** | zasięg widzenia 8, szybka grafika, mniej cząsteczek, bez cieni postaci. Limit FPS i pamięć zostają Twoje |
| **Bardzo lekki – stary komputer** | zasięg widzenia 6, bez chmur i cieni, mało cząsteczek, limit 60 FPS, 2–3 GB pamięci dla gry |
| **Raspberry Pi** | zasięg widzenia 4, wszystko na minimum, limit 30 FPS, do 2 GB pamięci, grafika przez OpenGL |

Każdą część trybu wyłączysz osobno:

- **Lżejsza grafika** – po wyłączeniu wracają Twoje ustawienia,
- **Mniej pamięci dla gry**,
- **Mody wydajności** – Sodium, Lithium i inne, instalowane przy zapisie,
- **Tryb oszczędny w grze** – bez cudzych kosmetyków, efektów i animacji menu. W nowym profilu moduły HUD-a są wtedy na start wyłączone; włączysz te, których potrzebujesz.

## Raspberry Pi

SlashClient ma osobną wersję na Linuksa ARM – zobacz [Instalacja](Instalacja-i-pierwsze-uruchomienie#pobieranie).

- Tryb **Raspberry Pi** jest polecany tylko na prawdziwym Raspberry Pi.
- **Poprawka grafiki dla Raspberry Pi** – Minecraft 26.x działa na karcie graficznej, a nie na procesorze.
- **Limit 30 FPS** – odznacz go, żeby grać do 60 FPS. Procesor pracuje wtedy więcej, a płytka mocniej się grzeje.
- Paczki zasobów serwerów, które są za duże dla karty graficznej, SlashClient sam zmniejsza.
- Link **Raspberry Pi – co warto wiedzieć** przy trybie otwiera porady o grafice, Sodium, Javie i chłodzeniu.

## Inne płytki ARM

Orange Pi 5, Radxa ROCK 5 i podobne dostają propozycję **Bardzo lekki**. Gra rysuje tam przez Vulkan, bez wymuszania OpenGL.

## Granie przez VNC

Grasz przez zdalny pulpit (VNC, Raspberry Pi Connect)? Włącz w grze moduł **Myszka przez VNC** (**Prawy Shift → Dodatki**). Kamera idzie za kursorem, a przy brzegu okna obraca się dalej sama. Szybkość ustawisz w **Obrót przy brzegu okna**. Najlepiej grać na pełnym ekranie (**F11**).

Moduł działa od Minecrafta **26.3**.

## Co jeszcze pomaga

- W launcherze włącz **Ogranicz animacje** (**Ustawienia → Wygląd**).
- Zmierz efekt [benchmarkiem](Launcher#benchmark-fps) i zajrzyj do **Co poprawić** pod wynikiem.
- Wyłącz **klipy** i **natychmiastową powtórkę**, gdy ich nie używasz – trzymają obraz w pamięci.
- Wyłącz **narratora** (**Ctrl+B**). Czyta czat na głos i mocno obniża FPS, nawet gdy dźwięk jest wyciszony. SlashClient przypomni, że jest włączony.
- Na GNOME oknu gry może brakować przycisków. Launcher podpowie wtedy brakujący pakiet, a **Kopiuj polecenie** skopiuje komendę, która go instaluje.

Dalej: [Launcher](Launcher) · [Mod SlashClient (HUD)](Mod-SlashClient)
