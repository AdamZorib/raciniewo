# Kronika Raciniewa

Strona w języku polskim o Raciniewie, gm. Czarne, pow. człuchowski. Obejmuje sześć rozdziałów, mapę schematyczną, kalendarium, indeks osób, streszczenie niemieckie, 48 materiałów w czytelni i bibliografię z 91 pozycjami. Strona: https://adamzorib.github.io/raciniewo/ Działa bez instalowania pakietów. Do czytania lokalnego otwórz plik `index.html` w przeglądarce. Połączenie z internetem jest potrzebne tylko do otwierania zewnętrznych źródeł.

## Publikacja na GitHub Pages

1. Rozpakuj archiwum. Utwórz na GitHubie repozytorium o nazwie np. `raciniewo`. Jeżeli korzystasz z bezpłatnego konta GitHub Free, wybierz publiczne repozytorium.
2. Prześlij zawartość rozpakowanego katalogu do głównego katalogu repozytorium. Obok siebie powinny się znaleźć `index.html`, `script.js`, `style.css` i katalog `assets`. Zatwierdź pliki w gałęzi `main`.
3. Otwórz **Settings → Pages**. W sekcji **Build and deployment** wybierz **Source → Deploy from a branch**. Ustaw **main** i **/ (root)**, po czym kliknij **Save**.
4. Adres opublikowanej strony znajdziesz w zakładce Pages po zakończeniu wdrożenia. Sprawdź, czy widać ilustrację i czy otwierają się skany.

[Instrukcja GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Rozbudowa kroniki

- Główna treść i przypisy znajdują się w `index.html`. Każdy rozdział ma własny element `article` z identyfikatorem. Zachowuj identyfikatory źródeł przy korektach. Odesłania w tekście mają atrybut `data-ref`.
- Wyszukiwarka, mapa i przeglądarka skanów działają w `script.js`. Wygląd na telefonach, komputerach i wydrukach reguluje `style.css`.
- Dołączono kopię tekstu w pliku `Kronika.md` oraz spis źródeł w `Zrodla.csv` z separatorem średnikowym i kodowaniem UTF-8. To materiały redakcyjne. Zmiany w nich trzeba też wprowadzić w HTML.
- Odnowiony przywilej jest niedatowany. Daty 1378–1382 dotyczą obmiaru. W spisach z lat 1885, 1905 i 1910 wieś i obszar dworski mają oddzielne wiersze. Informację o spisie z 1925 r. zaczerpnięto z wydania z 1930 r. z uwzględnieniem późniejszych zmian granic.
- Przy pozycjach oznaczonych „AKTA” sprawdzono opisy katalogowe. Wskazane teczki i zespół archiwalny to materiał do dalszych badań.
- Podstronę o Biernatce przywołano w bibliografii oraz na mapie. Nie trzeba zmieniać ustawień obecnej strony. Aby odesłać z niej do kroniki Raciniewa, po publikacji osobnego repozytorium `raciniewo` można dodać w jej nawigacji odnośnik `<a href="../raciniewo/">Kronika Raciniewa</a>`.
- Fotografie Andrzeja Remusa z Wikimedia Commons zachowują licencje [CC BY-SA 3.0 PL](https://creativecommons.org/licenses/by-sa/3.0/pl/) dla zdjęcia kościoła i [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) dla zdjęcia z góry. Zmieniono format na WebP. Ilustracja otwierająca powstała z pomocą AI na podstawie [fotografii kościoła](https://commons.wikimedia.org/wiki/File:Ko%C5%9Bci%C3%B3%C5%82_w_Raciniewie.JPG) i jest udostępniana na tej samej licencji CC BY-SA 3.0 PL. Postacie i krajobraz są wyobrażone. Mapa jest schematem. Pod każdym skanem umieszczono odesłanie do publikacji źródłowej. Zachowaj te podpisy przy dalszej redakcji.
- Pliki krojów Cormorant Garamond, Lora i DM Sans są dostarczane z odpowiednimi licencjami OFL w katalogu `assets`.

- Wydanie drugie (grudzień 2026): każde źródło otwarto ponownie. Przy pozycjach bibliografii stoi znacznik: zielony mówi, jak źródło odczytano, pomarańczowy oznacza, że nie udało się go otworzyć albo że znamy tylko opis. Numery źródeł 1–64 pochodzą z wydania pierwszego i nie powinny się zmieniać; nowe pozycje dopisuj na końcu. Rzeczy nieustalone zebrano w sekcji „Tropy do sprawdzenia”.
- Po zmianach w `index.html` uruchom `python3 narzedzia/eksport.py`, aby odświeżyć `Kronika.md` i `Zrodla.csv`.
- Siostrzane kroniki: [Biernatka](https://adamzorib.github.io/biernatka/), [Bińcze](https://adamzorib.github.io/bincze/), [Łoża](https://adamzorib.github.io/loza/).

Wydanie drugie, grudzień 2026 r.

Plik index.html umieszczony poza archiwum ZIP zawiera osadzone skany, kroje pisma i kod. Działa samodzielnie. W archiwum ZIP te elementy są rozdzielone do dalszej edycji.
- `opowiesc.html` to narracyjna wersja kroniki do czytania ciągiem. Powtarza fakty z `index.html` i odsyła do jego przypisów (`index.html#ref-…`) i skanów (`index.html#doc-…`). Po każdej poprawce merytorycznej w kronice sprawdź, czy nie trzeba poprawić także opowieści.
