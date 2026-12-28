<h1 align="center">What a Memory Preview Cannot Tell You</h1>

<p align="center">
  <b>Ambiguity in AI memory permissions</b><br>
  Sadia Noman Tonni, United International University<br>
  Nafis Fuad Shahid, Islamic University of Technology
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2611.17874"><img alt="arXiv 2611.17874" src="https://img.shields.io/badge/arXiv-2611.17874-1f3b33?logo=arxiv&logoColor=white"></a>
  <img alt="ACM IUI 2027 poster paper" src="https://img.shields.io/badge/ACM_IUI_2027-poster_paper-1f3b33">
  <img alt="Node.js 22 or newer" src="https://img.shields.io/badge/Node.js-22+-1f3b33?logo=nodedotjs&logoColor=white">
  <img alt="Scenarios: fictional" src="https://img.shields.io/badge/scenarios-fictional-b4552f">
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-1f3b33"></a>
</p>

<p align="center">
  <a href="research/paper/manuscript.pdf"><b>Read the paper</b></a> ·
  <a href="https://arxiv.org/abs/2611.17874">arXiv</a> ·
  <a href="#try-it">Try it</a> ·
  <a href="#reproduce-the-numbers">Reproduce the numbers</a> ·
  <a href="research/CLAIMS.md">Every claim and its evidence</a>
</p>

---

## A small puzzle first

You tell an assistant: *"I chose the pale-wood desk for my temporary workspace because it fits."*

It asks how it may use that later. You pick a setting, and it shows you two examples to confirm:

| | The preview says |
|---|---|
| ✅ **Allowed** | Recommending something for you, for your temporary workspace |
| ⛔ **Blocked** | Treating it as your general preference, in an unrelated situation |

Both look right, so you press save. **Which rule did you just save?**

<details>
<summary><b>Show the answer</b></summary>
<br>

You cannot tell. There are six possible rules for this event, and **four of them** would have shown you those same two examples. In our scenarios the blocked example ruled out nothing at all, because every one of the six rules blocks it.

</details>

That gap is what this project measures.

## What we did

An assistant that remembers needs a rule for when it may reuse a memory. An editor can help you confirm that rule by previewing one use it allows and one it blocks. We list **every** rule that fits such a preview, count what stays ambiguous, and look for the follow-up requests that settle it.

![Six possible rules shown as cards. One allowed and one blocked example still leave four that fit. Three well-chosen tests leave one](docs/rules.svg)

```mermaid
flowchart LR
  event["A remembered event"] --> rules["Every possible rule<br>6 or 12"]
  rules --> preview["Show one allowed and<br>one blocked use"]
  preview --> left{"How many rules<br>still fit?"}
  left -->|more than one| ask["Ask about the request that<br>splits them most evenly"]
  ask --> left
  left -->|one| known["You know what<br>you saved"]
```

## What we found

| | One-off choice<br><sub>"I chose the pale-wood desk"</sub> | Stated preference<br><sub>"I generally prefer warm lighting"</sub> |
|---|:---:|:---:|
| Possible rules | 6 | 12 |
| Left after our preview pair | **4** | **6** |
| Left after two adaptive tests instead | 2 | 3 |
| Fewest tests that identify the rule | **3** | **4** |
| Requests, out of 16, that separate any rules | 4 | 5 |
| Preview pairs whose blocked example rules out nothing | 36 of 39 | 44 of 48 |

- **For the rule in each example, no allowed and blocked pair identifies it.** Weak previews are the normal case here, not bad luck.
- **Splitting evenly is not the same as asking what matters.** For a stated preference, two adaptive tests still leave open whether the assistant may use it for no task, this task or any task.
- **People can misread the rule they saved.** In a small pilot, 10 of 20 participants mispredicted, or were unsure about, at least one of two uses of the rule they had just saved.

### How far this goes

The counts hold for our sixteen-request menu and our rule vocabulary. The pilot was a convenience sample of 20 people known to the authors, with one scenario and no formal ethics review. It shows that what people expect and what the rule does can differ. It does not show that a preview causes the problem or fixes it. [`CLAIMS.md`](research/CLAIMS.md) lists each statement next to the script and result file behind it, including the claims we removed.

---

## Try it

The prototype and the survey run on your own computer. They need Node.js 22 or newer, no API key and no AI model.

```bash
node research/ui/server.mjs 4199
```

| Open | What it is |
|---|---|
| http://127.0.0.1:4199/ | **The diagnostic.** Answer *allow* or *block* and watch the number of rules that still fit go down |
| http://127.0.0.1:4199/workshop | **The memory editor.** Keep the event, change how it may be used, and preview the result |

![The memory editor's first screen: Keep the event. Change how it's used.](docs/workshop.webp)

To see the survey in practice mode:

```bash
node launch.mjs interface
```

`node launch.mjs survey` collects real responses. It needs `configuration/participant-information.txt`, which you make by copying and completing the example file.

## Reproduce the numbers

You need Node.js 22 or newer, and Python 3 with Pillow, reportlab and pypdf. Run these from `research/`:

```bash
node analysis/01-pairs.mjs
node analysis/02-reference.mjs
node analysis/03-space.mjs
node analysis/08-metrics.mjs
node analysis/09-identify.mjs
node analysis/10-previews.mjs
node analysis/robustness.mjs
python analysis/07-figures.py
python analysis/validate.py
```

The task-matching and model scripts (`04`, `05`, `06`) replay archived responses, so they need no API key either. The [analysis guide](research/analysis/README.md) explains each step. To build the paper, run `pdflatex`, `bibtex` and two more `pdflatex` runs in `research/paper/`.

## What is in here

| Path | What it holds |
|---|---|
| [`research/src/`](research/src) | The permission gate, the fictional scenarios and the diagnostic |
| [`research/analysis/`](research/analysis) | Numbered scripts, their inputs, and every result file the paper reports |
| [`research/paper/`](research/paper) | LaTeX source, figures and the built PDF |
| [`research/CLAIMS.md`](research/CLAIMS.md) | Each claim in the paper, next to its evidence |
| [`research/ui/`](research/ui) | The prototype: the memory editor and the diagnostic |
| [`survey/`](survey) | The pilot survey program |
| [`configuration/`](configuration) | The information shown to participants, with contact details removed |

## Data

All scenarios are fictional. Survey responses are not published, because they include participants' written answers. [`survey-pilot.json`](research/analysis/results/survey-pilot.json) holds the total counts reported in the paper. No identifying information was collected.

## Cite

```bibtex
@misc{tonni2026memory,
  title={What a Memory Preview Cannot Tell You: Ambiguity in AI Memory Permissions},
  author={Tonni, Sadia Noman and Shahid, Nafis Fuad},
  year={2026},
  eprint={2611.17874},
  archivePrefix={arXiv},
  primaryClass={cs.HC},
  url={https://arxiv.org/abs/2611.17874}
}
```

## License

MIT, see [`LICENSE`](LICENSE). `research/paper/acmart.cls` and `ACM-Reference-Format.bst` are ACM's template files and keep their own licence.

## AI use

Generative AI tools (OpenAI Codex and Anthropic Claude) were used to write the code, author the fictional fixtures and provisional labels, run the archived model calls, and draft and edit the paper. The authors reviewed the work and are responsible for it.
