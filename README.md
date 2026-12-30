# mini-zombie-survival

Kooperacyjna gra survival z zombie w przeglądarce (three.js). Masz 8 × 8 km lasów i dolin, zadania zamiast fal, własny obóz i do 8 graczy przez WebRTC. Zaczynasz z kijem baseballowym i pistoletem z małym zapasem amunicji; resztę broni, amunicję i noktowizor (w bazach wojskowych) trzeba znaleźć. Celem jest ewakuacja helikopterem po trzech kontaktach z wieży radiowej. Gra zapisuje się sama w przeglądarce, więc można do niej wrócić.

## Pliki

| Plik | Do czego |
|---|---|
| `index.html` | cała gra |
| `heightmap.js` | teren (wygenerowany z `assets/heightmap.webp`) |
| `assets/heightmap.webp` | źródłowa mapa wysokości |
| `tools/build_heightmap.py` | generator `heightmap.js` |
| `backup/index-fale.html` | stara wersja z falami (niepotrzebna do gry) |

Do działania gry wystarczą **`index.html` i `heightmap.js`** w jednym folderze.

## Granie lokalnie

Uruchom prosty serwer w folderze gry (potrzebny przynajmniej do gry przez sieć):

```powershell
python -m http.server 8123
```

Następnie otwórz http://localhost:8123.

## Grafika

Podczas gry naciśnij **F8**, aby przełączyć tryb rozszerzony i oszczędny. Przeglądarka zapamiętuje wybór. Jeśli obraz się zacina, użyj trybu oszczędnego. Skraca on zasięg podszytu i wyłącza dodatkowe efekty ekranowe.

Tryb rozszerzony wymaga WebGL 2 z obsługą buforów HDR (`EXT_color_buffer_float`). Gra automatycznie wybiera tryb oszczędny, gdy ta funkcja jest niedostępna.

## Publikacja na GitHub Pages (za darmo)

Na darmowym koncie GitHub Pages działa tylko z **publicznego** repozytorium, więc kod gry będzie widoczny dla wszystkich.

### Sposób 1: przez stronę GitHuba (bez instalowania czegokolwiek)

1. Zaloguj się na https://github.com i utwórz nowe repozytorium (**New repository**), np. `mini-zombie-survival`, jako **Public**.
2. W repozytorium wybierz **Add file → Upload files** i przeciągnij `index.html` oraz `heightmap.js`. Opcjonalnie dodaj `README.md`, `assets/` i `tools/`. Kliknij **Commit changes**.
3. Wejdź w **Settings → Pages**. W **Build and deployment** ustaw *Source: Deploy from a branch*, gałąź `main`, folder `/ (root)` i kliknij **Save**.
4. Po 1–2 minutach gra będzie pod adresem `https://TWOJ-LOGIN.github.io/mini-zombie-survival/`. GitHub pokaże go na tej samej stronie ustawień.

Aktualizacja: wgraj nowy `index.html` tak samo jak w kroku 2. Strona odświeży się sama po minucie.

### Sposób 2: z wiersza poleceń (git + GitHub CLI)

Potrzebne są `git` i `gh`. Najpierw zaloguj się poleceniem `gh auth login`, potem w folderze gry uruchom:

```powershell
git init
```

```powershell
git add index.html heightmap.js README.md .gitignore assets tools
```

```powershell
git commit -m "mini-zombie-survival"
```

```powershell
git branch -M main
```

```powershell
gh repo create mini-zombie-survival --public --source . --push
```

```powershell
gh api -X POST "repos/{owner}/{repo}/pages" -f "source[branch]=main" -f "source[path]=/"
```

Kolejne wersje publikujesz tak:

```powershell
git commit -am "Nowa wersja"
```

```powershell
git push
```

## Gra ze znajomymi

- **Stwórz grę co-op** w menu. Gra dostaje 4-znakowy kod (widać go w lewym górnym rogu i w pauzie).
- Znajomi wpisują kod i klikają **Dołącz** albo wybierają twoją grę z listy **Otwarte gry**. Na liście jest tylko wtedy, gdy przy zakładaniu zaznaczysz „pokaż moją grę w lobby”.
- Host liczy cały świat. Gdy zminimalizuje grę, u reszty wszystko zwalnia, a gdy wyjdzie, gra się kończy.
- Do zestawiania połączeń gra używa darmowego serwera PeerJS (0.peerjs.com), a biblioteki ładuje z unpkg.com. Potrzebny jest więc dostęp do internetu.

### Gdy znajomy nie może się połączyć

Zwykle połączenie idzie bezpośrednio (w HUD: „ping … (bezpośrednio)”). Za internetem mobilnym, w sieciach firmowych albo za NAT-em operatora potrzebny jest **serwer TURN**, który przekazuje ruch:

1. Załóż darmowe konto u dostawcy TURN, np. metered.ca (Open Relay) albo Cloudflare Calls.
2. W `index.html` znajdź `const NET_CONFIG` i:
   - dopisz serwer do `iceServers`: `{ urls: 'turn:ADRES:3478', username: '...', credential: '...' }`,
   - **albo** wpisz w `turnCredentialsUrl` adres, który zwraca listę serwerów ICE (metered.ca daje taki adres z kluczem API).
3. Opublikuj nową wersję. W HUD klienta pojawi się wtedy „(przez TURN)”, gdy połączenie idzie przez przekaźnik.

Dane TURN wpisane do gry są widoczne dla każdego gracza. Używaj konta z limitem ruchu przeznaczonego tylko dla tej gry.

## Dla twórcy

- `index.html?debug` w adresie włącza tryb testowy: informacje o świecie w konsoli i pomocnicze funkcje w `window.__game` (teleport, wymuszenie zadania, strzał bez blokady myszy itp.).
- `START_WEAPONS` w `index.html` (teraz `[0, 1]`: kij i pistolet) to bronie na start; numery jak na liście broni minus 1. Zapas amunicji na start i maksimum ustawiają pola `start` i `max` w `WEAPONS`.
- Nowy teren z obrazka (jasne = wysoko):

```powershell
python tools/build_heightmap.py --size 1024 --world 8000 --relief 450
```

Po zmianie świata albo protokołu sieci zmień `NET_PREFIX` w `index.html` (np. na `mini-zombie-survival-v2-`), żeby stare i nowe wersje gry nie łączyły się ze sobą.
