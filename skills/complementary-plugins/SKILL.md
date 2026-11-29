---
name: complementary-plugins
description: List and install plugins that complement ideation-planning: brainstorm, business-idea-eval. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `ideation-planning` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `brainstorm` | `danielrosehill` | Brainstorm N ideas grounded in your context, then tick which to pursue: general, tools/plugins, career (companies, roles, transitions) and blockers… | https://github.com/danielrosehill/Brainstorm |
| `business-idea-eval` | `danielrosehill` | Evaluate, refine, and develop business ideas through structured lenses — VC review, TAM, B2B/B2C fit, assumptions, objections, hardware feasibility,… | https://github.com/danielrosehill/Claude-Business-Idea-Eval-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install brainstorm@danielrosehill
   claude plugins install business-idea-eval@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- brainstorm generates ideas, ideation-planning evaluates and plans them, business-idea-eval stress-tests the chosen one.
