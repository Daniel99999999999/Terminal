# Przesuwany ekran terminala i klawiatura — wymagania 03.12.2026

Stan: zapis wymagań i analiza obecnego kodu, bez implementacji nowego firmware.
Na płytce pozostaje odebrana v0.3.12. Użytkownik zapowiedział linki do podobnych
rozwiązań; układ klawiatury i szczegóły interfejsu pozostają do wyboru po ich analizie.

## Wymagania użytkownika

- Przesuwanie widoku palcem w lewo/prawo oraz w górę/dół.
- Dłuższy tekst ma być dostępny poza szerokością fizycznego LCD. Krawędź widocznego
  okna nie może powodować zawijania ani zmieniać układu ekranu VT100.
- Przesunięty ekran VT100 nadal przyjmuje dane i odświeża zmieniające się wartości.
  Sam gest przesunięcia nie może automatycznie zamrażać takiego ekranu.
- Obszar ekranu i historia mają jawne, skończone limity pamięci i przesuwania.
- Prosta klawiatura ekranowa umożliwia wysyłanie podstawowych komend do badanego
  urządzenia przez UART1 i połączone HC-05. UART2 pozostaje nieaktywny.

## Co trzeba zmienić w obecnym kodzie

`screen.c` tworzy model o wymiarach fizycznego okna: touch ma 40 kolumn i 27
wierszy. Sam model `terminal.c` dopuszcza do 160 kolumn i 64 wierszy, ale te
limity nie oznaczają zarezerwowanej pamięci ani bezpiecznej konfiguracji runtime.

`touch_ui.c` rozpoznaje ruch pionowy i włącza przy nim PAUZĘ. Ruch poziomy tylko
anuluje tapnięcie. Nowy widok powinien mieć osobne przesunięcia X/Y i ograniczać
je do wymiarów modelu minus rozmiar widocznego okna. Przesunięcie nie zmienia
współrzędnych kursora, regionów przewijania ani działania komend VT100.

Historia logów i aktualny ekran VT100 wymagają osobnych zasad nawigacji. Pauza
logów pozostaje użyteczna; panning aktywnego ekranu nie powinien tworzyć jego
zamrożonej kopii. Samo wystąpienie ESC/SGR nie rozstrzyga rodzaju widoku, bo
zwykłe logi również używają kolorów. Wybór sposobu przełączania nawigacji
pozostaje elementem projektu UI; parser ANSI nadal działa automatycznie.

Domyślne `wrap=true` w modelu oraz obsługiwane DECAWM dotyczą prawej krawędzi
**modelu**, a nie okna TFT. Docelowo trzeba ustalić ustawienie zawijania na tej
logicznej krawędzi i zachowanie po jej przekroczeniu. Przesuwanie nie daje
nieskończenie długiego wiersza. Nie wolno przy tym zmieniać interpretacji
odebranych współrzędnych VT100 zależnie od położenia widoku.

## Budżet pamięci — propozycje, nie zatwierdzone ustawienia

Obecna komórka zajmuje 12 B: znak Unicode, kolor tekstu z atrybutami i kolor tła.
W v0.3.12 są dwa ekrany modelu, kopia pauzy, cache renderera i historia kołowa.
Historia 128 × 40 to 5120 komórek, czyli 61 440 B (60 KiB), nie surowe bajty UART.
Wszystkie pięć buforów zajmuje łącznie 113 280 B; kolejki, zadania i DMA są osobno.

Przy oddzieleniu cache renderera 40 × 27 od wymiarów modelu:

| Wariant | Model | Historia | Pięć buforów | Przyrost względem v0.3.12 |
| --- | --- | --- | ---: | ---: |
| Obecny | 40 × 27 | 128 × 40 | 113 280 B | 0 B |
| Propozycja oszczędniejsza | 80 × 32 | 64 × 80 | 166 560 B | 53 280 B |
| Zachowanie 128 wierszy historii | 80 × 32 | 128 × 80 | 228 000 B | 114 720 B |

Warianty zachowują dwie strony modelu i jedną pełną kopię pauzy. W każdej
pozycji tabeli są zatem trzy bufory model_cols × model_rows, cache 40 × 27
oraz model_cols × history_rows, po 12 B na komórkę.

W ostatniej próbie v0.3.12 odnotowano wolny heap 148 744 B
([wynik](logs/2026-11-17_v0.3.12_panel_result.json)). Sam przyrost drugiego
wariantu pozostawiłby szacunkowo tylko 34 024 B przed dodaniem TX/klawiatury.
To nie jest pomiar przyszłego firmware ani największego wolnego bloku.
80 × 32 i historia 64 wierszy to punkt wyjścia do rozważenia, nie zgoda na
zmniejszenie obecnego limitu 128. Ostateczny wariant wymaga bilansu alokacji,
rezerwy heap i testu przepełnienia. Profil touch używa teraz wewnętrznego RAM;
nie zakładać sprawnego startu PSRAM ani ponownie przypisywać GPIO16/17.

## Klawiatura i próby po implementacji

Proponowany zakres do dopasowania do przykładów użytkownika: litery, cyfry,
podstawowa interpunkcja, spacja, Backspace, Enter, Esc, Tab i strzałki. Trzeba
ustalić edycję całej komendy lub wysyłanie każdego klawisza oraz CR/CRLF.
`uart_input.c` konfiguruje TX32, ale obecnie nie udostępnia nadawania z UI.
Nadawanie wymaga ograniczonej kolejki i obsługi poza zadaniem rysującym ekran;
otwarcie klawiatury nie może zatrzymywać odbioru ani zmieniać wymiarów VT100.

Próby: długi wiersz i oba skraje X; wszystkie granice X/Y; aktualizacja wartości
w przesuniętym widoku i poza nim; kursor, kasowanie, regiony i ekran alternatywny;
nadpisanie historii podczas długiej pauzy bez utraty obsługi gestów; współbieżny
RX/TX, pełna kolejka TX, brak połączenia, zamknięcie klawiatury i powrót do widoku.
Znany błąd zakresu historii po długiej PAUSE w v0.3.12 nadal nie jest naprawiony.

Kolejność dla późniejszej zmiany kodu: kompilacja, nowa wersja i commit/push,
testy programowe oraz osobny zapis wyników. Upload i test COM dopiero na zlecenie.
