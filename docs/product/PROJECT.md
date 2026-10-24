# WordPower (Codename) / LexiPower (Public Brand) — Project Document

> [!abstract] Vision
> A personal word notebook that turns everyday vocabulary discoveries into lasting knowledge — collect words from daily life, and let the app teach you their meaning, spelling, pronunciation, and related vocabulary through quizzes, flashcards, and spaced repetition.

> [!note] Naming
> The product ships publicly as **LexiPower** (decided 2026-05-21 during [#842](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/842) — `wordpower.app` and `wordpower.com` were unavailable). **WordPower** remains the internal codename used in repos (`WordPower-app`, `WordPower-docs`), branches (`feature/wp-…`), commit prefixes (`WP-<N>`), and Issue/PR titles. See [[BRAND]] for usage rules.

| | |
|---|---|
| **Public Brand** | LexiPower |
| **Internal Codename** | WordPower |
| **Project Manager** | Mert Ertugrul |
| **Originally Conceived** | January 17, 2024 |
| **Platform** | Flutter (Web → iOS → Android) |

Related: [[SPACED_REPETITION]] | [[COMPETITIVE_ANALYSIS]]

---

## Table of Contents

1. [[#1. Vision]]
2. [[#2. Core Features]]
   - [[#2.1 Word Notebook]]
   - [[#2.2 Learning & Quiz Engine]]
   - [[#2.3 Spaced Repetition System (SRS)]]
   - [[#2.4 Pronunciation & Audio]]
   - [[#2.6 Word Domain & Level System]]
   - [[#2.7 User Accounts & Cloud Sync]]
3. [[#3. Target User]]
4. [[#4. Language Scope]]
5. [[#5. Platform Strategy]]
6. [[#6. Technical Stack]]
   - [[#Environments]]
7. [[#7. Key Screens]]
8. [[#8. Data Model (High-Level)]]
9. [[#9. Monetization]]
10. [[#10. Success Metrics]]
11. [[#11. Risks]]
12. [[#12. Milestones]]
    - [[#Phase 1 — MVP: "Jot & Flip"]]
    - [[#Phase 2 — Cloud & Enrichment: "Smart Notebook"]]
    - [[#Phase 3 — Quiz Engine & SRS: "Learn for Real"]]
    - [[#Phase 4 — Vocabulary System: "Organized Learning"]]
    - [[#Phase 5 — Launch Prep]]
    - [[#Phase 6 — Launch: "Ship It"]]
    - [[#Phase 7 — v1.1: "First hundred users"]]
    - [[#V2 — Post-Launch Backlog]]

---

## 1. Vision

WordPower is a ==personal word notebook==. Users collect words they encounter in daily life — from conversations, books, articles, exams, or anywhere else — and jot them down like they would in a notebook. The app then enriches each word with its meaning, pronunciation, synonyms, CEFR level, and semantic domain. It also surfaces similar words at the same level or in the same category, helping users expand their vocabulary organically. Through quizzes, spelling drills, pronunciation listening, flashcards, and vocabulary exercises, the app turns a personal word collection into deep, lasting knowledge. Words resurface at scientifically-timed intervals so users spend time on what they actually need to review.

```mermaid
flowchart LR
    A["Encounter a word<br/>in daily life"] --> B["Jot it down<br/>in WordPower"]
    B --> C["App auto-enriches<br/>(definition, pronunciation,<br/>domain, level, root)"]
    C --> D["Learn through<br/>quizzes & flashcards"]
    D --> E["SRS resurfaces it<br/>at the right time"]
    E --> D
    C --> F["Discover<br/>related words"]
    F --> B
```

## 2. Core Features

### 2.1 Word Notebook

> [!tip] Core principle
> The notebook is the heart of the app. ==Quick Capture must be frictionless== — type a word, tap save, done. Everything else flows from this.

| Feature | Description |
|---|---|
| **Quick Capture** | Jot down a word as fast as possible — just type the word you encountered and save. No friction, like scribbling in a notebook |
| **Auto-Enrichment** | The app automatically fills in the definition, pronunciation (audio + phonetic), part of speech, example sentences, CEFR level, semantic domain, and root family via the Dictionary API |
| **Personal Notes** | Optionally add your own context — where you heard the word, your own definition, a native-language translation |
| **Bulk Import** | Import word lists from CSV or Excel files for users migrating from other tools |
| **Word Detail View** | Full word card showing everything the app discovered plus your personal notes |
| **Word Lists / Folders** | Organize your collected words into custom collections (e.g., "IELTS Prep", "Words from Breaking Bad", "Office vocabulary") |
| **Word Domains** | Every word is automatically tagged with a semantic domain and CEFR level (see [[#2.6 Word Domain & Level System]]) |

### 2.2 Learning & Quiz Engine

All quiz types draw from the user's personal word collection. New types are introduced across phases as the engine and data sources mature.

#### Core Quizzes (Phase 3 — Quiz Engine & SRS)

> [!note] Foundation
> These build the quiz engine architecture and [[SPACED_REPETITION|SRS]] integration.

| Quiz Type | How It Works |
|---|---|
| **Flashcards** | Show word → reveal definition (and vice versa). User self-rates: Easy / Good / Hard / Again |
| **Multiple Choice** | Given a word, pick the correct definition from 4 options (or given a definition, pick the word) |
| **Spelling** | Hear the word pronounced → type the correct spelling |
| **Listening** | Hear the word → select the correct definition or type the word |
| **Matching** | Match a set of words to their definitions by dragging/tapping |
| **Fill-in-the-Blank** | Complete a sentence with the correct word from the user's notebook |

#### Semantic Quizzes (V2 — Post-Launch)

> [!note] Data source
> Leverage WordNet synonyms/antonyms and domain groupings — ==no new data sources needed==.

| Quiz Type | How It Works |
|---|---|
| **Synonym/Antonym Match** | Provide a word and ask the user to pick its closest synonym or opposite from a list |
| **Odd One Out** | Present 4 words (3 related, 1 unrelated). User must identify the word that doesn't belong in the semantic group |

#### Contextual Quizzes (V2 — Post-Launch)

> [!warning] New data source required
> Collocation Check needs a collocation data source not in the current pipeline (Oxford Collocations Dictionary or collocations mined from Oxford API example sentences).

| Quiz Type | How It Works |
|---|---|
| **Collocation Check** | Ask the user which word typically "goes with" the target word (e.g., for "commit," the user picks "crime" or "mistake" over "homework") |
| **Error Correction** | Show a sentence where the target word is used incorrectly (wrong tense, wrong context, or misspelled). The user must fix it |
| **Sentence Scramble** | Provide a sentence using the target word, but with the words in random order. User must rearrange them correctly |

#### Gamified Modes (V2 — Post-Launch)

> [!note]
> Engagement and fluency layers built on top of the working quiz engine.

| Quiz Type | How It Works |
|---|---|
| **Speed Recall** | A "beat the clock" mode where the user identifies as many definitions as possible in 60 seconds |
| **Definition Reverse** | Provide a complex definition and have the user "build" the word from a scrambled set of letters |
| **Word Ladder** | User must change one letter at a time to get from a starting word to the target word (useful for vocabulary with similar roots) |

### 2.3 Spaced Repetition System (SRS)

> [!info] Deep dive
> See [[SPACED_REPETITION]] for a full concept guide covering the forgetting curve, SM-2 algorithm, FSRS, and how the review queue works.

- Algorithm based on ==SM-2== (SuperMemo 2) or a modern variant (==FSRS==)
- Each word has a familiarity score, interval, and next review date
- Daily review queue is generated automatically based on due words
- Performance in any quiz type feeds back into the SRS scheduling
- Dashboard shows: words due today, mastered count, learning streak

```mermaid
stateDiagram-v2
    [*] --> NEW: Word collected
    NEW --> LEARNING: First review
    LEARNING --> REVIEW: Interval ≥ 3 days
    REVIEW --> MASTERED: Interval > 60 days
    REVIEW --> RELEARN: Rated "Again"
    LEARNING --> RELEARN: Rated "Again"
    RELEARN --> LEARNING: Back to short intervals
```

### 2.4 Pronunciation & Audio

- Text-to-speech (TTS) for word pronunciation
- Dictionary API audio where available (higher quality, native speaker)
- Phonetic transcription display (IPA)

### 2.6 Word Domain & Level System

Every word in WordPower lives on ==three axes==:

```mermaid
mindmap
  root((Word))
    Axis 1: Semantic Domain
      What it's about
      Travel & Places
      Body & Health
      Work & Business
    Axis 2: CEFR Level
      How hard it is
      A1 → C2
    Axis 3: Root Family
      How it's built
      port- = to carry
      graph- = to write
```

Users can explore vocabulary from any axis — by topic, by difficulty, or by word family. Learning one root unlocks 10+ words.

#### Axis 1: Semantic Domain Tree

> [!info] Inspiration
> Inspired by the ==Historical Thesaurus of the OED (HTOED)==, reorganized for modern learners.

```mermaid
mindmap
  root((WordPower Domains))
    The Physical World
      Nature
      Body & Health
      Food & Drink
      Home & Living
      Science & Technology
    The Mind
      Emotions & Feelings
      Thinking & Learning
      Communication
      Character & Personality
    Society
      Work & Business
      Travel & Places
      Culture & Arts
      Relationships
      Law & Politics
      Daily Life
```

> [!info]- Auto-suggest classifier vs. user-facing labels
>
> The 15-leaf hierarchy above is the **canonical, user-facing taxonomy** — every domain chip, filter, and browse surface displays a hierarchy-leaf label.
>
> The auto-suggest classifier ([WP-664](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/664), recommended by [WP-655 spike §5.4](https://github.com/AnunnakiCosmoCrew/WordPower-docs/blob/main/spikes/embedding-domain-suggestions/FINDINGS.md#54-divergence-from-projectmd)) operates internally on a **flat 10-domain pragmatic list** (Law, Business, Finance, Engineering, Medicine, Science, Technology, Learning, Arts, Daily Life, + `Other`). Flat codes are an implementation detail and are never shown to users — the picker resolves each flat code to its hierarchy leaf via the mapping in [[DOMAIN_TAXONOMY_MAPPING]] before display.
>
> Decision recorded in [WP-665](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/665) on 2026-05-15.

#### Axis 2: CEFR Levels

| Level | Label | Example words |
|---|---|---|
| **A1** | Beginner | head, water, hotel, job |
| **A2** | Elementary | stomach, recipe, luggage, salary |
| **B1** | Intermediate | diagnosis, cuisine, commute, negotiate |
| **B2** | Upper Intermediate | ailment, palatable, vicinity, leverage |
| **C1** | Advanced | prognosis, epicurean, expatriate, fiduciary |
| **C2** | Mastery | visceral, voracious, itinerant, arbitrage |

#### Axis 3: Word Root Families

Words are grouped by their morphological root — the core unit of meaning that generates entire word families through prefixes and suffixes.

> [!example]- Root origins
>
> | Origin | Character | Example roots |
> |---|---|---|
> | **Germanic** (Old English) | Everyday, simple, emotional | hand-, break-, love-, stand-, light- |
> | **Latin** (via French) | Formal, academic, professional | port-, dict-, duct-, ject-, rupt-, scrib- |
> | **Greek** | Scientific, technical, medical | graph-, log-, phon-, bio-, psych-, chron- |

> [!example]- How a root family expands — `port-` (Latin: "to carry")
>
> ```
> Root: port- (Latin: "to carry")
> │
> ├── trans + port         = transport (carry across)
> ├── ex + port            = export (carry out)
> ├── im + port            = import (carry in)
> │   └── import + -ant    = important (carrying weight)
> ├── re + port            = report (carry back)
> ├── de + port            = deport (carry away)
> ├── sup + port           = support (carry from below)
> ├── port + -able         = portable (can be carried)
> ├── port + -er           = porter (one who carries)
> └── port + -folio        = portfolio (carry + leaf/page)
> ```

> [!example]- Prefix meanings (how they change the root)
>
> | Prefix | Meaning | With "port" | With "duct" | With "ject" |
> |---|---|---|---|---|
> | trans- | across | transport | transduct | — |
> | ex- | out | export | — | eject |
> | im-/in- | in | import | induct | inject |
> | re- | back/again | report | reduce | reject |
> | de- | away/down | deport | deduct | — |
> | pro- | forward | — | produce | project |
> | con- | together | — | conduct | — |
> | sub-/sup- | under/below | support | — | subject |

> [!example]- Suffix meanings (how they change word class)
>
> | Suffix | Creates | Example |
> |---|---|---|
> | -tion, -sion | noun (action/result) | act → ac**tion**, export → exporta**tion** |
> | -ment | noun (result/state) | enjoy → enjoy**ment**, govern → govern**ment** |
> | -ness | noun (quality) | happy → happi**ness**, dark → dark**ness** |
> | -able, -ible | adjective (can be) | break → break**able**, port → port**able** |
> | -ive | adjective (tending to) | act → act**ive**, product → product**ive** |
> | -ous, -ful | adjective (full of) | danger → danger**ous**, hope → hope**ful** |
> | -ly | adverb (in the manner of) | quick → quick**ly**, active → active**ly** |
> | -ize, -ify | verb (to make) | modern → modern**ize**, simple → simpl**ify** |
> | -er, -or, -ist | noun (person who) | teach → teach**er**, act → act**or**, art → art**ist** |

> [!warning]- Exceptions and traps (the app should highlight these)
>
> | Trap | Example | Why |
> |---|---|---|
> | **False roots** | "uncle" is not un- + cle; "island" is not is- + land | Not all letter patterns are morphemes |
> | **Meaning drift** | "awful" meant "full of awe" (positive), now means terrible | Meaning shifted over centuries |
> | **Irregular negation** | im-possible, un-able, ir-regular, dis-loyal, in-accurate | Prefix depends on Latin vs Germanic origin and first letter |
> | **Unpredictable suffixes** | "action" but "amazement" (not "amazion"); "happiness" but "boredom" (not "boreness") | Historical/phonological reasons |
> | **Dead metaphors** | "understand" ≠ "under" + "stand"; "breakfast" = "break" + "fast" (stop fasting) | Compound origins lose literal meaning |
> | **Ambiguous affixes** | "unlockable" = "able to unlock" or "not lockable"? | Structural ambiguity — context required |
> | **Register pairs** | begin (Germanic) vs commence (Latin) — same meaning, different formality | English has parallel vocabularies from different origins |

#### Data Sources — Three Tiers

> [!info]
> WordPower's word intelligence comes from three tiers: paid API, free open data, and copyrighted reference material studied to inform our design.

> [!example]- Tier 1 — Paid Integration (direct API calls)
>
> | Source | What it provides | Cost |
> |---|---|---|
> | **Oxford Dictionaries API** | Definitions, pronunciation audio, phonetics, examples, part of speech | ~$63/mo (£50, cached) |

> [!info]- Dictionary API Comparison — Phase 1 vs Phase 2
>
> Oxford API is the long-term source (Phase 2+), but it requires a paid key and a backend to protect it. Phase 1 is web-only and local-only — no server. We evaluated free alternatives for Phase 1:
>
> | Criteria | Free Dictionary API | WordsAPI | Wiktionary (direct) | Datamuse |
> |---|---|---|---|---|
> | Definitions | Yes | Yes | Yes (hard to parse) | No |
> | Pronunciation audio | Yes | No | Yes (hard to parse) | No |
> | Phonetics (IPA) | Yes | Yes | Yes (hard to parse) | Partial |
> | Example sentences | Yes | No | Yes (hard to parse) | No |
> | API key required | No | Yes (RapidAPI) | No | No |
> | Rate limits | None | Limited free tier | None | 100K/day |
> | Dart packages on pub.dev | Yes | No | No | No |
>
> **Decision:** ==Free Dictionary API (dictionaryapi.dev)== for Phase 1.
>
> - Covers all MVP needs: definitions, POS, phonetics, audio URLs, examples
> - No API key, no rate limits, no cost
> - Wiktionary data served as clean JSON — reliable and community-maintained
> - Existing Dart packages (`free_dictionary_api_v2`) reduce integration work
> - Endpoint: `https://api.dictionaryapi.dev/api/v2/entries/en/{word}`
>
> **Why not stay on Free Dictionary API permanently?**
>
> | | Free Dictionary API | Oxford Dictionaries API |
> |---|---|---|
> | Data quality | Good (Wiktionary-sourced) | Best (professional lexicographers) |
> | Audio quality | Mixed (some words missing) | Consistent (native speaker recordings) |
> | Sense disambiguation | Basic | Detailed (per-sense definitions with examples) |
> | Register/frequency metadata | None | Yes (formal/informal, frequency bands) |
> | Uptime SLA | None (community project) | Commercial SLA |
> | CEFR level hints | None | Available in response metadata |
>
> Oxford's data quality justifies the ~£50/mo cost once we have a backend to cache responses (Phase 2). The ==server-side cache== (see [[#Dictionary Caching Architecture]]) means actual API call volume stays minimal regardless of user count.
>
> **Migration path:** `DictionaryService` is implemented behind an abstract interface from day one (WP-5). Swapping Free Dictionary for Oxford in Phase 2 is a single implementation class change — no frontend rewrites.

> [!example]- Tier 2 — Free/Open Data (shipped as static assets or database seed data)
>
> | Source | What it provides | License |
> |---|---|---|
> | **Open English WordNet (2025)** | 117K+ synonym sets (synsets), semantic hierarchy (is-a, part-of), antonyms, definitions. Primary source for synonyms, related words, and domain auto-tagging. | CC BY 4.0 |
> | **CEFR-J / Words-CEFR-Dataset** | Word → CEFR level mapping with POS, ~7,600 words. Primary source for level assignment. | Free for commercial use |
> | **Wordfreq** | Word frequency data across multiple corpora, 400K+ words. Powers "learn useful words first" and supplements CEFR leveling. | MIT |
> | **Roget's Thesaurus 1911** | 1,022 thematic categories with word clusters. Supplements WordNet with broader thematic groupings for quiz distractors and word discovery. | Public domain |

> [!example]- Tier 3 — Copyrighted Reference (studied, not copied)
>
> These are purchased/subscribed to, studied for methodology and structure, then used to inform our own original domain taxonomy and learning design. ==No data is extracted or redistributed.==
>
> | Source | What we learn from it | Access |
> |---|---|---|
> | **HTOED** (Historical Thesaurus of the OED) | How to structure a semantic taxonomy of English — the three-tier division (External World / Mind / Society), how categories relate hierarchically, how to handle words that belong in multiple domains | OED subscription (~£100/yr) |
> | **David Crystal — Words in Time and Place** | How semantic fields work in practice across 15 worked examples, how words within a field relate chronologically and thematically, what makes a good domain boundary | Book (~£15) |
> | **English Vocabulary Profile (full)** | How Cambridge assigns CEFR levels — what criteria distinguish B1 from B2, how polysemous words get different levels per sense, how collocations factor in | Cambridge site (free lookup, study methodology) |
> | **Oxford Learner's Dictionaries** | How Oxford organizes topic vocabulary for learners, which semantic groupings work best for language education, how to balance breadth vs depth per topic | Free online access |

#### How Levels Get Assigned Automatically

Words are auto-tagged when fetched from the Oxford API using these sources (in priority order):

1. **CEFR-J Dataset** — Direct word → level lookup in the 20MB SQLite database. Covers ~7,600 common words.
2. **Wordfreq ranking** — For words not in CEFR-J, frequency rank is mapped to a CEFR level (top 1,000 → A1-A2, top 3,000 → B1, top 6,000 → B2, top 10,000 → C1, beyond → C2). Methodology informed by studying the English Vocabulary Profile.
3. **Oxford API metadata** — Register and frequency info from the API response itself.
4. **Fallback** — Words not found in any source default to B2 (upper intermediate) and can be manually adjusted.

#### How Domains Get Assigned Automatically

1. **WordNet semantic hierarchy** — WordNet's is-a tree maps naturally to the domain tree (e.g., "fever" → hyponym of "illness" → Body & Health). Primary and most accurate method.
2. **Roget's category mapping** — The 1,022 categories are mapped to WordPower domains as a supplement for words where WordNet's hierarchy is less clear.
3. **Oxford API definition keywords** — Pattern matching on definitions (e.g., "a medical condition" → Body & Health)
4. **Pre-built override table** — Curated mapping for modern words not in WordNet or Roget's (technology, internet, etc.)
5. **User tagging** — Users can reassign or add domains to any word

#### Word Relationship Engine

Multiple sources are combined to power word connections:

| Feature | Primary source | Supplementary source |
|---|---|---|
| **Synonyms** | WordNet synsets (precise, curated) | Roget's clusters (broader groupings) |
| **Antonyms** | WordNet antonym links | Roget's adjacent opposite entries |
| **Related words / word discovery** | WordNet (hypernyms, hyponyms, meronyms) | Roget's thematic clusters |
| **Quiz distractors** | Roget's same-category words (close but wrong) | WordNet sibling synsets |
| **Word families** | WordNet derivational links | — |
| **Domain auto-tagging** | WordNet is-a hierarchy | Roget's category mapping |

> [!example]- Processing pipeline (one-time, at build)
>
> ```mermaid
> flowchart TD
>     A["Open English WordNet 2025<br/>(CC BY 4.0)"] --> D["Parse synsets,<br/>relationships, hierarchy"]
>     D --> E["Map hypernym chains<br/>to WordPower domains"]
>     D --> F["Extract synonym/antonym/<br/>related word lists"]
> 
>     B["Roget's 1911<br/>(public domain)"] --> G["Parse 1,022 entries"]
>     G --> H["Filter archaic words<br/>(cross-ref with Wordfreq)"]
>     H --> I["Map categories to<br/>WordPower domains"]
>     H --> J["Extract thematic clusters<br/>for quiz distractors"]
> 
>     C["CEFR-J + Wordfreq"] --> K["Build word → CEFR<br/>level lookup table"]
>     C --> L["Build frequency<br/>rank table"]
> 
>     E & F & I & J & K & L --> M[("Unified Dataset")]
>     M --> N["Static asset in app"]
>     M --> O["PostgreSQL<br/>dictionary tables"]
> ```

#### User Experience

> [!tip] Design principle
> The user's own collection is the centre of the app. Browsing and discovery ==always start from words the user has saved==.

| Path | Example |
|---|---|
| **Jot & enrich** | User hears "prognosis" at the doctor → jots it down → app auto-fills: Body & Health, C1, root: *gnos-* (to know), synonyms, pronunciation |
| **Browse your notebook** | Filter your collected words by domain, level, root family, or list |
| **Discover from your words** | User saved "transport" → app suggests: "You know the root *port-* (to carry). Want to add *export*, *import*, *portable* to your notebook?" |
| **Similar word suggestions** | User has 5 Body & Health words → app surfaces related words at the same CEFR level: "You might also encounter *ailment*, *symptom*, *diagnosis*" |
| **Combine axes** | "Show me my B1 Business words" → filters your collection: Work & Business × B1 |
| **Custom lists** | User creates "IELTS Prep" list → organizes collected words from any domain/level/family |
| **Level progress** | "You've collected 40 B2 words and mastered 28 — here are B2 words related to ones you already know" |

### 2.7 User Accounts & Cloud Sync

- User authentication via Firebase Auth (email/password, Google Sign-In, Apple Sign-In)
- Cloud database (PostgreSQL via Neon) accessed through Spring Boot API
- Real-time sync across devices
- Offline support with local cache — syncs when back online

## 3. Target User

> [!quote]
> English language learners who want a personalized vocabulary tool — not a fixed curriculum. Users who prefer to ==collect words they encounter in real life== (reading, conversations, exams) and actively practice them.

## 4. Language Scope

- **Target language:** English
- **Interface/translations:** Initially English UI; native-language translation field available per word for personal reference
- Future: expandable to other target languages if demand exists

## 5. Platform Strategy

> [!info] Approach
> Web first for fast iteration and validation, then iOS for the natural mobile use case, then Android if traction proves demand.

| Phase | Platform | Rationale |
|---|---|---|
| Phase 1 — MVP | Web | Zero friction — deploy, share a URL, iterate fast. No app store costs or review delays |
| Phase 2 — Cloud & Enrichment | Web + iOS | iOS brings the natural mobile use case (collect words on the go, quick reviews) |
| Phase 3–5 | Web + iOS | Single Flutter codebase targets both |
| Phase 6 — Launch | Web + iOS | App Store + web deployment |
| Post-launch | + Android | Added if the product proves successful |

## 6. Technical Stack

| Layer | Technology |
|---|---|
| **Frontend** | Flutter (Dart) |
| **State Management** | Riverpod |
| **Local Storage** | SQLite via drift (mirrors PostgreSQL schema for sync) |
| **Backend Testing** | Testcontainers (PostgreSQL) for component/integration tests |
| **Backend API** | Spring Boot (Java 21) |
| **Auth** | Firebase Auth (email/password, Google Sign-In, Apple Sign-In) |
| **Database** | PostgreSQL via Neon (serverless) |
| **Cloud** | Google Cloud Platform (Cloud Run) |
| **Dictionary API** | **Merriam-Webster Learner's** (primary, Phase 4+) + **Free Dictionary API** (coverage fallback). Cambridge was shelved post-spike ([#350](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/350)) due to licensing. Oxford is being reconsidered for Phase 6 pending pricing model — see [#513](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/513). All sources go through the multi-source `DictionaryAggregator` with composite `(word, source)` cache key. |
| **Word Intelligence** | Open English WordNet 2025 (synonyms, hierarchy, domains) + Roget's 1911 (thematic clusters, quiz distractors) |
| **CEFR Leveling** | CEFR-J Dataset + Wordfreq (frequency-to-level mapping) |
| **Reference Material** | HTOED, David Crystal's *Words in Time and Place*, English Vocabulary Profile, Oxford Learner's Dictionaries — studied for taxonomy design and leveling methodology |
| **TTS** | Platform-native TTS + dictionary audio files |
| **CI/CD** | GitHub Actions |

### Environments

| Environment | Purpose | Backend (Cloud Run) | Database (Neon) | Firebase Project |
|---|---|---|---|---|
| **DEV** | Local development, feature branches | dev instance | dev branch/database | dev project |
| **TEST** | Integration testing, PR validation, staging | test instance | test branch/database | test project |
| **PROD** | Live users | prod instance | prod database | prod project |

## 7. Key Screens

> [!important]
> **Add Word** is the ==most important screen== — it must be the fastest, lowest-friction path in the app.

1. **Home / Dashboard** — Today's review count, streak, words collected this week, progress stats
2. **Add Word** — Quick-capture screen: type a word, tap save, app enriches it automatically. Minimal friction — ==this is the most important screen==
3. **My Words** — Browse, search, filter your collected words (by domain, level, root family, status, or list)
4. **Word Detail** — Full word card with auto-fetched info + personal notes, domain badge, CEFR level, root family, edit capability
5. **Discover** — Word suggestions based on your collection: same domain, same level, same root family. "Words you might encounter next"
6. **Quiz Session** — Active quiz with the selected quiz type (can filter by domain/level from your collection)
7. **Review Queue** — SRS-driven daily review session (mixed quiz types, drawn from your words)
8. **Import** — CSV/Excel upload and field mapping
9. **Profile / Settings** — Account, sync status, quiz preferences, target CEFR level, notifications

## 8. Data Model (High-Level)

```mermaid
erDiagram
    User ||--o{ WordList : creates
    User ||--o{ UserWord : collects
    UserWord }o--|| DictionaryCache : references
    WordList ||--o{ UserWord : contains
    DictionaryCache }o--|| RootFamily : "belongs to"

    User {
        string id PK
        string email
        string displayName
        timestamp createdAt
    }

    WordList {
        string id PK
        string name
        string description
        timestamp createdAt
    }

    UserWord {
        string id PK
        string wordId FK
        string personalNotes
        string nativeTranslation
        float easeFactor
        int interval
        int repetitions
        date nextReviewDate
        date lastReviewDate
        enum status "new | learning | review | mastered"
    }

    DictionaryCache {
        string word PK
        string[] definitions
        string partOfSpeech
        string phonetic
        string audioUrl
        string[] exampleSentences
        string[] synonyms
        string[] antonyms
        string domain
        string domainPath
        enum cefrLevel "A1 | A2 | B1 | B2 | C1 | C2"
        int frequencyRank
        string rootId FK
        string source
        timestamp fetchedAt
    }

    RootFamily {
        string rootId PK
        string root
        string meaning
        enum origin "germanic | latin | greek"
        string[] words
        string[] commonPrefixes
        string[] commonSuffixes
        string[] exceptions
    }
```

## 9. Monetization

- **Model:** 7-day free trial → paid subscription
- **Pricing:** ==$4.99/month== or ==$29.99/year==
- **Free trial gives full access** — users experience Oxford-quality data before deciding
- **Break-even:** ~19 paying users at $4.99/mo (covers ~$78/mo infrastructure at launch; ~$15/mo during development without Oxford API)
- **App Store / Play Store cut:** 15% (Apple Small Business Program, Google reduced rate under $1M)

> [!example]- Monthly Cost Baseline (500 active users)
>
> | Expense | Cost |
> |---|---|
> | Oxford API Lite | ~$63 (£50) |
> | Apple Developer Program | $8.25 |
> | Google Play (amortized) | ~$2 |
> | Firebase Auth | $0 |
> | Neon PostgreSQL | $0–19 |
> | GCP Cloud Run | $0–10 |
> | **Total** | **~$73–102** |

### Dictionary Caching Architecture

> [!important]
> A shared, server-side cache ensures each English word is fetched from Oxford ==exactly once==, regardless of how many users look it up.

```mermaid
flowchart LR
    A["Flutter App"] -->|"GET /api/words/{word}"| B["Spring Boot API"]
    B -->|"Check cache"| C[("PostgreSQL<br/>dictionary_cache")]
    C -->|"CACHE HIT<br/>(most calls)"| B
    B -->|"CACHE MISS only"| D["Oxford API"]
    D -->|"Save to cache"| C
    B -->|"Return data"| A
```

> [!example]- Flow detail
>
> 1. User types a word in the app
> 2. App calls the Spring Boot API (`GET /api/words/{word}`)
> 3. API checks `dictionary_cache` table in PostgreSQL
>    - **HIT** → return cached data immediately (no Oxford API call)
>    - **MISS** → call Oxford API → save response to `dictionary_cache` → return to user
> 4. All future lookups for that word by any user are served from PostgreSQL

> [!example]- `dictionary_cache` table row
>
> ```json
> {
>   "word": "ambiguous",
>   "definitions": ["..."],
>   "partOfSpeech": "adjective",
>   "phonetic": "/amˈbɪɡjʊəs/",
>   "audioUrl": "https://...",
>   "exampleSentences": ["..."],
>   "synonyms": ["..."],
>   "antonyms": ["..."],
>   "domain": "communication",
>   "domainPath": "The Mind > Communication",
>   "cefrLevel": "B2",
>   "frequencyRank": 4521,
>   "rogetCategory": 520,
>   "relatedWords": ["vague", "unclear", "equivocal", "enigmatic", "cryptic"],
>   "source": "oxford",
>   "fetchedAt": "2026-04-15T12:00:00Z"
> }
> ```

> [!success] Why this matters
> - 500 users looking up "ambiguous" = ==**1 API call**==, not 500
> - English has ~170,000 words in common use; after a few months the cache covers nearly every word users will ever search
> - Oxford API costs stay flat at the base plan even as user count grows to thousands
> - The Oxford API key never touches the client — it stays secure in the Spring Boot API on GCP

## 10. Success Metrics

| Metric | Type | Why it matters |
|---|---|---|
| **Words collected per user per week** | Engagement | ==The notebook habit is the core engagement loop== |
| **Collection-to-review ratio** | Engagement | Are users coming back to learn what they collected? |
| Daily active users returning for review sessions | Retention | Core usage pattern |
| Average words mastered per user per month | Learning | Outcome measure |
| Review completion rate | Learning | % of due words actually reviewed |
| Retention rate (7-day, 30-day) | Retention | Long-term stickiness |

## 11. Risks

| Risk | Mitigation |
|---|---|
| Oxford API rate limits or downtime | Aggressive PostgreSQL caching (1 call per word ever); manual entry as fallback |
| Users abandoning due to lack of motivation | Streaks, progress stats, achievement badges. See [[COMPETITIVE_ANALYSIS#Why Users Abandon Vocabulary Apps]] |
| Complex SRS logic introducing bugs | Unit test the scheduling algorithm thoroughly in isolation. See [[SPACED_REPETITION#7. The SM-2 Algorithm]] |
| Cloud sync conflicts | Last-write-wins for simple fields; conflict detection for complex state |

## 12. Milestones

> [!info] Approach
> Each phase delivers a **usable product end-to-end** (skateboard → car). Phase 1 already lets users collect AND learn — every phase after that makes both better.

### Phase 1 — MVP: "Jot & Flip"

> **Platform:** Web

The simplest usable product. A user can collect words and learn them today.

| Deliverable | Details |
|---|---|
| Flutter project setup | Project structure, CI/CD skeleton, linting |
| Quick Capture | Type a word, tap save — lowest friction possible |
| Free dictionary lookup | Basic definition via free API (no Oxford yet) |
| Simple flashcard review | Flip through collected words (word ↔ definition) |
| Local-only storage | No auth, no cloud — everything on device |

### Phase 2 — Cloud & Enrichment: "Smart Notebook"

> **Platform:** Web + iOS

Words get richer, data lives in the cloud. iOS enters as the natural mobile home.

| Deliverable | Details |
|---|---|
| Firebase Auth | Email/password, Google Sign-In, Apple Sign-In |
| Cloud sync | Real-time sync across devices via Spring Boot API |
| Auto-enrichment | Definition, pronunciation (audio + IPA), part of speech, example sentences via ==Free Dictionary API== (the multi-source `DictionaryAggregator` arrived in Phase 4 with MW Learner's as primary — see Phase 4 below) |
| Word Detail View | Full word card with all enriched data + personal notes |
| iOS deployment | App Store submission for iOS |

### Phase 3 — Quiz Engine & SRS: "Learn for Real"

Learning becomes structured and scientifically timed.

| Deliverable | Details |
|---|---|
| Quiz engine architecture | Pluggable quiz type system — adding new types is easy |
| Core quiz types | Flashcards (with SRS rating), multiple choice, spelling, listening, matching, fill-in-the-blank |
| SM-2 spaced repetition | Familiarity score, intervals, next review date per word |
| Daily review queue | Auto-generated from due words, mixed quiz types |

### Phase 4 — Vocabulary System: "Organized Learning" ✅ Shipped 2026-05-18

The notebook became a real vocabulary system. All 9 epics closed. See [[PHASE_4_AUDIT]] for the full delivered scope and decisions.

| Deliverable | Status | Details |
|---|---|---|
| **Dictionary primary-source pivot** | ✅ Shipped (re-scoped) | Original plan was Cambridge Learner's as primary. After spike [#353](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/353) Cambridge's licensing was incompatible (no persistent caching, no free-product tier). Pivoted to **Merriam-Webster Learner's** as the dev primary, Free Dictionary as coverage fallback. The `DictionaryAggregator`, composite-key schema, two-pass async enrichment, and cache-miss instrumentation all shipped on the MW spine. Original epic [#350](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/350) closed as "not planned" — Oxford or Cambridge may join later if pricing changes (#513). |
| Word Lists / Folders | ✅ Shipped | Custom collections with inline-create-from-add-sheet, single-click navigation, and master-detail layout on wide windows. Epic [#383](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/383). |
| Domain browsing & filtering | ✅ Shipped | Per-domain chip landing with counts, filtered word list. Internally a flat 10-domain classifier ([#664](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/664)) with hierarchy-leaf labels on the surface — see [[DOMAIN_TAXONOMY_MAPPING]]. Epic [#384](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/384). |
| Root families | ✅ Shipped | Root → word family tree with POS-bucketed siblings and a custom morphology bundle pipeline (#526–#529, [[MORPHOLOGY_BUILD_PIPELINE]], [[ROOT_FAMILIES_ENGINE]]). v2 (top-30k bundle, more languages, alternative frequency lists) tracked under [#541](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/541) for later. Epic [#385](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/385). |
| Word discovery | ✅ Shipped | Three-action cards (Add / Not now / Don't suggest) with per-Roget-seed caps and a hash-based tiebreaker so results aren't alphabetical clusters ([#596](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/596)). Post-quiz suggestion is still future. Epic [#386](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/386). |
| Dashboard | ✅ Shipped | Stats page with CEFR distribution chart, 7-day activity chart, streak + words-mastered cards. Epic [#387](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/387). |
| Least-recently-quizzed candidate ordering | ✅ Shipped | `UserWord.lastQuizzedAt` column drives candidate-pool ordering. Folding SRS-due prioritisation into the same pool is deferred. See [[QUIZ_ENGINE#3. Candidate Pool]]. |
| Mixed quiz-type sessions | ✅ Shipped | One session can interleave MCQ + FITB + flashcards. Epic [#389](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/389). |
| Quiz-content variety (anti-string-pairing) | ✅ Shipped | MCQ correct-answer sense rotation ([#411](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/411)), FITB LRU stem rotation ([#412](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/412)), `quiz_content_usage` tracking ([#413](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/413)). Epic [#390](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/390). |
| Reduce capture friction | ✅ Shipped (Quick Capture surface) | Quick Capture got autofocus, duplicate detection with `View` action, instant error-helper clear, web DOM shim cleanup on route pop, notes-label fix. Browser extension + share-sheet + OCR-from-screenshot deferred to Phase 6 (distribution) / V2 (rollout polish). Epic [#391](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/391). |

#### Phase 4 — process & workflow improvements (also shipped)

Two failure modes surfaced repeatedly during the Phase 4 bug-fix sprint and prompted workflow changes. Both are now live:

| Change | Trigger | What it adds |
|---|---|---|
| **Proof-of-fix gate** ([#689](https://github.com/AnunnakiCosmoCrew/WordPower-app/pull/690)) | #623 shipped three speculative fixes that all passed CI but didn't stop the user-visible exception. Unit tests pass, behavior still broken. | Every `bug`-labelled PR must include a Chrome MCP screenshot (frontend) or curl/output excerpt (backend) demonstrating the user-visible flow works after the fix. Escape hatch: `no-proof-required` label with explanation. Lives in `.github/PULL_REQUEST_TEMPLATE.md`, `CLAUDE.md`, and `.github/copilot-instructions.md`. |
| **Bug-close-audit hardening** ([#699](https://github.com/AnunnakiCosmoCrew/WordPower-app/pull/700) + [#703](https://github.com/AnunnakiCosmoCrew/WordPower-app/pull/704)) | The audit's commit-reference grep only recognised `#{N}`, but squash-merge of `WP-{N}` PRs drops the body. And the audit treated its own auto-reopens as new evidence, creating a close → reopen → close lock. | Audit now matches both `#{N}` and `WP-{N}` commit refs, and filters out reopens triggered by `github-actions[bot]` so only human reopens move the `--since` pointer. |

#### Phase 4 — diagnostic pattern that worked (write it down)

After four failed speculative fix attempts on #623 (Dart exception on every page load), the bug was root-caused in 15 minutes by **building a profile bundle and reading the unobfuscated stack**:

```bash
cd frontend
flutter build web --profile --source-maps --base-href "/" \
  --dart-define=WORDPOWER_API_BASE_URL=...
firebase hosting:channel:deploy debug-NNN --project wordpower-f2398 --expires 24h
# Open the channel URL in Chrome MCP / DevTools. Console [EXCEPTION] line now has readable Dart frames.
```

This is now the recommended path for any "obfuscated stack at `main.dart.js:NNNN`" bug. The same approach diagnosed [#624](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/624) (existing-IndexedDB trap in `drift_flutter`, not the COOP/COEP regression everyone assumed).

### Phase 5 — Launch Prep ✅ Closed 2026-05-20

> [!info] Strategy pivot (2026-05-19)
> The original Phase 5 ("Advanced Modes: Deep Practice") was descoped after Phase 4 closure. Phase 4 already ships a complete vocabulary-notebook-and-learning product end-to-end, so we're pulling forward only what genuinely affects launch quality and deferring the rest to [[#V2 — Post-Launch Backlog]]. The pivot trades 5–7 weeks of pre-launch polish for real-user signal at launch — FSRS in particular trains *better* on real telemetry than dogfood telemetry.

A short hardening sprint that pulls forward the launch-critical pieces from the original Phase 5 scope. Tracked on GitHub with the `pre-launch` label.

| Deliverable | Why pre-launch | Issue |
|---|---|---|
| Playwright E2E suite for Flutter web | Phase 4 re-test cycle found 4 of 11 "fixed" bugs had regressed in production; JaCoCo + Flutter `integration_test` caught none. Playwright targets exactly that bug class — deploy-infra issues, runtime DOM leaks, end-to-end data flow, runtime exceptions. See [[PLAYWRIGHT_PRIMER]]. | [#705](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/705) |
| Flutter `integration_test` for iOS + Android | Web is covered by Playwright; this covers mobile. Phase 4 audit recommendation #2. | [#706](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/706) |
| Sync-divergence regression test | #567/#572 showed local Drift cache could diverge from server (frontend had 23 words, backend had 2). Property test prevents data-loss regression. Phase 4 audit recommendation #3. | [#708](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/708) |
| Notifications (review reminders + streak nudges) | The one V2 feature that meaningfully affects launch retention. Day-1 / 7-day / 30-day numbers without push reminders will mislead subsequent product decisions. | [#715](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/715) |
| Oxford API decision (re-evaluate) | Resolve [#513](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/513) before Phase 6 launch planning — either MW Learner's locks in as production primary, or Oxford re-enters if pricing has shifted. | [#513](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/513) |

### Phase 6 — Launch: "Ship It" ✅ Shipped 2026-06-08 (web + iOS 1.0; onboarding carried to Phase 7)

> **Platform:** Web + iOS (Android added post-launch if successful)

Polish and publish.

| Deliverable | Details |
|---|---|
| Oxford API integration (re-evaluate) | Originally planned for Phase 6 as a Free-Dictionary replacement. Re-evaluating against MW Learner's-as-primary (now shipping in Phase 4): Oxford's terms now ban persistent caching on affordable tiers, so the "1 call per word ever" caching model needs re-validation. Tracked in [#513](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/513). If Oxford remains incompatible, MW Learner's stays the primary into launch. |
| Onboarding flow | First-run experience explaining the collect → learn loop |
| UI polish | Animations, transitions, edge cases, accessibility |
| Beta testing | TestFlight (iOS) + web beta |
| Store submission | iOS App Store + web deployment |
| Analytics | Usage tracking, funnel analysis, crash reporting |

### Phase 7 — v1.1: "First hundred users"

> Scoped 2026-10-24.

> [!info] Where v1.0 landed
> Web went live at lexipower.app and iOS 1.0 reached the App Store on **2026-06-08** (free, no in-app purchase). Through 2026-10-24: no ratings, prod backend at ~19 API requests in 30 days, no product change merged since 2026-06-27. The launch epics ([#830](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/830), [#838](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/838), [#825](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/825)) are closed as done.

**Purpose.** Make the app findable, startable and measurable, then let real usage decide what V2 is. Nothing in the V2 backlog gets built before retention can be read. Tracked as the GitHub milestone [v1.1 — First hundred users](https://github.com/AnunnakiCosmoCrew/WordPower-app/milestone/1) (due 2026-11-14).

| Track | What ships | Issues |
|---|---|---|
| **1. Discoverability** | Astro marketing site at the `lexipower.app` root, the Flutter app on `app.lexipower.app`, four explainer pages, SEO basics, App Store listing refresh. Flutter renders to canvas, so the current root is invisible to search engines: this is the one structural blocker on organic acquisition. | Epic [#840](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/840): #841, #843–#848, [#833](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/833), [#1126](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/1126) |
| **2. Measurement** | The three [[#10. Success Metrics]] defined as queries and verified against prod events; GA4 and Firebase Auth wired into the cosmocrew-metrics dashboard. | [#1127](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/1127), [cosmocrew-metrics#80](https://github.com/AnunnakiCosmoCrew/cosmocrew-metrics/issues/80) |
| **3. First-run onboarding** | Three-screen collect → learn → review explainer, empty-notebook state with "add your first word" and a first-review nudge, each with an `integration_test` on three platforms. The Phase 6 onboarding deliverable, never built. | Epic [#1128](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/1128): #1129, #1130 |
| **4. Release process** | Tag `v1.0.0` retroactively, move the CHANGELOG, write the release routine, ship `1.0.1` through it; finish the Actions-minutes cut. | Epic [#821](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/821): [#1131](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/1131), [#1068](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/1068) |

**Decisions recorded with the scope (2026-10-24):**

- **Dictionary:** Merriam-Webster Learner's stays the production primary with Free Dictionary fallback; Oxford does not re-enter (its terms ban persistent caching on affordable tiers, which breaks the one-call-per-word cache model, and there is no quality or cost pressure). Closes [#513](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/513). Reopen only on a real user signal about definition quality.
- **Pricing:** the app stays free through v1.1. The subscription in [[#9. Monetization]] is not built until there is a retention curve to price against.
- **Android:** still deferred ([#839](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/839), parked).
- **V2:** every epic below is parked in Backlog without a milestone (comment on each epic dated 2026-10-24). The trigger to unpark is a measurable retention number from Track 2, not a calendar date.

**Done when:** the marketing site is indexed and sends visitors to the store and the web app; the dashboard shows signed-up users, 7-day active and the three product metrics from real data; a fresh account sees the onboarding once; `v1.0.1` is tagged, released and in the App Store.

### V2 — Post-Launch Backlog

> [!warning] Parked 2026-10-24
> All nine epics stay in Backlog without a milestone until [[#Phase 7 — v1.1: "First hundred users"]] ships and retention is measurable. The 2026-05-19 rationale below still holds; the signal it waits for does not exist yet.

Items originally scoped for Phase 5 ("Advanced Modes: Deep Practice") and deferred to a post-launch V2 milestone after the 2026-05-19 strategy pivot. Each lives in the GitHub backlog with full sub-issue breakdown under the `v2` label.

The rationale for deferring rather than building pre-launch: each of these is a depth/engagement layer on top of an already-working learning loop. Real-user signal is more valuable than pre-launch polish on features whose audience hasn't engaged with the V1 catalog yet.

| Deliverable | Why V2 | Epic |
|---|---|---|
| **FSRS migration** | Optimization, not table stakes. SM-2 powers Anki and works fine. FSRS *trains* on real-user telemetry — V2 timing means the per-user models start from the real distribution, not 5–10 dogfooders. | [#710](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/710) |
| **Semantic quizzes** (Synonym/Antonym Match, Odd One Out) | Variety expansion — V1's 6 quiz types already cover all 3 cognitive tiers (production / assisted production / recognition / self-assessed). | [#711](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/711) |
| **Contextual quizzes** (Collocation, Error Correction, Sentence Scramble) | Highest-data-source-risk feature in the original Phase 5 — collocation source unresolved (Oxford Collocations licensing vs mining pipeline). Defer to V2 with real-traffic signal informing the source decision. | [#712](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/712) |
| **Gamified modes** (Speed Recall, Definition Reverse, Word Ladder) | Pure engagement layer for power users. | [#713](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/713) |
| **CSV/Excel import + export** | Migration tool for users coming from Anki/Quizlet. Tiny day-1 audience; build when real users request specific source formats. | [#714](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/714) |
| **Offline progressive sync** | Already conditional on telemetry showing cold-start hurts. V2 verifies the trigger via real users rather than dogfood. | [#716](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/716) |
| **Embedding-based domain suggestions** | UX polish on a working feature (manual domain override). Production rollout pending budget call. | [#717](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/717) |
| **Algorithm spec docs** | Only needed when the corresponding V2 epic starts. | [#707](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/707) |
| **Lexical-data dogfooding** | Preflight for Semantic Quizzes V2 work. | [#709](https://github.com/AnunnakiCosmoCrew/WordPower-app/issues/709) |

```mermaid
timeline
    title WordPower Development Phases
    Phase 1 — MVP (Web) : Flutter setup, local storage
                        : Quick capture word entry
                        : Free dictionary lookup
                        : Simple flashcard review
    Phase 2 — Cloud & Enrichment (Web + iOS) : Firebase auth + Spring Boot API
                                              : Free Dictionary API + server-side caching
                                              : Auto-enrichment, word detail view
    Phase 3 — Quiz Engine & SRS : Core quiz types (6 types)
                                : SM-2 spaced repetition
                                : Daily review queue
    Phase 4 — Vocabulary System (shipped 2026-05-18) : MW Learner's primary + Free Dictionary fallback
                                : Lists, folders, domain browsing
                                : Root families, word discovery
                                : Dashboard, stats, streaks
                                : Quiz-content variety, mixed sessions
                                : Proof-of-fix gate (workflow)
    Phase 5 — Launch Prep : Playwright + native integration_test
                          : Sync-divergence regression test
                          : Notifications
                          : Oxford API decision
    Phase 6 — Launch (shipped 2026-06-08) : Web + iOS 1.0 on the App Store
                     : Polish, TestFlight beta
    Phase 7 — v1.1 First hundred users : Marketing site + SEO + store listing
                     : Success metrics on the dashboard
                     : First-run onboarding
                     : Release process, 1.0.1
    V2 (parked until retention is measurable) : FSRS migration
                     : Semantic + contextual + gamified quizzes
                     : CSV import/export, offline upgrade
                     : Embedding domain suggestions
```
