# decision-card

**Your agent says "done". Can you merge it?**

A one-file skill for Claude Code. When the agent finishes, it reviews its own work, then hands you a card you can
decide on in ten seconds, instead of a wall of text.

<p align="center">
  <img src="images/before-after.png" alt="The same task without and with decision-card: 254 words against 112" width="100%">
</p>

Same agent, same task. Without the skill, the message opens on what works. With it, the first words are
**"Not ready"**: nobody has seen the page yet.

## Install

```sh
npx skills add getomac/decision-card -g
```

Or give this to your agent:

```
Install the skill at https://github.com/getomac/decision-card for me: read its SKILL.md first, then copy it into ~/.claude/skills/decision-card/.
```

Or as a Claude Code plugin:

```
/plugin marketplace add getomac/decision-card
/plugin install decision-card@getomac
```

Or copy [the file](skills/decision-card/SKILL.md) into `~/.claude/skills/decision-card/`. There is nothing else to it.

Claude uses it on its own when it finishes a task. You can also ask: `/decision-card`, or "can I merge this?".

## What you get

- **A verdict first:** ✅ Ready, 🔁 Not ready or ❓ Your call.
- **What changes**, as behaviour, not as a list of files.
- **The one risk** worth your attention.
- **What was checked, and what was not.** A check that did not run is never "should pass".
- **One recommendation**, and the word to reply.

Before it writes the card, the agent rereads its own diff: what is missing, and which files have no business being there.

## What it costs

That second look is not free. On the task above (Claude Opus 5.6, one run without the skill, two with it):

| | Without | With |
| --- | --- | --- |
| Last message | 254 words | 112 and 116 words |
| Time | 73 s | 93 s and 84 s |
| Cost | $0.45 | $0.61 and $0.62 |

One task is not a benchmark. Try it on yours, and [tell me](https://github.com/getomac/decision-card/issues) where the card
gets it wrong.

## Make it always on

A skill is used when Claude judges it fits. To get a card every time, add this line to your `CLAUDE.md`:

```
When you finish a task, use the decision-card skill for your last message.
```

## Where it comes from

I run several agents at once. The hard part was never starting them, it was my attention. So I built
[omac](https://getomac.com/?utm_source=github&utm_campaign=decision-card), a free and open source cockpit where each agent's work
is reviewed, then reaches me as a card, on my phone too. This skill is that idea in one file. You do not need omac to use it.

## License

MIT
