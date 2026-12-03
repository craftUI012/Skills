# Social media

Skills for writing posts, one folder per platform. Each skill sits in its
own folder under its platform, so your agent can use it by name
(`/x-post-craft`).

| Platform | Skill | What it does |
| --- | --- | --- |
| [X](X/) | [`x-post-craft`](X/x-post-craft/) | Turns an idea, link, stat or rough draft into 2–3 ready-to-post X posts, each with a suggested visual. Checks every draft for the party test, the five-second rule and the MATT test (Memeable, Additive, True, Talkable). |
| [LinkedIn](LinkedIn/) | — | Coming soon. |
| [Substack](Substack/) | — | Coming soon. |

## Install

Every social media skill, and only those:

```bash
npx skills add https://github.com/craftUI012/Skills/tree/main/social-media
```

One skill:

```bash
npx skills add https://github.com/craftUI012/Skills/tree/main/social-media/X/x-post-craft
```

Choose **Symlink** when asked. Run `npx skills update` later to get new
versions.

## Use

> Use x-post-craft on this: <your idea, link, or draft>

## Credit

`x-post-craft` is packaged by [@hamzaalabou](https://x.com/hamzaalabou)
([mechanics-of-attention](https://github.com/hamzaalabou/mechanics-of-attention)),
from [@CDTEliot](https://x.com/CDTEliot)'s guide
[The Mechanics of Attention](https://x.com/CDTEliot/status/2123493376528175223).

## Adding a skill

A folder `social-media/<Platform>/<skill-name>/` with a `SKILL.md` whose
`name:` matches the folder name. Then add a row to the table above.
