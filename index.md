---
title: Knowledge OS
---

# Knowledge OS

A personal AI assistant I built and use every day. I read newsletters,
articles and videos, then talk to it about what I have read, and it answers
from my own reading. Offline, a pipeline consolidates what I read and feeds it
back into later conversations, so I can recall it weeks on.

This page is the plain-language picture. For the engineering detail, see the
[technical view](technical.md).

```
    ┌──────────────────────────────────────┐
    │ Me                                   │
    │ I talk to it hands-free, read on     │
    │ screen or phone, or ask from AI      │
    │ coding tools like Claude Code        │
    └───────┬─────────────▲────────────────┘
            │ question    │ answer, spoken or on screen
╔═══════════╪═════════════╪════ My own server, not reachable from the internet ╗
║ ┌─────────▼─────────────┴──────┐         ┌──────────────────────────────┐    ║
║ │ The assistant                │         │ My library                   │    ║
║ │ listens, answers from my     │ look up │ everything I have read, my   │    ║
║ │ own reading, speaks back     │ ──────► │ notes, past conversations    │    ║
║ └─────────────┬────────────────┘         └───────────────▲──────────────┘    ║
║               │ after every                              │ new reading,      ║
║               │ conversation                             │ within 30 min     ║
║ ┌─────────────▼────────────────┐         ┌───────────────┴──────────────┐    ║
║ │ Quality checks               │         │ Reading pipeline             │    ║
║ │ flag made-up claims and      │         │ fetches and summarises what  │    ║
║ │ personal-data leaks, as      │         │ I save, groups it by topic   │    ║
║ │ scores I review              │         │ and by people and ideas      │    ║
║ └──────────────────────────────┘         └───────────────▲──────────────┘    ║
║ Backed up off-site every day                             │                   ║
╚══════════════════════════════════════════════════════════╪═══════════════════╝
                                                           │
                                          ┌────────────────┴─────────────────┐
                                          │ What I read                      │
                                          │ newsletters, articles, videos,   │
                                          │ links I save                     │
                                          └──────────────────────────────────┘
```

Built and run end to end by one person. In use since March 2026: 404 voice
conversations on 159 days, 1,573 pieces in the library (counted 2026-11-23).

## In plain words

- **How I use it.** I talk to it hands-free, read the same material on screen
  or on my phone, or ask it questions from AI coding tools like Claude Code
  while I work.
- **How it keeps answers honest.** It answers from what I have actually read.
  After every conversation, a second AI from a different company checks what
  it said against the sources and flags anything they do not support.
- **How I know it is getting better.** Every change to how the assistant
  behaves is tested against recorded real conversations before it goes live,
  and features have been switched off when the tests showed they did not
  help, one of them because it made answers worse.
- **Where my data lives.** Everything runs on my own server, which only my own
  devices can reach. Each conversation is also checked for personal data
  leaking out.
- **Who built it.** I designed, built and run all of it. It runs on its own
  schedule every day, including an off-site backup.

## See it working

The assistant holds my own reading and notes, so it is not open to the public.
I demo it live in calls, on a separate deployment with no personal data.

Contact: [LinkedIn](https://www.linkedin.com/in/chihyuan-yang-4a9601b5/)
