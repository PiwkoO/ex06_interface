# Interfejs sterujący: protokół, driver, testy

## Cel

Zaprojektować i zaimplementować nieblokujący interfejs sterujący urządzeniem zewnętrznym z własnym protokółem komend (ramkowanie + kontrola błędów), maszyną stanów i telemetrią. Zweryfikować zachowanie w testach funkcjonalnych i przeciążeniowych.

## Zakres
- Warstwy: shell/CLI → protocol → driver/HAL → device (symulator).
- Protokół: ramka STX | LEN | CMD | PAYLOAD | CRC (min. XOR albo CRC-8/16), timeout ramki, retry.
- Driver: ring buffer RX/TX, API nieblokujące, FSM odbioru (IDLE→IN_FRAME→CHECK→OK/ERR).
- Komendy minimum:
    - SET SPEED <0..100> lub SET POS <…>,
    - MODE <OPEN|CLOSED>,
    - STOP,
    - GET STAT (telemetria: drop, broken, last_error, ticks).
    - Kody odpowiedzi: ACK, NACK <reason>.

## Kroki
1. Specyfikacja (1 strona): format ramki, lista komend, kody błędów, timing (timeout na bajty i na ramkę).
2. Ring buffer + FSM: zaimplementuj RB oraz automat odbioru ramki (IDLE/IN_FRAME/CHECK/OK/ERR).
3. Driver TX/RX: API proto_send(cmd, payload, len), proto_poll(); w proto_poll dekoduj przychodzące ramki i wywołuj handler.
4. Symulator urządzenia: funkcje „sprzętowe” (np. device_set_speed, device_stop) + stan urządzenia, ograniczenia (clamp 0..100).
5. Telemetria: licz dropped, broken_frames, crc_errors, last_cmd_latency.
6. Testy:
    - Funkcjonalne: poprawne komendy → ACK i zmiana stanu.
    - Błędne: zły LEN/CRC, nieznane CMD, niepełna ramka → NACK / odrzucenie.
    - Obciążeniowe: burst 200 ramek, pomiar dropped i latencji.
7. Ergonomia: CLI/shell do wstrzykiwania komend, log „RX→FSM→EVENT→TX”.

Artefakty do oddania
- protocol.md (format, kody błędów, timing).
- Kod: ringbuf.*, protocol.*, device.*, main.c.
- REPORT.md: logi z 3 kategorii testów + krótkie wnioski.