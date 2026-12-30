<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="Um observatório à beira de um lago. Texto: Eu construo sistemas de IA. Depois verifico se funcionam de verdade.">
</picture>

# Oi, eu sou o Aza

[English](README.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Português** · [Deutsch](README.de.md)

Sou engenheiro de IA aplicada, do México. Construo sistemas completos com IA e testo o que eles nunca podem fazer.

| Em 30 segundos | |
|---|---|
| **Construí** | Três sistemas de código aberto: um armazém, um consultório e uma loja |
| **Testei** | **Estoque:** 100 pedidos pelo último item, 1 confirmado e 99 barrados. **Privacidade:** 50 lojas dividindo uma doca, 27.700 linhas verificadas, 0 de outra loja. **Velocidade:** 50 trabalhadores em um armazém, de 16 para 317 tarefas por segundo. Usuários simulados, resultados públicos |
| **Antes** | Pouco mais de três anos (2022 a 2025) implantando software de armazém na América Latina e na Europa |
| **Orçamento** | Um Mac M1, um plano Claude Pro e planos gratuitos |
| **Procuro** | Uma equipe que construa com IA. Remoto a partir do México, ou aberto a me mudar |

## Três sistemas que você pode abrir agora mesmo

Você pode usar, modificar e instalar de graça. Os dois primeiros nasceram de trabalhos para clientes reais. O terceiro vem dos meus anos com software de armazém. As telas, os manuais e os READMEs já estão nos seis idiomas. Os apps abrem em espanhol por padrão e têm seletor de idioma; as capturas de tela dos manuais continuam em espanhol.

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.pt-BR.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.pt-BR.md"><img src="assets/almacen.png" alt="Almacén Abierto: um armazém e a tela de estoque com um assistente simulado que propõe uma movimentação antes que alguém a aprove"></a>

**Gestão de armazém, do caminhão ao cliente.** Recebimento, armazenagem, inventários, separação e expedição, pelo computador ou pelo celular. O que nunca pode acontecer: apagar um registro. Um erro é corrigido com outra movimentação, então o histórico fica preservado. Apache 2.0.

`TypeScript` `Hono` `React` `PostgreSQL` `Docker` `Claude API`

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.pt-BR.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.pt-BR.md"><img src="assets/consultorio.png" alt="Consultorio Abierto: calendário semanal e pedidos de aprovação com dados de exemplo"></a>

**Agendamentos, prontuários, pagamentos e aprovações** para quem atende em áreas como terapia, nutrição ou aulas particulares. O que nunca pode acontecer: um profissional ver os pacientes de outro profissional. O app e o banco de dados conferem isso. MIT.

`TypeScript` `Next.js` `Supabase` `Row-level security` `Python` `FastAPI`

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.pt-BR.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.pt-BR.md"><img src="assets/tienda.png" alt="Tienda Abierta: a loja e o painel de pedidos com dados de exemplo"></a>

**Uma loja on-line e seu painel de administração** para pequenos negócios que vendem pelo WhatsApp ou pelas redes sociais. O que nunca pode acontecer: vender o que não está em estoque. MIT.

`TypeScript` `Next.js` `Supabase` `PostgreSQL functions` `Playwright`

**O que não foi testado:** os pagamentos on-line só rodaram com notificações simuladas, e o hardware do armazém (leitores, impressoras, balanças, robôs), só com simuladores.

## Como eu trabalho

1. **Definir.** Começo pelo que nunca pode acontecer e registro as decisões principais com seus motivos: [armazém](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/pt-BR/DECISIONES.md), [consultório](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/pt-BR/DECISIONES.md), [loja](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/pt-BR/DECISIONES.md).
2. **Construir.** A IA escreve a maior parte do código e faz os rascunhos dos testes e dos manuais. Eu decido o que é publicado.
3. **Auditar.** Olho o resultado como o operador com pressa, como o engenheiro, como o designer e como quem tenta quebrá-lo. Depois, uma revisão separada tenta provar que estou errado.
4. **Quebrar de propósito, antes que outra pessoa quebre.** No teste de velocidade, coloquei 50 trabalhadores simulados no sistema de armazém ao mesmo tempo. 6.718 vezes, alguém tentou pegar uma tarefa que já tinha dono. O sistema recusou cada tentativa, então toda tarefa continuou com um único responsável, mas as recusas deixaram todo mundo mais lento. Mudei a forma como ele distribui o trabalho e rodei o mesmo teste de novo: zero tentativas repetidas. É para isso que serve um teste de carga. [As duas execuções são públicas](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/pt-BR/procesos/escalas.md), assim como [o que ainda falta](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/pt-BR/cumplimiento.md).

Um orçamento pequeno faz parte do método. Quando o uso é limitado, você aprende a definir bem a tarefa antes de pedir e a conferir a resposta antes de perguntar de novo.

## Ferramentas

Com IA, não preciso dominar uma ferramenta antes de começar a usá-la. Preciso saber o suficiente para pedir a coisa certa e perceber quando a resposta está errada. Estas são as que já usei, e onde.

| No código público | |
|---|---|
| IA | Claude API, avaliação de LLMs, assistentes que funcionam com vários provedores, permissões e guardrails, guias para agentes de programação (AGENTS.md, llms.txt) |
| Backend e dados | Python, FastAPI, Pydantic, Node.js, Hono, PostgreSQL, SQL, Supabase, row-level security, APIs REST, webhooks |
| Frontend | TypeScript, React, Next.js, Vite, Tailwind CSS, Radix UI, Framer Motion |
| Qualidade e entrega | Playwright, Vitest, Docker, GitHub Actions, Git |

| No trabalho, em projetos de clientes e no meu próprio fluxo de trabalho | |
|---|---|
| IA | Claude Code, MCP, Pydantic AI, OpenAI SDK, Gemini, Copilot, Ollama, RAG com pgvector, orquestração multiagente, saídas estruturadas, ElevenLabs |
| Armazém e sistemas corporativos | Blue Yonder WMS (certificações técnica e funcional), MOCA, Integrator, telas RF, etiquetas ZPL, EDI, XML, Jira |
| Nuvem e sistemas | Azure (máquinas virtuais, App Service, SQL), AWS, Google Cloud, IBM Cloud, Vercel, Linux, Windows, macOS, VPN, SSH, TCP/IP, DNS |
| Dados e automação | Oracle, MongoDB, pandas, Power BI, Power Apps, Power Automate, n8n, Postman, Datadog |
| Design e animação | Blender, GSAP, SVG |
| Idiomas | Espanhol (nativo), inglês (C1, Cambridge) |

## Por que os nomes são em espanhol

Eles nasceram em espanhol, de propósito. Cerca de metade dos sites está em inglês e por volta de 6%, em espanhol ([W3Techs](https://w3techs.com/technologies/cross/content_language/ranking), dezembro de 2026). Construir e ensinar em espanhol é o meu jeito de apoiar quem está começando no meu idioma. O projeto de ensino se chama Strivark, e o código dos vídeos dele está [aqui](https://github.com/Strivark-IA-Content/ejemplos).

## Vamos começar pelo trabalho

Ninguém tem a IA totalmente resolvida, nem eu, e as contratações ainda estão se ajustando. Prefiro uma conversa direta a rodadas intermináveis: abra um desses sistemas, tente quebrá-lo e me pergunte por que eu o construí assim.

[LinkedIn](https://linkedin.com/in/azahidgarcia) · [Portfólio](https://portfolio-azahid-garcia.vercel.app) · Região metropolitana da Cidade do México
