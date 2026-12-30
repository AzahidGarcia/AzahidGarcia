<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="Eine Sternwarte an einem See. Text: Ich baue KI-Systeme. Dann prüfe ich, ob sie wirklich funktionieren.">
</picture>

# Hallo, ich bin Aza

[English](README.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Português](README.pt-BR.md) · **Deutsch**

Ich bin Applied AI Engineer aus Mexiko. Ich baue komplette Systeme mit KI und teste, was sie niemals tun dürfen.

| In 30 Sekunden | |
|---|---|
| **Gebaut** | Drei Open-Source-Systeme: ein Lager, eine Praxis und ein Shop |
| **Getestet** | **Bestand:** 100 Bestellungen für den letzten Artikel, 1 bestätigt und 99 gestoppt. **Datenschutz:** 50 Shops, die sich eine Laderampe teilen, 27.700 Zeilen geprüft, 0 von einem anderen Shop. **Tempo:** 50 Arbeitskräfte in einem Lager, von 16 auf 317 Aufgaben pro Sekunde. Simulierte Nutzer, öffentliche Ergebnisse |
| **Vorher** | Gut drei Jahre (2022 bis 2025) Einführung von Lagersoftware in Lateinamerika und Europa |
| **Budget** | Ein M1-Mac, ein Claude-Pro-Abo und kostenlose Tarife |
| **Gesucht** | Ein Team, das mit KI baut. Remote aus Mexiko oder mit Bereitschaft zum Umzug |

## Drei Systeme, die du sofort öffnen kannst

Du kannst sie kostenlos nutzen, verändern und installieren. Die ersten beiden sind aus Arbeit für echte Kunden entstanden. Das dritte stammt aus meinen Jahren mit Lagersoftware. Oberflächen, Handbücher und READMEs gibt es jetzt in allen sechs Sprachen. Die Apps starten standardmäßig auf Spanisch und haben eine Sprachauswahl; die Screenshots in den Handbüchern sind noch auf Spanisch.

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.de.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.de.md"><img src="assets/almacen.png" alt="Almacén Abierto: ein Lager und die Bestandsansicht mit einem simulierten Assistenten, der eine Umbuchung vorschlägt, bevor jemand sie freigibt"></a>

**Lagerverwaltung, vom Lkw bis zur Kundschaft.** Wareneingang, Einlagerung, Inventur, Kommissionierung und Versand, am Desktop oder auf dem Handy. Was nie passieren darf: dass ein Datensatz gelöscht wird. Ein Fehler wird mit einer weiteren Buchung korrigiert, so bleibt die Historie erhalten. Apache 2.0.

`TypeScript` `Hono` `React` `PostgreSQL` `Docker` `Claude API`

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.de.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.de.md"><img src="assets/consultorio.png" alt="Consultorio Abierto: Wochenkalender und Freigabeanfragen mit Beispieldaten"></a>

**Termine, Akten, Zahlungen und Freigaben** für Praxen, etwa für Therapie, Ernährungsberatung oder Nachhilfe. Was nie passieren darf: dass eine Fachkraft die Patientinnen und Patienten einer anderen Fachkraft sieht. Das prüfen sowohl die App als auch die Datenbank. MIT.

`TypeScript` `Next.js` `Supabase` `Row-level security` `Python` `FastAPI`

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.de.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.de.md"><img src="assets/tienda.png" alt="Tienda Abierta: Shop und Bestellübersicht mit Beispieldaten"></a>

**Ein Onlineshop mit Verwaltungsoberfläche** für kleine Läden, die über WhatsApp oder Social Media verkaufen. Was nie passieren darf: etwas verkaufen, das nicht auf Lager ist. MIT.

`TypeScript` `Next.js` `Supabase` `PostgreSQL functions` `Playwright`

**Was nicht getestet ist:** Onlinezahlungen liefen bisher nur mit simulierten Benachrichtigungen, die Lagerhardware (Scanner, Drucker, Waagen, Roboter) nur mit Simulatoren.

## Wie ich arbeite

1. **Definieren.** Ich fange bei dem an, was nie passieren darf, und halte die wichtigen Entscheidungen mit ihren Gründen schriftlich fest: [Lager](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/de/DECISIONES.md), [Praxis](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/de/DECISIONES.md), [Shop](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/de/DECISIONES.md).
2. **Bauen.** Die KI schreibt den Großteil des Codes und entwirft die Tests und Handbücher. Ich entscheide, was veröffentlicht wird.
3. **Prüfen.** Ich schaue mir das Ergebnis an wie jemand, der es unter Zeitdruck bedient, wie ein Engineer, wie ein Designer und wie jemand, der es kaputt machen will. Danach versucht ein separates Review, mir Fehler nachzuweisen.
4. **Absichtlich kaputt machen, bevor es jemand anderes tut.** Für den Tempotest habe ich 50 simulierte Arbeitskräfte gleichzeitig ins Lagersystem geschickt. 6.718-mal griff jemand nach einer Aufgabe, die schon vergeben war. Das System hat jeden dieser Versuche abgelehnt, sodass jede Aufgabe genau eine zuständige Person behielt, aber die Ablehnungen haben alle ausgebremst. Ich habe geändert, wie es die Arbeit verteilt, und denselben Test noch einmal laufen lassen: null wiederholte Versuche. Genau dafür ist ein Lasttest da. [Beide Durchläufe sind öffentlich](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/de/procesos/escalas.md), und auch [was noch fehlt](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/de/cumplimiento.md).

Ein kleines Budget gehört zur Methode. Wenn die Nutzung begrenzt ist, lernst du, eine Aufgabe gut zu definieren, bevor du fragst, und die Antwort zu prüfen, bevor du noch einmal fragst.

## Werkzeuge

Mit KI muss ich ein Werkzeug nicht beherrschen, bevor ich es einsetze. Ich muss genug wissen, um das Richtige anzufragen und zu merken, wenn die Antwort falsch ist. Diese habe ich eingesetzt, und wo.

| Im öffentlichen Code | |
|---|---|
| KI | Claude API, LLM-Evaluation, Assistenten, die mit mehreren Anbietern funktionieren, Berechtigungen und Guardrails, Anleitungen für Coding-Agents (AGENTS.md, llms.txt) |
| Backend und Daten | Python, FastAPI, Pydantic, Node.js, Hono, PostgreSQL, SQL, Supabase, Row-level security, REST-APIs, Webhooks |
| Frontend | TypeScript, React, Next.js, Vite, Tailwind CSS, Radix UI, Framer Motion |
| Qualität und Auslieferung | Playwright, Vitest, Docker, GitHub Actions, Git |

| Im Job, in Kundenprojekten und in meinem eigenen Workflow | |
|---|---|
| KI | Claude Code, MCP, Pydantic AI, OpenAI SDK, Gemini, Copilot, Ollama, RAG mit pgvector, Multi-Agent-Orchestrierung, strukturierte Ausgaben, ElevenLabs |
| Lager und Unternehmenssoftware | Blue Yonder WMS (technische und funktionale Zertifizierungen), MOCA, Integrator, RF-Masken, ZPL-Etiketten, EDI, XML, Jira |
| Cloud und Systeme | Azure (virtuelle Maschinen, App Service, SQL), AWS, Google Cloud, IBM Cloud, Vercel, Linux, Windows, macOS, VPN, SSH, TCP/IP, DNS |
| Daten und Automatisierung | Oracle, MongoDB, pandas, Power BI, Power Apps, Power Automate, n8n, Postman, Datadog |
| Design und Animation | Blender, GSAP, SVG |
| Sprachen | Spanisch (Muttersprache), Englisch (C1, Cambridge) |

## Warum die Namen spanisch sind

Sie sind auf Spanisch entstanden, mit Absicht. Etwa die Hälfte aller Websites ist auf Englisch, rund 6 % sind auf Spanisch ([W3Techs](https://w3techs.com/technologies/cross/content_language/ranking), Dezember 2026). Auf Spanisch zu bauen und zu unterrichten ist meine Art, Menschen zu unterstützen, die in meiner Sprache gerade anfangen. Das Lernprojekt heißt Strivark, und den Code aus seinen Videos findest du [hier](https://github.com/Strivark-IA-Content/ejemplos).

## Fangen wir mit der Arbeit an

Niemand hat KI komplett durchschaut, ich auch nicht, und das Recruiting hinkt noch hinterher. Mir ist ein direktes Gespräch lieber als endlose Runden: Öffne eines dieser Systeme, versuch, es kaputt zu machen, und frag mich, warum ich es so gebaut habe.

[LinkedIn](https://linkedin.com/in/azahidgarcia) · [Portfolio](https://portfolio-azahid-garcia.vercel.app) · Großraum Mexiko-Stadt
