# fotz-media.pl — domena nadawcza pod cold mail

**Kupiona 20.08.2026.** Ten dokument to jedyna lista kroków, której potrzebujesz.

> **Dlaczego osobna domena, a nie fotz.pl ani fotz-studio.pl:**
> `fotz.pl` to jedyny kanał przynoszący ruch za darmo (pozycja 1 w Google, 19 100 wyświetleń/mc). `fotz-studio.pl` hostuje landing kampanijny, a Meta skanuje adresy docelowe reklam — domena na liście blokad to odrzucone reklamy.
> Sens osobnej domeny nadawczej: **jest zużywalna**. Jak dostarczalność siądzie, kupujesz następną za 60 zł i jedziesz dalej.

---

## ⏱️ Najważniejsza rzecz do zrozumienia

**Zegar 14 dni uruchamia jedna czynność: włączenie rozgrzewki w Instantly.** Nie zakup domeny, nie postawienie strony.

Dlatego kolejność poniżej jest ułożona według tego, co blokuje zegar, a nie według tego, co wydaje się naturalne.

| | Do zrobienia | Kiedy |
|---|---|---|
| **A** | Skrzynki + MX + SPF + DKIM → **rozgrzewka ON** | **dziś, ~50 minut** |
| **B** | Strona na Vercelu, DMARC, tracking domain | w ciągu 14 dni, dowolnie |

Część B **nie jest na ścieżce krytycznej.** Strona musi stać zanim wyjdzie pierwszy cold mail (dzień 14), nie zanim ruszy rozgrzewka.

---

# CZĘŚĆ A · dziś, ~50 minut

## A1 · Gdzie postawić pocztę · decyzja na 2 minuty

| Opcja | Koszt | Dostarczalność | Kiedy wybrać |
|---|---|---|---|
| **Google Workspace** ⭐ | ~30 zł/skrzynka/mc, więc ~60 zł/mc | najlepsza | **Rekomendacja.** Wydajesz 4 000 zł/mc na reklamy; 60 zł za to, żeby cold mail w ogóle dochodził, to dobra proporcja |
| OVH MX Plan | często **0 zł** w pakiecie z domeną | średnia | Współdzielone IP OVH. Przy 50 mailach dziennie da się, ale przy cold mailu współdzielona reputacja boli bardziej niż przy zwykłej poczcie |

Sprawdź w panelu OVH, czy do domeny dołączył darmowy MX Plan. Jeśli tak i chcesz zacząć bez kosztów — bierz go, migracja później to godzina roboty.

## A2 · Dwie skrzynki

- `adam@fotz-media.pl`
- `kontakt@fotz-media.pl`

Dwie, nie jedna i nie pięć. Dwie × 25–30 maili dziennie = **50–60 dziennie**, dokładnie tempo z planu. Jedna skrzynka wysyłająca 60 dziennie to czerwona flaga dla filtrów.

**W obu ustaw przekierowanie na `adam@fotz.pl`**, żeby odpowiedzi lądowały tam, gdzie masz filtr `● LEAD`. Inaczej zbudujesz sobie drugą skrzynkę do zaglądania, a jedna już Cię przerasta.

## A3 · Rekordy DNS · panel OVH, strefa `fotz-media.pl`

### MX — dla Google Workspace

| Typ | Host | Priorytet | Wartość |
|---|---|---|---|
| MX | `@` | 1 | `smtp.google.com` |

Jeśli panel nie przyjmuje pojedynczego rekordu, użyj piątki: `ASPMX.L.GOOGLE.COM` (1), `ALT1.ASPMX.L.GOOGLE.COM` i `ALT2.ASPMX.L.GOOGLE.COM` (5), `ALT3.ASPMX.L.GOOGLE.COM` i `ALT4.ASPMX.L.GOOGLE.COM` (10).

*Dla OVH MX Plan rekordy MX ustawia się same przy aktywacji usługi.*

### SPF

| Typ | Host | Wartość |
|---|---|---|
| TXT | `@` | Google: `v=spf1 include:_spf.google.com ~all` |
| TXT | `@` | OVH: `v=spf1 include:mx.ovh.com ~all` |

**Jeden rekord SPF na domenę.** Dwa unieważniają oba.

### DKIM

**Google:** admin.google.com → Aplikacje → Google Workspace → Gmail → **Uwierzytelnij e-mail** → wybierz `fotz-media.pl` → klucz **2048** → Generuj. Wklejasz do DNS, czekasz godzinę, wracasz i klikasz **Rozpocznij uwierzytelnianie**.

**OVH:** panel domeny → zakładka **E-maile** → DKIM → aktywuj.

| Typ | Host | Wartość |
|---|---|---|
| TXT | `google._domainkey` | *(z panelu, zaczyna się od `v=DKIM1; k=rsa; p=...`)* |

### ⚠️ DMARC — uwaga na pułapkę w OVH

Sprawdzone na żywo 20.08.2026: **kreator DMARC w OVH NIE dokłada prefiksu `_dmarc` sam.** Ekran potwierdzenia pokazuje wtedy `Domena: fotz-media.pl.` zamiast `_dmarc.fotz-media.pl.` i rekord ląduje w złym miejscu — wygląda na dodany, a nie robi nic.

**W polu Subdomena wpisz `_dmarc`.** Na kroku 3 sprawdź, czy „Domena" pokazuje `_dmarc.fotz-media.pl.`

| Pole w kreatorze | Wartość |
|---|---|
| Subdomena | `_dmarc` |
| Reguła dla domeny | `none` |
| Procent filtrowanych wiadomości | `100` |
| URI dla tworzenia globalnych raportów | `mailto:adam@fotz.pl` |
| Reguła dla subdomeny | `none` |
| Tryb wyrównania dla SPF | Relaxed |

Daje rekord: `v=DMARC1; p=none; pct=100; rua=mailto:adam@fotz.pl; sp=none; aspf=r`

Startujemy z `p=none`, czyli „obserwuj, nie blokuj". Od razu `p=reject` przy źle ustawionym DKIM zablokuje Twoją własną pocztę, a dowiesz się o tym po tygodniu ciszy. Po miesiącu czystych raportów podnosisz do `p=quarantine`.

### Sprawdzenie

`mxtoolbox.com/SuperTool.aspx` → `fotz-media.pl` przez **SPF Record Lookup**, **DMARC Lookup** i **DKIM Lookup** (selektor `google`). Trzy zielone przed pierwszą wysyłką.

## A4 · Instantly — **to uruchamia zegar**

Konto już masz (połączenie **FOTZ Instantly**, API V2, widoczne w Make, nieużywane w żadnym scenariuszu).

1. Instantly → **Accounts** → **Add New** → Google albo IMAP/SMTP
2. Podłącz obie skrzynki
3. Limit dzienny: **30** na każdą
4. **Warmup: ON** przy obu
5. **Zapisz sobie datę.** Od niej liczy się 14 dni

| Parametr rozgrzewki | Wartość |
|---|---|
| Start | 2–3 dziennie |
| Przyrost | +1 do +2 dziennie |
| Cel | 30–40 dziennie |
| Wskaźnik odpowiedzi | ~30% (domyślny) |
| Czas trwania | **minimum 14 dni** |

Trzy ustawienia, które robią różnicę:

- **Wyłącz śledzenie otwarć.** Piksel śledzący dokłada obcy obraz do wiadomości i obniża dostarczalność. Otwarcia i tak nic nie mówią
- **Zostaw śledzenie odpowiedzi.** To jedyna metryka, na której podejmujesz decyzje
- **Losowe opóźnienia** między wysyłkami (60–180 s)

---

# CZĘŚĆ B · w ciągu 14 dni, bez pośpiechu

## B1 · Strona na tej domenie

**Pusta domena to sygnał spamu**, dla filtra i dla człowieka: około jedna trzecia odbiorców cold maila wpisuje domenę nadawcy w przeglądarkę, żeby sprawdzić, kto do nich pisze. Jeśli zobaczą błąd 404 albo stronę parkingową rejestratora, kasują maila.

`index.html` w tym repo jest gotowy.

1. Vercel → **Add New** → **Project** → zaimportuj `adam420412/fotz-media-pl`
2. Framework Preset: **Other**. Build command: **puste**. Output directory: **puste**
3. Deploy
4. Settings → **Domains** → dodaj `fotz-media.pl` i `www.fotz-media.pl`
5. Vercel poda rekordy A / CNAME do wklejenia w OVH

## B2 · Automatyczne odnawianie domeny

Jeśli nie włączyłeś przy zakupie, włącz teraz. W tym roku wygasł już cyber_SPRINT, a `ps-candles.pl` poszła do kwarantanny. Domena nadawcza, która wygaśnie w trakcie kampanii, kasuje kanał z dnia na dzień.

---

## 🚫 Czego NIE robimy przez najbliższe 14 dni

**Nie wysyłamy ani jednego cold maila.** Przez dwa tygodnie domena ma jedno zadanie: grzać się i milczeć.

Pokusa „przetestuję jednym mailem" jest największym zagrożeniem dla tego kroku. Jeden cold mail wysłany w trzecim dniu rozgrzewki potrafi zerować reputację i zaczynasz od nowa.

Listy firm i sekwencje przygotowujemy równolegle. Wysyłka rusza dopiero po rozgrzewce.
