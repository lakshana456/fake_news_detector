# Credibility Heuristic Checker

Paste a forwarded WhatsApp message or article snippet and get a transparent breakdown of common
misinformation patterns — deliberately framed as a heuristic tool, not an AI fact-checker, because
that's a more honest (and more defensible) claim about what pattern-matching can actually tell you.

## Features

- Paste any text and get an instant credibility signal breakdown
- Checks for 6 patterns commonly associated with misinformation and chain forwards:
  - Excessive capitalization
  - Excessive exclamation marks
  - Urgency/forwarding-pressure language ("share before it's deleted", "wake up")
  - Clickbait phrasing ("you won't believe", "doctors hate this")
  - Vague sourcing ("experts say", "studies show") without a specific, checkable source
  - Unverified numeric claims cited without any source
- Every flagged signal shows exactly what triggered it — no black-box scoring
- Three-tier verdict (low / some / multiple signals) based on how many patterns are present
- Built-in disclaimer reminding the user what the tool does and does not prove

## Why it's built this way

Early drafts of this idea framed it as an "AI fake news detector," but that overclaims what simple
keyword and pattern matching can actually determine — a fact can be true and still use urgent
language, and a lie can be phrased calmly with perfect grammar. Framing it honestly as a
**heuristic checker** makes the tool both more useful (people learn to spot these patterns
themselves) and easier to defend if someone asks "so how does it actually work?" — the answer is a
straightforward, inspectable one.

## How it works

- Pure regex and keyword matching against the pasted text, run entirely client-side
- Each signal is independently computed and displayed with its own evidence, so the final verdict
  is fully explainable rather than a single opaque score
- No text ever leaves the browser — no API calls, no logging

## Run it

Open `index.html` in any browser. Paste text, click "check credibility signals."

## Possible extensions

- Add a signal for reverse-image-search prompts if an image URL is detected
- Track which flagged phrases show up most often across pastes (locally, with consent) to refine
  the pattern list over time
- Link out to real fact-checking resources (e.g. Alt News, PIB Fact Check) based on topic keywords
