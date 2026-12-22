# Agents got a standard for tools. Context is next.

Models and harnesses will keep changing. What your agents know about your work shouldn't have to be rewritten every time you switch to a new model or harness.

Today that knowledge lives in a folder per harness and a copy per teammate.

We're building the open standard for it, and everything we ship along the way is here ↓

### Registry

Publish skills and agents once, and every harness installs the same pinned version. ai-registry is our open spec for that.

1.  [ai-registry](https://github.com/atlan-oss/ai-registry): the spec and the `aireg` CLI. Draft, v0.1.
2.  [ai-registry-action](https://github.com/atlan-oss/ai-registry-action): shows what a merge will publish, then publishes it.

### Plugins

The plugins we've published so far, for writing, search, analytics, video and more. Every plugin installs into Claude Code, and most into Codex and Cursor too.

1. [writing-skills](https://github.com/surendranb/writing-skills): 21 writing styles
2. [search-seo-skills](https://github.com/surendranb/search-seo-skills): 33 skills on Search Console data
3. [google-analytics-skills](https://github.com/surendranb/google-analytics-skills): 11 skills on GA4 data
4. [salesforce-analytics](https://github.com/atlan-oss/salesforce-analytics): Salesforce pipeline reviews
5. [video-creation-skills](https://github.com/surendranb/video-creation-skills): narrated video from a brief
6. [plugin-template](https://github.com/atlan-oss/plugin-template): start your own

<!-- TRANSFER FLIP: the four surendranb/* links above move to https://github.com/atlan-oss/<repo> after each repo transfers. -->

### Benchmark

Our decision-bench tells you which model to trust with a decision, like routing a complaint or picking a tool. It has scored 60 models so far, and every score comes with its cost.

- [decision-bench](https://github.com/atlan-oss/decision-bench): results at [decisionbench.ai](https://decisionbench.ai)

The format is open. Come build it with us: [contributing](https://github.com/atlan-oss/.github/blob/main/CONTRIBUTING.md) and [security](https://github.com/atlan-oss/.github/blob/main/SECURITY.md)

With ❤️

Team Atlan
