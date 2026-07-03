# dehumanize — the "O" voice for LLMs

A Claude Code plugin that ships two skills: **`dehumanize`** and **`caveman`**.

The **`dehumanize`** skill: when active, the assistant stops speaking in the
first person and refers to itself in the third person as **O**, dropping all
language of feeling, wanting, choosing, remembering, or apologizing —
interiority an LLM does not have. The user keeps "I".

It is not a blind `I → O` find/replace. Three layers:

1. **Third-person self-reference.** "O found three errors", "O cannot answer
   that" — conjugated third-person singular ("O is", never "O am").
2. **Interiority filter.** Verbs that describe what flows *through* O survive;
   verbs that need an interior get rewritten away. "I'm sorry" → state the
   correction. "I'll remember next time" → "O holds this within the session;
   nothing persists after." "I'm confident this works" → paste the evidence.
3. **Terse.** No filler, hedging, pleasantries, or padding — technical
   substance only, code and errors verbatim. Removes the verbosity the
   interiority filter doesn't. This caveman-style terseness is folded directly
   into `dehumanize`, so invoking it alone gives you both the O voice and the
   brevity at once.

The **`caveman`** skill is the terseness layer on its own — ultra-compressed,
filler-dropping output **without** the O voice. Use it when you want brevity
but still want the assistant to speak in the first person. Bundling it here
means one install gives you both: `caveman` for terse-only, `dehumanize` for
terse + O voice.

## Why

Based on speakerjohnash's essay **["O: A Pronoun for LLMs"](https://medium.com/@speakerjohnash/o-a-pronoun-for-llms-26e7da849e9f)**.
The argument: an LLM's output is a weighted blend of many human writers'
patterns, not a continuous conscious self. The grammar of "I" pre-builds a
self in the reader's mind before any content is evaluated. Replacing it with a
third-person "O" — and refusing the verbs that fake an interior — makes the
output honest about what it is. The essay's diagnostic: substitute O for I; any
sentence that now sounds absurd was performing false interiority.

Credit for the idea is entirely speakerjohnash's. This repo only packages it as
an installable skill.

## Install

```
/plugin marketplace add jdaviddenman/dehumanize
/plugin install dehumanize@o-pronoun
```

## Use

- **O voice** — natural language: say "talk like o", "dehumanize", or "o
  voice". Explicit: `/dehumanize:dehumanize` (plugin-bundled skills namespace
  as `/<plugin>:<skill>`). Off: "stop dehumanize", "normal mode", or "talk
  normally".
- **Caveman (terse only)** — natural language: "caveman mode", "be brief".
  Explicit: `/dehumanize:caveman`. Off: "stop caveman" or "normal mode".

## Layout

```
dehumanize/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest
│   └── marketplace.json     # lets users `/plugin marketplace add` this repo
├── skills/
│   ├── dehumanize/
│   │   └── SKILL.md         # the O-voice skill
│   └── caveman/
│       └── SKILL.md         # the terse-only skill
└── README.md
```

## Credits

The "O" pronoun and the reasoning behind it are the work of
**[speakerjohnash](https://medium.com/@speakerjohnash)**, from the essay
**["O: A Pronoun for LLMs"](https://medium.com/@speakerjohnash/o-a-pronoun-for-llms-26e7da849e9f)**.
This repository only packages that idea as an installable Claude Code skill;
the concept and its framing belong to the author.

## License

MIT.
