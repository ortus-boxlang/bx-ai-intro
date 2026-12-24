# Lesson: Decisions (BoxLang AI 3.9.0)

## Why

"Is this spam?" asked to a chat model returns a sentence you have to parse. A **decision model** returns a number:
`isSpam: 0.04`. Your code picks the threshold.

## The three question types

| Type | Method | Read with |
|---|---|---|
| Yes or no | `yesNo( name, instructions )` | `isYes()`, `getProbability()` |
| Pick one | `choice( name, instructions, options )` | `getChoice()` |
| Grade | `score( name, instructions, levels )` | `getScore()`, where 0 is the lowest level |

## Steps

| # | Run | You learn |
|---|---|---|
| 1 | [46-decisions.bxs](46-decisions.bxs) | Build questions, read answers, act on thresholds |
| 2 | [47-decision-routing.bxs](47-decision-routing.bxs) | `filter()`, `rank()`, `branch()`, `evals()` |
| 3 | [48-decision-guard.bxs](48-decision-guard.bxs) | Stop risky agent tool calls for a human |

## Try it

1. In lesson 46, change the mock `isSpam` answer to `0.7`. Which action runs?
2. In lesson 47, add a sample to the evals that the mock gets wrong. What happens to the accuracy?
3. In lesson 48, raise the mock `risk` to `0.99`. What changes?

## Using a real provider

Set `DECISION_PROVIDER` to `typesafe`, `novita`, `openrouter`, `perplexity`, `cloudflare` or `openai`,
and that provider's API key:

```bash
DECISION_PROVIDER=typesafe TYPESAFE_API_KEY=... boxlang examples/46-decisions.bxs
```

More: [Decisions documentation](https://ai.ortusbooks.com).
