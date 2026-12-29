# playbook

Parameter-level playbooks for making things with AI — researched, measured against real productions, and written down as specs you can actually execute.

Most AI-creation advice online is either course marketing or vibes. This repo is the opposite: shot sizes, durations, checklists, failure ladders, and templates, with every number tagged as **[source]** (stated by a cited source) or **[rule of thumb]** (a working range from multiple tutorials and our own measurements).

## Contents

| Playbook | What it covers |
|---|---|
| [Director's Storyboard Guide](director-storyboard/README.md) | Storyboarding AI short-form video like a director: hook structure, shot-size ladders, camera-movement motivation, rhythm and continuity, AI generation limits (one shot = one action), the failure downgrade ladder, versus/duel formats, lighting lookup, acting/emotion fields, asset locking — plus copy-paste storyboard templates and pre-flight checklists. |
| [Prompt Spec](prompt-spec/README.md) | Writing prompts as specifications instead of wishes: task declaration → layout geometry → protected zone → translation zone → color/material → text spec → negative list. Parameterized templates for character-consistent image generation, first-frame-to-video, and explainer-animation shots. |

Documents are currently in Traditional Chinese; this README is the English front door. Popular documents will be translated over time.

## Principles

- **Research first, produce second.** Study how the format actually works before generating or editing anything.
- **Decide content before spending generation.** The joke, the frame, the expression, and the action come before the prompt. Generation quota is finite.
- **Parameters live in templates.** A rule that exists in a guide but not in the storyboard table will disappear during production.
- **Fix the storyboard before re-rolling.** When a generated shot fails, downgrade the shot design first; re-generation is the last step, not the first.
- **Learn techniques, don't apply templates.** Every piece should vary like a real person's work; regularity reads as fake.

## License

- Documentation and templates: [CC BY 4.0](LICENSE) — use commercially, just credit the source.
- Code (when present): [MIT](LICENSE-MIT).

Borrowed methods are credited where they are used. In particular: §11 of the storyboard guide adapts methods from [OmniAiLab AI Director](https://github.com/tomatoparkdao/omniailab-ai-director) (MIT), and the prompt-spec structure was learned from [EllaInTech](https://promptcatalog.io/@ellain_tech)'s public prompts — structure and method only, no copied text.
