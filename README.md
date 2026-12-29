# DNS Filter

## Background

This project started with a cybersecurity meme about a fake copy of Amazon's website, built to collect people's banking details. Its web address swapped Latin letters for Cyrillic ones that look the same.

That concerned me. I can't tell the difference for the life of me, and I doubt even a high-level security engineer could by eye. I want my filter to catch this instead of relying on me to notice.

![Two address bars that both appear to read amazon.com](images/Background_section.png)

Modern browsers block many of these lookalikes, so I don't claim this exact meme would work today, but it is what sparked this project.

Ready-made tools such as Pi-hole already do DNS filtering. I'm building my own to learn how it works and to have something modular that I can change.

## Mission

Ads, trackers and phishing links bother me, but my bigger concern is security: being sent somewhere malicious from an ordinary search or click. This filter is meant to stop lookups for known bad domains and lookalike names before my Mac ever connects to them.

Success means setting it up once and forgetting about it, with only the blocklists needing updates.

## How it works

```mermaid
flowchart TD
    A[App asks for a domain] --> B[DNS filter, running on the Mac]
    B --> C{On a blocklist or a lookalike?}
    C -- Yes --> D[Blocked: the lookup stops here]
    C -- No --> E[Forward to an upstream DNS server]
    E --> F[Return the answer to the app]
```

## Workflow

I'm using Kanban to manage this project. You can follow it on the [project board](https://github.com/users/YonasHiluf/projects/1/views/1).

- Tickets move from **Todo** to **In Progress** to **Done**.
- Only one ticket is in progress at a time.
- Done means tested: a ticket closes only after I've seen it work.

## Note

The source code is not published. This repository is documentation only.
