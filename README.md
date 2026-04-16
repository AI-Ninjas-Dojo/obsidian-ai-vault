# Obsidian AI Vault - szablon

Gotowy szablon vault'a Obsidian do budowania baz wiedzy z AI (Claude Code / Claude).

Wzorowany na [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) Andreja Karpathy'ego. Rozszerzony o: capture pipeline, quality gate, ingestion tracking, persona, supersession, lifecycle wiedzy.

---

## Szybki start

1. **Sklonuj / pobierz** ten szablon do folderu na dysku
2. **Otwórz** folder jako vault w Obsidian
3. **Otwórz `bootstrap.md`** i odpowiedz na pytania o siebie i temat vault'a
4. **Uruchom Claude Code** w folderze vault'a: `cd twoj-vault && claude`
5. **Powiedz:** "skonfiguruj vault" - Claude uzupełni pliki na podstawie Twoich odpowiedzi
6. **Wrzuć pierwsze źródło** do `raw/` i powiedz: "zingestuj"

---

## Jak to działa

```
Ty wrzucasz źródło          Claude robi resztę
       │                              │
       ▼                              ▼
   raw/ (1:1)  ──────────►  wiki/ (synteza)
                                      │
                              ┌───────┼───────┐
                              ▼       ▼       ▼
                           index   log    cross-refs
```

**Twoja robota:** dodawanie źródeł + pytania.
**Robota Claude'a:** synteza, cross-references, utrzymanie spójności, quality gate.

---

## Trzy warstwy

| Warstwa | Folder | Kto pisze | Rola |
|---------|--------|-----------|------|
| Źródła | `raw/` | Ty (immutable) | Surowe artykuły, transkrypcje, dokumenty |
| Synteza | `wiki/` | Claude | Strony tematyczne, porównania, entity |
| Schema | `CLAUDE.md` | Ty + Claude | Konwencje, workflow, reguły |

---

## Operacje

### Ingest (dodawanie wiedzy)

Wrzuć plik/link do `raw/` → powiedz "zingestuj". Claude:

0. Skanuje `raw/` na wszystkie niezingestowane pliki
1. Ocenia jakość źródła (quality gate - ostrzega przed marketingiem/ogólnikami)
2. Pyta co Cię interesuje (pytania kontrolne)
3. Tworzy/aktualizuje strony wiki z cytatami
4. Kaskadowo aktualizuje powiązane strony
5. Flaguje sprzeczności (supersession)
6. Aktualizuje index, log, confidence

### Query (pytanie)

Pytaj o cokolwiek z domeny vault'a. Claude czyta wiki, syntezuje odpowiedź z cytatami. Wartościowe odpowiedzi mogą wrócić jako nowe strony.

### Lint (health-check)

Powiedz "lint" → Claude sprawdza spójność, strukturę, lifecycle. Output: `_audit/lint-YYYY-MM-DD.md`.

---

## Struktura vault'a

```
/
├── CLAUDE.md       ← schema (instrukcja dla Claude'a)
├── README.md       ← ten plik
├── bootstrap.md    ← jednorazowa konfiguracja (usuniesz po setupie)
├── index.md        ← katalog stron wiki
├── log.md          ← chronologia zmian
│
├── persona/        ← kim jesteś (Claude czyta na starcie)
│   └── o-mnie.md   ← Twój profil
├── raw/            ← źródła 1:1 (treść nietykalna)
├── wiki/           ← syntezy Claude'a
└── _audit/         ← raporty z lint
```

---

## Lifecycle wiedzy

Nie każda informacja jest tak samo pewna i aktualna:

- **Confidence** (`high | medium | low`) - ile źródeł potwierdza
- **Freshness** (`last-confirmed`) - kiedy ostatnio zweryfikowane
- **Supersession** - nowa info jawnie zastępuje starą (z historią)

---

## Wymagania

- [Obsidian](https://obsidian.md) (darmowy)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) lub Claude w przeglądarce
- Opcjonalnie: plugin [Dataview](https://github.com/blacksmithgu/obsidian-dataview) (do query na frontmatter)

## Polecane pluginy

- **Dataview** - queryowanie vault'a jak bazy danych
- **Web Clipper** - clipowanie stron z przeglądarki prosto do `raw/`
- **Templater** - szablony nowych notatek
- **Obsidian Git** - wersjonowanie vault'a w Git

---

## Inspiracje

- [Andrej Karpathy - LLM Wiki (gist)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [rohitg00 - LLM Wiki v2](https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2) - lifecycle extensions
- [Starmorph - Complete Guide](https://blog.starmorph.com/blog/karpathy-llm-wiki-knowledge-base-guide)

---

*Szablon przygotowany przez [AI Ninjas](https://spolecznosc.aininjas.pl) na bazie praktycznego doświadczenia z budowy vault'ów.*
