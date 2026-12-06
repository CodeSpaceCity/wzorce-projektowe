# Wzorce projektowe — Better Space

Prywatna biblioteka ocenionych przykładów: wzorce, antywzorce i przypadki mieszane. Służy wszystkim projektom Artura (Forge, Inspect, strony, aplikacje, treści). Materiał wewnętrzny do nauki — bez publikacji.

## Obszary

| Obszar | Folder | Indeks | Skill, który z niego korzysta | Wpisów |
|---|---|---|---|---|
| Interfejsy (UI, UX, IxD, teksty na ekranie) | `interfejsy/` | [interfejsy/INDEKS.md](interfejsy/INDEKS.md) | `dev-frontend` | 0 |
| Treści (oferty, maile, posty, nagłówki, opisy) | `tresci/` | [tresci/INDEKS.md](tresci/INDEKS.md) | `styl-pisania`, `mkt-copywriting` | 0 |
| Kod (przypadki z naszych projektów) | `kod/` | [kod/INDEKS.md](kod/INDEKS.md) | `dev-kanon`, `dev-review` | 0 |
| Zasoby (własne ikony, logotypy, ilustracje, typografia) | `zasoby/` | [zasoby/LICENCJE.md](zasoby/LICENCJE.md) | `dev-frontend` | — |

Nowy obszar dostaje własny folder i indeks dopiero przy trzech pierwszych wpisach, gdy wiadomo, czym jest. Nie ma folderu „inne”.

## Zasady wspólne

1. **Przykład tutaj, reguła w skillu.** Wpis opisuje konkretny przypadek. Gdy ten sam problem wraca drugi raz, zasada trafia do skilla (repo `claude-skills`), a wpis zostaje jako historia i dowód.
2. **Ocena zawsze z uzasadnieniem.** `wzor`, `antywzor` albo `mieszany` + skutek dla użytkownika lub czytelnika. Samo „ładne” lub „słabe” to nie wpis.
3. **Słowa Artura dosłownie** w polu „Komentarz Artura”.
4. **Jeden folder na źródło.** Strona, aplikacja, dokument albo przypadek z kodu = jeden folder z `wpis.md`. Kolejne zrzuty tego samego źródła dopisujemy do istniejącego folderu.
5. **Kolumna `projekt` w każdym indeksie** (`—`, gdy wpis nie dotyczy żadnego naszego projektu). Wyszukanie przekrojowe: `grep -ri lockerbox */INDEKS.md`.
6. **Prawa:** cudze materiały tylko do nauki. Nie kopiujemy 1:1 układów, grafik, ikon, logotypów ani tekstów — bierzemy decyzję. Do `zasoby/` trafiają wyłącznie rzeczy nasze albo z jasną licencją.
7. **Dane osobowe** (nazwiska, telefony, adresy, numery umów — także z Forge) zamazane przed dodaniem. W `kod/` nigdy haseł, kluczy, tokenów ani kodu klientów.
8. **Wpisów nie usuwamy** bez zgody Artura. Zmiana zdania = zmiana oceny z dopiskiem daty i powodu.

## Nazwy i pliki

- Folder wpisu: `RRRR-MM-DD-zrodlo-temat`, małe litery, myślniki, bez polskich znaków.
- Zrzuty: WebP lub PNG, szerokość do 1600 px, do ok. 300 KB, numerowane w kolejności (`1-glowna.webp`, `2-kontakt.webp`).
- Przy kilkuset MB obrazów — przeniesienie do Git LFS albo na dysk, w repo zostaje `wpis.md` z linkiem.

## Dodawanie

Artur wkleja zrzuty, tekst albo opis przypadku i pisze „dodaj do wzorców” (albo „do inspiracji”, „jako antywzorzec”), najlepiej z jednym zdaniem: co dobre, co słabe, adres źródła. Claude rozpoznaje obszar, robi wpis według skilla z tabeli wyżej, dopisuje wiersz w indeksie obszaru, aktualizuje licznik w tej tabeli i robi commit.
