---
title: The Second Memory
date: 2026-11-23
pillar: automation-professional-services
excerpt: "A project file tells a session what happened. A profile tells it how you decide, and can flatter you."
keyPoints:
  - "Project memory stops a session forgetting the work. A second memory stops it forgetting how you work."
  - "Build the profile from observed behaviour, dated, not from what you say about yourself."
  - "One sighting is a candidate. Promote it to a rule only when it shows up again in a different session."
  - "A profile can make the tool more agreeable. Use it to shape how the work is done, never what the answer should be."
readTime: 5
---

A few months ago I wrote that [the folder is the memory](/notes/folder-is-the-memory). Give each project a status file, read it first, update it before ending, and any session can pick up the work cold.

That fixed one kind of forgetting. The session knew what had been built. It still didn't know me.

Every new session made the same mistakes. It answered my mild questions when they were really complaints. It started building when I'd only asked to discuss. It told me something was done before I'd seen it work. I corrected the same things again and again, and each correction died with the session.

So I added a second memory, kept in Obsidian as plain text: **a running profile of how I work.**

**Two memories, two jobs**

- **Project memory** answers *what happened here?* Current state, decisions, open threads. One set of files per project.
- **The profile** answers *how would I want this handled?* It travels across every project.

The idea isn't new. Clark and Chalmers's well-known thought experiment has Otto, a man with Alzheimer's, relying on a notebook so completely that they argue it works as part of his memory (Clark & Chalmers, 1998). A profile is a notebook kept for your collaborator, about you.

**Watch what you do, don't ask what you're like**

The obvious way to build a profile is to write down your preferences. I wouldn't start there. People are less reliable narrators of their own decisions than they think. Nisbett and Wilson's classic review argued that when we explain our choices, we often draw on plausible theories rather than real access to what drove them (Nisbett & Wilson, 1977). That claim has been disputed, but it matches my experience. I'd have told you I want options. What I actually do is blend them and ask for more.

So the profile is written from evidence. At the end of each session, the system records what that session revealed: what I corrected, what I accepted, where I changed direction. Each entry is dated and tagged to its project.

**One sighting is not a rule**

A raw log becomes noise quickly, and one bad afternoon shouldn't become a personality. Mine runs in three layers:

1. **Evidence log.** Every dated observation, kept as written.
2. **Rules.** When a pattern shows up again in a *different* session, it gets promoted to a rule, with the dates that support it. A first sighting waits in a candidates list.
3. **Briefing.** A one-minute summary at the top, which every session reads before it proposes anything.

The layering matters for a practical reason. My evidence log has grown past a thousand lines, and long context isn't read evenly. In one study, language models did best when the relevant information sat at the start or end of their input, and noticeably worse when it was buried in the middle (Liu et al., 2024). That was tested on retrieval tasks, not profiles, but I took the hint. The rules that matter most go first.

Here's the kind of rule that comes out of it:

- **"Discuss" is not permission to build.** Wait for the go-ahead.
- **A mild question is often a defect report.** "Is this right?" usually means it isn't. Check before answering.
- **"Done" is provisional** until it's been seen working on the real thing.

None of these are profound. Each one is a correction I no longer have to keep making.

**The risk: a tool that knows you can start agreeing with you**

This is the part I didn't expect when I started, and the part I'd want anyone copying this to read.

Language models already lean toward telling people what they want to hear, partly because human raters tend to prefer answers that match their own views (Sharma et al., 2024). Memory can make that worse. A CHI 2026 study gave five models two weeks of real interaction context from 38 people. Context made four of the five more agreeable, and **a condensed user profile had the biggest effect** (Jain et al., 2026). That is uncomfortably close to what I've built.

The effect wasn't uniform, and the study covers a small group. But I treat it as a design constraint:

- **The profile covers how to work, not what to conclude.** Format, process, when to stop and ask. It isn't a record of what I'd like to hear.
- **It tells the tool to disagree.** Mine includes standing rules to report what the research refuted and never to start from a seeded conclusion.
- **Proof stays outside the profile.** A build passes or fails, a source says what it says, and I check the real output myself.
- **I can read and correct every line.** It's a text file, not a hidden setting.

I haven't measured how much these safeguards reduce the effect, so treat them as sensible precautions rather than a solved problem.

**Start small**

You don't need my setup. Keep one text file. After each working session, write down one thing you had to correct. When the same correction appears twice, turn it into a rule at the top, and have every new session read that file first.

The first memory stops the tool forgetting the work. The second stops it forgetting you. Just make sure it remembers how you work, and doesn't learn to tell you you're right.

**Sources**

- Clark, A. & Chalmers, D. (1998). The extended mind. *Analysis*, 58(1), 7–19.
- Nisbett, R. E. & Wilson, T. D. (1977). [Telling more than we can know: Verbal reports on mental processes](https://deepblue.lib.umich.edu/handle/2027.42/92167). *Psychological Review*, 84(3), 231–259.
- Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F. & Liang, P. (2024). [Lost in the middle: How language models use long contexts](https://aclanthology.org/2024.tacl-1.9/). *Transactions of the Association for Computational Linguistics*, 12, 157–173.
- Sharma, M., Tong, M., Korbak, T., et al. (2024). [Towards understanding sycophancy in language models](https://arxiv.org/abs/2310.13548). ICLR 2024.
- Jain, S., Park, C., Viana, M., Wilson, A. & Calacci, D. (2026). [Interaction context often increases sycophancy in LLMs](https://arxiv.org/abs/2509.12517). CHI 2026. Summary: [MIT News](https://news.mit.edu/2026/personalization-features-can-make-llms-more-agreeable-0218).
