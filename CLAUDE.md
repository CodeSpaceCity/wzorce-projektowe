# Repozytorium wzorce-projektowe — instrukcja dla agenta

To repo danych, nie kodu. Zasady wspólne, obszary i nazewnictwo: `README.md` (przeczytaj przed pierwszym wpisem w sesji).

## Który skill przy którym obszarze

| Obszar | Skill i plik z przepływem i szablonem |
|---|---|
| `interfejsy/` | skill `dev-frontend`, plik `references/biblioteka-wzorcow.md` |
| `tresci/` | skill `styl-pisania`, plik `references/wzorce-tresci.md` |
| `kod/` | skill `dev-kanon`, plik `references/biblioteka-przypadkow.md` |
| `zasoby/` | skill `dev-frontend`, plik `references/biblioteka-wzorcow.md` (sekcja „Zasoby”) |

Materiał pasuje do dwóch obszarów (np. strona z mocnym tekstem oferty) → jeden wpis w obszarze głównym; tekst na ekranie oceniamy jako sekcję z `obszar: tresc` w `interfejsy/`. Osobny wpis w `tresci/` tylko wtedy, gdy przedmiotem jest sam tekst.

## Po każdym wpisie

1. Wiersz w `INDEKS.md` obszaru (nowe wiersze na górze tabeli).
2. Licznik wpisów w tabeli obszarów w `README.md`.
3. Commit: `wpis: <obszar>/<folder>` (dopisanie do istniejącego: `uzupełnienie: …`). Push na `main` — to repo danych, bez gałęzi i PR.
4. Przed pracą: `git pull`.

## Nie rób

- Nie usuwaj ani nie przenoś wpisów bez zgody Artura.
- Nie twórz nowych obszarów ani folderu „inne” — zaproponuj Arturowi przy trzecim wpisie, który nigdzie nie pasuje.
- Nie oceniaj z pamięci ekranu, którego nie widziałeś — poproś o zrzut.
