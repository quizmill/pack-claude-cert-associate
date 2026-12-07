# Claude Associate Practice — quizmill practice pack

**Unofficial** practice for the **Claude Certified Associate – Foundations (CCAO-F)** exam. Not
affiliated with or endorsed by Anthropic.

This is a learning pack for [quizmill](https://github.com/quizmill/quizmill).
The pack is pure JSON; the engine turns it into an installable, offline-first
practice app.

## What's in it

**60 questions** (50 single-answer, 10 "select TWO") from
Matthew Purcell's [CCAO-F full practice question set](https://www.linkedin.com/feed/update/urn:li:activity:7485091186098077697/), with his rationale on every answer. The app offers it as the paper
"CCAO-F practice exam"; the domains below are also practised one by one.

The domains and weights are those of the
[CCAO-F exam guide v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946609/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf),
which applies to every sitting from 7 December 2026:

| Domain | Weight | Questions |
|---|---|---|
| Task Definition and Prompting | 15% | 11 |
| Output Evaluation and Quality Control | 20% | 13 |
| Capability, Model, and Context Selection | 15% | 8 |
| Workflow Design and Integration | 18% | 10 |
| Configuration and Knowledge Management | 15% | 9 |
| Responsible Use, Data Protection, and Governance | 17% | 9 |

His advice: 120 minutes for the whole set, the live exam's time limit, and
aim for about 75% in every domain.

### The paper follows the earlier guide

The 60 questions were written against guide v1.0, when the exam had 60 items
and seven domains. The paper is kept whole and in his order. The exam now has
**70 items** (60 scored, 10 unscored and not identified) in the same 120
minutes, so a sitting is ten questions longer than this paper; the pass mark
(720 on a 100–1,000 scale) is unchanged.

| # | v1.0 | v1.1 |
|---|---|---|
| 1 | Prompting and Task Execution, 14% | Task Definition and Prompting, 15% |
| 2 | Output Evaluation and Validation, 21% | Output Evaluation and Quality Control, 20% |
| 3 | Product and Model Selection, 12% | Capability, Model, and Context Selection, 15% |
| 4 | Workflow Integration and Solution Design, 16% | Workflow Design and Integration, 18% |
| 5 | Configuration and Knowledge Management, 12% | Configuration and Knowledge Management, 15% |
| 6 | Governance, Risk, and Responsible Use, 15% | Responsible Use, Data Protection, and Governance, 17% |
| 7 | Troubleshooting and Optimization, 10% | removed |

Questions in domains 1–6 stay in the domain he gave them. His six domain 7
questions (paper questions 55–60) are filed under the v1.1 skill each one
tests; their text, answer keys and rationales are unchanged.

| Question | What it tests | v1.1 domain (skill) |
|---|---|---|
| 55 (`ccao-f-purcell-7-1`) | Tracing generic answers back to a prompt short on context | 1, Task Definition and Prompting (Prompt Diagnosis and Iteration) |
| 56 (`ccao-f-purcell-7-2`) | Too many requirements in one request: prioritise or split into steps | 1, Task Definition and Prompting (Prompt Diagnosis and Iteration; Task Decomposition and Sequencing) |
| 57 (`ccao-f-purcell-7-3`) | Fixing a tone problem that recurs in every chat in the Project's instructions | 5, Configuration and Knowledge Management (Persistent-Instruction Design) |
| 58 (`ccao-f-purcell-7-4`) | An overlong conversation: summarise, verify, restart | 3, Capability, Model, and Context Selection (Context and Memory Management) |
| 59 (`ccao-f-purcell-7-5`) | Moving requirements re-explained every week into Project instructions | 5, Configuration and Knowledge Management (Persistent-Instruction Design) |
| 60 (`ccao-f-purcell-7-6`) | Changing one element at a time against the same test input | 1, Task Definition and Prompting (Prompt Diagnosis and Iteration) |

## Run it

```
npx quizmill run quizmill/pack-claude-cert-associate
```

## Checking the pack

```
npx quizmill validate .
```

See [NOTICE.md](NOTICE.md) for attribution.
