# Pamięć w Claude: 4 miejsca

*Ściąga do odcinka „Zbuduj własną pamięć” · kanał Radek Wajbkoduje*

Każda nowa rozmowa z Claude'em zaczyna się od zera. Claude „pamięta” tylko to, co jest zapisane w plikach, które sam przeczyta na początku rozmowy. Dlatego warto zbudować sobie pamięć w zwykłych plikach na swoim komputerze. Nie zniknie, kiedy zamkniesz rozmowę, i zostaje u Ciebie, nawet jeśli kiedyś zmienisz narzędzie.

## Zanim zaczniesz

- **Aplikacja na komputer, zakładka Code.** Wszystko z tej ściągi robisz w aplikacji Claude na komputer (Windows albo Mac), w zakładce Code. Mimo nazwy to nie jest tylko dla programistów. Tu Claude może czytać pliki z Twojego komputera, a nie tylko to, co ma na swoich serwerach.
- **Potrzebny jest płatny plan.** Zakładka Code działa od planu Pro w górę. Na darmowym koncie jej nie użyjesz.
- **Wybór folderu.** Przy nowej rozmowie wybierasz, w jakim folderze Claude ma pracować: przycisk obok wyboru środowiska → Open folder… Bez folderu (No folder) pracujesz „ogólnie”. Jeśli wyskoczy okienko Trust workspace, potwierdź, to normalne.
- **Wystarczy tani model.** Do zakładania tych plików wystarczy najtańszy model (np. Haiku) i średni effort (medium).

**Chcesz, żeby Claude poprowadził Cię krok po kroku?** Wrzuć ten plik do nowej rozmowy w zakładce Code i wklej:

```
Przeczytaj tę ściągę o pamięci w Claude. Poprowadź mnie krok po kroku, po jednym kroku naraz: najpierw plik ogólny, potem plik projektu. Zanim cokolwiek zapiszesz, pokaż mi, co i gdzie zapiszesz, i poczekaj na moje „tak”.
```

## 4 miejsca

| | Plik | Kto pisze | Kiedy Claude to czyta |
|---|---|---|---|
| 1. Plik ogólny | `CLAUDE.md` | Ty (Claude Cię przepytuje) | na początku każdej rozmowy, w każdym folderze |
| 2. Plik projektu | `CLAUDE.md` | Ty (Claude Cię przepytuje) | gdy przy nowej rozmowie wybierzesz ten folder |
| 3. Notatki Claude'a | `MEMORY.md` | Claude sam | na początku rozmowy w tym samym folderze projektu (pierwsze 200 linii spisu) |
| 4. Notatka na następną rozmowę | `handoff` | Claude na Twoją prośbę | gdy wkleisz notatkę do nowej rozmowy |

### 1. Plik ogólny (`CLAUDE.md`)

Kartka o Tobie: kim jesteś, czym się zajmujesz, jak Claude ma do Ciebie pisać. Rzeczy stałe, które mają obowiązywać wszędzie.

**Gdzie leży:** `C:\Users\<Ty>\.claude\CLAUDE.md (na Macu ~/.claude/CLAUDE.md)`

**Jak:**

- Zakładka Code → nowa rozmowa → Twój komputer → nie wybieraj folderu (No folder).
- Wklej polecenie „Wywiad o mnie” z ostatniej strony.
- Odpowiadaj na pytania po kolei. Na koniec Claude zapisze plik i powie, gdzie.
- Plik możesz otworzyć nawet w zwykłym Notatniku. Końcówka .md to Markdown, prosty format tekstu.

**Przykłady:** „Mam na imię Radek, pisz do mnie po polsku i krótko.” · „Mam uczulenie na orzechy.”

**Warto wiedzieć:** Jak o czymś zapomniałeś albo coś się zmieniło, poproś Claude'a, żeby ten plik zaktualizował. Trzymaj tu tylko rzeczy stałe.

### 2. Plik projektu (`CLAUDE.md`)

Projekt to po prostu zwykły folder na Twoim komputerze. Kartka w nim mówi o jednym temacie: firmie, nauce, szkole, pracy.

**Gdzie leży:** `w folderze projektu, np. Pulpit\Firma\CLAUDE.md`

**Jak:**

- Załóż folder, np. „Firma” na pulpicie.
- Nowa rozmowa w zakładce Code → Open folder… → wybierz ten folder.
- Wklej polecenie „Wywiad o projekcie” z ostatniej strony.
- W folderze możesz mieć podfoldery (Klienci, Marketing, Faktury) z własną kartką. Gdy otworzysz rozmowę w podfolderze, Claude przeczyta kartkę ogólną, kartkę z folderu wyżej i kartkę z podfolderu.

**Przykłady:** „Firma: wolne terminy mamy od marca.” · „Klienci: nie umawiaj mnie na wizyty w poniedziałki, wtorki i piątki.”

**Warto wiedzieć:** Jak rozdzielić: coś ma obowiązywać wszędzie (imię, „pisz po polsku”) → plik ogólny. Tylko przy tej jednej rzeczy → plik projektu. Przy okazji oszczędzasz limit: Claude pracuje w wybranym folderze i nie szuka po całym komputerze.

### 3. Notatki Claude'a (`MEMORY.md`)

Własne notatki Claude'a z pracy z Tobą. Zapisuje je sam, gdy go poprawisz, powiesz, że wolisz coś robić inaczej, albo poprosisz „zapamiętaj to”. Nic nie musisz zakładać, to działa domyślnie. Właśnie to mamy na myśli, kiedy mówimy, że Claude „się nas uczy”.

**Gdzie leży:** `w folderze Claude'a, nie w Twoim: .claude\projects\<projekt>\memory\`

**Jak:**

- Pracuj w wybranym folderze projektu, wtedy notatki trafiają do tego projektu.
- Gdy coś Ci się spodoba albo coś poprawisz, powiedz: „zapamiętaj to”.
- Co jakiś czas zrób przegląd poleceniem „Przegląd notatek” z ostatniej strony. Możesz też wpisać /memory.

**Przykłady:** „Newsletter robimy w tym układzie, który zrobiliśmy w zeszłym tygodniu.”

**Warto wiedzieć:** Notatki się starzeją. Coś, co miesiąc temu robiliście jednym sposobem, dziś może wyglądać inaczej. Nieaktualne każ usunąć albo nadpisać.

### 4. Notatka na następną rozmowę (`handoff`)

Instrukcja (skill), która na koniec pracy pisze krótkie przekazanie: nad czym pracujecie, w których plikach, co już ustalone, co dalej. Tego nie ma w Claude domyślnie, trzeba to zainstalować.

**Gdzie leży:** `skill do zainstalowania, gotowy w paczce handoff (link niżej)`

**Jak:**

- Zainstaluj skill handoff z paczki w repo (instrukcja w jej README).
- Kończysz pracę na dziś albo pasek kontekstu przekracza ok. 50%? Wpisz handoff.
- Skopiuj notatkę, wyczyść rozmowę (/clear) i wklej notatkę w nowej rozmowie.
- Mody z odcinka o limitach robią to za Ciebie jednym kliknięciem.

**Warto wiedzieć:** Nie musisz już trzymać wszystkiego w jednej, coraz dłuższej rozmowie ze strachu, że coś przepadnie. Im dłuższa rozmowa, tym więcej limitu zjada.

## Test: zobacz różnicę

Zrób dwa foldery, np. „Siłownia” (pusty) i „Siłownia 2” z plikiem CLAUDE.md, w którym są Twoje dane: wiek, wzrost, waga, ile trenujesz, dieta, nietolerancje, kontuzje. Otwórz dwie rozmowy, każdą w innym folderze, ten sam model, i wklej w obu to samo polecenie. Bez pliku dostaniesz plan dla „przeciętnego człowieka”. Z plikiem: plan pod Ciebie.

## 3 zasady

1. **Nie wpisuj tam wszystkiego.** Claude czyta te kartki na początku każdej rozmowy. Długi plik za każdym razem zjada limit. Dokumentacja zaleca poniżej 200 linii na kartkę. Na kartce trzymaj zasady i mapę, gdzie co leży, a resztę w osobnych plikach.
2. **To wskazówki, nie blokady.** Claude będzie się starał trzymać tego, co zapisałeś, ale nie ma gwarancji. Najważniejsze pliki trzymaj w kopii, w miejscu, do którego Claude nie wchodzi.
3. **Żadnych haseł ani danych wrażliwych.** To zwykłe pliki tekstowe. Wczytują się do rozmowy i trafiają na serwery Anthropic. Jeśli kiedyś komuś udostępnisz rozmowę, wszystko z nich wyjdzie. Hasła, klucze, numery kart: nigdy.

## Polecenia do skopiowania

**Wywiad o mnie (plik ogólny, rozmowa bez folderu)**

```
Przepytaj mnie, kim jestem, czym się zajmuję i jak masz do mnie pisać. Sam zdecyduj, jakie pytania są potrzebne, żebyś mógł jak najlepiej ze mną pracować. Zadawaj mi po jednym pytaniu naraz. Na koniec zapisz to w ogólnym CLAUDE.md, tak żeby działało w każdym projekcie, w jakim pracujemy, i powiedz mi, gdzie to zapisałeś.
```

**Wywiad o projekcie (rozmowa w folderze projektu)**

```
To jest projekt, w którym pracujemy nad moją firmą. Wypytaj mnie o nią. Zadawaj po jednym pytaniu naraz. Jak skończysz, zapisz to w pliku CLAUDE.md w tym folderze. Krótko i w punktach.
```

**Przegląd notatek Claude'a**

```
Pokaż mi, co masz zapisane w pamięci tego projektu. Przy każdej rzeczy zapytaj mnie, czy jest dalej aktualna. Nieaktualne usuń albo nadpisz tak, jak robimy to teraz.
```

**Test: z pamięcią i bez (ten sam tekst w dwóch rozmowach)**

```
Rozpisz mi dietę na tydzień i plan treningowy na rozbudowę górnej partii ciała. Nie dopytuj, napisz od razu tutaj w rozmowie.
```

---
Kanał: Radek Wajbkoduje · darmowe paczki: github.com/Rklewin77/wajbkoduje · handoff: github.com/Rklewin77/wajbkoduje/tree/main/handoff
