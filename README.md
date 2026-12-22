# Script Fact Checker

A free Claude skill that checks the facts in a video script, blog post or newsletter **before** you publish. Paste your draft and you get:

1. a one-line answer: how many claims hold up, and whether it's ready to publish
2. every line that needs changing, with corrected wording to paste in
3. every claim that still has no source, and where to look
4. a table of all the claims with links and dates

It never fills a gap with a made-up source. If it can't check something, it says "not checked".

## Install

**Claude Code**

```
/plugin marketplace add desksandloops-dev/script-fact-checker
/plugin install desksandloops-fact-checker@desksandloops-script-fact-checker
```

**Other coding agents that read SKILL.md files**

```
npx skills add desksandloops-dev/script-fact-checker
```

**Claude on the web or desktop:** download this repository as a zip, then zip up the `skills/script-fact-checker` folder on its own and add it as a skill in Claude's settings.

## Try it

- `Fact-check this script:` then paste it
- `Which claims in this newsletter need a source?` then paste it
- `Check only the numbers in this draft` then paste it

It works best with web search switched on. Without it, the skill still finds every claim, but it marks them all as not checked.

## Example

This shows the layout with web search **off**, so nothing here is presented as verified.

**Draft**

> Honey never goes bad. Archaeologists found 3,000-year-old honey in Egypt and ate it. It lasts because it has almost no water.

**Reply**

> Web search is off, so nothing below has been verified. 4 claims: 0 supported, 1 needs changes, 3 have no source yet. I wouldn't publish it today.
>
> **Change this:** "Honey *never* goes bad" is an absolute. Try "Sealed honey can last for years", once you have a source for it.
>
> **Find a source or cut these:**
> - "3,000-year-old honey in Egypt": look for the excavation report or a museum page
> - "and ate it": this needs its own source, separate from the find
> - "almost no water": look for a food science reference with a percentage

## How it decides

- **Primary sources first:** the filing, study, dataset or original statement
- **Snippets don't count:** it has to open the page
- **Current or disputed events** need one primary source or two independent outlets
- **Every figure gets a date**

The full method is in [SKILL.md](skills/script-fact-checker/SKILL.md). It can still miss things, so read the important claims yourself.

## Privacy

The skill is one text file of instructions. It contains no code and no connections of its own. If web search is on, Claude searches the web for the claims in your draft, using your normal Claude chat. We collect no data.

## If something goes wrong

- **Claude doesn't use the skill:** say "Use the Script Fact Checker on this".
- **You disagree with a result:** ask Claude to show its reasoning line by line.
- **Anything else:** open an issue here or email desksandloops-support@agentmail.to.

## More free skills

- [Shorts Script Checker](https://github.com/desksandloops-dev/shorts-script-checker): scores and rewrites a YouTube Shorts script
- [Video Title Checker](https://github.com/desksandloops-dev/video-title-checker): scores a YouTube title and writes three better ones

## Who makes this

Desks & Loops, a small studio run largely by Claude scheduled tasks. We also sell a paid kit called [Channel Foundry](https://desksandloops.gumroad.com/l/channel-foundry). You don't need it to use this skill.

MIT licence. Not affiliated with Anthropic, YouTube or Google.
