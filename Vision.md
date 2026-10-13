# Vision

## Problem

The skills of [ssoft-hub/ai](https://github.com/ssoft-hub/ai) grew one at a time. Nothing
fixed where a rule belongs, so one skill mixed several processes, names did not say what a
skill covered, and changing one skill meant correcting references across many others. Its
installer copied files into `~/.claude/` and merged settings by hand.

## Goal

A set of skills for software development in full conformance with the industry standards,
ordered from the general to the specific:

1. the software life cycle as a whole;
2. one skill per life cycle process of ISO/IEC/IEEE 12207;
3. the practices a process is carried out by, after the standard that refines it;
4. what a language or a tool adds to a practice.

A narrower skill rests on the wider one: it takes its steps, names and conditions as given,
contradicts none of them and only refines them.

## Principles

| Principle | Meaning |
|---|---|
| The standard's terms | process names and terms come from ISO/IEC/IEEE 12207 and 24765 (English) and GOST R 57193 (Russian); no coined jargon |
| A process is described by its outcomes | a process skill states its purpose and the observable outcomes that show it achieved (ISO/IEC 33004) |
| Judged by outcome | an eval case passes on the state a response leaves, never on the commands it chose |
| One skill at a time | a skill is written, reviewed, measured and merged before the next one starts |
| Holds in any setup | no skill relies on this repository's layout, hooks or branch protection |
| Any agent | every skill follows the open Agent Skills format and carries its rules in its own text, so Claude Code, Codex, Cursor and other agents reading that format apply it alike |
| A plugin, not an installer | for Claude Code the catalog ships as a plugin; its hooks only check what the skills state, and neither a hook, an agent nor a command carries a rule of its own |

## Out of scope

- Keeping the names, wording or structure of the old skills: they are raw material.
- Tests that compare one text with another: a test holds a relation between two artifacts
  or the behaviour of code.
- An agent's personal settings - permissions, status line, notifications: they belong to the
  user, and a Claude Code plugin cannot set them.
