# Plan kolejnych etapów i kryteria odbioru

**Nowe wymagania 03.12.2026:** przewijanie widoku także w poziomie, skończony ekran wirtualny większy od TFT, aktualizowanie przesuniętego ekranu VT100 bez automatycznej PAUZY oraz klawiatura ekranowa nadająca przez UART1/HC-05. [Analiza i budżet RAM](VIEWPORT_KEYBOARD_PLAN.md). Użytkownik zapowiedział przykłady/linki do klawiatury. Wymiary modelu, pojemność historii, sposób wyboru nawigacji i układ klawiatury są propozycjami do dopracowania, nie nową implementacją. Firmware nadal v0.3.12; bez uploadu ani otwierania COM.

**Odbiór17.11.2026 / v0.3.12 zakończony:** firmware wgrane, użytkownik potwierdził duży pasek, pauzę/gesty/WZNOW, CAL i kontrolkę niebieska→szara→niebieska z STATE35. COM14:3821 B bez strat, CRC zgodne. NVS odtworzone także po ręcznym resecie; T_CS33/STATE35. [Wynik](logs/2026-11-17_v0.3.12_panel_result.json). Porty wolne. Pozostaje osobny błąd anchor historii podczas długiej PAUSE po nadpisaniu starej zawartości; ostatnie dane są zachowane i dostępne po WZNOW. Nie rozpoczynać samodzielnie nowego etapu po zakończonej próbie. Starsze oczekiwania na test paska niżej są historyczne.

**Aktualizacja17.11.2026 / v0.3.12:** fizyczny test nadpisania bufora zaliczony:512 wierszy,15360 B bez strat, dokładne krańce BUF0485…0512 i BUF0357 potwierdzone przez użytkownika. Pauza/gesty/WZNOW v0.3.11 działają, lecz mały napis utrudnia trafienie. Zlecono graficzny pasek z WZNOW, kalibracją i kontrolką BT. [Nowy układ](TOOLBAR_v0.3.12.md):24 px,40×27 tekstu, STATE GPIO35 HIGH włączone po potwierdzeniu podłączenia i3,24 V. T_CS jest naP33, STATE naP35; użytkownik poprawił luźne przewody i potwierdził działający sprzęt. Kompilacja i publikacja przed kontrolami; później osobny zapis wyników, nowy upload tylko na zlecenie. COM5/COM14 wolne. Pozostałe kryteria: wygoda nowych przycisków, stan kropki przy łączeniu/rozłączeniu i poprawa zakresu przewijania podczas długiej PAUSE po nadpisaniu całej dawnej historii. Ostatni punkt nie został zmieniony w etapie paska.

**17.11.2026 / v0.3.11:** gesty obu kierunków potwierdzone przez użytkownika; transmisja937 wierszy bez strat i limit historii128 sprawdzone. [Raport](SCROLL_TEST_2026-11-17.md). Zmieniono obsługę na tapnięcie w tekst → PAUZA, WZNOW → LIVE, powiększono pole WZNOW/CR do24 px. Kompilacje SUCCESS, po publikacji `7e22aab` regresje kalibracji/UI, ekranu i historii PASS; stary kod odtwarza zgłoszony błąd WZNOW. Wyniki zapisane osobno. Nowego firmware nie wgrywano. Próba panelu po jego wgraniu: pauza samym tapnięciem podczas strumienia, ponowne tapnięcie bez wznowienia, gesty obu kierunków, WZNOW, zachowanie odbioru i obrazu po nadpisaniu historii. Nie kasować kalibracji NVS. COM5/COM14 zamknięte. Poniższe zapowiedzi rozpoczęcia testów są historyczne.

**Potwierdzenie17.11.2026:** LCD działa na P4 według użytkownika. Wracamy do fizycznej próby IRQ XPT2046 i historii128 wierszy: ciąg numerowanych logów przez COM14, gest w dół/starsze i w górę/nowsze, PAUZA/WZNOW podczas ciągłego odbioru, gesty nad paskiem bez przypadkowych przycisków. Testy programowe przeszły; próba panelu jeszcze niezaliczona. Kalibracja ukończona wcześniej i zachowana w NVS; nie zaczynać jej od nowa bez potrzeby. Wiadomość o działaniu P4 była pytaniem o dotychczasowy stan — bez automatycznego uruchamiania portów.

**Nowsze zlecenie17.11.2026 / v0.3.10:** użytkownik wybrał zmianę pinu zamiast dalszych pomiarów P21. LCD SPI CS teraz **GPIO4/P4**; usunięta nieużywana rezerwa EN podświetlenia, LED na3,3 V. Skompilować i opublikować zmianę przed kontrolami; wyniki zapisać osobno. Nowy pinout wymaga przepięcia samego CS przy wyłączonym zasilaniu oraz v0.3.10 `esp32dev_touch`. Upload na zlecenie; dopiero potem sprawdzić powitanie i terminal po resecie, następnie gesty. Dotychczasowe pytanie o rezystancję P21 nie blokuje tej zmiany. Wyniki w STATUS; brak deklaracji naprawy LCD.

**Aktualizacja po nowym zgłoszeniu16.11.2026:** v0.3.9 touch już potwierdzona na płytce przez COM5. Aplikacja rusza, LCD nadal biały. [Dane](LCD_WHITE_v0.3.9.md): VCC/RESET około3,25 V, CS około0 V. Przewód CS odłączony; podczas wymuszonego HIGH w ROM użytkownik mierzy5 mV na zgłoszonym GPIO21, kontrolnie3V3=3,257 V, podczas gdy cyfrowe wejście podąża za LOW/HIGH. Teraz zidentyfikować dokładny punkt pomiarowy i połączenie wyprowadzenia z GPIO21. Nie uznawać GPIO za uszkodzone ani nie zmieniać pinoutu bez tej weryfikacji. Próba ROM zakończona i COM5 zamknięty; brak nowego uploadu. Próby gestów odłożone do odzyskania obrazu. Poniższy zapis o v0.3.8/testach później opisuje poprzedni etap.

**Etap przygotowany w v0.3.9 — IRQ dotyku i przewijanie gestami.** [Audyt LCD i obsługa](LCD_INIT_AUDIT_v0.3.9.md): IRQ GPIO36 budzi zadanie, bez odczytów ADC/GPIO w spoczynku; podczas kontaktu zadanie mierzy ruch. Historia128 wierszy i kopia pauzy, gest pionowy w dowolnym miejscu terminala, WZNOW wraca do LIVE. Kompilacja/testy programowe w STATUS. Na polecenie użytkownika próby fizyczne później: nie wgrywać ani nie otwierać COM5/COM14 w tej zmianie. Płytka nadal v0.3.8. Do odbioru: stabilny start LCD i LCD_REG, brak bezczynnych próbek dotyku, gesty nad całym ekranem bez przypadkowego PAUZA/CR/CAL, przepełnienie historii i powrót LIVE podczas ciągłego UART.

**Wybrany następny etap — 15.11.2026:** XPT2046 i kalibracja, zamiast historii przewijania. Obrót LCD 3 zaakceptowany; bez dalszych opisów narożników. [Połączenia i procedura pięciu punktów](TOUCH_CALIBRATION_v0.3.0.md). XPT2046 jest podłączony; użytkownik ukończył pełną kalibrację w v0.3.5. W v0.3.6 odtworzenie mapy sprawdzono po aktualizacji; do odbioru pozostaje wygoda ponownego pomiaru i obsługi gestów z poprawioną tolerancją braków ADC. Odbiór HC-05 na UART1 ma działać także podczas kalibracji; kryteria: niezależna walidacja, poprawny znacznik dotyku, powrót do terminala i odtworzenie ustawień po resecie. Kompilacja i testy programowe nie zastępują tych prób fizycznych.

**Aktualne polecenie 15.11.2026 / v0.2:** badane urządzenie wysyła logi przez HC-05 master do slave przy UART1 TX32/RX34 ESP32; to UART1 zasila TFT. UART2 i most wyłączone, telefonu nie ma. [Nowy runtime](REWRITE_v0.2.0.md), faktyczne wyniki w STATUS. Starsze etapy poniżej opisują poprzedni projekt i nie zmieniają tego toru danych.

## Aktualizacja 15.11.2026 — alternatywy TFT i przyszłe SD

- Wybrać jeden [profil i pinout TFT](TFT_PROFILES_v0.1.12.md). Nowy ILI9341 SPI + XPT2046 ma potwierdzone przez użytkownika VCC/LED 3,3 V. Zweryfikować fizycznie wzór kolorów/tekst/ANSI oraz reakcję dotyku RAW, następnie dodać kalibrację i UI. Dotychczasowe odłożenie panelu rezystancyjnego dotyczy tylko shielda I80.
- Stary I80: brak podświetlenia nawet przy samym 5V/GND; identyfikacja i pomiary toru LED nadal otwarte. Dodanie profilu SPI nie potwierdza sprawności ani uszkodzenia starego LCD.
- **Przyszła funkcja zlecona do zapamiętania: zapis na karcie SD.** Zakres, SDSPI/FATFS, kolejki, wymagania i kryteria testów w [FUTURE_SD](FUTURE_SD.md). Nie ma jeszcze kodu zapisu ani przydziału CS.
- Kod kompilować przed commitem; nowszą wersję opublikować przed testami zgodnie z poleceniem użytkownika. Kontrole po publikacji zapisać oddzielnie. Bez automatycznego uploadu.

Poniższy plan zachowuje historię poprzednich etapów i shielda I80.

## Etap A — wbudowany Bluetooth: diagnoza zamknięta decyzją użytkownika

Oryginalny akceptor Espressif i ostatni wariant pełnej kalibracji RF pozostają niewidoczne na Samsungu. Windows na ostatnim wariancie zestawia ACL, ale po 30,13 s następuje LMP timeout 0x22, bez potwierdzonego AUTH/SPP. Nie ustalono przyczyny. Szczegóły i logi w [STATUS](STATUS.md) oraz [porównaniu kodu](BT_CODE_COMPARISON_2026-11-03.md).

**Nie wykonywać kolejnych prób wewnętrznego BT bez nowego polecenia użytkownika.** Wybrano HC-05; aktualny priorytet to TFT. Ostatni ref-fullcal-6.0.1 pozostaje na płytce do następnego uploadu.

## Etap B — identyfikacja shielda LCD (bieżący priorytet)

**Decyzja 13.11.2026:** TFT na razie bez dotyku. Obowiązuje [wspólny przydział HC-05 + LCD](PIN_ASSIGNMENT_HC05_TFT.md), nadal wymagający pomiarów PCB i napięć. Dawne rezerwy ADC oraz tabela samego LCD są historyczne.

- Użytkownik ma multimetr. Wykonać pierwsze cztery pomiary VCC U2/U3 → 3V3/5V na odłączonym shieldzie, zgodnie z [procedurą](TFT_BRINGUP.md). Wyniki w [arkuszu](TFT_MEASUREMENTS.csv).
- Zweryfikować stany startowe GPIO0/5/15 nowego planu, w szczególności CS nieaktywne podczas BOOT/uploadu przy RD0=LOW. Nie łączyć niezbadanych poziomów shielda z ESP32.
- Nie uruchamiać dotyku ani nie dokładać przewodów osi. Jeśli osie są fabrycznie wspólne z LCD, uwzględnić to przy mapowaniu i przyszłym powrocie do dotyku.
- Odczytać dostępne oznaczenia układu LCD lub bezpiecznie odczytać ID po określeniu torów 8080 i poziomów napięć.
- Rozrysować D0–D7, WR, RD, CS, DC/RS, RST, podświetlenie, VCC/GND oraz sterowanie HC245; dopiero potem zatwierdzić fizyczne połączenia według planu GPIO ESP32-WROVER.
- **Kryterium odbioru:** potwierdzony kontroler, tabela połączeń poparta pomiarem, brak 5 V na GPIO ESP32.

## Etap C — test grafiki I80 (w ESP-IDF)

- Wydzielić `lcd_bus.c/.h` i `lcd_panel.c/.h`; dobrać sterownik **po** identyfikacji LCD.
- Przetestować reset, inicjalizację, wypełnienia kolorami, test wzoru RGB565 i obrót; transfer przez I80 + DMA, bez pełnoekranowych blokad.
- Bufor DMA w INTERNAL DMA RAM, opcjonalnie framebuffer w PSRAM, odświeżanie obszarów zmienionych.
- **Kryterium odbioru:** powtarzalne testy kolorów i poprawny obraz bez zawieszania BT/UART.

## Etap D — dotyk 4-wire

Odłożony decyzją z 13.11.2026. Nowy wariant nie rezerwuje GPIO32/33 dla panelu; wznowienie wymaga ponownego bilansu, ewentualnie zewnętrznego kontrolera.

- Pomierzyć X+/X−, Y+/Y−, zmapować do shielda i sprawdzić potencjalny współdział z magistralą LCD.
- Zaimplementować stan wyjść i odczyt ADC z filtrowaniem, kalibrację i wykrywanie kliknięcia / gestów.
- **Kryterium odbioru:** poprawne i powtarzalne współrzędne w testowym UI.

## Etap E — HC-05 na osobnym UART1

- Zidentyfikować moduł i płytkę nośną, poziomy UART/zasilanie, nastawy baud oraz ewentualny STATE.
- Pierwszy etap: RXD→GPIO32, TXD→GPIO34, GND i zasilanie dobrane do nośnika. Plan obejmuje późniejszy STATE35 i warunkowy KEY12, przy zachowaniu UART2 TX25/RX26, konsoli USB i debug LED na GPIO2; GPIO16/17 zajęte PSRAM.
- Użytkownik potwierdził ZS-040 i AT przez EN. Przed EN/KEY12 zabezpieczyć fabryczny strap VDD_SDIO; określić obciążenie, poziomy oraz sekwencję sterowania z ESP32 i potrzebę restartu/zasilania do pełnego AT. STATE i dodatkową LED sprawdzić oddzielnie; nie obciążać wyjścia STATE diodą bezpośrednio.
- Wydzielić transport nieblokujący UART1 i sprawdzić telefon ↔ UART2 oraz sygnalizację LED. [Szczegóły](HC05_INTEGRATION.md).
- **Kryterium odbioru:** sparowanie HC-05 i stabilny przesył w obu kierunkach przy równoległej pracy TFT.

## Etap F — funkcje terminala

- W v0.1.10 dodano `terminal.c/.h`, `ansi_parser.c/.h` i adapter kolejki `terminal_view.c/.h`: domyślnie biały/czarny, automatyczne sterowanie strumieniem, podzbiór ANSI/VT100 i kolorów xterm. [Dokładny zakres](TERMINAL_EMULATION.md). Model jest testowalny bez LCD; fizyczne wyświetlanie nadal wymaga etapu B/C.
- Dodać renderer TFT respektujący kolory/atrybuty/kursor i zmienione komórki, następnie scrollback. Siatkę/font/viewport dobrać do ustalonego kontrolera i wymiarów.
- Tryb telefon ↔ UART oraz lokalny ekran, historia, status linii i nastawy 9600–115200, CR/LF.
- Testy funkcjonalne: ANSI CSI, CR/LF/BS, zawijanie, scrollback, długie bloki danych, brak gubienia bajtów (o ile przepływ/limity poprawnie ustawione).
- **Kryterium odbioru:** dwukierunkowa stabilna komunikacja z urządzeniem docelowym i responsywny UI.

**Zasada:** nie realizować całego planu w jednym patchu. Każdy etap powinien zakończyć się logiem, kryteriami i aktualizacją `docs/STATUS.md`.
