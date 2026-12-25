<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="An observatory by a lake. Text: I build AI systems. Then I check if they really work.">
</picture>

# Hi, I'm Aza

**English** · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md)

I build AI systems and check whether they really work.

## Start here: the judge that was too generous

[**llm-judge-calibration**](https://github.com/AzahidGarcia/llm-judge-calibration)

I built an AI judge to score job postings. It gave one a 93 when the honest score was 48. The rubric added points for every partial match, so I turned it around: start at 100 and subtract for every gap.

| | Before | After |
|---|---|---|
| False positive rate | 73% (8 of 11) | 9% (1 of 11) |
| Precision | 53% | 89% |
| Recall | 100% | 89% |

The limits: 20 postings, one labeler (me), and a cutoff chosen on those same 20. You can reproduce the table from saved outputs, no API key needed. The full story is in the [case study](https://portfolio-azahid-garcia.vercel.app/research/job-agent-calibration).

## Open systems

Three systems, free to use, change and install. The first two grew out of work for real clients. The third comes from my years in warehouse software. Their READMEs are in six languages. The screens and manuals are in Spanish today, and their translations are under way.

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1"><img src="assets/tienda.png" alt="Tienda Abierta: storefront and order panel with sample data"></a>

An online store and admin panel for small shops that sell through WhatsApp or social media. Set up for five kinds of business, plus a general one, with optional online payment. MIT.

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1"><img src="assets/consultorio.png" alt="Consultorio Abierto: weekly calendar and approval requests with sample data"></a>

Appointments, records, payments and approvals for practices such as therapy, nutrition or tutoring. Four kinds of account with different permissions, and two-step verification. MIT.

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1"><img src="assets/almacen.png" alt="Almacén Abierto: a warehouse, and the inventory screen with a simulated assistant that proposes a move before anyone approves it"></a>

A warehouse system: receiving, storage, counts, picking and shipping, from a desktop or a phone. A mistake is fixed with another movement, so the history stays. It comes from just over three years (2022 to 2025) implementing warehouse software at a logistics software consultancy. Apache 2.0.

**What's tested:** all three have end-to-end tests across Chromium, Firefox and WebKit (Safari's engine), and across phone, tablet and desktop screens. Not every test runs in every combination. **What isn't:** online payments have only run with simulated notifications, and the warehouse hardware (scanners, printers, scales, robots) only with simulators.

## What I do differently

Anyone can build an app with AI today. I don't stop when it works: I look after the whole path, from the first definition to the last test.

1. **Define.** I start with what must never happen. The key decisions are written down with their reasons: [store](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/DECISIONES.md), [practice](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/DECISIONES.md), [warehouse](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/DECISIONES.md).
2. **Build.** AI writes most of the code, and drafts the tests and manuals. I choose what ships.
3. **Audit.** I look at the result as the operator in a hurry, as the engineer, as the designer and as the person trying to break it. Then a separate review tries to prove me wrong.
4. **Show it, failures included.** The warehouse system clashed 6,718 times in its first load test with 50 simulated workers. After the fix, zero. [Both runs are public](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/procesos/escalas.md). So is the [check against its plan](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/cumplimiento.md): of 368 points, 303 are done, 40 are partial, 22 have only been tested with simulators and 3 are missing.

## Why the names are in Spanish

Tienda, Consultorio and Almacén Abierto were born in Spanish, names included, on purpose. About half of all websites are in English and around 6% are in Spanish ([W3Techs](https://w3techs.com/technologies/cross/content_language/ranking), December 2026). Spanish-speaking developers and researchers deserve recognition, and building and teaching in Spanish is how I support the ones starting out. The teaching project is called Strivark. The code from the videos is [here](https://github.com/Strivark-IA-Content/ejemplos).

## Let's start with the work

I'm looking for a team that builds with AI and cares about what it must never do. Remote from Mexico, or open to relocation.

AI is a tool that keeps changing, and nobody has it all figured out, me included. Hiring is still catching up, and many processes have become long and impersonal for the people on both sides. I'd rather have a direct conversation than endless rounds: open one of these systems, try to break it, and ask me why I built it that way.

If you have a role in mind, write to me on [LinkedIn](https://linkedin.com/in/azahidgarcia).

## Tools and contact

Python · TypeScript/Next.js · PostgreSQL/Supabase · Claude API · Pydantic AI · MCP

Greater Mexico City, open to relocation · [Portfolio](https://portfolio-azahid-garcia.vercel.app) · [LinkedIn](https://linkedin.com/in/azahidgarcia)
