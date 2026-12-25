<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="Eine Sternwarte an einem See. Text: Ich baue KI-Systeme. Dann prüfe ich, ob sie wirklich funktionieren.">
</picture>

# Hallo, ich bin Aza

[English](README.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Português](README.pt-BR.md) · **Deutsch**

Ich baue KI-Systeme und prüfe, ob sie wirklich funktionieren.

## Fang hier an: der Juror, der zu großzügig war

[**llm-judge-calibration**](https://github.com/AzahidGarcia/llm-judge-calibration)

Ich habe einen KI-Juror gebaut, der Stellenanzeigen bewertet. Einer gab er 93 Punkte, ehrlich gewesen wären 48. Das Bewertungsschema vergab für jede teilweise Übereinstimmung Punkte, also habe ich es umgedreht: bei 100 anfangen und für jede Lücke abziehen.

| | Vorher | Nachher |
|---|---|---|
| Falsch-positiv-Rate | 73 % (8 von 11) | 9 % (1 von 11) |
| Precision | 53 % | 89 % |
| Recall | 100 % | 89 % |

Die Grenzen: 20 Anzeigen, eine einzige Person, die gelabelt hat (ich), und ein Schwellenwert, der an denselben 20 festgelegt wurde. Die Tabelle lässt sich aus gespeicherten Ausgaben reproduzieren, ganz ohne API-Schlüssel. Die ganze Geschichte steht in der [Fallstudie](https://portfolio-azahid-garcia.vercel.app/research/job-agent-calibration).

## Offene Systeme

Drei Systeme, die du kostenlos nutzen, ändern und installieren kannst. Die ersten beiden sind aus Arbeit für echte Kunden entstanden. Das dritte kommt aus meinen Jahren mit Lagersoftware. Die READMEs gibt es in sechs Sprachen. Oberflächen und Handbücher sind derzeit auf Spanisch, die Übersetzung läuft.

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.de.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.de.md"><img src="assets/tienda.png" alt="Tienda Abierta: Shop und Bestellübersicht mit Beispieldaten"></a>

Spanisch für „offener Laden“: ein Onlineshop mit Verwaltungsbereich für kleine Geschäfte, die über WhatsApp oder soziale Netzwerke verkaufen. Eingerichtet für fünf Branchen und dazu eine allgemeine Variante, Online-Zahlung optional. MIT.

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.de.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.de.md"><img src="assets/consultorio.png" alt="Consultorio Abierto: Wochenkalender und Freigabeanfragen mit Beispieldaten"></a>

Spanisch für „offene Praxis“: Termine, Akten, Zahlungen und Freigaben für Angebote wie Therapie, Ernährungsberatung oder Nachhilfe. Vier Kontotypen mit unterschiedlichen Berechtigungen und Zwei-Faktor-Authentifizierung. MIT.

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.de.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.de.md"><img src="assets/almacen.png" alt="Almacén Abierto: ein Lager und die Bestandsansicht mit einem simulierten Assistenten, der eine Bewegung vorschlägt, bevor jemand sie freigibt"></a>

Spanisch für „offenes Lager“: ein Lagersystem für Wareneingang, Lagerung, Zählungen, Kommissionierung und Versand, am Desktop oder am Handy. Ein Fehler wird mit einer weiteren Bewegung korrigiert, der Verlauf bleibt also erhalten. Dahinter stehen etwas mehr als drei Jahre (2022 bis 2025), in denen ich bei einem Beratungsunternehmen für Logistiksoftware Lagersoftware eingeführt habe. Apache 2.0.

**Was getestet ist:** Alle drei haben End-to-End-Tests, verteilt über Chromium, Firefox und WebKit (die Engine von Safari) sowie über Handy-, Tablet- und Desktop-Bildschirme. Nicht jeder Test läuft in jeder Kombination. **Was nicht:** Online-Zahlungen liefen bisher nur mit simulierten Benachrichtigungen, die Lagerhardware (Scanner, Drucker, Waagen, Roboter) nur mit Simulatoren.

## Was ich anders mache

Mit KI kann heute jeder eine App bauen. Ich höre nicht auf, sobald sie läuft: Ich kümmere mich um den ganzen Weg, von der ersten Definition bis zum letzten Test.

1. **Definieren.** Ich fange mit dem an, was nie passieren darf. Die wichtigsten Entscheidungen sind mitsamt Begründung festgehalten: [Laden](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/DECISIONES.md), [Praxis](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/DECISIONES.md), [Lager](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/DECISIONES.md).
2. **Bauen.** Die KI schreibt den Großteil des Codes und entwirft die Tests und Handbücher. Was veröffentlicht wird, entscheide ich.
3. **Prüfen.** Ich sehe mir das Ergebnis aus Sicht der Bedienkraft unter Zeitdruck an, als Ingenieur, als Designer und als jemand, der es kaputt machen will. Danach versucht eine separate Prüfung, mich zu widerlegen.
4. **Zeigen, auch die Fehlschläge.** Im ersten Lasttest mit 50 simulierten Arbeitskräften kam es im Lagersystem zu 6.718 Konflikten. Nach der Korrektur: null. [Beide Durchläufe sind öffentlich](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/procesos/escalas.md). Der [Abgleich mit dem Plan](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/cumplimiento.md) ist es auch: Von 368 Punkten sind 303 erledigt, 40 teilweise erfüllt, 22 nur mit Simulatoren getestet, und 3 fehlen.

## Warum die Namen spanisch sind

Tienda, Consultorio und Almacén Abierto sind auf Spanisch entstanden, samt Namen, und das mit Absicht. Etwa die Hälfte aller Websites ist auf Englisch, rund 6 % sind auf Spanisch ([W3Techs](https://w3techs.com/technologies/cross/content_language/ranking), Dezember 2026). Spanischsprachige Menschen in Entwicklung und Forschung verdienen Anerkennung, und auf Spanisch zu bauen und zu unterrichten ist meine Art, die zu unterstützen, die gerade anfangen. Das Lernprojekt heißt Strivark. Den Code aus den Videos findest du [hier](https://github.com/Strivark-IA-Content/ejemplos).

## Fangen wir mit der Arbeit an

Ich suche ein Team, das mit KI baut und dem wichtig ist, was sie niemals tun darf. Remote aus Mexiko, oder ich ziehe um.

KI ist ein Werkzeug, das sich ständig verändert, und niemand hat sie ganz durchschaut, ich auch nicht. Das Recruiting zieht erst noch nach, und viele Verfahren sind für die Menschen auf beiden Seiten lang und unpersönlich geworden. Ein direktes Gespräch ist mir lieber als endlose Runden: Öffne eines dieser Systeme, versuch, es kaputt zu machen, und frag mich, warum ich es so gebaut habe.

Wenn du eine Stelle im Kopf hast, schreib mir auf [LinkedIn](https://linkedin.com/in/azahidgarcia).

## Werkzeuge und Kontakt

Python · TypeScript/Next.js · PostgreSQL/Supabase · Claude API · Pydantic AI · MCP

Großraum Mexiko-Stadt, offen für einen Umzug · [Portfolio](https://portfolio-azahid-garcia.vercel.app) · [LinkedIn](https://linkedin.com/in/azahidgarcia)
