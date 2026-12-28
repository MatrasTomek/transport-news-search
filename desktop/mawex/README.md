# Mawex w Claude Desktop (darmowe konto)

Wersja wyszukiwania tematów i pisania postów na Facebooka dla firmy MAWEX, przygotowana do projektu w aplikacji Claude Desktop na darmowym koncie. Wersja terminalowa (komendy w `.claude/commands/`, dane w `firmy/`) jest osobna i działa bez zmian.

## Pliki w tym katalogu

- `instrukcja-projektu.md` — tekst do wklejenia w instrukcję projektu.
- `profil.md` — profil firmy, do wgrania do wiedzy projektu.
- `zrodla.md` — zaufane źródła, do wgrania do wiedzy projektu.

## Ustawienie (raz)

1. W Claude Desktop utwórz projekt o nazwie „Mawex”.
2. Otwórz instrukcję projektu i wklej całą treść pliku `instrukcja-projektu.md`.
3. Do wiedzy projektu wgraj `profil.md` i `zrodla.md`. Nie zmieniaj ich nazw.
4. W ustawieniach aplikacji (Settings → Capabilities) włącz tworzenie plików. Nazwa i miejsce tej opcji mogą się różnić między wersjami aplikacji; szukaj „Create and edit files” albo „Code execution”.
5. Upewnij się, że w rozmowie włączone jest wyszukiwanie w sieci („Web search”). Zwykle jest to przełącznik w menu narzędzi przy polu wiadomości; nazwa i miejsce też mogą się różnić.

Po czym poznać, że działa: po `tematy` dostajesz plik raportu do pobrania, a pod postem jest `Znaków: N / 1000` bez dopisku „długość szacunkowa”. Jeśli tworzenie plików jest wyłączone albo niedostępne na Twoim koncie, wszystko nadal działa, tylko raport pojawia się w treści odpowiedzi (skopiuj go wtedy do pliku o nazwie podanej nad raportem), a długość posta jest podana jako „ok. N”.

Jeśli pole instrukcji odrzuci tekst jako za długi, wgraj `instrukcja-projektu.md` do wiedzy projektu, a w instrukcji wpisz: „Postępuj zgodnie z plikiem instrukcja-projektu.md z wiedzy projektu.”

## Użycie

Otwórz nową rozmowę w projekcie „Mawex” i napisz:

- `tematy 14` — nowości z ostatnich 14 dni w obszarach domyślnych z profilu (1–365 dni, domyślnie 14).
- `tematy 14: KSeF, e-CMR` — nowości tylko w podanych tematach (najwyżej 8, oddzielone przecinkami). Zakres trzeba podać przy każdym wyszukiwaniu, bo nie jest zapamiętywany.
- `post 3` — post na Facebooka o temacie nr 3 z raportu. Pełna postać: `post <nr> [ekspercki|lekki] [limit znaków] [wskazówki]`, np. `post 3 lekki 500 podkreśl termin`. Domyślnie styl ekspercki i 1000 znaków (zakres 200–3000).
- `post` — lista tematów z raportu.

Po napisaniu posta możesz w tej samej rozmowie poprosić np. „skróć do 500 znaków”, „wersja lekka” albo „dodaj przykład”.

## Raport w innej rozmowie

Raporty i posty nie zapisują się same na dysk.

1. Pobierz raport z rozmowy i zapisz go w `firmy/mawex/raporty/`, żeby mieć jedno archiwum z wersją terminalową. Jeśli plik o tej nazwie już tam jest (np. raport z terminala z tego samego dnia), nie nadpisuj go: zapisz nowy jako `RRRR-MM-DD-2.md`.
2. Najprościej pisać posty w tej samej rozmowie, w której powstał raport.
3. Żeby napisać post w nowej rozmowie, załącz raport do wiadomości z poleceniem `post` albo dodaj go do wiedzy projektu.
4. W wiedzy projektu trzymaj tylko ostatni raport; stary usuń przed dodaniem nowego. Każdy plik w wiedzy projektu zużywa darmowy limit w każdej rozmowie.

Raport z bieżącej rozmowy ma pierwszeństwo przed raportem z wiedzy projektu. Nad każdym postem jest linia „Raport: …”, w której widać, z którego raportu powstał.

Posty kopiujesz z rozmowy. Jeśli chcesz je archiwizować, zapisz je ręcznie w `firmy/mawex/posty/`.

## Zmiana profilu albo źródeł

Popraw `profil.md` lub `zrodla.md` w tym katalogu, usuń starą wersję z wiedzy projektu i wgraj nową. Pliki w `firmy/mawex/` to osobne kopie dla wersji terminalowej: zmiana w jednym miejscu nie przenosi się do drugiego.

## Zmiana instrukcji

Popraw `instrukcja-projektu.md` w tym katalogu i wklej całą treść ponownie do instrukcji projektu, zastępując poprzednią.

## Pierwsze uruchomienie — lista prób

1. `tematy 14` kończy się w darmowym limicie, a raport ma podsumowanie w tabeli, tematy ze źródłami i sekcje końcowe.
2. `tematy 7: KSeF` szuka tylko tego tematu.
3. `post 2` w tej samej rozmowie daje post do 1000 znaków z linkiem, zachętą i hashtagami z profilu (dokładna liczba znaków tylko przy włączonym tworzeniu plików).
4. `post 2 lekki 500` w nowej rozmowie, z załączonym raportem, działa.
5. `post` bez numeru wypisuje listę tematów.

Zapisz, która próba się nie udała i czy podczas `tematy 14` skończył się darmowy limit. Wtedy trzeba zmniejszyć liczbę wyszukiwań w kroku 2 polecenia `tematy` w instrukcji (teraz najwyżej 3 na obszar).

## Uwaga

Raporty i posty to materiał roboczy. Przed publikacją zweryfikuj informacje w źródłach.
