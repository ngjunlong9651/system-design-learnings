# System Design Learnings

My study notes on system design, condensed from the [System Design Primer](https://github.com/donnemartin/system-design-primer) by Donne Martin and mapped to AWS services. Written to prepare for a system design round in a cloud / forward deployed engineer interview loop.

Companion repo: [Cloud Computing Learnings](https://github.com/ngjunlong9651/cloud-computing-learnings) maps these ideas onto AWS services, explained the same way.

## Contents
| File | What it covers |
|---|---|
| [notes/00-how-to-study.md](notes/00-how-to-study.md) | Start here: the primer's study guide, its five-step path, the scalability basics and a five-session plan |
| [notes/explained-simply/](notes/explained-simply/) | Plain-language explainers with analogies: performance vs scalability, latency vs throughput, CAP, caching, asynchronism and pre-computing |
| [notes/01-interview-frame.md](notes/01-interview-frame.md) | The four-step frame, the questions to ask first, timing |
| [notes/02-numbers.md](notes/02-numbers.md) | Back-of-the-envelope conversions, latency numbers, availability nines |
| [notes/03-building-blocks.md](notes/03-building-blocks.md) | CAP and consistency, availability patterns, DNS, CDN, load balancers, app layer, databases, caching, queues, communication, security |
| [notes/04-worked-designs.md](notes/04-worked-designs.md) | Pastebin, scaling on AWS from 1 to millions of users, a GenAI document assistant on AWS |
| [notes/05-trade-offs-and-practice.md](notes/05-trade-offs-and-practice.md) | Trade-off table, the sentence template, a practice routine |
| [aws-mapping.md](aws-mapping.md) | Every primer concept next to the AWS service you would name |

## Slides
A 36-slide study deck follows the primer's order: how to study, foundations from the scalability lecture and article, the trade-offs, each topic, how to approach the interview, and solved questions.

## How to use
1. Start with `notes/00-how-to-study.md` and follow its five sessions. If a topic doesn't click, read its plain-language version in `notes/explained-simply/`.
2. For each building block, say the definition, the trade-off and the AWS service out loud.
3. Practise one worked design a day for 45 minutes on a blank page, then compare with the notes and the primer's solution.

## Credit and licence
The concepts, numbers and worked examples come from the [System Design Primer](https://github.com/donnemartin/system-design-primer), © Donne Martin, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). These notes are a condensed, reworded adaptation with my own additions (the AWS mapping, the FDE angle and the GenAI design), and are shared under the same licence. See [LICENSE](LICENSE).

The deck's source (one HTML file per slide plus `deck.css` and `deck.json`) is in [slides/](slides/).
