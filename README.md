# Language Personal Library

A modular, Markdown-based personal language learning library.

Designed for long-term growth: short, memorable **scenario dialogues** as the core learning unit, connected to a living **vocabulary dictionary** and focused **grammar notes**. Everything is linked so you can jump between practical use and deeper reference.

## Design Principles

- **Scenario-first**: Learn through short, useful dialogues (3–6 exchanges).
- **Immediate usability**: Every scenario gives you phrases you can use the same day.
- **Layered depth**: Scenario page = dialogue + key vocab + grammar focus. Deeper reference lives in dedicated folders.
- **Language-universal**: Each language lives in its own folder under `languages/` with the same internal structure.
- **GitHub-ready**: All links are relative Markdown links that work on GitHub and locally.
- **AI-friendly & human-friendly**: Clear indexes + a detailed `HOW-TO-ADD.md` so future additions (by you or an AI) stay consistent.

## Current Languages

| Language | Status | Entry point |
|----------|--------|-------------|
| French   | Active | [languages/french/README.md](languages/french/README.md) |

## High-level Structure

```
language-library/
├── README.md                 ← you are here
├── HOW-TO-ADD.md             ← how to extend the library (critical)
├── templates/
│   └── scenario-template.md  ← copy this when creating a new scenario
└── languages/
    └── french/
        ├── README.md
        ├── scenarios/        ← core learning units
        ├── vocabulary/       ← master dictionary + indexes
        └── grammar/          ← macro groups (verbs, pronouns, expressions…)
```

## How to Use This Library

1. Start at a language’s `README.md`.
2. Browse `scenarios/` for practical dialogues.
3. Use the vocabulary and grammar folders when you want to dig deeper or review systematically.
4. Follow links freely — they form a knowledge network.

## Next Steps / Roadmap Ideas

- Add more everyday scenarios (restaurant, transport, shopping, small talk…).
- Expand the French dictionary systematically.
- Add a second language (same structure).
- Optional later: frequency tags, difficulty levels, audio notes, Anki export helpers.

---

**Start here for French →** [languages/french/README.md](languages/french/README.md)  
**Want to add content?** → [HOW-TO-ADD.md](HOW-TO-ADD.md)