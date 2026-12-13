# Allen Yang

Independent builder and US equities trader. I build AI-assisted research
workflows for markets, and I'm now applying the same agent tooling to a
factory production-process system.

## What I'm building

### AI-assisted market research desk
A scheduled research pipeline that runs every day, not a demo:

- **Geopolitics + macro briefing (daily, 09:11 Beijing time)** — US–Iran and
  Russia–Ukraine developments read through Brent crude and US Treasury yields
  (2Y/10Y/30Y), with every price labelled by contract and source so stale or
  mismatched quotes never stand.
- **X notables digest (7 runs/day)** — only weighty new posts from
  policymakers, traders and tech figures, capped at 3–4 per round, each round
  ending with interpretation: what the posts add up to, which way the
  narrative is turning, the direct market implication, and what to watch next.
  Silent when there is nothing new; never repeats a post.
- **YouTube analyst digest (5 channels, twice daily)** — same-day videos
  summarised in Chinese with each blogger's views kept explicitly separate
  from verified facts.

The design rule throughout: facts, other people's views, and my own
inferences stay in separate buckets, and every number carries its source.

### Quant research system (in development)
A model-routing design for equity research:

- A fast, cheap model handles real-time scanning and high-frequency routine
  analysis.
- A long-context model handles heavy documents — earnings filings, research
  reports, central-bank minutes.
- Key signals are cross-validated by both models; disagreement is flagged
  for human review instead of being guessed away.
- Neither model places orders. Execution stays human.

### Factory production-process system (in development)
Digitising a factory's production workflow on a small cloud server, with an
AI assistant as the monitoring and reporting layer.

## Working with Grok

I run Grok Build CLI (1.x) locally and have been testing it headlessly,
including where its X-search tooling does and doesn't surface in
non-interactive mode. If accepted into Grok for Builders, I want to:

1. Add Grok as a third cross-validation voice in the quant research routing
   above, and measure where it agrees/disagrees with the other two models on
   the same filings and minutes.
2. Use Grok's X-native access to verify notable posts against originals
   instead of mirrors.
3. Report concrete feedback: tool-use failures, latency, and where
   headless/agent workflows break.

## Elsewhere

- X: [@AllenYang6666](https://x.com/AllenYang6666)
