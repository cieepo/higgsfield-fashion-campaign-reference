# Higgsfield fashion campaign reference

**Made by cieepo** — this credit identifies the creator/curator of this analysis and workflow pack. It does not claim authorship of the reference video itself.

Zestaw materiałów roboczych z analizy filmu referencyjnego. Zawiera film źródłowy, pełny opis jego przebiegu, transkrypcję, kadry poglądowe, listę potrzebnych materiałów marki oraz gotowy prompt dla Claude z Higgsfield MCP.

## Zawartość

- `reference/video/reference.mp4` — oryginalny film przekazany do analizy.
- `reference/contact-sheets/` — siedem plansz kontaktowych z przebiegiem filmu, próbkowanych co 0,5 s.
- `reference/keyframes/` — wybrane klatki w pełnej rozdzielczości, w tym ekran moodboardu, podmiany ubrania i panelu video.
- `reference/video_metadata.json` — parametry techniczne pliku oraz suma SHA-256.
- `docs/analysis.md` — szczegółowa analiza obrazu, napisów, dźwięku, przebiegu, stylu i etapów workflow.
- `docs/transcript.srt` — angielska transkrypcja z przybliżonymi znacznikami czasu.
- `docs/asset-checklist.md` — lista materiałów, które warto przygotować dla własnej marki.
- `prompts/claude-higgsfield-campaign.txt` — prompt do wklejenia do Claude i użycia z Higgsfield MCP.

## Szybki start

1. Przeczytaj `docs/analysis.md`, by poznać referencję i zrozumieć kolejność produkcji.
2. Przygotuj swoje zdjęcia produktu oraz informacje z `docs/asset-checklist.md`.
3. Podłącz Higgsfield do Claude i otwórz nową rozmowę z włączonym konektorem.
4. Wklej prompt z `prompts/claude-higgsfield-campaign.txt` i dołącz pliki. Jeśli pliki są widoczne w Claude, ale nie są dostępne w Higgsfield, użyj okna uploadu Higgsfield i potwierdź agentowi, że przesyłanie się zakończyło.
5. Zanim rozpoczniesz serię, sprawdź koszt kredytowy, zatwierdź próbne zdjęcie i dopiero potem zamów pozostałe kadry.

## Prywatność i prawa do materiałów

Repozytorium zawiera pełny film referencyjny i kadry wycięte z tego filmu. Przed publicznym udostępnieniem tych plików upewnij się, że masz do tego prawa lub zgodę. Oznaczenie „Made by cieepo” dotyczy analizy i materiałów roboczych w repozytorium, nie autorstwa filmu referencyjnego. Własną kampanię opieraj na produktach, znakach i materiałach, do których masz prawa. Przenoś ogólne rozwiązania montażowe i produkcyjne, a nie cudze logo, konkretną kampanię ani dokładny scenariusz.

## Ograniczenia interpretacji

Film jest reklamowym tutorialem. Wypowiedzi o 10 minutach, 19 obrazach, nieograniczonej liczbie filmów i „idealnym” dopasowaniu są twierdzeniami autora, a nie gwarancją wyniku. Etykiety modeli i ich możliwości mogą się zmieniać; Claude ma sprawdzić aktualną listę narzędzi i opcji Higgsfield przed generowaniem.
