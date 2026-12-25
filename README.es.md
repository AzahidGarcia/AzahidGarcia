<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="Un observatorio junto a un lago. Texto: Construyo sistemas de IA. Luego reviso si de verdad funcionan.">
</picture>

# Hola, soy Aza

[English](README.md) · **Español** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md)

Construyo sistemas de IA y reviso si de verdad funcionan.

## Empieza por aquí: el juez que era demasiado generoso

[**llm-judge-calibration**](https://github.com/AzahidGarcia/llm-judge-calibration)

Hice un juez de IA para calificar vacantes. A una le puso 93 cuando la calificación honesta era 48. La rúbrica sumaba puntos por cada coincidencia parcial, así que le di la vuelta: empezar en 100 y restar por cada cosa que falta.

| | Antes | Después |
|---|---|---|
| Tasa de falsos positivos | 73% (8 de 11) | 9% (1 de 11) |
| Precisión | 53% | 89% |
| Exhaustividad (recall) | 100% | 89% |

Los límites: 20 vacantes, una sola persona etiquetando (yo) y un punto de corte elegido con esas mismas 20. Puedes reproducir la tabla con las respuestas guardadas, sin necesidad de una API key. La historia completa está en el [caso de estudio](https://portfolio-azahid-garcia.vercel.app/research/job-agent-calibration).

## Sistemas abiertos

Son tres sistemas que puedes usar, modificar e instalar gratis. Los dos primeros surgieron de trabajo para clientes reales. El tercero viene de mis años en software de almacenes. Sus README están en seis idiomas. Las pantallas y los manuales hoy están en español, y su traducción está en camino.

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1"><img src="assets/tienda.png" alt="Tienda Abierta: la tienda y el panel de pedidos con datos de ejemplo"></a>

Una tienda en línea con panel de administración para negocios pequeños que venden por WhatsApp o redes sociales. Viene preparada para cinco tipos de negocio, más uno general, y el pago en línea es opcional. MIT.

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1"><img src="assets/consultorio.png" alt="Consultorio Abierto: calendario semanal y solicitudes de aprobación con datos de ejemplo"></a>

Citas, expedientes, pagos y aprobaciones para quienes dan servicios como terapia, nutrición o tutorías. Cuatro tipos de cuenta con permisos distintos y verificación en dos pasos. MIT.

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1"><img src="assets/almacen.png" alt="Almacén Abierto: un almacén y la pantalla de inventario con un asistente simulado que propone un movimiento antes de que alguien lo apruebe"></a>

Un sistema de almacén: recepción, almacenaje, conteos, surtido y embarque, desde la computadora o el celular. Un error se corrige con otro movimiento, así que el historial se conserva. Viene de poco más de tres años (2022 a 2025) implementando software de almacenes en una consultora de software logístico. Apache 2.0.

**Qué está probado:** los tres tienen pruebas de extremo a extremo en Chromium, Firefox y WebKit (el motor de Safari), y en pantallas de celular, tableta y escritorio. No todas las pruebas corren en todas las combinaciones. **Qué no:** los pagos en línea solo han corrido con notificaciones simuladas, y el equipo del almacén (lectores, impresoras, básculas, robots), solo con simuladores.

## Lo que hago diferente

Hoy cualquiera puede hacer una app con IA. Yo no me detengo cuando ya funciona: cuido todo el camino, desde la primera definición hasta la última prueba.

1. **Definir.** Empiezo por lo que nunca debe pasar. Las decisiones clave quedan escritas con sus razones: [tienda](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/DECISIONES.md), [consultorio](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/DECISIONES.md), [almacén](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/DECISIONES.md).
2. **Construir.** La IA escribe la mayor parte del código y los borradores de las pruebas y los manuales. Yo decido qué se publica.
3. **Auditar.** Miro el resultado como el operador con prisa, como el ingeniero, como el diseñador y como quien intenta romperlo. Después, una revisión aparte intenta demostrar que me equivoco.
4. **Mostrarlo, con todo y fallas.** El sistema de almacén chocó 6,718 veces en su primera prueba de carga, con 50 trabajadores simulados. Después del arreglo, cero. [Las dos corridas son públicas](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/procesos/escalas.md). También lo es la [revisión contra su plan](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/cumplimiento.md): de 368 puntos, 303 están listos, 40 están parciales, 22 solo se han probado con simuladores y faltan 3.

## Por qué los nombres están en español

Tienda, Consultorio y Almacén Abierto nacieron en español, con todo y nombre, y fue a propósito. Cerca de la mitad de los sitios web están en inglés y alrededor del 6% en español ([W3Techs](https://w3techs.com/technologies/cross/content_language/ranking), diciembre de 2026). Quienes desarrollan e investigan en español merecen reconocimiento, y construir y enseñar en español es mi forma de apoyar a quienes van empezando. El proyecto de enseñanza se llama Strivark. El código de los videos está [aquí](https://github.com/Strivark-IA-Content/ejemplos).

## Empecemos por el trabajo

Busco un equipo que construya con IA y al que le importe lo que la IA nunca debe hacer. En remoto desde México, o con disposición a reubicarme.

La IA es una herramienta que no deja de cambiar y nadie la tiene completamente resuelta, yo tampoco. La contratación todavía se está poniendo al día, y muchos procesos se han vuelto largos e impersonales para las personas de ambos lados. Prefiero una conversación directa que rondas interminables: abre uno de estos sistemas, intenta romperlo y pregúntame por qué lo construí así.

Si tienes un puesto en mente, escríbeme por [LinkedIn](https://linkedin.com/in/azahidgarcia).

## Herramientas y contacto

Python · TypeScript/Next.js · PostgreSQL/Supabase · Claude API · Pydantic AI · MCP

Zona metropolitana de la Ciudad de México, con disposición a reubicarme · [Portafolio](https://portfolio-azahid-garcia.vercel.app) · [LinkedIn](https://linkedin.com/in/azahidgarcia)
