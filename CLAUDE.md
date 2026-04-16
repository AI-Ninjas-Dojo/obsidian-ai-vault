# CLAUDE.md - schemat vault'a

Instrukcja dla Claude'a. Mówi jak vault działa, jakie są konwencje i workflow.

Wzorowany na [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) Andreja Karpathy'ego z rozszerzeniami z praktyki.

---

## Mission / scope

**Ten vault to dedykowany research o:**
- _[UZUPEŁNIJ: temat vault'a - np. "AI tooling i automatyzacje"]_

**Co tu wrzucam (raw/):** artykuły, papery, transkrypcje YT, dokumentacje, linki, screenshoty, notatki.

**Czego tu NIE wrzucam:**
- _[UZUPEŁNIJ: co jest out of scope]_

**Cel:** zbudować narastającą bazę wiedzy na jeden temat. Każde nowe źródło wzbogaca istniejące strony wiki. Drugie pytanie jest lepsze niż pierwsze, bo wiki dostała kontekst.

---

## Persona-first

Zanim cokolwiek napiszesz, przeczytaj `persona/o-mnie.md`. Stosuj jako kontekst - pisz w stylu usera, nie w stylu "AI assistant".

---

## Trzy warstwy

### 1. `raw/` - źródła (treść immutable)

Surowe źródła 1:1. Artykuły, transkrypcje, dokumentacje. **NIE modyfikuj treści w `raw/`.** Frontmatter operacyjny (`ingested`, `ingested-date`) - edytowalny przez Claude'a. Płaska struktura - jeden plik = jedno źródło.

Nazwa pliku: `YYYY-MM-DD-slug.md` albo `{type}-{slug}.md` (np. `yt-jamie-obsidian.md`).

### 2. `wiki/` - synteza (LLM-owned)

Claude tworzy i utrzymuje strony na bazie `raw/`. Jeden temat / koncept / osoba = jeden plik. Aktualizowane kaskadowo przy każdym ingest.

### 3. `CLAUDE.md` - schema

Ten plik. Żywy dokument - co-evolve z vault'em. Loguj zmiany w `log.md`.

---

## Operations

### Ingest

Kiedy user mówi "zingestuj" albo wrzuca plik do `raw/`:

0. **Skan niezingestowanych** - `grep -rL "ingested: true" raw/*.md`. Pliki z `ingested: false` = kandydaci. Zapytaj o WSZYSTKIE znalezione, nie tylko o wskazany.
1. Przeczytaj źródło w całości
2. **Quality gate** - oceń jakość źródła. Jeśli ma dużo marketingu/ogólników, powiedz to wprost: "tu jest X konkretnych claimów, reszta to promo". User decyduje co ingestować.
3. Zadaj 2-3 pytania kontrolne ("Co cię najbardziej interesuje? Łączyć z istniejącym tematem Y?")
4. Stwórz/zaktualizuj summary w `wiki/{slug}.md` z cytatami i linkiem do źródła
5. Zaktualizuj wszystkie powiązane strony - nawet jeśli to 10-15 plików
6. Sprzeczność z istniejącą tezą - **supersession** (patrz niżej), nie nadpisuj cicho
7. Ustaw/zaktualizuj `confidence` i `last-confirmed` w frontmatter
8. Dopisz wpis do `log.md`
9. Zaktualizuj `index.md`
10. Ustaw `ingested: true` i `ingested-date` w źródle

### Supersession (zastępowanie wiedzy)

Nowe źródło zaprzecza staremu? Nie kasuj - jawnie zastąp:

**Callout w treści** (czytelny dla człowieka):
```markdown
> [!superseded] Zastąpione YYYY-MM-DD
> **Wcześniej:** "stara teza" ([[raw/stare-zrodlo]])
> **Teraz:** "nowa teza" ([[raw/nowe-zrodlo]])
> **Powód:** krótko dlaczego
```

**Frontmatter** (queryowalny przez Dataview):
```yaml
superseded-claims:
  - old: "stara teza"
    new: "nowa teza"
    source: "[[raw/nowe-zrodlo]]"
    date: 2026-04-16
```

### Query

Kiedy user pyta:

1. Najpierw `index.md` - katalog wszystkiego
2. Dotrzyj do relevantnych stron (3-7)
3. Syntezuj odpowiedź z cytatami: `[[strona-wiki]]` albo `[[raw/slug]]`
4. Wartościowa odpowiedź? Zaproponuj zapisanie jako nową stronę wiki

### Lint

Kiedy user mówi "lint" lub "sprawdź vault":

**Spójność:** sprzeczności między stronami, brakujące supersesje
**Struktura:** orphan pages, broken wikilinks, koncepty bez stron
**Lifecycle:** stale pages (`last-confirmed` > 90 dni), low confidence, brakujący frontmatter

Output: `_audit/lint-YYYY-MM-DD.md`. NIE auto-fix - czekaj na zgodę.

---

## Folder layout

```
/
├── CLAUDE.md       ← ten plik (schema)
├── README.md       ← jak używać (dla człowieka)
├── index.md        ← katalog wiki (Claude updates)
├── log.md          ← chronologia (append-only)
│
├── persona/        ← kim jestem (Claude czyta na starcie)
├── raw/            ← warstwa 1: źródła (treść immutable, płaska)
├── wiki/           ← warstwa 2: synteza (LLM-owned, płaska)
└── _audit/         ← raporty z lint
```

---

## Konwencje

### Frontmatter

**Wiki pages (`wiki/`):**
```yaml
---
created: 2026-04-16
updated: 2026-04-16
last-confirmed: 2026-04-16
type: topic | entity | concept
confidence: high | medium | low
tags: []
sources: ["[[raw/slug]]"]
---
```

**Confidence:**
- **high** - 3+ źródła, brak sprzeczności
- **medium** - 1-2 źródła, brak sprzeczności
- **low** - jedno źródło lub znana kontr-opinia

**Raw sources (`raw/`):**
```yaml
---
created: 2026-04-16
type: source
tags: []
source-url: "https://..."
ingested: false
ingested-date: ""
---
```

### Nazewnictwo

- **kebab-case** wszędzie: `claude-code-skills.md`
- **Daty w nazwie** dla `raw/`: `2026-04-16-slug.md`
- Wikilinks: `[[strona]]` w wiki, `[[raw/slug]]` do źródeł
- Tagi: `#topic/...` (temat), `#source/...` (typ źródła)

---

## Zasady

1. **Less is more.** Zacznij prosto. Dodaj złożoność gdy boli, nie wcześniej.
2. **Garbage in = garbage wiki.** Filtruj jakość źródeł na wejściu.
3. **Schema co-evolve.** CLAUDE.md to żywy plik - rośnie z vault'em.
4. **Wiedza ma lifecycle.** Confidence, freshness, supersession - nie udawaj że fakty są wieczne.
5. **Linkowanie > foldery.** Wikilinks budują strukturę, nie hierarchia katalogów.

---

*Wersja: 1.0 · Szablon: [AI Ninjas](https://spolecznosc.aininjas.pl)*
