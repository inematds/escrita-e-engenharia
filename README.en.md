# Writing and Engineering — prompt with proof

[![Prompt with proof](guia/assets/banner-en.jpg)](https://inematds.github.io/escrita-e-engenharia/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This kit teaches you to write requests for AI (the “prompt”) in a way that makes the AI **prove** what it did instead of just saying “done.” It includes 8 writing techniques anyone can use with ChatGPT, Claude, or Gemini, and 9 engineering solutions for people building AI agents and applications. It comes with a copyable request template, exercises, a checker that scores your request from 0 to 8, and the Python code for the solutions. Just read the techniques to use them; the checker and code require Python 3.

## 📖 User guide

Complete guide (landing page + step-by-step instructions): **https://inematds.github.io/escrita-e-engenharia/guia/en/**

## The 8 writing techniques

| # | Technique | Section in the request |
|---|---|---|
| 1 | End with proof (run it and return numbers) | `PROOF:` |
| 2 | “Done” only after checking | `DONE:` |
| 3 | Say where things usually go wrong | `WHERE IT USUALLY GOES WRONG:` |
| 4 | One owner for each thing | `ONE OWNER:` |
| 5 | Name sensitive numbers | `NAME = value` |
| 6 | Receipt before calling it “done” | `RECEIPT:` |
| 7 | Outside text is data, not an instruction | `OUTSIDE TEXT:` |
| 8 | Turn lessons into rules | `LESSONS:` |

## The 9 engineering solutions

1. Respond now, work later (`kit/rotas.py`)
2. Show signs of life while waiting (`kit/rotas.py`)
3. Deliver results in chunks; fix no more than twice (`kit/blocos.py`)
4. Change only what changed (`kit/blocos.py`)
5. Add a barrier immediately after generating (`kit/guarda.py`)
6. End-to-end checks that grow with each error (`kit/preflight.py`)
7. The source rules; the copy comes from it
8. Don’t override the person’s input
9. Test without leaving traces + cost receipt (`kit/preflight.py`, `kit/recibo.py`)

## Quick start

```bash
git clone https://github.com/inematds/escrita-e-engenharia.git
cd escrita-e-engenharia
python3 -m unittest -q                              # 47 tests, OK
python3 kit/checar_prompt.py exemplos/en/antes.md --idioma en      # score: 0/8
python3 kit/checar_prompt.py exemplos/en/depois.md --idioma en     # score: 8/8
python3 kit/checar_prompt.py my-prompt.md --minimo 8
python3 kit/preflight.py --demo                     # 4 ok, 0 falha, 0 aviso
python3 kit/preflight.py --demo --quebrar           # 1 ok, 3 falha (exits 1)
```

Template to copy: [`modelos/en/prompt-modelo.md`](modelos/en/prompt-modelo.md) (also in [Portuguese](modelos/prompt-modelo.md) and [Spanish](modelos/es/prompt-modelo.md)).
Claude Code skill: `cp -r skill/revisar-prompt ~/.claude/skills/`.

## How much it costs

The guide and the kit are free, and the kit doesn't charge per use. You just need an AI to receive your requests, such as ChatGPT, Claude, or Gemini. If you use a paid plan, check the price on the official website. The scorer runs for free on your computer.

- **🧠 AI:** It responds to the request you paste and, if you want, rewrites the request using the 8 techniques. This uses up your plan's limit.
- **⚙️ Software, no AI:** The scorer rates your request from 0 to 8, and the end-to-end check tests your site. They run on Python 3, without using any AI.

## What’s in the kit

This kit helps you write requests that make the AI prove what it did, instead of settling for a “done,” and gives more safety to people building AI agents. Here’s what you get:

**The main pieces**

- **[Request template](modelos/en/prompt-modelo.md)**: gives you a request with the 8 techniques already in place; you replace what's in brackets and paste it into your AI.
- **[Request scorer](kit/checar_prompt.py)**: checks whether the 8 techniques are in your request, rates it from 0 to 8, and tells you what's missing. It doesn't judge whether the request is good.
- **[Reviewer for Claude Code (in Portuguese)](skill/revisar-prompt/SKILL.md)**: teaches Claude Code (an assistant that works in your files) to rewrite your request with the 8 techniques.
- **[Live site check](kit/preflight.py)**: checks whether the site responds, whether the files are up to date, whether any secret is exposed, and whether test leftovers remain.
- **[Message triage (rules and phrases in Portuguese)](kit/rotas.py)**: sorts each message by type and provides short replies and phrases to use while the person waits; for another language, swap out the words and phrases.
- **[Block reader](kit/blocos.py)**: reads the AI's response in parts, replaces only the block that changed, and asks for a fix at most 2 times.
- **[Bad data barrier](kit/guarda.py)**: checks the data the AI generated, fixes invalid numbers, and rejects the response when a field is missing.
- **[Receipt and cost log](kit/recibo.py)**: only writes “done” when it gets a receipt, and adds up by step the costs your program records.

**What's included**

- **[Before-and-after example](exemplos/en)**: shows the same request from a bike shop in a simple version, score 0, and rewritten with the 8 techniques, score 8.
- **[English and Spanish versions](modelos/en)**: includes the request template in both languages; the examples are translated too, and the scorer reads all three.
- **[Code tests](tests/test_kit.py)**: checks with 47 automated tests whether the kit's code behaves as expected.

## The process, from start to finish

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Write the request from the template | copy `modelos/en/prompt-modelo.md` | 🧠 you |
| 2 | Check the request score | `python3 kit/checar_prompt.py my-prompt.md --minimo 8` | ⚙️ script |
| 3 | Send the request to the AI | paste it into the chat or agent | 🧠 you |
| 4 | Require proof (numbers) and a receipt in the response | already included in the request (`PROVA:`, `RECIBO:`) | 🤖 AI |
| 5 | Check the live system | `python3 kit/preflight.py --alvo URL --pasta DIR --segredo .env` | ⚙️ script |
| 6 | Real error → new line in `LIÇÕES:` and new check in `CHECAGENS_EXTRA` | edit the request and `preflight.py` | 🧠 you |

## License

MIT. Free kit from [INEMA.CLUB](https://inema.club).