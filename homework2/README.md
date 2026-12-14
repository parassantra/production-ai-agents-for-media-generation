# Homework 2: Media Agent

Follows the current
[homework.md](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/02-multi-agent-media-workflows/homework.md).

## Setup

1. Nebius CLI with a profile (`nebius ai endpoint list` works).
2. For Q2 and Q3: an Object Storage bucket and the AWS CLI configured for it, as in
   [lesson 1.4](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/01-consistent-media-generation-on-serverless-gpus/04-serving-vs-batch.md#set-up-the-cli-and-the-bucket).
3. `.env` with `NEBIUS_API_KEY` and `BUCKET` (see `.env.example`).
4. `uv sync`, then `uv run jupyter lab`.

## Part 1: the quiz

| Question | Notebook | Needs |
| --- | --- | --- |
| Q1 | `03-gpu-tools.ipynb` section 1: count the `TOOL CALL` lines | GPU Endpoint |
| Q2, Q3 | `03-gpu-tools.ipynb` section 2: the cell after the gallery prints both | GPU Job, bucket |
| Q4 to Q6 | `04-judge-loop.ipynb`, the last cells | LLM tokens only |

Always run the 2.3 notebook's "Clean up" cell, even after a failed run.

## Part 2: the agent on my own idea

`homework2.ipynb` runs the agent and judge on the panda storybook from Homework 1. It is the
learning-in-public part of the current homework, and it also answers the three questions in the
older `homework.md` (GPU tools used, media and model, judge criteria).

## Changes to the course notebooks

- Leo's idea replaces Emma's, and the Job agent asks for 6 prompts (both from the homework).
- Added cells that print the answers.
- `stop_endpoint` now removes the model from `running_since`, so a stopped Endpoint isn't stopped twice.

The GPU, model, size and seed are unchanged. `gen.py` is the course file; `gen_retry.py` is the
copy with a `seed` argument that `homework2.ipynb` uses.

## Submit

[Homework form](https://datatalks.club/courses/production-ai-agents-generative-media/2026/homework/module2),
with a link to these notebooks after you've run them.
