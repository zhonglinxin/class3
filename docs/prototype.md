# Prototype (Wireframes) - Literary Scoring Website

Language note: UI copy examples are in English for engineering consistency.

---

## 0) Core concept (MVP)

Users can:

- Browse works
- Open a work detail page
- Submit a score using a clear rubric
- See leaderboards

---

## 1) Information architecture

- `/` Home (discover + search)
- `/works/[id]` Work detail (overview + rubric + reviews summary)
- `/works/[id]/rate` Rate a work (form)
- `/leaderboard` Leaderboard (filters)

Optional (phase 2):

- `/login`
- `/me` Profile
- `/admin` Admin console

---

## 2) Data model (conceptual)

### Work

- `id`
- `title`
- `author`
- `originalLanguage` (optional)
- `year` (optional)
- `genre` (optional)
- `summary`
- `coverImageUrl` (optional)
- `tags` (array)

### Rating (one submission)

- `id`
- `workId`
- `userId` (optional for MVP; can be anonymous)
- `createdAt`
- `overallScore` (0-100)
- `dimensionScores` (see rubric)
- `confidence` (Low/Medium/High)
- `shortComment` (max 200 chars)

---

## 3) Rubric (simple, understandable, defensible)

### Scoring scale

- Each dimension: 0-10
- Overall score: weighted to 0-100

### Dimensions (MVP default)

- **Craft** (0-10): language, structure, coherence
- **Originality** (0-10): novelty of ideas/voice
- **Depth** (0-10): themes, insight, complexity
- **Impact** (0-10): emotional/intellectual resonance

### Weights (MVP default)

- Craft: 35%
- Originality: 25%
- Depth: 25%
- Impact: 15%

Overall formula:

\[
overall = (craft*0.35 + originality*0.25 + depth*0.25 + impact*0.15) * 10
\]

---

## 4) Wireframes

### 4.1 Home `/`

Purpose: discover works and jump into scoring.

```
┌──────────────────────────────────────────────────────────────┐
│ Header: Logo | Search [____________________] (Search)        │
│         Leaderboard                                          │
├──────────────────────────────────────────────────────────────┤
│ Hero                                                         │
│ "Score literary works with a clear rubric."                  │
│ [Browse Works]   [How scoring works]                          │
├──────────────────────────────────────────────────────────────┤
│ Filters: Genre [v]  Language [v]  Year [v]  Tags [v]         │
├──────────────────────────────────────────────────────────────┤
│ Work Cards (grid/list)                                       │
│ ┌───────────────┐  ┌───────────────┐  ┌───────────────┐      │
│ │ Cover         │  │ Cover         │  │ Cover         │      │
│ │ Title         │  │ Title         │  │ Title         │      │
│ │ Author • Year │  │ Author • Year │  │ Author • Year │      │
│ │ Avg 84/100    │  │ Avg 76/100    │  │ Avg 92/100    │      │
│ │ [View] [Rate] │  │ [View] [Rate] │  │ [View] [Rate] │      │
│ └───────────────┘  └───────────────┘  └───────────────┘      │
├──────────────────────────────────────────────────────────────┤
│ Footer                                                       │
└──────────────────────────────────────────────────────────────┘
```

Key interactions:

- Search by title/author keyword
- Click a work card → Work detail
- Click Rate → Rate page for that work

Empty state:

- If no results: show "No works found" + clear filters button.

---

### 4.2 Work detail `/works/[id]`

Purpose: provide context + aggregated rating summary + CTA to rate.

```
┌──────────────────────────────────────────────────────────────┐
│ Header: Logo | Search | Leaderboard                          │
├──────────────────────────────────────────────────────────────┤
│ [Cover]  Title                                               │
│         Author • Year • Genre                                 │
│         Tags: #... #... #...                                  │
│ [Rate this work]                                              │
├──────────────────────────────────────────────────────────────┤
│ Summary                                                      │
│ - Short description of the work                               │
├──────────────────────────────────────────────────────────────┤
│ Rating summary                                                │
│ Avg overall: 84/100   (N=128)                                 │
│ Craft 8.6  Originality 7.8  Depth 8.2  Impact 8.0             │
│ [Distribution chart placeholder]                              │
├──────────────────────────────────────────────────────────────┤
│ Recent comments (optional)                                   │
│ - "..." (score + confidence)                                 │
│ - "..."                                                      │
│ [View more]                                                  │
└──────────────────────────────────────────────────────────────┘
```

Key interactions:

- Rate this work → `/works/[id]/rate`
- Optional: show only short comments, no long review system in MVP.

---

### 4.3 Rate a work `/works/[id]/rate`

Purpose: quick scoring with clear hints to keep users consistent.

```
┌──────────────────────────────────────────────────────────────┐
│ Back  | Rate: Title by Author                                 │
├──────────────────────────────────────────────────────────────┤
│ Rubric tips (collapsible)                                    │
│ - Craft: language, structure, coherence                       │
│ - Originality: voice, novelty                                 │
│ - Depth: themes, insight                                      │
│ - Impact: resonance                                           │
├──────────────────────────────────────────────────────────────┤
│ Sliders (0-10)                                                │
│ Craft         [----●------]  8                                 │
│ Originality   [---●-------]  7                                 │
│ Depth         [----●------]  8                                 │
│ Impact        [----●------]  8                                 │
│                                                              │
│ Confidence: ( ) Low  (●) Medium  ( ) High                      │
│ Comment (optional, max 200):                                  │
│ [__________________________________________________________]  │
│                                                              │
│ Calculated overall: 84/100                                    │
│ [Submit score]                                                │
└──────────────────────────────────────────────────────────────┘
```

Validation (MVP):

- All 4 sliders required
- Comment optional
- Prevent accidental spam: simple cooldown (e.g., 1 per work per hour per device) in phase 2

Submit result:

- Success → redirect back to work detail with a toast: "Thanks! Your score is recorded."
- Failure → inline error + retry

---

### 4.4 Leaderboard `/leaderboard`

Purpose: show top works by overall score with enough context.

```
┌──────────────────────────────────────────────────────────────┐
│ Header: Logo | Search | Leaderboard                           │
├──────────────────────────────────────────────────────────────┤
│ Leaderboard                                                   │
│ Filters: Period [All v]  Genre [All v]  Language [All v]       │
│ Sort: (●) Overall  ( ) Craft  ( ) Originality  ( ) Depth  ( ) Impact │
├──────────────────────────────────────────────────────────────┤
│ Table                                                         │
│ #  Title                  Author        Avg  N    Trend        │
│ 1  ...                    ...           92  88   ↑             │
│ 2  ...                    ...           90  120  →             │
│ 3  ...                    ...           89  40   ↓             │
│ [Click row → work detail]                                     │
└──────────────────────────────────────────────────────────────┘
```

Rules:

- Display only works with minimum rating count (e.g., N >= 10) to reduce noise.

---

## 5) MVP user stories (super short)

- As a visitor, I can search a work by title/author.
- As a visitor, I can view a work detail and understand its current score.
- As a visitor, I can submit a score with a rubric and see the updated average.
- As a visitor, I can browse a leaderboard filtered by period/genre.

---

## 6) Questions for you (answer with A/B or short text)

1) **Anonymous rating**: Allow anonymous users to rate in MVP?
   - A) Yes (fastest)
   - B) No (login required)

2) **What exactly are you scoring?**
   - A) Overall quality
   - B) Professionalism (more “craft-focused”)
   - C) Both (two scores)

3) **Work sources**:
   - A) Admin adds works manually
   - B) Users can submit works (needs moderation)

