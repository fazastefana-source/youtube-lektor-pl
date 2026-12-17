YouTube Lektor PL — wersja z automatycznym wyszukiwaniem napisów

WAŻNE: ta wersja wymaga wdrożenia Netlify Functions. Samo wrzucenie pliku index.html nie wystarczy.

Co robi:
- wklejasz link do YouTube i otwierasz film;
- naciskasz „Znajdź napisy automatycznie i przetłumacz”;
- strona próbuje pobrać ścieżkę napisów udostępnioną publicznie przez YouTube;
- tłumaczy napisy na polski i odczytuje je głosem iPhone'a po naciśnięciu Start lektora.

Ograniczenia:
- działa tylko dla filmów, dla których YouTube udostępnia ścieżkę napisów;
- nie rozpoznaje mowy z filmów bez napisów;
- może przestać działać, jeśli YouTube zmieni sposób udostępniania napisów;
- tłumaczenie korzysta z bezpłatnego endpointu MyMemory, który może mieć limity;
- głos polski zależy od głosów zainstalowanych w iPhonie.

Wdrożenie:
1. Rozpakuj ZIP na komputerze.
2. Połącz projekt z repozytorium GitHub i zaimportuj je w Netlify (Add new project -> Import an existing project).
3. Build command pozostaw pusty, Publish directory ustaw na ".". Plik netlify.toml wskazuje katalog funkcji.
4. Wdróż projekt. Netlify musi wdrożyć katalog netlify/functions — zwykły upload samego pliku HTML nie uruchomi funkcji.
5. Otwórz istniejący adres Netlify po zakończeniu wdrożenia.

Nie umieszczaj kluczy API ani haseł w plikach strony.
