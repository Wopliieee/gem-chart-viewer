# Gem Chart Viewer (Statyczny GitHub Pages)

Statyczny podgląd wykresu **TradingView Lightweight Charts** dla kart analizy GemTradera — z kolorami wykresu z systemu, pełnym kontekstem świec Gemini, prawdziwą nazwą instrumentu, realnymi cenami i wyłącznie topkami **Fibo (`TOP 1/2/3`)**.

Cały ładunek dekodowany jest lokalnie w przeglądarce z fragmentu `#v2.<token>` (binarne kolumnowe kodowanie + `zlib deflate` + `base64url` — fragment po `#` nie opuszcza przeglądarki i nie trafia do logów serwera).

## Szybkie uruchomienie na osobnym repozytorium GitHub Pages

1. Utwórz nowe **publiczne** repozytorium na GitHubie (np. `gem-chart-viewer`).
2. Wypchnij do niego wyłącznie zawartość tego katalogu (`index.html` + `README.md`).
3. Włącz **Settings → Pages → Deploy from a branch (`main` / `/root`)**, a uzyskany adres `https://<login>.github.io/gem-chart-viewer` wpisz w GemTraderze w **Ustawienia Discorda → Interaktywny podgląd wykresu — URL (GitHub Pages)**.
