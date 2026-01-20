# Szablon pracy magisterskiej UEK (LaTeX / Overleaf)

Ten projekt to **gotowy szablon pracy magisterskiej** przygotowany w LaTeX, dostosowany do pracy w **Overleaf**. Zawiera kompletną strukturę dokumentu, konfigurację bibliografii, spisy treści/tabel/rysunków oraz przykładowe rozdziały.

---

## Spis treści README
1. [Wymagania](#wymagania)
2. [Struktura projektu](#struktura-projektu)
3. [Szybki start](#szybki-start)
4. [Pliki główne i ich rola](#pliki-główne-i-ich-rola)
5. [Rozdziały pracy](#rozdziały-pracy)
6. [Rysunki i tabele](#rysunki-i-tabele)
7. [Spisy: treści, tabel i rysunków](#spisy-treści-tabel-i-rysunków)
8. [Bibliografia i cytowania](#bibliografia-i-cytowania)
9. [Oświadczenia i strona tytułowa](#oświadczenia-i-strona-tytułowa)
10. [Dostosowanie szablonu](#dostosowanie-szablonu)
11. [Najczęstsze problemy](#najczęstsze-problemy)

---

## Wymagania
- Konto w **Overleaf** (zalecane)
- Alternatywnie: lokalna instalacja LaTeX (TeX Live / MiKTeX)
- Podstawowa znajomość składni LaTeX

---

## Struktura projektu
```
├── main.tex              % plik główny
├── preamble.tex          % konfiguracja pakietów i stylów
├── titlepage.tex         % strona tytułowa
├── oswiadczenia.tex      % oświadczenia studenta
├── refs.bib              % bibliografia (BibLaTeX)
├── chapters/             % rozdziały pracy
│   ├── 00_wstep.tex
│   ├── 01_teoria.tex
│   ├── 02_metodyka.tex
│   ├── 03_praktyka.tex
│   └── 04_zakonczenie.tex
└── media/                % rysunki i grafiki
```

---

## Szybki start
1. **Wgraj projekt do Overleaf** (Upload Project → ZIP)
2. Otwórz plik `main.tex`
3. Kliknij **Recompile**
4. Edytuj zawartość rozdziałów w katalogu `chapters/`

---

## Pliki główne i ich rola

### `main.tex`
Centralny plik projektu. Odpowiada za:
- kolejność elementów pracy
- numerację stron
- generowanie spisów
- włączanie rozdziałów
- druk bibliografii

To **jedyny plik**, który kompilujesz.

---

### `preamble.tex`
Zawiera:
- pakiety LaTeX (`babel`, `csquotes`, `biblatex`, `graphicx` itd.)
- ustawienia marginesów
- interlinię
- styl cytowań

> ⚠️ Zmiany globalnego wyglądu pracy wykonuj właśnie tutaj.

---

## Rozdziały pracy
Każdy rozdział jest osobnym plikiem w katalogu `chapters/`.

Przykład:
```latex
\chapter{Wstęp}
\section{Cel pracy}
```

Aktywne rozdziały są dołączane w `main.tex`:
```latex
\input{chapters/00_wstep}
```

Aby **tymczasowo wyłączyć rozdział**, zakomentuj linię:
```latex
% \input{chapters/03_praktyka}
```

---

## Rysunki i tabele

### Rysunki
Pliki graficzne umieszczaj w katalogu `media/`.

Przykład wstawienia rysunku:
```latex
\begin{figure}[h]
  \centering
  \includegraphics[width=0.8\textwidth]{media/nazwa_pliku}
  \caption{Przykładowy rysunek}
  \label{fig:przyklad}
\end{figure}
```

Odwołanie w tekście:
```latex
(rys. \ref{fig:przyklad})
```

---

### Tabele
```latex
\begin{table}[h]
\centering
\caption{Przykładowa tabela}
\label{tab:przyklad}
\begin{tabular}{|c|c|}
\hline
A & B \\
\hline
1 & 2 \\
\hline
\end{tabular}
\end{table}
```

---

## Spisy treści, tabel i rysunków
Generowane automatycznie w `main.tex`:
```latex
\tableofcontents
\listoftables
\listoffigures
```

Nie wymagają ręcznej edycji.

---

## Bibliografia i cytowania

### Plik `refs.bib`
Zawiera wszystkie źródła w formacie BibTeX/BibLaTeX.

### Cytowanie w tekście
- Przypis:
```latex
\parencite{klucz_z_bib}
```
- Jako część zdania:
```latex
\textcite{klucz_z_bib}
```

### Podział bibliografii
- **Literatura** – źródła drukowane
- **Netografia** – źródła internetowe

Sterowane przez `keyword=net`:
```latex
\printbibliography[notkeyword=net, title={Literatura}]
\printbibliography[keyword=net, title={Netografia}]
```

---

## Oświadczenia i strona tytułowa

### `titlepage.tex`
Zawiera dane:
- uczelnia
- wydział
- tytuł pracy
- autor
- promotor

### `oswiadczenia.tex`
Oficjalne oświadczenia wymagane przez uczelnię.

Oba pliki:
- **nie mają numerów stron**
- są automatycznie wstawiane przed spisem treści

---

## Dostosowanie szablonu
Najczęstsze modyfikacje:
- czcionka / interlinia → `preamble.tex`
- tytuł pracy → `titlepage.tex`
- kolejność rozdziałów → `main.tex`

---

## Najczęstsze problemy

### ❌ Brak rysunku
- sprawdź ścieżkę `media/`
- nie podawaj rozszerzenia pliku (`.png`, `.jpg`)

### ❌ Bibliografia się nie wyświetla
- sprawdź klucz cytowania
- upewnij się, że używasz `\parencite`
- wykonaj pełną kompilację (Overleaf robi to automatycznie)

---

## Licencja i użycie
Szablon przeznaczony do **użytku akademickiego**.
Możesz go dowolnie modyfikować na potrzeby własnej pracy dyplomowej.

---

✍️ *Powodzenia w pisaniu pracy magisterskiej!*

