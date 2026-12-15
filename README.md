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
    D[TSSP4038 1] --> B
    E[PC 2 – GUI Python] <-->|USB / UART| F[KL05Z 2 – C++]
    F --> G[LED IR 2]
    H[TSSP4038 2] --> F
    C -. Podczerwień .-> H
    G -. Podczerwień .-> D
```

Obie stacje wykorzystują identyczny firmware. Transmisja odbywa się naprzemiennie (half-duplex). Własny odbiornik jest ignorowany podczas nadawania.

## Funkcjonalności

- [ ] Komunikacja PC–KL05Z przez UART.
- [ ] Kodowanie i dekodowanie alfabetu Morse’a w C++.
- [ ] Sterowanie diodą IR za pomocą PWM 38 kHz i cyfrowy odbiór sygnału przez GPIO.
- [ ] Pomiar długości impulsów i przerw za pomocą timerów.
- [ ] Dwukierunkowe przesyłanie wiadomości.
- [ ] GUI z historią rozmowy, wyborem portu COM i statusem transmisji.
- [ ] Wyświetlanie kodu Morse’a bezpośrednio pod każdą wiadomością.
- [ ] Opcjonalnie: CRC-8, ACK i retransmisja.

## Interfejs użytkownika

Każda wiadomość zawiera tekst, odpowiadający mu kod Morse’a i godzinę. Wiadomości własne są wyrównane do prawej, odebrane do lewej. Kod Morse’a jest wyświetlany mniejszą czcionką pod tekstem. Osobny monitor Morse’a nie jest potrzebny.

![Podgląd interfejsu MORSE CHAT](docs/gui-preview.png)

*Makieta planowanego GUI; nie przedstawia działającej aplikacji. Kod Morse’a znajduje się pod tekstem każdej wiadomości.*

## Transmisja optyczna

Nadajnik TSAL6200 emituje podczerwień 940 nm modulowaną sprzętowym PWM o częstotliwości 38 kHz (początkowo wypełnienie 50%). Kropka i kreska są paczkami tej nośnej, a w przerwach dioda pozostaje wyłączona. TSSP4038 demoduluje sygnał i przekazuje jego obwiednię na GPIO. Firmware mierzy długość stanów LOW i HIGH, a nie pojedynczych okresów PWM.

Jednostka czasu T = 50 ms (początkowo można testować 100 ms).

| Element | Długość | Czas |
|---|---:|---:|
| Kropka | 1T | 50 ms |
| Kreska | 3T | 150 ms |
| Przerwa wewnątrz znaku | 1T | 50 ms |
| Przerwa między znakami | 3T | 150 ms |
| Przerwa między słowami | 7T | 350 ms |

Pierwsza wersja obsługuje A–Z, cyfry i spacje. Firmware normalizuje małe litery do wielkich; pozostałe znaki zgłasza jako nieobsługiwane. Przykład: `SOS` → `... --- ...`.

Proponowane ramkowanie: paczka nośnej START (10T), przerwa 3T, tekst Morse’a, przerwa 3T, paczka nośnej STOP (15T). Odbiornik rozpoznaje specjalne impulsy przed klasyfikacją kropek i kresek, kończy ostatni znak przy STOP i odrzuca błędne ramki. Jednostka T musi być jednakowa na obu stacjach. CRC i ACK będą rozszerzeniem protokołu, po uruchomieniu wersji podstawowej.

## Sprzęt i lista zakupów

Posiadamy już dwa mikrokontrolery FRDM-KL05Z, płytki stykowe i przewody połączeniowe. Poniższa lista obejmuje wyłącznie części potrzebne do pierwszego prototypu obu stacji, bez zapasów.

| Element | Ilość | Cena łącznie (orientacyjna) | Gdzie kupić |
|---|---:|---:|---|
| TSAL6200 – dioda IR 940 nm | 2 | 4,50 zł | [TME – wyszukaj TSAL6200](https://www.tme.eu/pl/katalog/?search=TSAL6200) |
| TSSP4038 – cyfrowy odbiornik IR 38 kHz | 2 | 13,50 zł | [Farnell](https://pl.farnell.com/vishay/tssp4038/ir-receiver-25m-0-4mw-m2-side/dp/2251441) |
| BC337 – tranzystor NPN | 2 | 2 zł | [TME – wyszukaj BC337](https://www.tme.eu/pl/katalog/?search=BC337) |
| Rezystor 100 Ω | 2 | 0,50 zł | [TME – rezystory](https://www.tme.eu/pl/) |
| Rezystor 1 kΩ | 2 | 0,50 zł | [TME – rezystory](https://www.tme.eu/pl/) |
| Kondensator ceramiczny 100 nF | 2 | 1 zł | [TME](https://www.tme.eu/pl/) |
| **Razem** | **12** | **ok. 22 zł** | |

Ceny szacunkowe z planu zakupów, niezweryfikowane na bieżąco; bez wysyłki i ewentualnych minimalnych ilości zamówienia. Na jedną stację przypada sześć elementów. Zakładamy również dostępność dwóch przewodów USB z transmisją danych.

Nie kupujemy wzmacniaczy, fotodiod BPW34 ani dodatkowych zasilaczy. TSSP4038 zawiera układ wzmacniający i demodulator.

### Połączenia jednej stacji – koncepcja

Nadajnik: 3,3 V → 100 Ω → anoda LED IR → katoda → kolektor BC337; emiter do GND; wyjście TPM/PWM przez 1 kΩ do bazy. Prąd i napięcia zweryfikować miernikiem.

Odbiornik TSSP4038:

| Wyprowadzenie odbiornika | Połączenie |
|---|---|
| VS (zasilanie) | 3,3 V z FRDM-KL05Z |
| GND | GND |
| OUT | Wejście cyfrowe GPIO KL05Z |
| Kondensator 100 nF | Między VS i GND, blisko odbiornika |

Wyjście OUT jest aktywne w stanie niskim: stan LOW oznacza wykrycie nośnej 38 kHz, HIGH – brak sygnału. Nie używamy ADC. Fizyczną kolejność nóżek sprawdzić w dokumentacji przed montażem.

Zasilanie 3,3 V pobieramy z wyprowadzenia 3.3V/VOUT płytki FRDM-KL05Z zasilanej przez USB; GND podłączamy do lokalnej szyny masy płytki stykowej. Nie podłączamy odbiornika do 5 V.

Zasilanie i sygnały zgodne z 3,3 V. Wspólna masa elementów w obrębie jednej stacji; nie potrzeba przewodu masy między stacjami. Piny dobrać po sprawdzeniu schematu posiadanej płytki i konfiguracji UART/GPIO/TPM.

## Oprogramowanie

- Firmware: C++, nagłówki CMSIS / środowisko zgodne z KL05Z i wymaganiami zajęć.
- Peryferia: GPIO, UART0, TPM (PWM 38 kHz), PIT/SysTick (odmierzanie czasu), przerwania GPIO.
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
| PWM i timer nadawania | GPIO, pomiar czasu i UART |
| GUI | Protokół odbioru |

Wspólnie: uzgodnienie interfejsów, integracja, testy i dokumentacja.

## Testy i kryteria zaliczenia

- Poprawny odbiór SOS, wszystkich obsługiwanych liter i cyfr oraz spacji.
- Przesłanie wiadomości w obu kierunkach.
- Zgodność tekstu i kodu Morse’a w GUI.
- Pomiar skuteczności transmisji przy różnych odległościach i oświetleniu (np. 10 prób dla każdego ustawienia).
- Odrzucenie niepoprawnej ramki i powrót do stanu gotowości.
- Brak zawieszania GUI podczas nadawania i odbierania.

Pierwsze próby: 10–30 cm, następnie 0,5 m, 1 m i 2 m. Cel projektowy: stabilna transmisja na 1–2 m w pomieszczeniu przy ustawieniu nadajników na odbiorniki. Zasięg nie jest jeszcze potwierdzony pomiarami.

## Dokumentacja

- [FRDM-KL05Z – NXP](https://www.nxp.com/design/design-center/development-boards-and-designs/general-purpose-mcus/frdm-development-platform-for-the-kinetis-kl05-and-kl04-mcus:FRDM-KL05Z)
- [TSSP4038 – datasheet](https://www.vishay.com/docs/82458/tssp4038.pdf)
- [TSAL6200 – datasheet](https://www.vishay.com/docs/81010/tsal6200.pdf)

Projekt edukacyjny. Firmware, GUI i schematy docelowe pozostają do wykonania.
