# Zaszyfrowany sejf na pulpicie Linux

Interaktywny poradnik krok po kroku do utworzenia zaszyfrowanego sejfu na pulpicie Linuxa z własną ikoną (SVG), przełącznikiem motywu (jasny/ciemny), dynamiczną ścieżką użytkownika oraz gotowymi plikami do pobrania (`sejf.svg`, `sejf.sh`).

## Strona online (GitHub Pages)

- **Live:** https://wwns.github.io/sejf-linux/

## Zawartość instrukcji

1. **Główna metoda (`gocryptfs` + FUSE + ikona pulpitu)** — automatyczne montowanie i odmontowywanie sejfu jednym kliknięciem z użyciem `zenity`.
2. **Szybka podmiana samej ikony** — dla osób, które mają już działający sejf.
3. **Jak działa FUSE** — wyjaśnienie zasady działania i tzw. „folderu wymiany”.
4. **Wariant zapasowy bez FUSE (`7z`)** — do środowisk takich jak Proxmox LXC bez dostępu do `/dev/fuse`.
5. **Diagnostyka i najczęstsze błędy** — rozwiązania typowych problemów.
6. **Uprawnienia `root`, Midnight Commander (`mc`) i aplikacje GUI**.

## Uruchomienie lokalne

Wystarczy otworzyć plik `index.html` bezpośrednio w przeglądarce lub uruchomić lokalny serwer HTTP:

```bash
python3 -m http.server 8080
```
