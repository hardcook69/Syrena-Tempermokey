---
name: syrena-api
description: Use when writing, debugging or reviewing code that calls the Syrena DPS system API (hosts apedps01 / ttapedps01, ports 5000/5005/5010/5020/5070) — Python scripts, Tampermonkey userscripts, reports. Covers which service/port owns an endpoint, login and token, paged lists, Europe/Warsaw date ranges, enum codes (statuses, types), known traps, and how to look up any of the 776 endpoints in docs/syrena_api.txt.
---

# Syrena API

Źródło prawdy: `docs/` w repo **hardcook69/Skrypty-syrena-python**:
- `docs/README.md` — indeks: rozdziały i tabela *wszystkich* endpointów (metoda, ścieżka → strony PDF).
- `docs/syrena_api.txt` — pełny tekst PDF (726 stron), strony rozdzielone `\f`. Strona N = element `N-1` po `split('\f')`.
- `docs/slowniki.json` — 30 enumów: `{"slowniki": {"Nazwa": {"pola": [...], "kody": {"1": "..."}, "uwaga": ...}}}`.
- `docs/syrena_api.pdf` — 21 MB, nie czytaj; tekst jest w `.txt`.

Dokumentacja jest odtworzona z crawlera i kodu klienta, nie od producenta. Gdy LAN mówi co innego — wygrywa LAN, popraw dokumentację.

## Jak znaleźć endpoint
```bash
D=docs   # albo ścieżka do klonu Skrypty-syrena-python/docs
grep -n 'medicine-dosage' $D/README.md                       # strony PDF dla ścieżki
python3 -c "import sys;t=open('$D/syrena_api.txt',encoding='utf-8').read().split('\f');[print(t[int(p)-1]) for p in sys.argv[1:]]" 464 465
```
Opis endpointu zaczyna się od `NNN. METODA /api/...` i bywa przecięty końcem strony — czytaj też następną.
Poza tym repo: `git clone --depth 1 https://github.com/hardcook69/Skrypty-syrena-python` (nie ściągaj txt przez contents API w JSON — ma 1,5 MB, limit to 1 MB; użyj nagłówka `Accept: application/vnd.github.raw`).

## Serwisy i porty
| Serwis | ApiKind (Angular) | Port | Co tam jest |
|---|---|---|---|
| auth | Common | 5010 | token, użytkownik, organizacja, słowniki, katalog leków, logo |
| employee | Administration | 5000 | mieszkańcy (`/api/service-panel/beneficiary/…`), pracownicy, budynek, EKD |
| care | Care | 5020 | obserwacje, psycholog, leki, recepty, wizyty, choroby, bliscy, zlecenia, pomiary, spotkania |
| shift | WorkArrangement | 5070 | zadania, kalendarz, plany IPWM, usługi, grafik, nieobecności, dyżur, higiena |
| warehouse | WarehouseManagement | 5005 | magazyn (tylko JSON na 5005; 4209 = SPA HTML, 5080 milczy) |

Hosty: `apedps01.bzmw.gov.pl` (dokumentacja, sondy) i `ttapedps01.bzmw.gov.pl` (userscripty w Syrena-Tempermokey). Jeden skrypt = jeden host; `@match` i adres API muszą się zgadzać.

## Logowanie
```
POST http://<host>:5010/api/authentication/token
{"login":"…","password":"…"}
→ {"accessToken":"…","organizations":[{"id":1,"name":"…"}]}
```
- Token dalej w `Authorization: Bearer <token>` na *każdym* porcie (+ ciasteczka `token`, `keep-auth`, jeśli serwer je ustawił).
- Token bywa też w `access_token`/`token`/`jwt`/`idToken` albo zagnieżdżony w `data`/`result`/`payload`.
- Organizacja domyślna: id `1`, inaczej pierwsza z listy.
- JWT niesie `functionalities` (FunctionalityType). Brak 56 → 403 na obserwacjach psychologa. Nie obchodź tego.
- **Jeden token na sesję.** Równoległe logowania blokują odpowiedzi logowania.
- Userscript w przeglądarce nie loguje się sam — przechwytuje token z `XMLHttpRequest.setRequestHeader` strony (wzór: `ObserwacjeSkrot.user.js` w Syrena-Tempermokey).
- Hasła i tokeny nigdy w repo ani w logach.

## Listy i okresy
- `/paged` zwraca `{"results":[], "totalNumberOfRecords":N, "pageNumber":1, "pageSize":500}`. Pobieraj dalej, dopóki pobrane < total i strona pełna.
- Okres: `Europe/Warsaw`, przedział `[start, end)`. „Dziś” 7.10.2026 to `plannedStartTime=2026-10-06T22:00:00.000Z&plannedFinishTime=2026-10-07T22:00:00.000Z` (zimą `T23:00`). Licz z `zoneinfo`, nigdy „UTC dzisiaj”. Czas serwera: `GET /api/app-diagnostic/server-date-time`.
- Nazwy ze słowników: `GET /api/dictionary-value/by-dictionary-kind/{kind}`; etykieta w `name`, a gdy puste — w `content`.
- Timeout pojedynczego GET: 20 s. Brak odpowiedzi ≠ zero wyników.

## Najczęstsze kody (pełne: `slowniki.json`)
- `visitorType`: 1 rodzina, 2 interesant, **3 mieszkaniec**, **4 pracownik**, 5 przedst. ustawowy, 6 znajomy
- `BeneficiaryStatus`: -1 nieznany, **1 aktywny**, 2 nieaktywny, 3 oczekujący (nie „w domu”), 4 odrzucony, 5 przyjęty, 6 wnioskodawca
- `TaskStatus`: 1 anulowane, 2 do przypisania, 3 do wykonania, 4 odrzucone, 5 w trakcie, 6 wykonane, 7 zaakceptowane
- `OrderType`: 1 ćwiczenie, 2 opatrunek, 3 pieluchomajtki, **4 podanie leku**, **5 pomiar**, 6 zabieg, 7 zajęcie
- `PlanKind`: 1 adaptacyjny, 2 kwalifikacyjny, 3 operacyjny, 4 przyjęcia, 5 wsparcia (IPWM), 6 pracowniczy, 7 administracyjny
- `eventKind` (EKD): 1 wejście, 2 wyjście, 3 przejście · `AbsenceType`: 1 nieobecność, 2 delegacja, 3 urlop · `ShiftType`: 1 praca, 2 urlop, 3 zwolnienie

## Pułapki (potwierdzone)
- **Nigdy bez daty**: `GET /api/task/by-organization-id` (pełny, bez `/paged`) i bez `plannedStartTime/FinishTime` — setki tysięcy wierszy, timeout.
- `/api/task/deleted/by-organization-id/paged` ignoruje daty i oddaje całą historię — nie wołaj.
- EKD `/api/identity-card-event/…` nie filtruje dat po stronie API (~775 tys. zdarzeń). Tylko `/paged`, filtruj `accessTime` u siebie. Ten sam czytnik + osoba w ciągu 5 s = echo, jedno przejście.
- Plany: bez `visitorType=3` lista IPWM jest pusta; `serviceDefinitions` tylko w `GET /api/plan/{id}?withServiceDefinitions=true`.
- Lista spotkań nie ma uczestników → `GET /api/meeting/{id}`. Lista dyżurów nie ma `reportBody` → `GET /api/daily-shift-report/{id}`.
- `BeneficiaryListItem` nie ma salda → `GET /api/service-panel/beneficiary/{id}`. 204 na karcie osoby nie znaczy „brak danych” — ponów.
- Magazyn: pierwszy HTML albo timeout = serwis niedostępny, nie dobijaj reszty ścieżek.

## Zapisy (POST/PUT/DELETE)
Dokumentacja opisuje 283 operacje zapisu (105 POST, 113 PUT, 65 DELETE) (katalog: ostatnia sekcja txt, ok. str. 700–725). To żywe dane mieszkańców DPS.
- Nowy zapis najpierw na środowisku testowym (zapytaj użytkownika, który host nim jest), nigdy od razu na danych produkcyjnych.
- Nigdy nie wołaj (efekty uboczne): `GET /api/task-executor/populate`, `GET /api/daily-shift-report/data`, `POST /api/data-entry`, `POST /api/beneficiary/resident-death/{id}`, `POST /api/authentication/{change,reset,set}-password`, `POST /api/order/{addMany,list,set-completed/{id}}`.
- W repo i przykładach tylko zmyślone nazwiska, nigdy prawdziwe PESEL/dane mieszkańców.
