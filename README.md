# Agile Pain Relief Skills

The Claude Code plugin marketplace for [Agile Pain Relief](https://agilepainrelief.com)'s Agent/Claude Skills. No skills live here — this repository is the catalogue, and each plugin is fetched from its own repository.

## Install

```
/plugin marketplace add AgilePainRelief/agile-pain-relief-skills
/plugin install thinking-skills@agile-pain-relief-skills
/plugin install refactoring-skills@agile-pain-relief-skills
/plugin install vision-to-product@agile-pain-relief-skills
```

The first line registers the catalogue and installs nothing. Install as many or as few of the plugins as you want.

To see what's on offer without installing: `/plugin marketplace update agile-pain-relief-skills`, then browse `/plugin`.

## The Plugins

| Plugin | Repository | What it's for |
| --- | --- | --- |
| `thinking-skills` | [agent-thinking-skills](https://github.com/AgilePainRelief/agent-thinking-skills) | Systems Thinking, Critical Thinking, and Critical Thinking for GenAI. Question-led skills that hand agency back to the person. |
| `refactoring-skills` | [refactoring-skills](https://github.com/AgilePainRelief/refactoring-skills) | Code smell detection that reports what it found, how sure it is, why the code might be fine, and the refactoring that would address it. |
| `vision-to-product` | [vision-to-product](https://github.com/AgilePainRelief/vision-to-product) | Vision Board and Story Map skills that help a Product Owner take a group through building a product vision and a story map, one question at a time. The cards are Markdown files next to the code. |

## Adding a Plugin

An entry names only the plugin, where to fetch it, and a category. Description, version, licence and the rest come from that repository's `plugin.json`, which is the authority — restating them here only invites drift.

No entry pins a `ref`, so users get whatever is on each repository's default branch. Add `"ref": "v1.2.3"` to hold one at a tag.

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — full text in [LICENSE](LICENSE).

Created by [Agile Pain Relief](https://agilepainrelief.com)
