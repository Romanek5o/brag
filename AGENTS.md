# Brag

## Co to jest

Skill dla agentów: z projektu albo strony robi krótki film startowy (muzyka, ruch, tekst do udostępnienia). Pełna ścieżka używa Hyperframes. `/brag-slim` buduje film bez Hyperframes i bez paczki assetów; na Opus 5.5 `/brag` przełącza się na nią, chyba że podano `--full`. (źródło: README.md, plugin.json, skills/brag/SKILL.md, skills/brag-slim/SKILL.md)

## Stos i struktura

- Manifest: `plugin.json` (nazwa `brag`, 0.4.0, MIT, repo `latent-spaces/brag`). (źródło: plugin.json, LICENSE)
- `skills/brag/` — skill, referencje, muzyka, SFX. `skills/brag-slim/SKILL.md` — skill w jednym pliku; kopia ma być w `skills/brag/slim.md`. (źródło: README.md, scripts/check-brag-slim.mjs)
- `examples/` — fikcyjne strony-benchmark. `docs/` — strona GitHub Pages, HTML/CSS/JS, bez buildu. (źródło: README.md, docs/README.md)
- Sprawdzenia: `scripts/check-docs.mjs`, `scripts/check-brag-slim.mjs`. Beaty: `skills/brag/scripts/analyze_music_cues.py` (Python ≥ 3.11, uv, librosa). (źródło: te pliki, skills/brag/scripts/pyproject.toml)
- W korzeniu nie ma `package.json`. W `.github/` jest tylko `FUNDING.yml`.

## Uruchamianie

To nie jest aplikacja z `npm start`. Instalacja (źródło: README.md):

- Codex: `codex plugin marketplace add latent-spaces/brag`, potem `codex plugin add brag@brag`
- Claude Code: `/plugin marketplace add latent-spaces/brag`, potem `/plugin install brag@brag`
- Inne agenty: `npx skills add https://github.com/latent-spaces/brag --skill brag` (sam slim: `--skill brag-slim`)

Użycie: `let's /brag`. Ton: `--tone`. Lektor tylko z `--voice` (Kokoro przez Hyperframes). Wynik: katalog `brag-output/` (`brag.mp4`, plan, brief, share copy). (źródło: README.md, skills/brag/SKILL.md)

Wymagania pełnego `/brag`: agent ze skillami, Node.js 22+, FFmpeg na PATH, `npx hyperframes` (sprawdzenie: `npx hyperframes doctor`). (źródło: README.md, docs/other-agents.md)

Podgląd strony, z katalogu `docs/`: `python3 -m http.server 8000`, potem http://localhost:8000. (źródło: docs/README.md)

## Testy i jakość

- Z katalogu `docs/`: `node ../scripts/check-docs.mjs` — lokalne linki i media galerii. (źródło: docs/README.md)
- `node scripts/check-brag-slim.mjs` — `skills/brag/slim.md` ma być identyczne z `skills/brag-slim/SKILL.md`. (źródło: scripts/check-brag-slim.mjs)
- Brak `npm test` i brak workflow CI.

## Dane

- Muzyka: `skills/brag/assets/music/` (ende.app, „Happy Beats / Business Moves”) i presety w `cues/`. SFX: Kenney, `skills/brag/assets/sfx/`. (źródło: README.md, skills/brag/assets/music/README.md)
- `examples/` i `docs/examples/` to fikcyjne produkty. (źródło: README.md, PRODUCT.md)
- Wynik skillu, `brag-output*`, jest w `.gitignore`. (źródło: .gitignore)

## Sekrety

W przejrzanych plikach kodu nie ma odwołań do zmiennych środowiskowych ani `.env`.

## Czego nie ruszać / pułapki

- `skills/brag/slim.md` i `skills/brag-slim/SKILL.md` muszą zostać identyczne. Poprawka ze skryptu: `cp skills/brag-slim/SKILL.md skills/brag/slim.md`. (źródło: scripts/check-brag-slim.mjs)
- Symlinki discovery na Windows wymagają `git config core.symlinks true` i trybu dewelopera. `.gitignore` ignoruje `.claude/` i `.agents/`. (źródło: README.md, .gitignore)
- Nie commituj `brag-output*`, `renders/`, `.thumbnails/`. Przed redystrybucją muzyki sprawdź licencję. (źródło: .gitignore, skills/brag/assets/music/README.md)
- `/brag` nie wchodzi w ogólny wywiad intencji Hyperframes. Gate przed renderem: `npx hyperframes check` w `<output-dir>/composition/`. (źródło: skills/brag/SKILL.md)

## Do potwierdzenia

- Czy w tym klonie są symlinki `.claude/skills/brag`, `.agents/skills/brag`, `.opencode/skills/brag` (README je opisuje, `.gitignore` ukrywa `.claude/` i `.agents/`).
- Dokładne warunki licencji utworów ende.app — w repo jest tylko polecenie, żeby je sprawdzić przed publikacją.

## Zespół agentów (Herdr)

W Herdr pracujemy zespołem: orkiestrator (pierwszy czat) ustala z użytkownikiem cel i podział, wykonawcy (agenci
dobrani modelem do trudności) pracują na własnych gałęziach i kończą PR-em z opisem, wynik sprawdza model innej
firmy (werdykt na SHA), a do `main` scala tylko orkiestrator. Metoda: `E:\Herdr\wiki\index.md`
(Codex: sekcja „Codex jako orkiestrator” w jego instrukcji). Pliki `.herdr/` i `ZADANIA.md` są poza gitem.

- **Scalanie do `main` w tym projekcie:** orkiestrator pyta użytkownika przed każdym scaleniem.
