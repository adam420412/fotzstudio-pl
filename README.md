# fotzstudio.pl — domena nadawcza pod cold mail

Strona wizytówkowa dla domeny, z której wychodzi cold mail. **Pusta domena to sygnał spamu**, dla filtra i dla człowieka: około jedna trzecia odbiorców cold maila wpisuje domenę nadawcy w przeglądarkę, żeby sprawdzić, kto do nich pisze.

> **Dlaczego nie wysyłamy z fotz.pl:** fotz.pl to jedyny kanał, który przynosi ruch za darmo (pozycja 1 w Google na „strony internetowe Poznań", 19 100 wyświetleń miesięcznie). Cold mail z tej domeny oznacza, że przy pierwszej większej fali zgłoszeń spamowych reputacja nadawcy leci w dół, a wraz z nią dostarczalność ofert, faktur i korespondencji z klientami. To jedyny nieodwracalny błąd w całym planie 90 dni.

---

## Stan na 20.08.2026

| | |
|---|---|
| Domena `fotzstudio.pl` | **WOLNA** — sprawdzone w rejestrze NASK (RDAP), brak wpisu |
| Rejestrator pozostałych domen FOTZ | **OVH SAS** (tam jest `fotz.pl`, wygasa 24.10.2027) |
| Ta strona | gotowa, czeka na domenę |

---

## Krok 1 · Kup domenę · 10 minut · ~60–80 zł/rok

Najprościej w **OVH**, bo masz tam już `fotz.pl` i wszystko zostaje w jednym panelu.

**Od razu przy zakupie włącz automatyczne odnawianie.** W tym roku wygasł już cyber_SPRINT, a `ps-candles.pl` poszła do kwarantanny. Domena nadawcza, która wygaśnie w trakcie kampanii, kasuje cały kanał z dnia na dzień.

---

## Krok 2 · Postaw tę stronę · 3 minuty

1. Vercel → **Add New** → **Project** → zaimportuj `adam420412/fotzstudio-pl`
2. Framework Preset: **Other**. Build command: **puste**. Output directory: **puste**
3. Deploy
4. Settings → **Domains** → dodaj `fotzstudio.pl` i `www.fotzstudio.pl`
5. Vercel poda rekordy A / CNAME do wklejenia w OVH

---

## Krok 3 · Dwie skrzynki · 15 minut

- `adam@fotzstudio.pl`
- `kontakt@fotzstudio.pl`

Dwie, nie jedna i nie pięć. Dwie skrzynki × 25–30 maili dziennie = **50–60 dziennie**, dokładnie tempo z planu. Jedna skrzynka wysyłająca 60 dziennie to czerwona flaga dla filtrów.

**W obu ustaw przekierowanie na `adam@fotz.pl`**, żeby odpowiedzi lądowały tam, gdzie działa filtr `● LEAD`.

Rekomendacja: **Google Workspace** (~30 zł/skrzynka/mc). Najlepsza dostarczalność, DKIM w dwóch kliknięciach.

---

## Krok 4 · Rekordy DNS · 20 minut · **bez tego wszystko idzie do spamu**

### MX

| Typ | Host | Priorytet | Wartość |
|---|---|---|---|
| MX | `@` | 1 | `smtp.google.com` |

Jeśli panel nie przyjmuje pojedynczego rekordu, użyj klasycznej piątki: `ASPMX.L.GOOGLE.COM` (1), `ALT1.ASPMX.L.GOOGLE.COM` i `ALT2.ASPMX.L.GOOGLE.COM` (5), `ALT3.ASPMX.L.GOOGLE.COM` i `ALT4.ASPMX.L.GOOGLE.COM` (10).

### SPF

| Typ | Host | Wartość |
|---|---|---|
| TXT | `@` | `v=spf1 include:_spf.google.com ~all` |

**Jeden rekord SPF na domenę.** Dwa rekordy unieważniają oba.

### DKIM

Generujesz w: **admin.google.com → Aplikacje → Google Workspace → Gmail → Uwierzytelnij e-mail** → wybierz `fotzstudio.pl` → długość klucza **2048** → **Generuj nowy rekord**.

| Typ | Host | Wartość |
|---|---|---|
| TXT | `google._domainkey` | *(z panelu Google, zaczyna się od `v=DKIM1; k=rsa; p=...`)* |

Po wklejeniu odczekaj godzinę i wróć do panelu Google, żeby kliknąć **Rozpocznij uwierzytelnianie**.

### DMARC

| Typ | Host | Wartość |
|---|---|---|
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:adam@fotz.pl; pct=100; adkim=r; aspf=r` |

Startujemy z `p=none`, czyli „obserwuj, nie blokuj". Ustawienie od razu `p=reject` przy źle skonfigurowanym DKIM zablokuje Twoją własną pocztę i dowiesz się o tym po tygodniu ciszy. Po miesiącu czystych raportów podnosisz do `p=quarantine`.

### Sprawdzenie

`mxtoolbox.com/SuperTool.aspx` → przepuść `fotzstudio.pl` przez **SPF Record Lookup**, **DMARC Lookup** i **DKIM Lookup** (selektor `google`). Wszystkie trzy zielone, zanim wyślesz pierwszą wiadomość.

---

## Krok 5 · Rozgrzewka w Instantly · 20 minut

Konto Instantly już istnieje (połączenie **FOTZ Instantly**, API V2, widoczne w Make, nieużywane w żadnym scenariuszu).

1. Instantly → **Accounts** → **Add New** → **Google / Gmail**
2. Podłącz obie skrzynki
3. Limit dzienny: **30** na każdą
4. Włącz **Warmup** przy obu

| Parametr | Wartość |
|---|---|
| Start | 2–3 dziennie |
| Przyrost | +1 do +2 dziennie |
| Cel | 30–40 dziennie |
| Wskaźnik odpowiedzi | ~30% (domyślny) |
| **Czas trwania** | **minimum 14 dni** |

Trzy ustawienia kampanii, które robią różnicę:

- **Wyłącz śledzenie otwarć.** Piksel śledzący dokłada obcy obraz do wiadomości i obniża dostarczalność. Otwarcia i tak nic nie mówią
- **Zostaw śledzenie odpowiedzi.** To jedyna metryka, na której podejmujesz decyzje
- **Losowe opóźnienia** między wysyłkami (60–180 s), żeby wysyłka nie wyglądała maszynowo

---

## ⏱️ Licznik

**Rozgrzewka trwa 14 dni i nie da się jej przyspieszyć.**

| Dzień zakupu | Rozgrzewka gotowa | Cold mail rusza |
|---|---|---|
| 20.08 | 3.09 | **7.09, zgodnie z planem** |
| 27.08 | 10.09 | 10.09, cały kanał spóźniony o tydzień |

---

## ⚠️ Czego NIE robimy przez najbliższe dwa tygodnie

**Nie wysyłamy ani jednego cold maila.** Przez 14 dni domena ma jedno zadanie: grzać się i milczeć.

Pokusa, żeby „przetestować jednym mailem", jest największym zagrożeniem dla tego kroku. Jeden cold mail wysłany w trzecim dniu rozgrzewki z nowej domeny potrafi zerować reputację i zaczynasz od nowa.

Listy firm i sekwencje pisujemy równolegle, ale wysyłka rusza dopiero po rozgrzewce.
