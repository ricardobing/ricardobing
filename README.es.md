<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark-es.webp">
  <img src="assets/header-light-es.webp" alt="Ricardo Brossard. Inteligencia artificial que trabaja dentro de tu negocio. AI Engineer, Full Stack Developer. Trabajo remoto, Argentina, UTC-3." width="100%">
</picture>

[![Portfolio](https://img.shields.io/badge/Portfolio-ricardobrossard.com-1D1E22?style=flat-square&logo=googlechrome&logoColor=white)](https://ricardobrossard.com/portfolio/)
[![Blog](https://img.shields.io/badge/Blog-artículos-C8341F?style=flat-square&logo=rss&logoColor=white)](https://ricardobrossard.com/blog/)
[![CV](https://img.shields.io/badge/CV-PDF-6B7280?style=flat-square&logo=readthedocs&logoColor=white)](https://ricardobrossard.com/cv/Ricardo-Brossard-CV-ES.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ricardo--brossard-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ricardo-brossard)
[![Email](https://img.shields.io/badge/Email-info%40ricardobrossard.com-EA4335?style=flat-square&logo=maildotru&logoColor=white)](mailto:info@ricardobrossard.com)

[English](README.md) · **Español**

</div>

Construyo sistemas que le sacan trabajo manual a un negocio: consultas que llegan ya ordenadas, pedidos de WhatsApp que entran con el precio correcto, tasaciones listas en minutos. Trabajo directo con el dueño, desde la primera charla hasta el soporte después del lanzamiento.

| +3.500 | 1 a 2 min | 1.203 |
| :---: | :---: | :---: |
| consultas procesadas sin carga manual, en una inmobiliaria | por tasación de una propiedad, en vez de una hora o más | conversaciones simuladas para probar una IA que toma pedidos |

## Proyectos destacados

<p align="center">
<a href="#lexinton-crm"><img src="assets/card-crm-es.webp" alt="CRM Lexinton. En producción, inmobiliaria. Más de 3.500 consultas sin carga manual." width="360"></a>
<a href="#zizu"><img src="assets/card-zizu-es.webp" alt="Zizu. En producción, delivery. 4 pantallas y un mismo pedido, en vivo." width="360"></a>
<a href="#kontaktu"><img src="assets/card-kontaktu-es.webp" alt="Kontaktu.ai. Entregado, startup española. 18 tools que un agente de IA puede pedir." width="360"></a>
<a href="#tomanota"><img src="assets/card-tomanota-es.webp" alt="TomaNota. En producción, producto propio. 0 precios puestos por la IA: los calcula el servidor." width="360"></a>
<a href="#tasador-rag"><img src="assets/card-tasador-es.webp" alt="Tasador. Código público, datos reales. 1 a 2 minutos por tasación, en vez de una hora o más." width="360"></a>
</p>

---

<a id="lexinton-crm"></a>
## CRM Lexinton · todas las consultas en un solo sistema

**Inmobiliaria de Buenos Aires · En producción · 10 usuarios** · [panel.lexinton.com.ar](https://panel.lexinton.com.ar) · [Caso completo](https://ricardobrossard.com/proyectos/crm-lexinton/)

<img src="assets/crm-case-es.gif" alt="CRM Lexinton en movimiento: las consultas entran solas desde los portales, cada una con su propiedad y su agente; la visita queda en el Google Calendar del agente; cuando el cliente responde por WhatsApp, los mensajes automáticos se callan; y el tablero muestra qué tan rápido responde el equipo" width="100%">

Alguien tenía que copiar cada consulta a mano en una planilla. Ahora entran solas a un único sistema: vinculadas a la propiedad por la que preguntan, asignadas al agente correcto y seguidas desde ahí, con WhatsApp incluido.

> **+3.500 consultas · 98 % de las consultas de portales del último mes, vinculadas solas a su propiedad · 6 canales de entrada**

`Next.js 14` `TypeScript` `Supabase` `WhatsApp Cloud API` `API de Tokko Broker` `API de Google Calendar`

<details>
<summary><b>Detalles técnicos</b></summary>
<br>

- **6 canales de entrada, cero carga manual.** La casilla se lee cada 15 minutos. El sistema reconoce de qué portal viene cada consulta, detecta si esa persona ya había escrito (también cuando llega por el portal y otra vez por Tokko) y la vincula a su propiedad por el código del aviso o, si no viene, por la dirección.
- **Integración con Tokko Broker.** Copia de lectura de las propiedades, los precios, los emprendimientos y los agentes. El mismo inventario alimenta el sitio de la inmobiliaria, que también hice: [lexinton.com.ar](https://lexinton.com.ar), con 177 páginas generadas de antemano y 100/100 en SEO.
- **WhatsApp con la API oficial de Meta.** Cada conversación queda en la ficha del cliente. Webhooks firmados, envíos en cola en PostgreSQL y la ventana de 24 horas resuelta con 9 plantillas aprobadas.
- **Automatizaciones que saben cuándo frenar.** 7 flujos de seguimiento, que se configuran sin tocar código y se cancelan apenas el cliente responde.
- **Google Calendar por agente** para las visitas, y un tablero donde el dueño ve por primera vez el negocio en números.
- **En cifras:** 207 tasaciones, 186 visitas, 6.805 cambios de estado auditados, 100 pruebas unitarias y 33 de punta a punta.

**Stack completo:** Next.js 14 · TypeScript · Supabase (PostgreSQL, RLS, Realtime, Edge Functions) · API de Tokko Broker · WhatsApp Cloud API · API de Gmail · API de Google Calendar · Vitest · Playwright · Vercel

</details>

---

<a id="zizu"></a>
## Zizu · delivery para todos los comercios de una ciudad, con cobros online

**Cliente en Argentina · En producción** · [zizu.com.ar](https://zizu.com.ar) · [Caso completo](https://ricardobrossard.com/proyectos/zizu/)

<img src="assets/zizu-case-es.gif" alt="Zizu en movimiento: un pedido recorre las pantallas reales; el cliente pide, el comercio acepta, el repartidor lo toma y el cliente lo sigue en vivo" width="100%">

En las ciudades chicas los comercios toman pedidos por teléfono y WhatsApp, sin nada que coordine al cliente, al local y al repartidor. En Zizu cada uno tiene su pantalla y todos ven avanzar el mismo pedido, en vivo. Lo construí desde cero, de punta a punta.

> **4 roles, un mismo pedido en vivo · 209 pruebas automáticas en cada cambio · 4 etapas entregadas y facturadas**

`React 18` `TypeScript` `Supabase` `Mercado Pago` `Playwright`

<details>
<summary><b>Detalles técnicos</b></summary>
<br>

- **Plata que no se puede alterar.** Mercado Pago de punta a punta: cobro, contracargos, devoluciones y comisiones, además del efectivo. Cada pago se confirma de servidor a servidor con un webhook firmado e idempotente. El libro de cobros solo admite agregar, está protegido por triggers y no se edita ni entrando directo a la base.
- **Las reglas viven en la base, no en la pantalla.** Seguridad por fila (RLS) en las 30 tablas y cambios de estado controlados en el servidor: cada rol hace únicamente lo suyo.
- **Un pedido, un repartidor.** Si dos tocan «Tomar» al mismo tiempo, gana exactamente uno. Lo verifica una prueba de concurrencia real.
- **En vivo e instalable.** Supabase Realtime en las cuatro áreas, app instalable (PWA) y código separado por rol.
- **Probado como en producción.** 152 pruebas de punta a punta y 57 unitarias en un entorno idéntico al de producción, y 118 migraciones versionadas.

**Stack completo:** React 18 · Vite · TypeScript · Supabase (PostgreSQL, RLS, Realtime, Edge Functions, pg_cron) · Mercado Pago · TanStack Query · Zustand · Playwright · GitHub Actions · Vercel

</details>

---

<a id="kontaktu"></a>
## Kontaktu.ai · las bases para agentes de IA que atienden llamadas y WhatsApp

**Startup española, agentes de IA para inmobiliarias · Especificación y base de datos entregadas** · [Caso completo](https://ricardobrossard.com/proyectos/kontaktu/) · [Una llamada, paso a paso](https://ricardobrossard.com/blog/sistema-preparado-para-agentes-de-ia/)

<img src="assets/kontaktu-case-es.gif" alt="Una llamada a una inmobiliaria, por dentro: Nora pide ver una casa, el agente le pide la visita al sistema, que contesta que se reservó esa tarde; el agente ofrece otra y agenda la visita; al terminar, otra IA encuentra que el agente dio por incluidos unos gastos que la ficha no nombra, y una persona decide qué corregir" width="100%">

Un agente de IA puede sonar perfecto por teléfono y agendar una visita a una casa que ya se reservó. Para la nueva versión de una plataforma que ya tiene agentes en producción, definí qué puede hacer un agente, qué datos ve, cuándo sigue una persona y cómo se controla su trabajo. También construí la base de datos donde trabajan.

> **18 tools para el agente · 1.389 escenarios de la capa de IA · el contexto de una llamada en 81 ms, antes 568**

`PostgreSQL` `tool calling` `evals` `OpenSpec` `TypeScript`

<details>
<summary><b>Detalles técnicos</b></summary>
<br>

- **El agente pide, el sistema decide.** Un catálogo de 18 tools (las acciones que el agente puede pedir), acordado con el desarrollador a cargo de la voz y del motor de IA. Cada pedido se aplica, o se rechaza con el motivo, y así el agente puede ofrecer otra cosa.
- **Cada conversación se revisa.** Al terminar, otra IA hace de juez: si resolvió, si inventó algo, si tenía que pasar a una persona. Una persona decide qué corregir, y el caso queda como prueba.
- **Cada dato guarda su origen.** Lo dijo el cliente, lo dedujo la IA o lo cargó una persona. La base rechaza un dato sin origen, y los valores anteriores quedan.
- **Ninguna inmobiliaria ve datos de otra.** Lo garantiza PostgreSQL con seguridad por fila: si al código le falta un filtro, la consulta igual devuelve únicamente lo suyo.
- **Seguridad que no hace esperar a quien llama.** Con 4,7 GB de datos, leer el contexto de una llamada tardaba 568 ms. Encontré la causa en cómo se evaluaban las reglas de seguridad y lo bajé a 81 ms.
- **En cifras:** 2.732 requisitos, 6.782 escenarios, un modelo de datos de 186 tablas y unas 1.270 pruebas de la base.

**Stack completo:** PostgreSQL (RLS, PL/pgSQL) · tool calling · evals (LLM-as-judge) · MCP · OpenSpec · XState · Node.js · TypeScript

</details>

---

<a id="tomanota"></a>
## TomaNota · un asistente con IA que toma pedidos por WhatsApp

**Producto propio · En producción** · [tomanota.lat](https://tomanota.lat) · [Probar la demo, sin registrarse](https://app.tomanota.lat/probar) · [Caso completo](https://ricardobrossard.com/proyectos/tomanota/)

<img src="assets/tomanota-case-es.gif" alt="TomaNota en movimiento: los pedidos de WhatsApp, de la carta con QR y del mostrador llegan al mismo tablero, cada uno con su origen y al mismo precio" width="100%">

En la hora pico, la pizzería del barrio deja mensajes sin contestar y anota pedidos en papel, con errores. TomaNota atiende ese WhatsApp como lo haría una persona, arma el pedido con los precios reales de la carta y lo deja en el tablero del local cuando el cliente confirma.

> **+900 pruebas automáticas · 1.203 conversaciones simuladas contra el modelo real · 3 entradas, un solo tablero**

`Node.js 22` `TypeScript` `Fastify` `Vercel AI SDK` `Supabase` `Redis` `WhatsApp Cloud API`

<details>
<summary><b>Detalles técnicos</b></summary>
<br>

- **El modelo no puede equivocarse con la plata.** Trabaja con 8 herramientas de parámetros cerrados: emite ids de producto y cantidades, y el servidor calcula cada precio y cada total. Ningún pedido existe hasta que el cliente toca *Confirmar*. Lo que no está en la carta no se promete.
- **Controles fijos antes del modelo.** Los mensajes se procesan en orden por chat, los duplicados se descartan en Redis y en la base, el bot se calla cuando escribe el dueño y se cortan los bucles entre bots. Si el modelo falla, sigue un motor de reglas.
- **Hecho para comercios reales.** Tamaños, extras con mínimo y máximo, apodos («muza»), mitad y mitad con precio propio y venta por peso. La zona de envío sale de la dirección: 17 de 17 direcciones reales resueltas sin preguntar.
- **Varios comercios desde la primera tabla.** Seguridad por fila en 46 de 46 tablas. Sumar un comercio es configurarlo, no programar.
- **En cifras:** 847 pruebas unitarias, 88 contra PostgreSQL real y 13 conversaciones completas guardadas como especificación.

<img src="assets/tomanota-panel.webp" alt="Pantallas de TomaNota para el comercio: zonas de envío, editor de productos con tamaños y extras, y la carta online en un celular" width="100%">

**Stack completo:** Node.js 22 · TypeScript · Fastify · Vercel AI SDK sobre una API compatible con OpenAI · tool calling · Supabase (PostgreSQL, RLS, Realtime) · Redis · WhatsApp Cloud API · React 18 · Vite · Docker · Vitest

</details>

---

<a id="tasador-rag"></a>
## Tasador · tasaciones donde la IA nunca pone el precio

**Para una inmobiliaria de Buenos Aires · Aplicación completa, probada con datos reales** · [Código](https://github.com/ricardobing/tasador-rag) · [Caso completo](https://ricardobrossard.com/proyectos/tasador/)

<img src="assets/tasador-case-es.gif" alt="Tasador en movimiento: el agente carga la propiedad, el informe se arma paso a paso en uno o dos minutos y muestra el precio sugerido, los avisos comparables y respuestas con citas verificadas" width="100%">

Tasar una propiedad a mano lleva una hora o más de comparar avisos, sin que quede escrito por qué. Tasador arma el informe en uno o dos minutos y muestra los avisos que justifican el precio. La IA lee y compara; **el precio lo calcula una fórmula escrita, nunca el modelo**.

> **1 a 2 min por informe · 93.544 avisos · 2 a 5 centavos de dólar por informe**

`Python` `FastAPI` `LangGraph` `pgvector` `Next.js 15` `Docker`

<details>
<summary><b>Detalles técnicos</b></summary>
<br>

- **Un RAG completo, medido antes de elegir.** Fragmentación, embeddings locales en pgvector, búsqueda de texto en español, Reciprocal Rank Fusion y un reranker. Los comparé sobre 113 consultas con bootstrap apareado, contra criterios escritos *antes* de medir. Ganó la búsqueda léxica, la opción más simple, y es la que está encendida. La búsqueda densa y el reranker están construidos, medidos y apagados.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rag-eval-dark-es.svg">
  <img src="assets/rag-eval-light-es.svg" alt="Comparación de búsquedas, nDCG@25 sobre 113 consultas: SQL + fecha 0,747, densa recortada 0,805, densa por oraciones 0,760, léxica 0,821 (encendida), híbrida RRF 0,781, híbrida + reranker 0,790." width="100%">
</picture>

- **Un agente de 11 pasos en LangGraph** con su avance guardado en PostgreSQL: si el proceso se cae en el paso 6, sigue en el paso 6.
- **Un control en dos fases.** La primera, sin IA, busca en los datos cada número del texto, y una sola cifra sin respaldo rechaza el borrador. La segunda es un modelo adversarial. Lo audité inyectando precios inventados: al principio pasaba el 50,5 %; después de tres correcciones medidas, el 4,3 %.
- **Sabe decir «no sé».** Con menos de 5 comparables válidos no da precio. Un segundo RAG («Preguntale al informe») contesta con citas verificadas, o se niega en milisegundos si no hay evidencia.
- **En cifras:** 492 pruebas de backend y 55 de punta a punta con Playwright contra el sistema real, en CI; 9 servicios en Docker Compose; costo trazado por paso.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tasador-architecture-dark.png">
  <img src="assets/tasador-architecture-light.png" alt="Arquitectura de Tasador: web en Next.js, API en FastAPI, cola en Redis, worker con LangGraph, PostgreSQL con pgvector, LiteLLM y modelos locales" width="100%">
</picture>

**Stack completo:** Python 3.12 · FastAPI · LangGraph · PostgreSQL 16 + pgvector · Redis · fastembed · LiteLLM · Next.js 15 (React 19, TypeScript) · Docker Compose · GitHub Actions · pytest · Playwright

</details>

---

## Más código público

| Proyecto | Qué muestra |
| --- | --- |
| [**CORIS · agente con tool use de Claude**](https://github.com/ricardobing/CORIS-claude-tool-use) | Agente hecho con el tool use de Anthropic: bucle del agente, esquemas, tools en paralelo, defensas contra prompt injection, reintentos con el error a la vista, respaldo sin IA y métricas de costo, tokens y latencia |
| [**Doctor de Planillas**](https://github.com/ricardobing/excel-doctor) | Diagnostica y limpia archivos de Excel desordenados: ~20 detectores, un puntaje de salud de 0 a 100 y cada arreglo registrado |

## Artículos

Decisiones técnicas de estos proyectos, contadas para dueños de negocio y para técnicos:

<!-- BLOG-POST-LIST:START -->
- [Qué necesita tu sistema para que un agente de IA atienda llamadas y WhatsApp](https://ricardobrossard.com/blog/sistema-preparado-para-agentes-de-ia/)
- [Lo que más se pide no es pizza: las dos primeras semanas de una app de delivery](https://ricardobrossard.com/blog/delivery-primeras-dos-semanas/)
- [Seis canales, cero carga manual: así entran solas las consultas de una inmobiliaria](https://ricardobrossard.com/blog/seis-canales-cero-carga-manual/)
- [Una IA que elige en vez de escribir: de 3 segundos a medio segundo con Jev](https://ricardobrossard.com/blog/una-ia-que-elige-en-vez-de-escribir/)
- [Agentes de IA que no inventan números: dónde termina el modelo y empieza el código](https://ricardobrossard.com/blog/ia-que-no-inventa-numeros/)
- [WhatsApp oficial dentro de tu sistema: bandeja compartida y seguimientos que se frenan solos](https://ricardobrossard.com/blog/whatsapp-oficial-en-tu-sistema/)<!-- BLOG-POST-LIST:END -->

[Todos los artículos](https://ricardobrossard.com/blog/) · [RSS](https://ricardobrossard.com/rss.xml)

## Cómo trabajo

- **Me hago cargo del problema, no de un ticket.** Desde la primera charla con el dueño hasta la base de datos, la API, las pantallas, la puesta en producción y el soporte.
- **El modelo nunca toca la plata.** La IA lee, conversa y juzga. Los precios, los totales y las confirmaciones pasan por código que se puede probar.
- **Mido antes de decidir.** Comparo las opciones con una métrica escrita de antemano y enciendo la que gana, aunque sea la menos vistosa.
- **Construyo con agentes de IA, y pruebo en consecuencia.** Diseño la arquitectura y dirijo agentes de programación (Claude Code) para construirla. La calidad sale de las pruebas automáticas en cada cambio.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=py,fastapi,ts,nodejs,react,nextjs,vite,tailwind&theme=dark" alt="Python, FastAPI, TypeScript, Node.js, React, Next.js, Vite, Tailwind">
  <br>
  <img src="https://skillicons.dev/icons?i=postgres,supabase,redis,docker,githubactions,vercel&theme=dark" alt="PostgreSQL, Supabase, Redis, Docker, GitHub Actions, Vercel">
</p>

**IA:** LangGraph · Vercel AI SDK · Claude de Anthropic · APIs compatibles con OpenAI · tool calling · RAG (pgvector, texto completo, RRF, reranking) · evaluación de búsquedas (nDCG, MRR, bpref) · bancos de pruebas contra el modelo real

**Integraciones:** WhatsApp Cloud API · Mercado Pago · Tokko Broker · API de Gmail · API de Google Calendar · webhooks firmados e idempotentes · Make

**Calidad:** Playwright · Vitest · pytest · CI en cada cambio · pruebas de RLS y de concurrencia · entornos idénticos a producción

<div align="center">

**Ingeniería en Sistemas, Universidad Tecnológica Nacional (UTN)**

[Servicios](https://ricardobrossard.com/) · [Portfolio](https://ricardobrossard.com/portfolio/) · [Sobre mí](https://ricardobrossard.com/sobre-mi/) · [CV (PDF)](https://ricardobrossard.com/cv/Ricardo-Brossard-CV-ES.pdf) · [LinkedIn](https://linkedin.com/in/ricardo-brossard) · [info@ricardobrossard.com](mailto:info@ricardobrossard.com)

</div>
