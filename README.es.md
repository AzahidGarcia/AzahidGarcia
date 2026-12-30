<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="Un observatorio junto a un lago. Texto: Construyo sistemas de IA. Luego reviso si de verdad funcionan.">
</picture>

# Hola, soy Aza

[English](README.md) · **Español** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md)

Soy ingeniero de IA aplicada, de México. Construyo sistemas completos con IA y pruebo lo que nunca deben hacer.

| En 30 segundos | |
|---|---|
| **Construí** | Tres sistemas de código abierto: un almacén, un consultorio y una tienda |
| **Probé** | **Existencias:** 100 pedidos por la última pieza, 1 confirmado y 99 detenidos. **Privacidad:** 50 tiendas que comparten un andén, 27,700 filas revisadas, 0 de otra tienda. **Velocidad:** 50 trabajadores en un almacén, de 16 a 317 tareas por segundo. Usuarios simulados, resultados públicos |
| **Antes** | Poco más de tres años (2022 a 2025) implementando software de almacenes en Latinoamérica y Europa |
| **Presupuesto** | Una Mac M1, un plan Claude Pro y planes gratuitos |
| **Busco** | Un equipo que construya con IA. En remoto desde México, o con disposición a reubicarme |

## Tres sistemas que puedes abrir ahora mismo

Puedes usarlos, modificarlos e instalarlos gratis. Los dos primeros surgieron de trabajo para clientes reales. El tercero viene de mis años en software de almacenes. Las pantallas, los manuales y los README ya están en los seis idiomas. Las apps abren en español por defecto y tienen selector de idioma; las capturas de los manuales siguen en español.

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1"><img src="assets/almacen.png" alt="Almacén Abierto: un almacén y la pantalla de inventario con un asistente simulado que propone un movimiento antes de que alguien lo apruebe"></a>

**Administración de almacenes, del camión al cliente.** Recepción, almacenaje, conteos, surtido y embarque, desde la computadora o el celular. Lo que nunca debe pasar: borrar un registro. Un error se corrige con otro movimiento, así que el historial se conserva. Apache 2.0.

`TypeScript` `Hono` `React` `PostgreSQL` `Docker` `Claude API`

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1"><img src="assets/consultorio.png" alt="Consultorio Abierto: calendario semanal y solicitudes de aprobación con datos de ejemplo"></a>

**Citas, expedientes, pagos y aprobaciones** para quienes dan servicios como terapia, nutrición o tutorías. Lo que nunca debe pasar: que un profesional vea a los pacientes de otro profesional. Lo revisan tanto la app como la base de datos. MIT.

`TypeScript` `Next.js` `Supabase` `Row-level security` `Python` `FastAPI`

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1"><img src="assets/tienda.png" alt="Tienda Abierta: la tienda y el panel de pedidos con datos de ejemplo"></a>

**Una tienda en línea y su panel de administración** para negocios pequeños que venden por WhatsApp o redes sociales. Lo que nunca debe pasar: vender lo que no hay en existencia. MIT.

`TypeScript` `Next.js` `Supabase` `PostgreSQL functions` `Playwright`

**Lo que no se ha probado:** los pagos en línea solo han corrido con notificaciones simuladas, y el equipo del almacén (lectores, impresoras, básculas, robots), solo con simuladores.

## Cómo trabajo

1. **Definir.** Empiezo por lo que nunca debe pasar, y dejo por escrito las decisiones clave con sus razones: [almacén](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/DECISIONES.md), [consultorio](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/DECISIONES.md), [tienda](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/DECISIONES.md).
2. **Construir.** La IA escribe la mayor parte del código y hace los borradores de las pruebas y los manuales. Yo decido qué se publica.
3. **Auditar.** Miro el resultado como el operador con prisa, como el ingeniero, como el diseñador y como quien intenta romperlo. Después, una revisión aparte intenta demostrar que me equivoco.
4. **Romperlo a propósito, antes que nadie.** Para la prueba de velocidad, mandé al mismo tiempo 50 trabajadores simulados al sistema de almacén. 6,718 veces, alguien intentó tomar una tarea que ya estaba tomada. El sistema rechazó cada intento, así que cada tarea conservó un solo dueño, pero los rechazos frenaron a todos. Cambié la forma en que reparte el trabajo y corrí la misma prueba otra vez: cero intentos repetidos. Para eso sirve una prueba de carga. [Las dos corridas son públicas](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/procesos/escalas.md), y también [lo que todavía falta](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/cumplimiento.md).

Un presupuesto pequeño es parte del método. Cuando el uso es limitado, aprendes a definir bien la tarea antes de pedirla y a revisar la respuesta antes de volver a preguntar.

## Herramientas

Con IA, no necesito dominar una herramienta antes de empezar a usarla. Necesito saber lo suficiente para pedir lo correcto y darme cuenta cuando la respuesta está mal. Estas son las que he usado, y dónde.

| En el código público | |
|---|---|
| IA | Claude API, evaluación de LLM, asistentes que funcionan con varios proveedores, permisos y guardrails, guías para agentes de programación (AGENTS.md, llms.txt) |
| Backend y datos | Python, FastAPI, Pydantic, Node.js, Hono, PostgreSQL, SQL, Supabase, row-level security, APIs REST, webhooks |
| Frontend | TypeScript, React, Next.js, Vite, Tailwind CSS, Radix UI, Framer Motion |
| Calidad y entrega | Playwright, Vitest, Docker, GitHub Actions, Git |

| En el trabajo, en proyectos de clientes y en mi propio flujo de trabajo | |
|---|---|
| IA | Claude Code, MCP, Pydantic AI, OpenAI SDK, Gemini, Copilot, Ollama, RAG con pgvector, orquestación multiagente, salidas estructuradas, ElevenLabs |
| Almacenes y empresa | Blue Yonder WMS (certificaciones técnica y funcional), MOCA, Integrator, pantallas RF, etiquetas ZPL, EDI, XML, Jira |
| Nube y sistemas | Azure (máquinas virtuales, App Service, SQL), AWS, Google Cloud, IBM Cloud, Vercel, Linux, Windows, macOS, VPN, SSH, TCP/IP, DNS |
| Datos y automatización | Oracle, MongoDB, pandas, Power BI, Power Apps, Power Automate, n8n, Postman, Datadog |
| Diseño y animación | Blender, GSAP, SVG |
| Idiomas | Español (nativo), inglés (C1, Cambridge) |

## Por qué los nombres están en español

Nacieron en español, a propósito. Cerca de la mitad de los sitios web están en inglés y alrededor del 6% en español ([W3Techs](https://w3techs.com/technologies/cross/content_language/ranking), diciembre de 2026). Construir y enseñar en español es mi forma de apoyar a quienes van empezando en mi idioma. El proyecto de enseñanza se llama Strivark, y el código de sus videos está [aquí](https://github.com/Strivark-IA-Content/ejemplos).

## Empecemos por el trabajo

Nadie tiene la IA completamente resuelta, yo tampoco, y la contratación todavía se está poniendo al día. Prefiero una conversación directa que rondas interminables: abre uno de estos sistemas, intenta romperlo y pregúntame por qué lo construí así.

[LinkedIn](https://linkedin.com/in/azahidgarcia) · [Portafolio](https://portfolio-azahid-garcia.vercel.app) · Zona metropolitana de la Ciudad de México
