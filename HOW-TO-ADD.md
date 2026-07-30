# How to Add Content (Continuation Guide)

This document is the single source of truth for extending the library.  
Read it fully before adding anything. Follow it so the structure stays clean and links keep working.

## Golden Rules

1. **Scenarios are the center.** Every new practical content starts as a scenario file.
2. **One scenario page = Dialogue + Key vocabulary + Grammar focus.** Keep these three sections together.
3. **Always update the connected reference files** (dictionary + relevant grammar notes) in the same session.
4. **Use relative Markdown links** so everything works on GitHub and offline.
5. **Keep grammar macro and simple.** Prefer grouping (verbs, pronouns, expressions…) over creating dozens of tiny files.
6. **Never mix languages.** All French content stays under `languages/french/`.

---

## Adding a New Scenario (Standard Workflow)

### 1. Create the scenario file

- Location: `languages/<lang>/scenarios/`
- Naming: `NN-short-descriptive-name.md` (e.g. `02-ordering-at-a-bakery.md`)
- Use the template: copy `templates/scenario-template.md`

### 2. Fill the three required sections

```markdown
# Scenario: Title (X exchanges)

## Dialogue
... (with English translations under each line)

## Key vocabulary
- Word / phrase = translation
  (link to dictionary entry when possible)

## Grammar focus
- Short, clear explanations of the most useful patterns in this dialogue
  (link to the deeper grammar note)
```

### 3. Update the scenarios index

Open `languages/<lang>/scenarios/_index.md` and add a line with a relative link and a one-line description.

### 4. Add every new word/phrase to the dictionary

- File: `languages/<lang>/vocabulary/dictionary.md`
- Add the entry in alphabetical order (or under a clear section).
- Include:
  - The word/phrase
  - Translation
  - Short note / example if useful
  - Link back to the scenario(s) that use it
- Then update `languages/<lang>/vocabulary/_index.md` if needed.

### 5. Expand or create the relevant grammar notes

- Look inside `languages/<lang>/grammar/`
- Preferred places:
  - `verbs/` for verb patterns, conjugations, polite forms
  - `pronouns/` for object pronouns, relative pronouns, etc.
  - `expressions/` for fixed phrases and common collocations
- If a suitable file already exists → add a short section and link back to the new scenario.
- If not → create a new focused file and update the corresponding `_index.md`.

### 6. Cross-link everything

From the scenario:
- Link key vocab items → dictionary
- Link grammar points → grammar notes

From dictionary and grammar notes:
- Link back to the scenario(s)

---

## File Naming & Organization Conventions

| Type              | Location                          | Naming example                  |
|-------------------|-----------------------------------|---------------------------------|
| Scenario          | `scenarios/`                      | `01-cafe-ordering.md`           |
| Dictionary        | `vocabulary/dictionary.md`        | (single living file)            |
| Grammar note      | `grammar/verbs/`, etc.            | `polite-requests.md`            |
| Index             | every folder                      | `_index.md`                     |
| Language home     | `languages/<lang>/`               | `README.md`                     |

- Use lowercase + hyphens.
- Numbers (`01-`, `02-`) are optional but recommended for scenarios so they sort nicely.
- Keep grammar files relatively high-level (macro groups). Split only when a file becomes too long.

---

## Adding a Completely New Language

1. Create `languages/<new-lang>/` with the same subfolders:
   - `scenarios/`
   - `vocabulary/`
   - `grammar/verbs/`, `grammar/pronouns/`, `grammar/expressions/`
2. Copy the French `_index.md` and `README.md` files as starting templates and adapt them.
3. Add the new language to the table in the root `README.md`.
4. Create at least one complete scenario following the full workflow above.

---

## Checklist for Every Addition Session

- [ ] New scenario file created from template
- [ ] Dialogue + Key vocabulary + Grammar focus all present
- [ ] Scenario added to `scenarios/_index.md`
- [ ] All new words added to `vocabulary/dictionary.md`
- [ ] Relevant grammar note(s) updated or created
- [ ] Relative links work in both directions
- [ ] Language README or main indexes updated if the addition is significant

---

## Tips for Working with an AI

When you paste this project to an AI for continuation, always:

1. Point it to this file (`HOW-TO-ADD.md`) first.
2. Tell it which language you are working on.
3. Give it the next scenario topic (or ask it to propose one).
4. Remind it to follow the full workflow (scenario + dictionary + grammar + indexes + links).

This keeps the knowledge network coherent over time.