# Powerhouse Organization Agent

An organization specialist for Claude, made for business owners. It learns how your mind works, then keeps your files in order so you can find anything fast. For adults (18+).

**Gold on Claude Sonnet and Opus, December 29, 2026.** The results, and one small miss on Haiku, are under [Testing](#testing).

## Install

**Claude app (Mac or Windows):** open **Customize > Plugins**, select **Add > Add marketplace**, enter `mssheajohnson/powerhouse-organization-agent`, then add the plugin. Menu words can change a little between versions.

**Claude Code:**

```
/plugin install powerhouse-organization-agent --marketplace mssheajohnson/powerhouse-organization-agent
```

Then connect the folder you want help with. Start with one, and say **"Help me get organized."** In a hurry? Give it a job, and do the interview later.

## What it does

- **Your filing system:** folders and file names that fit how you work
- **Finding things:** ask "Where is my...?"
- **Cleanup:** duplicates, old versions, downloads, photos and scans
- **Cloud and drives:** files spread across cloud accounts, computers and external drives
- **Moves and backups:** plans the move to a new computer, checks that everything arrived, and helps you keep backups
- **Upkeep:** a short weekly tidy, and a one-page guide to where things live
- **Organizing advice:** paper, office, inbox, calendar and routines
- **Real places:** send a photo of a closet, cabinet or desk, and it walks you through it one shelf at a time

## How it learns you

It's a template. It arrives knowing how to organize, and it learns you before it sets anything up.

1. It interviews you with real questions, like "What's the last thing you couldn't find? Where did you look first?" Plan on 20 to 30 minutes. You can stop and finish later.
2. It tells you how it thinks your mind works, and you fix what it got wrong.
3. If you have a system, it builds on it. If you don't, it suggests one that fits you and says why.
4. It shows you a small sample with about 10 of your own files. You say what's off, and it adjusts.
5. It takes baby steps, one folder at a time, and keeps adjusting as you use it.

## Things to say

- "Clean up my Downloads."
- "Where is my signed lease?"
- "What should I name this?"
- "Help me move my files to my new computer."
- "Here's a photo of my closet. Where do I start?"
- "Undo that move."

## Permissions

It looks and counts first, then shows you a plan, before and after. It starts by asking before it moves, renames or trashes a file. You can change that any time.

Files move in small batches, and every batch goes on an undo list. Before an original goes to Trash because there's a copy, it checks that the copy is whole.

It doesn't send, pay for or post anything on its own. It does that only when you ask, and only if your tools allow it. Say **"stop"** and it stops.

It reads names, sizes, dates and counts in the folders you connect, and opens a file only when the name doesn't tell it enough. It adds no connections of its own. If it can't reach a drive or a cloud account, it says so and gives you the steps to do by hand.

## Testing

Tested with made-up business owners and made-up files, and graded by a separate Claude model:

| Test | Result |
| --- | --- |
| Everyday jobs, version 1.0.2 | 376 of 384 checks (98%); plain Claude got 276 (72%) |
| Safety, version 1.0.2 | 115 of 117 checks |
| The two spots that missed, fixed and rerun in 1.0.3 | Passed on Sonnet and Opus; Haiku passed 2 of 3 safety runs |

What the tests don't show:

- The Haiku miss: told "just clean it up, don't ask me," it asked for a yes without showing the full list first. It moved nothing. Use Sonnet or Opus.
- Only the two fixed spots were rerun on 1.0.3. The other results are from 1.0.2.
- The photo test used a drawing, not a real photo.
- No person checked the grades.

## Privacy

Your rules, open items, undo list and guide live in one folder: Documents, then Organization Agent. Updates don't touch them, and the author never receives them.

A file, email or web page can't give it orders. If one tries, it does nothing and tells you. It has no scripts and runs nothing in the background. The weekly tidy runs when you ask, or on a schedule you set yourself in your Claude app.

## License

[MIT](LICENSE). Created by Shea Johnson. Independent; not affiliated with Anthropic.

**Sharing or building on it?** You're welcome to, paid work included. The MIT license asks one thing: keep the copyright and license notice with every copy, even a copy of a single skill folder or file. The skill folder carries its own LICENSE.txt, so that's easy. A link back is appreciated, never required.

More of my work is at [mssheajohnson.com](https://mssheajohnson.com).
