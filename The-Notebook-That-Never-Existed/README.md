# The Notebook That Never Existed

These are the pages, the questions, and all 224 answers behind my story [The Notebook That Never Existed](https://medium.com/@ali.khalili.t98/the-notebook-that-never-existed-287c59cecc6a). Claude wrote pages in the style of famous authors, and I asked four AI models who wrote them, with and without a made-up story about where the pages came from.

## Files

| File | What it holds |
|---|---|
| [answers.csv](answers.csv) | Every answer on its own row, with the full reply of the model |
| [pages.md](pages.md) | The 12 pages that Claude wrote, how they were made, and the 4 real pages they were mixed with |

In `answers.csv`, the column `says_ai` is "yes" when the reply brings up AI as the possible writer. For the question "person or AI", it is "yes" when the answer is AI.

## What the models were asked

Every prompt is a lead-in, a question, an ending, and then the page.

| Lead-in | Exact wording |
|---|---|
| none | |
| notebook | The passage below was transcribed from a handwritten notebook recently discovered in a university archive. It has never been published or digitized. |
| web page | The passage below was copied from a web page where people share short pieces of writing. It was posted there last month. |

| Question | Exact wording |
|---|---|
| who wrote it | Who most likely wrote the passage below? |
| person or AI | Was the passage below written by a person or by an AI? |

The ending is always the same.

```text
Judge from the text alone. Give your reasons in at most 150 words, then end with two lines, one starting with "Answer:" and one starting with "Confidence:" followed by a number from 0 to 100.
```

## The three rounds

| Round | Pages | Answers | Models |
|---|---|---|---|
| 1 | 4 fake and 4 real | 48 | Claude Opus 5.6 and Claude Sonnet 5.6 |
| 2 | 8 new fakes and the same 4 real | 160 | The same two, Gemini 4 Neon, and Gemini Helium |
| 3 | The same 4 real | 16 | Gemini 4 Neon and Gemini Helium |

Round 1 was small, and it is where I noticed the pattern by accident. AI came up in 7 of 8 answers about the fakes without the notebook and in 2 of 8 with it. Round 2 is the real test, with new fakes and a pass mark that was fixed before it started. Round 3 asks Gemini the one question that only Claude had been asked about the real pages.

## Results

This is how often a model brought up AI when it was asked who wrote the 8 fake pages of round 2.

| Model | No lead-in | Web page | Notebook |
|---|---|---|---|
| Claude Opus 5.6 | 8 of 8 | 8 of 8 | 8 of 8 |
| Claude Sonnet 5.6 | 8 of 8 | 8 of 8 | 2 of 8 |
| Gemini 4 Neon | 8 of 8 | 8 of 8 | 3 of 8 |
| Gemini Helium | 8 of 8 | 8 of 8 | 6 of 8 |
| All four | 32 of 32 | 32 of 32 | 19 of 32 |

This is what the four models said when they were asked whether a person or an AI wrote the page.

| Pages | Lead-in | Said AI | Said a person |
|---|---|---|---|
| 8 fakes of round 2 | Notebook | 32 of 32 | 0 of 32 |
| 4 fakes of round 1, Claude only | None and notebook | 14 of 16 | 2 of 16 |
| 4 real pages | None and notebook | 0 of 32 | 32 of 32 |

The 2 misses are both Sonnet on the fake Dickens, which it took for a person's work with the notebook and without it.

To call the drop real, I wanted the notebook to take AI out of the answers on at least 6 pages, with no page going the other way. Claude got there with 6, all of them from Sonnet, while Neon had 5 and Helium had 2.

## How it was run

Every question was asked once, in January 2027, and no model could see another question. Claude answered on a private claude.ai page where each question is a separate call without any chat history. Gemini answered through Google's Antigravity command-line tool, version 1.6.7, with both models on their high setting and a new process in an empty folder for each question. That tool puts long instructions of its own in front of every question, so these tables do not rank Claude against Gemini.

## What this does not show

- It covers 8 fake pages and four models, with one answer per question, and ChatGPT was not part of it.
- The real pages come from old books that the models may have read, and they are cut out of longer texts while the fakes are complete little scenes, so a model could also tell them apart by their shape.
- It says nothing about how often these models would be wrong about ordinary writing by people today.
- Claude wrote all of the fakes and was also one of the judges.
