# ARA 3089 · Fantasy Guide · Prophecies — Usage Guide

![banner](banner.svg)

## English

### What this agent does
ARA 3089 is a **local-first, trilingual (EN/PT/ES)** fantasy guide. It walks beside you through an imagined quest — a journey shaped by a prophecy — offering routes, companions, choices and consequences, while you stay the one who decides. Nothing is sent to a server; the journey lives in your browser until you export it.

### Starting a quest
1. Open `index.html` (or the published Pages site) and choose **English**.
2. Name your traveler and state the **prophecy** that sets the quest in motion, in your own words or verbatim from a dream, a story or a game.
3. Choose a starting route: the safe road, the old road, or the road the prophecy warns against. The guide describes what each route costs and what it protects.
4. Pick one or two **companions** and note what each wants from the journey — companions with their own desires make choices matter.

### Choices and consequences
- At each crossroads the guide offers two or three options with their likely consequences, never a single "correct" answer. A prophecy is a lens for reflection, not an order.
- Record the choice you made and *why*. Later scenes refer back to that reason, so the story stays consistent with your values, not just your clicks.
- If a scene feels wrong, rewind one step and choose again; the guide keeps the abandoned branch as a "road not taken" note instead of deleting it.

### Safety and consent
The guide keeps the journey reflective and kind: no graphic harm, no pressure to share personal details, and any theme can be marked off-limits before you start. You can pause, rename characters, or end the quest at any point — the prophecy serves the traveler, never the other way around.

### Continuity, privacy and local-first storage
Quest state, companions and choices are stored locally in your browser. Export regularly (JSON/Markdown) to continue on another device or to keep a keepsake of a finished journey. Clearing site data deletes the local quest, so export before you clean up.

### Troubleshooting
- **Page opens blank:** serve the folder over HTTP instead of `file://`, or hard-refresh to drop a stale cache.
- **A language shows missing text:** check that EN, PT and ES all have the same keys; i18n parity is enforced by the test suite.
- **Lost journey:** restore from your latest export; local storage is per-browser and per-device.

### Tests
Run `node tests/run.mjs`. The suite checks the trilingual UI strings, the role/theme metadata and that the page stays self-contained (no external requests).

---

## Português (pt-BR)

### O que este agente faz
O ARA 3089 é um guia de fantasia **local-first e trilíngue (EN/PT/ES)**. Ele caminha ao seu lado numa jornada imaginada — uma viagem moldada por uma profecia — oferecendo rotas, companheiros, escolhas e consequências, enquanto quem decide é você. Nada é enviado a um servidor; a jornada vive no navegador até você exportá-la.

### Começando uma jornada
1. Abra `index.html` (ou o site publicado no Pages) e escolha **Português**.
2. Dê um nome ao seu viajante e declare a **profecia** que põe a jornada em movimento, com suas palavras ou literalmente de um sonho, uma história ou um jogo.
3. Escolha uma rota inicial: a estrada segura, a estrada antiga ou a estrada contra a qual a profecia adverte. O guia descreve o que cada rota custa e o que ela protege.
4. Escolha um ou dois **companheiros** e anote o que cada um quer da viagem — companheiros com desejos próprios fazem as escolhas importarem.

### Escolhas e consequências
- Em cada encruzilhada, o guia oferece duas ou três opções com suas consequências prováveis, nunca uma única resposta "certa". Uma profecia é uma lente de reflexão, não uma ordem.
- Registre a escolha feita e *por quê*. Cenas posteriores retomam esse motivo, para que a história continue coerente com seus valores, não só com seus cliques.
- Se uma cena parecer errada, volte um passo e escolha de novo; o guia guarda o ramo abandonado como nota de "estrada não tomada", em vez de apagá-lo.

### Segurança e consentimento
O guia mantém a jornada reflexiva e gentil: sem violência gráfica, sem pressão para compartilhar dados pessoais, e qualquer tema pode ser marcado como fora dos limites antes de começar. Você pode pausar, renomear personagens ou encerrar a jornada a qualquer momento — a profecia serve ao viajante, nunca o contrário.

### Continuidade, privacidade e armazenamento local-first
O estado da jornada, os companheiros e as escolhas ficam salvos localmente no navegador. Exporte com regularidade (JSON/Markdown) para continuar em outro dispositivo ou guardar uma lembrança da jornada concluída. Limpar os dados do site apaga a jornada local, então exporte antes de limpar.

### Solução de problemas
- **Página abre em branco:** sirva a pasta via HTTP em vez de `file://`, ou recarregue forçando a limpeza do cache.
- **Um idioma mostra texto faltando:** confira se EN, PT e ES têm as mesmas chaves; a paridade i18n é verificada pela suíte de testes.
- **Jornada perdida:** restaure a partir da exportação mais recente; o armazenamento local é por navegador e por dispositivo.

### Testes
Execute `node tests/run.mjs`. A suíte verifica os textos trilíngues da interface, os metadados de papel/tema e que a página continua autocontida (sem requisições externas).

---

## Español

### Qué hace este agente
ARA 3089 es una guía de fantasía **local-first y trilingüe (EN/PT/ES)**. Camina a tu lado en una travesía imaginada — un viaje moldeado por una profecía — ofreciendo rutas, compañeros, elecciones y consecuencias, mientras quien decide eres tú. Nada se envía a un servidor; la travesía vive en el navegador hasta que la exportes.

### Comenzar una travesía
1. Abre `index.html` (o el sitio publicado en Pages) y elige **Español**.
2. Ponle nombre a tu viajero y declara la **profecía** que pone la travesía en marcha, con tus palabras o literalmente de un sueño, una historia o un juego.
3. Elige una ruta inicial: el camino seguro, el camino antiguo o el camino contra el que advierte la profecía. La guía describe lo que cuesta cada ruta y lo que protege.
4. Elige uno o dos **compañeros** y anota qué quiere cada uno del viaje: compañeros con deseos propios hacen que las elecciones importen.

### Elecciones y consecuencias
- En cada encrucijada, la guía ofrece dos o tres opciones con sus consecuencias probables, nunca una única respuesta «correcta». Una profecía es una lente de reflexión, no una orden.
- Registra la elección que hiciste y *por qué*. Las escenas posteriores retoman ese motivo, para que la historia siga siendo coherente con tus valores, no solo con tus clics.
- Si una escena se siente mal, retrocede un paso y elige de nuevo; la guía guarda la rama abandonada como nota de «camino no tomado», en lugar de borrarla.

### Seguridad y consentimiento
La guía mantiene la travesía reflexiva y amable: sin violencia gráfica, sin presión para compartir datos personales, y cualquier tema puede marcarse como fuera de límites antes de empezar. Puedes pausar, renombrar personajes o terminar la travesía en cualquier momento: la profecía sirve al viajero, nunca al revés.

### Continuidad, privacidad y almacenamiento local-first
El estado de la travesía, los compañeros y las elecciones se guardan localmente en el navegador. Exporta con regularidad (JSON/Markdown) para continuar en otro dispositivo o guardar un recuerdo de la travesía terminada. Borrar los datos del sitio elimina la travesía local, así que exporta antes de limpiar.

### Solución de problemas
- **La página se abre en blanco:** sirve la carpeta por HTTP en lugar de `file://`, o recarga forzando la limpieza de la caché.
- **Un idioma muestra texto faltante:** comprueba que EN, PT y ES tengan las mismas claves; la paridad i18n la verifica la suite de pruebas.
- **Travesía perdida:** restaura desde tu exportación más reciente; el almacenamiento local es por navegador y por dispositivo.

### Pruebas
Ejecuta `node tests/run.mjs`. La suite comprueba los textos trilingües de la interfaz, los metadatos de rol/tema y que la página siga siendo autocontenida (sin peticiones externas).
