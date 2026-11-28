# Gem Chart Viewer (Statyczny GitHub Pages)

Minimalny, w 100% statyczny podgląd znormalizowanej geometrii świec i poziomów Fibo/VP/FVG — bez symboli, bez rzeczywistych cen brokera i bez znaczników czasu.

Cały ładunek dekodowany jest lokalnie w przeglądarce z fragmentu `#v1.<token>` (fragment po `#` nie opuszcza przeglądarki i nie trafia do logów serwera).

## Szybkie uruchomienie na osobnym repozytorium GitHub Pages

1. Utwórz nowe **publiczne** puste repozytorium na GitHubie (np. `gem-chart-viewer`).
2. Wypchnij do niego wyłącznie zawartość tego katalogu (`index.html` + `README.md`).
3. Włącz **Settings → Pages → Deploy from a branch (`main` / `/root`)**, a uzyskany adres `https://<login>.github.io/gem-chart-viewer` wpisz w GemTraderze w **Ustawienia Discorda → Bazowy URL podglądu wykresu**.
