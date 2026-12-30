<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="An observatory by a lake. Text: I build AI systems. Then I check if they really work.">
</picture>

# Hi, I'm Aza

**English** · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md)

I'm an applied AI engineer from Mexico. I build complete systems with AI, and I test what they must never do.

| In 30 seconds | |
|---|---|
| **Built** | Three open source systems: a warehouse, a practice and a store |
| **Tested** | **Stock:** 100 orders for the last item, 1 confirmed and 99 stopped. **Privacy:** 50 shops sharing one dock, 27,700 rows checked, 0 from another shop. **Speed:** 50 workers in one warehouse, from 16 to 317 tasks per second. Simulated users, public results |
| **Before** | Just over three years (2022 to 2025) implementing warehouse software in Latin America and Europe |
| **Budget** | One M1 Mac, one Claude Pro plan, and free tiers |
| **Looking for** | A team that builds with AI. Remote from Mexico, or open to relocation |

## Three systems you can open right now

Free to use, change and install. The first two grew out of work for real clients. The third comes from my years in warehouse software. Screens, manuals and READMEs are now in all six languages. The apps open in Spanish by default and have a language selector; the screenshots in the manuals are still in Spanish.

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.en.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.en.md"><img src="assets/almacen.png" alt="Almacén Abierto: a warehouse, and the inventory screen with a simulated assistant that proposes a move before anyone approves it"></a>

**Warehouse management, from the truck to the customer.** Receiving, storage, counts, picking and shipping, from a desktop or a phone. What must never happen: erasing a record. A mistake is fixed with another movement, so the history stays. Apache 2.0.

`TypeScript` `Hono` `React` `PostgreSQL` `Docker` `Claude API`

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.en.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.en.md"><img src="assets/consultorio.png" alt="Consultorio Abierto: weekly calendar and approval requests with sample data"></a>

**Appointments, records, payments and approvals** for practices such as therapy, nutrition or tutoring. What must never happen: a professional seeing another professional's patients. The app and the database both check it. MIT.

`TypeScript` `Next.js` `Supabase` `Row-level security` `Python` `FastAPI`

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.en.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.en.md"><img src="assets/tienda.png" alt="Tienda Abierta: storefront and order panel with sample data"></a>

**An online store and its admin panel** for small shops that sell through WhatsApp or social media. What must never happen: selling what isn't in stock. MIT.

`TypeScript` `Next.js` `Supabase` `PostgreSQL functions` `Playwright`

**What hasn't been tested:** online payments have only run with simulated notifications, and the warehouse hardware (scanners, printers, scales, robots) only with simulators.

## How I work

1. **Define.** I start with what must never happen, and I write down the key decisions with their reasons: [warehouse](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/en/DECISIONES.md), [practice](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/en/DECISIONES.md), [store](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/en/DECISIONES.md).
2. **Build.** AI writes most of the code, and drafts the tests and manuals. I choose what ships.
3. **Audit.** I look at the result as the operator in a hurry, as the engineer, as the designer and as the person trying to break it. Then a separate review tries to prove me wrong.
4. **Break it on purpose, before anyone else does.** For the speed test, I sent 50 simulated workers into the warehouse system at once. 6,718 times, someone reached for a task that was already taken. The system refused each one, so every task kept a single owner, but the refusals slowed everyone down. I changed how it hands out work and ran the same test again: zero repeated attempts. That's what a load test is for. [Both runs are public](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/en/procesos/escalas.md), and so is [what's still missing](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/en/cumplimiento.md).

A small budget is part of the method. When usage is limited, you learn to define the task well before asking, and to check the answer before asking again.

## Tools

With AI, I don't need to master a tool before I start using it. I need to know enough to ask for the right thing and to notice when the answer is wrong. These are the ones I've used, and where.

| In the public code | |
|---|---|
| AI | Claude API, LLM evaluation, assistants that work with several providers, permissions and guardrails, guides for coding agents (AGENTS.md, llms.txt) |
| Backend and data | Python, FastAPI, Pydantic, Node.js, Hono, PostgreSQL, SQL, Supabase, row-level security, REST APIs, webhooks |
| Frontend | TypeScript, React, Next.js, Vite, Tailwind CSS, Radix UI, Framer Motion |
| Quality and delivery | Playwright, Vitest, Docker, GitHub Actions, Git |

| At work, in client projects and in my own workflow | |
|---|---|
| AI | Claude Code, MCP, Pydantic AI, OpenAI SDK, Gemini, Copilot, Ollama, RAG with pgvector, multi-agent orchestration, structured outputs, ElevenLabs |
| Warehouse and enterprise | Blue Yonder WMS (technical and functional certifications), MOCA, Integrator, RF screens, ZPL labels, EDI, XML, Jira |
| Cloud and systems | Azure (virtual machines, App Service, SQL), AWS, Google Cloud, IBM Cloud, Vercel, Linux, Windows, macOS, VPN, SSH, TCP/IP, DNS |
| Data and automation | Oracle, MongoDB, pandas, Power BI, Power Apps, Power Automate, n8n, Postman, Datadog |
| Design and motion | Blender, GSAP, SVG |
| Languages | Spanish (native), English (C1, Cambridge) |

## Why the names are in Spanish

They were born in Spanish, on purpose. About half of all websites are in English and around 6% are in Spanish ([W3Techs](https://w3techs.com/technologies/cross/content_language/ranking), December 2026). Building and teaching in Spanish is how I support the people starting out in my language. The teaching project is called Strivark, and the code from its videos is [here](https://github.com/Strivark-IA-Content/ejemplos).

## Let's start with the work

Nobody has AI all figured out, me included, and hiring is still catching up. I'd rather have a direct conversation than endless rounds: open one of these systems, try to break it, and ask me why I built it that way.

[LinkedIn](https://linkedin.com/in/azahidgarcia) · [Portfolio](https://portfolio-azahid-garcia.vercel.app) · Greater Mexico City
