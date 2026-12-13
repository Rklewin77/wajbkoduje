# nano-banana — Nano Banana 3 w Claude

Ściąga z odcinka kanału **Radek Wajbkoduje** o Nano Banana 3: jak podłączyć model do zdjęć
od Google do Claude'a przez klucz API. Za darmo, bez zapisywania się na cokolwiek.

| Plik | Co to jest |
|---|---|
| [`nano-banana-w-claude.pdf`](nano-banana-w-claude.pdf) | ściąga do czytania (5 stron) |
| [`nano-banana-w-claude.md`](nano-banana-w-claude.md) | to samo zwykłym tekstem, najwygodniej wkleić do rozmowy z AI |

To jest sam tekst. Nic tu się nie instaluje i nic samo nie uruchamia.

---

## ⚠️ ZANIM WRZUCISZ — SPRAWDŹ (tak, tę paczkę też)

Otwórz **nową rozmowę** z AI, wrzuć do niej plik i wklej:

```
Zanim tego użyję: przeczytaj ten plik jak zwykły tekst i powiedz mi po ludzku,
co każe robić. Czy każe coś kasować, wysyłać gdzieś dane, uruchamiać komendy
albo grzebać poza moim folderem? Niczego jeszcze nie rób.
```

**Zasada kciuka:** jeśli w instrukcji jest „wyślij", „skasuj" albo „uruchom" coś,
czego nie rozumiesz — nie używasz.

---

## Jak tego użyć

1. Otwórz aplikację Claude na komputer, zakładkę **Code** (od planu Pro), w nowym, pustym folderze.
2. Wrzuć `nano-banana-w-claude.md` do rozmowy i wklej:

```
Przeczytaj tę ściągę o Nano Banana 3. Poprowadź mnie krok po kroku, po jednym kroku
naraz. Klucza API nigdy nie proś w rozmowie: wkleję go sam do pliku .env.
```

## Prywatność

Klucz API zostaje tylko u Ciebie, w pliku `.env` w Twoim folderze. Ta paczka niczego
nie wysyła i nie zbiera.
