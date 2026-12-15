# MORSE CHAT

Dwukierunkowy komunikator optyczny wykorzystujący alfabet Morse’a i dwa mikrokontrolery FRDM-KL05Z.

**Przedmiot:** Systemy mikroprocesorowe  
**Autorzy:** do uzupełnienia  
**Status:** projekt w fazie planowania

## Cel projektu

Przesyłanie wiadomości pomiędzy dwoma komputerami za pomocą impulsów światła podczerwonego, bez połączenia sieciowego między stacjami. Cała logika transmisji, kodowania, dekodowania i kontroli błędów zostanie zaimplementowana w C++. Python będzie wykorzystywany wyłącznie do GUI oraz obsługi jego połączenia szeregowego z lokalnym mikrokontrolerem.

## Architektura

```mermaid
flowchart LR
    A[PC 1 – GUI Python] <-->|USB / UART| B[KL05Z 1 – C++]
    B --> C[LED IR 1]
    D[Fotodioda 1] --> B
    E[PC 2 – GUI Python] <-->|USB / UART| F[KL05Z 2 – C++]
    F --> G[LED IR 2]
    H[Fotodioda 2] --> F
    C -. Podczerwień .-> H
    G -. Podczerwień .-> D
```

Obie stacje wykorzystują identyczny firmware. Transmisja odbywa się naprzemiennie (half-duplex). Własny odbiornik jest ignorowany podczas nadawania.

## Funkcjonalności

- [ ] Komunikacja PC–KL05Z przez UART.
- [ ] Kodowanie i dekodowanie alfabetu Morse’a w C++.
- [ ] Sterowanie diodą IR i pomiar sygnału fotodiody przez ADC.
- [ ] Pomiar długości impulsów i przerw za pomocą timerów.
- [ ] Dwukierunkowe przesyłanie wiadomości.
- [ ] GUI z historią rozmowy, wyborem portu COM i statusem transmisji.
- [ ] Wyświetlanie kodu Morse’a bezpośrednio pod każdą wiadomością.
- [ ] Opcjonalnie: automatyczna kalibracja, CRC-8, ACK i retransmisja.

## Interfejs użytkownika

Każda wiadomość zawiera tekst, odpowiadający mu kod Morse’a i godzinę. Wiadomości własne są wyrównane do prawej, odebrane do lewej. Kod Morse’a jest wyświetlany mniejszą czcionką pod tekstem. Osobny monitor Morse’a nie jest potrzebny.

![Podgląd interfejsu MORSE CHAT](docs/gui-preview.png)

*Makieta planowanego GUI; nie przedstawia działającej aplikacji. Kod Morse’a znajduje się pod tekstem każdej wiadomości.*

## Transmisja optyczna

Jednostka czasu T = 50 ms (początkowo można testować 100 ms).

| Element | Długość | Czas |
|---|---:|---:|
| Kropka | 1T | 50 ms |
| Kreska | 3T | 150 ms |
| Przerwa wewnątrz znaku | 1T | 50 ms |
| Przerwa między znakami | 3T | 150 ms |
| Przerwa między słowami | 7T | 350 ms |

Pierwsza wersja obsługuje A–Z, cyfry i spacje. Firmware normalizuje małe litery do wielkich; pozostałe znaki zgłasza jako nieobsługiwane. Przykład: `SOS` → `... --- ...`.

Proponowane ramkowanie: impuls START (10T), przerwa 3T, tekst Morse’a, przerwa 3T, impuls STOP (15T). Odbiornik rozpoznaje specjalne impulsy przed klasyfikacją kropek i kresek, kończy ostatni znak przy STOP i odrzuca błędne ramki. Jednostka T musi być jednakowa na obu stacjach. CRC i ACK będą rozszerzeniem protokołu, po uruchomieniu wersji podstawowej.

## Sprzęt i lista zakupów

Posiadamy już dwa mikrokontrolery FRDM-KL05Z, płytki stykowe i przewody połączeniowe. Poniższa lista obejmuje wyłącznie części potrzebne do pierwszego prototypu obu stacji, bez zapasów.

| Element | Ilość | Cena łącznie (orientacyjna) | Gdzie kupić |
|---|---:|---:|---|
| TSAL6200 – dioda IR 940 nm | 2 | 4,50 zł | [TME – wyszukaj TSAL6200](https://www.tme.eu/pl/katalog/?search=TSAL6200) |
| BPW34 – fotodioda | 2 | 8–12 zł | [TME – wyszukaj BPW34](https://www.tme.eu/pl/katalog/?search=BPW34) |
| BC337 – tranzystor NPN | 2 | 2 zł | [TME – wyszukaj BC337](https://www.tme.eu/pl/katalog/?search=BC337) |
| Rezystor 100 Ω | 2 | 0,50 zł | [TME – rezystory](https://www.tme.eu/pl/) |
| Rezystor 1 kΩ | 2 | 0,50 zł | [TME – rezystory](https://www.tme.eu/pl/) |
| Rezystor 100 kΩ | 2 | 0,50 zł | [TME – rezystory](https://www.tme.eu/pl/) |
| **Razem** | **12** | **16–20 zł** | |

Ceny szacunkowe z planu zakupów, niezweryfikowane na bieżąco; bez wysyłki i ewentualnych minimalnych ilości zamówienia. Na jedną stację przypada sześć elementów. Zakładamy również dostępność dwóch przewodów USB z transmisją danych.

Nie kupujemy na start wzmacniaczy, dodatkowych modułów ani zasilaczy. Jeśli prosty odbiornik okaże się niewystarczający, rozbudujemy go dopiero po testach.

### Połączenia jednej stacji – koncepcja

Nadajnik: 3,3 V → 100 Ω → anoda LED IR → katoda → kolektor BC337; emiter do GND; GPIO przez 1 kΩ do bazy. Prąd i napięcia zweryfikować miernikiem.

Odbiornik do pierwszych prób: katoda BPW34 do 3,3 V, anoda do wejścia ADC i przez rezystor 100 kΩ do GND. Dobierać rezystor na podstawie pomiarów, aby uniknąć nasycenia od oświetlenia. Przy zbyt słabym sygnale zastosować wzmacniacz transimpedancyjny MCP6002 z odpowiednio dobranym sprzężeniem zwrotnym. Układ analogowy wymaga testów; nie jest to gotowy zweryfikowany schemat PCB.

Zasilanie i sygnały zgodne z 3,3 V. Wspólna masa elementów w obrębie jednej stacji; nie potrzeba przewodu masy między stacjami. Piny dobrać po sprawdzeniu schematu posiadanej płytki i konfiguracji UART/ADC/TPM.

## Oprogramowanie

- Firmware: C++, nagłówki CMSIS / środowisko zgodne z KL05Z i wymaganiami zajęć.
- Peryferia: GPIO, ADC, UART0, PIT/SysTick, opcjonalnie TPM i przerwania.
- GUI: Python 3, CustomTkinter, pySerial.
- UART: 115200 baud, 8N1, zakończenie linii LF (proponowane ustawienia).

Proponowana komunikacja szeregowa (ramki tekstowe, pola oddzielone tabulatorem):

```text
SEND\tSOS
TX\tSOS\t... --- ...
RX\tSOS\t... --- ...
STATUS\tBUSY
STATUS\tREADY
ERROR\tINVALID_CHAR
```

`\t` oznacza rzeczywisty znak tabulacji. Firmware zwraca tekst i Morse’a w jednej ramce TX/RX, co pozwala uniknąć pomylenia wiadomości w GUI. TX oznacza zakończenie nadawania, nie gwarantuje dostarczenia. Potwierdzenie dostarczenia pojawi się dopiero po wdrożeniu ACK. GUI korzysta z kolejki i mechanizmu `after()` do bezpiecznego aktualizowania widoku.

## Planowana struktura repozytorium

```text
MORSE-CHAT/
├── firmware/
│   ├── main.cpp
│   ├── morse.cpp / morse.hpp
│   ├── ir_tx.cpp / ir_tx.hpp
│   ├── ir_rx.cpp / ir_rx.hpp
│   ├── uart.cpp / uart.hpp
│   ├── timer.cpp / timer.hpp
│   └── protocol.cpp / protocol.hpp
├── desktop/
│   ├── chat_gui.py
│   └── requirements.txt
├── docs/
│   ├── gui-preview.png
│   ├── schematics/
│   └── tests.md
└── README.md
```

## Uruchamianie (po implementacji)

1. Zbudować i wgrać identyczny firmware na obie płytki.
2. Podłączyć nadajniki i odbiorniki według zweryfikowanych schematów.
3. Podłączyć każdą płytkę przez USB do odpowiedniego komputera.
4. Zainstalować biblioteki GUI:

```bash
python -m pip install customtkinter pyserial
```

5. Uruchomić `python desktop/chat_gui.py`, wybrać port szeregowy i połączyć się.
6. Ustawić stacje naprzeciwko siebie i wysłać wiadomość testową SOS.

## Podział pracy

| Osoba 1 | Osoba 2 |
|---|---|
| Nadajnik IR i kodowanie Morse’a | Odbiornik IR i dekodowanie |
| GPIO i timer nadawania | ADC, pomiar czasu i UART |
| GUI | Protokół odbioru |

Wspólnie: uzgodnienie interfejsów, integracja, testy i dokumentacja.

## Testy i kryteria zaliczenia

- Poprawny odbiór SOS, wszystkich obsługiwanych liter i cyfr oraz spacji.
- Przesłanie wiadomości w obu kierunkach.
- Zgodność tekstu i kodu Morse’a w GUI.
- Pomiar skuteczności transmisji przy różnych odległościach i oświetleniu (np. 10 prób dla każdego ustawienia).
- Odrzucenie niepoprawnej ramki i powrót do stanu gotowości.
- Brak zawieszania GUI podczas nadawania i odbierania.

Pierwsze próby: 5–10 cm, następnie stopniowe zwiększanie odległości do 0,5 m, jeśli pozwoli na to czułość odbiornika. Zasięg nie jest jeszcze potwierdzony.

## Dokumentacja

- [FRDM-KL05Z – NXP](https://www.nxp.com/design/design-center/development-boards-and-designs/general-purpose-mcus/frdm-development-platform-for-the-kinetis-kl05-and-kl04-mcus:FRDM-KL05Z)
- [BPW34 – datasheet](https://www.vishay.com/docs/81521/bpw34.pdf)
- [TSAL6200 – datasheet](https://www.vishay.com/docs/81010/tsal6200.pdf)

Projekt edukacyjny. Firmware, GUI i schematy docelowe pozostają do wykonania.
