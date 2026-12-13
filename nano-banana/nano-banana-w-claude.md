# Nano Banana 3 w Claude: jak podłączyć

*Ściąga do odcinka o Nano Banana 3 · kanał Radek Wajbkoduje*

Claude sam z siebie nie ma generatora obrazków. Nano Banana 3 to model do zdjęć od Google. Łączysz je kluczem API: piszesz Claude'owi, co chcesz zobaczyć, Claude wysyła polecenie do Google, a gotowe zdjęcie ląduje w Twoim folderze.

## Zanim zaczniesz

- **Aplikacja na komputer, zakładka Code.** Wszystko z tej ściągi robisz w aplikacji Claude na komputer (Windows albo Mac), w zakładce Code. Mimo nazwy to nie jest tylko dla programistów. Tu Claude może zapisywać pliki w folderze na Twoim komputerze.
- **Potrzebny jest płatny plan Claude.** Zakładka Code działa od planu Pro w górę. Na darmowym koncie jej nie użyjesz.
- **Konto Google i kredyty.** Klucz API do Nano Banana 3 jest płatny: najpierw doładowujesz kredyty w Google AI Studio, a każde zdjęcie zjada trochę z tego doładowania. Darmowego limitu w API nie ma.
- **Klucz to jak hasło do portfela.** Kto ma Twój klucz, ten robi zdjęcia na Twój koszt. Klucz trzymasz tylko w pliku .env w swoim folderze. Nie wklejasz go do rozmowy, nie wysyłasz nikomu, nie pokazujesz na nagraniu.

**Chcesz, żeby Claude poprowadził Cię krok po kroku?** Wrzuć ten plik do nowej rozmowy w zakładce Code i wklej:

```
Przeczytaj tę ściągę o Nano Banana 3. Poprowadź mnie krok po kroku, po jednym kroku naraz. Klucza API nigdy nie proś w rozmowie: wkleję go sam do pliku .env.
```

## Ile to kosztuje

| Rozdzielczość | Standard (za 1 zdjęcie) | Batch (za 1 zdjęcie) |
|---|---|---|
| 1K (1024×1024 px) | 0,0336 USD (ok. 0,14 zł) | 0,0168 USD (ok. 0,07 zł) |
| 2K (2048×2048 px) | 0,0504 USD (ok. 0,20 zł) | 0,0252 USD (ok. 0,10 zł) |
| 4K (4096×4096 px) | 0,1130 USD (ok. 0,45 zł) | 0,0567 USD (ok. 0,23 zł) |
| 8K (8192×8192 px) | 0,3402 USD (ok. 1,36 zł) | 0,1701 USD (ok. 0,68 zł) |

Ceny Google z grudnia 2026, za jedno zdjęcie. Tryb wsadowy (batch) jest o połowę tańszy, ale zdjęcia przychodzą z opóźnieniem. Aktualny cennik: ai.google.dev/gemini-api/docs/pricing. Dobra rada: ustaw w Google Cloud alert budżetu, żeby nic Cię nie zaskoczyło.

## 5 kroków

### 1. Google AI Studio i kredyty

Model jest od Google, więc korzystasz z niego przez Google AI Studio. Tam też możesz robić zdjęcia bez Claude'a, prosto na stronie.

- Wpisz w wyszukiwarkę „Google AI Studio” (adres: aistudio.google.com) i zaloguj się kontem Google.
- Wejdź w Rozliczenia i doładuj kredyty.
- Na początek wystarczy małe doładowanie: przy 2K jedno zdjęcie kosztuje ok. 20 groszy.

**Warto wiedzieć:** U mnie przycisk doładowania był po hiszpańsku: „Comprar créditos”, choć reszta strony była po polsku. To ten sam przycisk.

### 2. Klucz API

Klucz API to długi ciąg znaków, którym Claude „przedstawia się” Google, kiedy prosi o zdjęcie.

- W AI Studio kliknij „Pobierz klucz API”.
- Kliknij „Utwórz klucz API”.
- Skopiuj klucz. Na razie nigdzie go nie wklejaj.

**Warto wiedzieć:** Jeśli klucz kiedyś wycieknie (np. pokażesz go na nagraniu), usuń go w AI Studio i utwórz nowy.

### 3. Folder i plik .env

Plik .env to zwykły plik tekstowy w Twoim folderze, w którym leży klucz. Claude czyta go, kiedy robi zdjęcie, ale nie musi go widzieć w rozmowie.

- Załóż na pulpicie nowy folder, np. „grafiki”.
- W aplikacji Claude, w zakładce Code, otwórz nową rozmowę w tym folderze (Open folder…).
- Wklej polecenie „Plik na klucz” z ostatniej strony.

**Warto wiedzieć:** Polecenie każe też dopisać .env do .gitignore. Dzięki temu klucz nie trafi do internetu, nawet jeśli kiedyś wrzucisz ten folder na GitHuba.

### 4. Wklej klucz do pliku

Ten krok robisz sam, bez Claude'a. Tak klucz nie przechodzi przez rozmowę.

- Otwórz plik .env w Notatniku. Jeśli go nie widzisz, poproś Claude'a, żeby Ci go otworzył.
- Wklej klucz zaraz po GEMINI_API_KEY=, bez spacji i bez cudzysłowów. Zapisz plik.
- Napisz Claude'owi: „gotowe”.

**Warto wiedzieć:** Jeśli Claude kiedyś poprosi, żebyś wkleił klucz do rozmowy, nie wklejaj. Napisz mu, że klucz jest w pliku .env.

### 5. Pierwsze zdjęcie

Teraz Claude może korzystać z Nano Banana 3 prosto z rozmowy. Wystarczy opisać, co chcesz zobaczyć.

- Wklej polecenie „Pierwsze zdjęcie” z ostatniej strony i dopisz, co ma być na zdjęciu.
- Możesz też wrzucić swoje zdjęcie z telefonu i poprosić o zmianę jednej rzeczy: tła, koloru, światła.
- Gotowe zdjęcia lądują w Twoim folderze.

**Warto wiedzieć:** Nano Banana 3 robi zdjęcie z osobnych warstw. Kiedy prosisz o zmianę jednej rzeczy, reszta zdjęcia zostaje taka sama.

## Gdy coś nie działa

- **Błąd o kluczu.** Sprawdź, czy w .env nie ma spacji ani cudzysłowów i czy plik jest zapisany.
- **Błąd o płatności albo limicie.** Doładuj kredyty w Rozliczeniach w Google AI Studio.
- **Claude nie zna nazwy modelu.** Poproś go, żeby sprawdził aktualną listę modeli Google. Nazwy modeli czasem się zmieniają.

## Polecenia do skopiowania

**Plik na klucz (krok 3)**

```
W tym folderze będę robić zdjęcia przez Nano Banana 3 z Google AI Studio. Załóż plik .env z pustym miejscem na klucz: GEMINI_API_KEY= i dopisz .env do .gitignore. Nie pytaj mnie o klucz w rozmowie, wkleję go sam do pliku i napiszę „gotowe”. Zanim cokolwiek zainstalujesz, powiedz mi, co i po co.
```

**Pierwsze zdjęcie (krok 5)**

```
Zrób mały skrypt, który czyta klucz z .env (nigdy go nie wypisuje) i robi zdjęcie przez Nano Banana 3. Sprawdź na liście modeli Google, jak się teraz dokładnie nazywa. Pierwsze zdjęcie: [opisz, co chcesz zobaczyć].
```

**Poprawka jednej rzeczy na zdjęciu**

```
Wrzucam zdjęcie. Zmień na nim tylko [tło / kolor / światło] na [opis]. Wszystko inne ma zostać dokładnie takie samo.
```

---
Kanał: Radek Wajbkoduje · darmowe paczki: github.com/Rklewin77/wajbkoduje
