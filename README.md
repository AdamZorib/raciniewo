# Raciniewo. Kronika wsi

Wydanie trzecie z 20 grudnia 2026 roku. Kompletna aktualizacja [strony Raciniewa](https://adamzorib.github.io/raciniewo/) z repozytorium `adamzorib/raciniewo`. Punktem wyjścia była rewizja `2b3c61e0522b1cadb188e8e246274730f5f9b53d`. Przed zmianami porównano strony główną i narracyjną z publicznym wydaniem.

## Publikacja przez Claude Code

Rozpakuj ZIP obok lokalnego repozytorium. Otwórz Claude Code w repozytorium Raciniewa i przekaż mu poniższe polecenie.

> Sprawdź remote, gałąź publikacji GitHub Pages, status katalogu i historię zmian od rewizji podanej w README aktualizacji. Porównaj pliki z sąsiednim folderem Raciniewo-Kronika-2026-12-20. Scal jego zawartość w katalogu publikacji, tak by index.html pozostał na dotychczasowym poziomie. Uwzględnij .nojekyll, assets i narzedzia. Zachowaj nowsze i niezwiązane zmiany. Uruchom python3 narzedzia/sprawdz.py oraz node --check script.js. Obejrzyj git diff i sprawdź liczbę materiałów. Zatwierdź wyłącznie aktualizację kroniki i wypchnij na właściwą gałąź bez force push. Po wdrożeniu sprawdź stronę, opowiesc.html#stoly, #trakt, #doc-spis164, #powrot i wyszukiwanie numeru 105 w bibliografii. Podaj adres i identyfikator commitu.

Opowieść można też odsłuchać na stronie. Nagrania z katalogu `audio` czyta głos syntetyczny Google Chirp 3 HD (Algieba).

## Zawartość wydania

- Sześć części kroniki, 64 pozycje w czytelni, 207 wpisów bibliografii (stan z 22 grudnia 2026 roku, po dodaniu mleczarni, pogrzebów Przywickich i wzmianki o Blücherze). Źródła 1–91 zachowały numery. Zachowano wszystkie dotychczasowe adresy sekcji oraz oryginalne grafiki. Osiem nowych plików JPG to pełne strony wydawnictw. W tekście wyświetlane są też fragmenty tych stron.
- Opowieść liczy 16 rozdziałów, prolog i epilog, około 6000 słów. Przy tempie 200 słów na minutę daje to około 30 minut cichej lektury. Wersja tekstowa, bez nagrania.
- Dwie mapy. Przy schemacie okolicy jest fragment dawnego arkusza z czterema punktami. W czytelni można powiększyć go bez oznaczeń. Działa wyszukiwanie w kronice pod Ctrl+K lub Cmd+K, osobno w źródłach po numerze, fragmencie opisu albo roku.
- W źródłach 1, 26, 42 i 85 odczytano pełne karty. Źródła 50, 52, 53, 93 oraz 103–105 potwierdzają zakres i sygnatury akt. Nie udostępniają treści wymienionych teczek. Wspomnienie Eriki Janke z pozycji 48 zachowano i rozszerzono jego kontekst.
- Nowe pozycje 92–105 obejmują regest porównawczy z 1398 roku, szkołę, prasę z lat 1986–2000, wykaz dróg, raport gminy i grudniowy plan funduszu, a także inwentarze gminy Łoża. Zapis nazwiska Ewy Łosińskiej przyjęto za odczytem gazety z 1986 roku. Plan funduszu nie potwierdza zakupu, a ogłoszenia o sprzedaży nie dowodzą transakcji.
- Katalog mapy pod numerem 44 i odsyłacz do programu zabytków pod numerem 51 pozostawiono do weryfikacji. Fragment mapy znajduje się w katalogu assets. Pod numerem 70 jest drugi adres programu. Pozostałe źródła z wcześniejszego wydania zachowują opisy sposobu ich odczytania.

## Podgląd i aktualizacje

Otwórz `index.html` lokalnie lub uruchom w katalogu strony `python3 -m http.server 8000`. Zasoby są lokalne. Internet jest potrzebny do otwierania zewnętrznych źródeł i sąsiednich kronik. Po zmianie faktów zaktualizuj obie wersje tekstu. Nowe pozycje bibliografii dopisuj na końcu.

```sh
python3 narzedzia/eksport.py
python3 narzedzia/sprawdz.py
node --check script.js
```

Pierwszy skrypt odświeża `Kronika.md` oraz `Zrodla.csv`. Drugi porównuje je ze stroną, kontroluje przypisy, łącza wewnętrzne, spis rozdziałów i galerię. Nie sprawdza działania obcych serwisów.

## Autorstwo i materiały

- Fotografie Andrzeja Remusa z Wikimedia Commons zachowują licencje [CC BY-SA 3.0 PL](https://creativecommons.org/licenses/by-sa/3.0/pl/) dla zdjęcia kościoła i [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) dla zdjęcia z góry. Zmieniono format na WebP. Ilustracja otwierająca powstała z pomocą AI na podstawie [fotografii kościoła](https://commons.wikimedia.org/wiki/File:Ko%C5%9Bci%C3%B3%C5%82_w_Raciniewie.JPG) i jest udostępniana na tej samej licencji CC BY-SA 3.0 PL. Postacie i krajobraz są wyobrażone. Mapa jest schematem. Pod każdym skanem umieszczono odesłanie do publikacji źródłowej. Zachowaj te podpisy przy dalszej redakcji.
- Pliki krojów Cormorant Garamond, Lora i DM Sans są dostarczane z odpowiednimi licencjami OFL w katalogu `assets`.
