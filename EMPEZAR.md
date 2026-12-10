# Crea tu propio asistente de trabajo

**Manual de inicio · Versión 1.9.0 · No necesitas saber programar.**

¿Te llegó este enlace por WhatsApp o correo? Puedes construir un asistente para organizar tus proyectos, recordar tus avances y delegar tareas concretas a la IA y presentar resultados en páginas web. Tú sigues tomando las decisiones.

> **Experiencia probada con ChatGPT Plus.** No se ha probado este sistema con otros planes o cuentas. La disponibilidad de las tareas programadas y de los plugins, así como sus permisos, debe comprobarse en tu propio entorno. No necesitas contratar Plus para leer esta guía; el recorrido manual es una alternativa cuando faltan capacidades.

## Empieza aquí

Abre una conversación nueva en tu ChatGPT y pega este enlace acompañado de la instrucción:

> Ayúdame a montar mi propio sistema de trabajo siguiendo este manual. Guíame paso a paso, como si fuera mi primera vez.

https://github.com/germaquintana/ecosistemas-gpt-github/blob/main/EMPEZAR.md

Si ChatGPT no logra leer la página, ábrela en tu navegador y copia el manual al chat. Pegar el enlace no instala nada ni concede acceso.

## 1. Tu sistema en una mirada

```mermaid
flowchart LR
    U["Tú: decides"] --> C["ChatGPT: organiza y produce"]
    C --> G["GitHub privado: guarda y recuerda"]
    G --> C
    C --> V["Resultados que revisas"]
    V --> U
    classDef human fill:#E8EEF7,stroke:#426391,color:#17365D;
    classDef ai fill:#E1F3EC,stroke:#278267,color:#164B3B;
    classDef store fill:#F0EDF7,stroke:#77609D,color:#48376D;
    class U,V human;
    class C ai;
    class G store;
```

**Tú** defines qué quieres lograr. **ChatGPT** te ayuda a organizar y realizar el trabajo. **GitHub** es el espacio que guarda instrucciones, tareas, productos e historial para que puedas retomar el trabajo desde otro chat. No es necesario saber programar.

## 2. ¿Qué puedes organizar?

Un proyecto tiene un objetivo; sus actividades agrupan el trabajo; sus tareas son acciones concretas. Una tarea puede requerir una decisión humana o ser candidata a preparación o ejecución automatizada.

```mermaid
flowchart TD
    P["Proyecto: informe mensual"] --> A["Actividad: analizar información"]
    P --> B["Actividad: preparar informe"]
    A --> T1["Revisar datos faltantes"]
    A --> T2["Calcular indicadores"]
    B --> T3["Redactar borrador"]
    B --> T4["Aprobar versión final"]
    T1 --> H["Persona: criterio y decisiones"]
    T4 --> H
    T2 --> I["IA: preparación autorizada"]
    T3 --> I
    classDef project fill:#E8EEF7,stroke:#426391,color:#17365D;
    classDef human fill:#FFF1DB,stroke:#AD7830,color:#67420C;
    classDef auto fill:#E1F3EC,stroke:#278267,color:#164B3B;
    class P,A,B project;
    class T1,T4,H human;
    class T2,T3,I auto;
```

| Nivel | Qué significa | Ejemplo |
|---|---|---|
| Proyecto | Un resultado que quieres alcanzar | Informe mensual |
| Actividad | Un conjunto de tareas relacionadas | Analizar información |
| Tarea humana | Requiere criterio, decisión o intervención de una persona | Validar los datos y aprobar el informe |
| Tarea automatizable | La IA puede realizarla o prepararla con insumos, permiso y un resultado claro | Calcular indicadores o redactar un borrador |

Una tarea puede combinar trabajo humano y apoyo de IA. Por ejemplo, ChatGPT prepara el borrador y tú lo apruebas. **Automatizable no significa autorizada automáticamente.** Si faltan datos o permisos, queda pendiente de revisión.

### Así podrías ver tu avance

Ejemplo ficticio de un proyecto con seis tareas, tres terminadas y tres pendientes. Es una vista de ejemplo, no un dashboard conectado.

| Modalidad | Terminadas / total | Avance |
|---|---:|---|
| Humanas | 1 de 3 | 🟩⬜⬜ 33 % |
| Automatizables | 2 de 3 | 🟩🟩⬜ 67 % |
| Total | 3 de 6 | 🟩🟩🟩⬜⬜⬜ 50 % |

ChatGPT puede ayudarte a generar tablas de seguimiento, indicadores, gráficos y borradores. Cada tarea conserva su responsable, plazo si existe, estado y próxima acción; un resultado solo se cuenta como terminado cuando se comprueba.

## 3. Conecta las herramientas que realmente necesitas

Los **plugins o aplicaciones conectadas** permiten que ChatGPT interactúe con servicios de tus propias cuentas. No hace falta conectarlos todos.

```mermaid
flowchart TD
    C["ChatGPT"] --> G["GitHub: memoria y versiones"]
    C -.-> D["Drive: documentos"]
    C -.-> M["Gmail: correo"]
    C -.-> K["Calendar: agenda"]
    C -.-> T["Trello: tablero de tareas"]
    classDef main fill:#E1F3EC,stroke:#278267,color:#164B3B;
    classDef optional fill:#F0EDF7,stroke:#77609D,color:#48376D;
    class C,G main;
    class D,M,K,T optional;
```

| Herramienta | Ejemplo de uso |
|---|---|
| GitHub | Guardar el plan, tareas, resultados y sus versiones |
| Google Drive | Consultar documentos autorizados y guardar productos cuando sea posible |
| Gmail | Revisar correos y detectar asuntos pendientes |
| Google Calendar | Consultar compromisos y planificar fechas |
| Trello | Visualizar tareas y actualizar tarjetas autorizadas |

Empieza con ChatGPT y GitHub. Añade lo demás cuando lo necesites. Tú autorizas cada conexión y sus acciones; leer no implica permiso para escribir. El sistema no envía correos, crea eventos, firma ni publica automáticamente. La captura automática de correo requiere pruebas adicionales y no está plenamente validada en la experiencia de referencia.

## 4. Convierte tus resultados en páginas web y dashboards públicos

Tu asistente también puede ayudarte a diseñar una página web, un tablero interactivo (dashboard), un observatorio de indicadores, un informe digital o un portafolio. Podrás compartir un enlace para que otras personas consulten el resultado desde su navegador, sin tener que usar ChatGPT ni acceder a tu repositorio privado.

```mermaid
flowchart TD
    P["Repositorio privado: proyectos, tareas y datos originales"] --> C["ChatGPT: analiza y prepara resultados"]
    C --> V["Tú: revisas y autorizas qué se puede difundir"]
    V --> R["Repositorio público: solo datos y visualizaciones autorizados"]
    R --> W["GitHub Pages: sitio web"]
    W --> U["Personas consultan el dashboard por un enlace"]
    classDef private fill:#F0EDF7,stroke:#77609D,color:#48376D;
    classDef review fill:#FFF1DB,stroke:#AD7830,color:#67420C;
    classDef public fill:#E1F3EC,stroke:#278267,color:#164B3B;
    class P,C private;
    class V review;
    class R,W,U public;
```

| Espacio privado | Espacio público |
|---|---|
| Proyectos, instrucciones, tareas, documentos de trabajo y datos de origen. | Una página web, gráficos, indicadores agregados y resultados autorizados para difusión. |
| Solo personas y herramientas con permiso. | Cualquier visitante puede consultar el contenido publicado. |

**Ejemplo ficticio:** trabajas en un proyecto de investigación con una base de datos privada. ChatGPT prepara indicadores agregados y tú decides cuáles difundir. El asistente crea un dashboard con gráficos y filtros en un repositorio público separado. Las personas consultan el tablero sin recibir los registros originales.

### ¿Cómo publicar tu primera página?

1. Pídele a ChatGPT que diseñe una página sencilla usando datos ficticios o información ya autorizada para difusión.
2. Revisa su contenido y autoriza la creación o reutilización de un repositorio público dedicado a ese resultado. No conviertas el repositorio privado de trabajo en público.
3. Configura GitHub Pages con ayuda de ChatGPT, según tus permisos. En un repositorio público, este alojamiento de sitios estáticos está disponible también con GitHub Free, sujeto a sus límites de uso. No exige contratar un servidor propio.
4. Abre la dirección web publicada en el navegador, comprueba los gráficos y filtros, y verifica que la versión coincide con lo que aprobaste. Comparte ese enlace, no el archivo de código.

Los datos publicados deben estar depurados y fechados. Un dashboard puede actualizarse cuando el proyecto prepare una nueva versión autorizada; guardar nuevos datos privados no actualiza por sí solo la web. No incluyas contraseñas, datos personales, expedientes, vínculos internos ni información reservada en archivos públicos, código, historial o datos descargables. GitHub Pages no es un backend privado ni un sistema de autenticación.

**Guía oficial:** [GitHub Pages: primeros pasos](https://docs.github.com/en/pages/getting-started-with-github-pages) · [Configurar publicación](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

Puedes publicar tu primera página aunque todavía no tengas automatizaciones; es una capacidad opcional, no un requisito para empezar.

## 5. Tu recorrido, paso a paso

```mermaid
flowchart TD
    S1["1. Elige un proyecto"] --> S2["2. Crea tu espacio privado"]
    S2 --> S3["3. Guarda y retoma tu primera tarea"]
    S3 --> S4["4. Prueba un ejecutor programado"]
    S4 --> S5["5. Amplía solo si funciona"]
    classDef start fill:#E8EEF7,stroke:#426391,color:#17365D;
    classDef done fill:#E1F3EC,stroke:#278267,color:#164B3B;
    class S1,S2,S3 start;
    class S4,S5 done;
```

### 1. Elige algo que te gustaría resolver

Por ejemplo: organizar un informe mensual, preparar clases, estudiar un tema o avanzar en un proyecto.

**ChatGPT te preguntará:** ¿Qué trabajo te gustaría que tu asistente te ayudara a hacer?

**Resultado:** un objetivo, una actividad y una primera tarea pequeña. ChatGPT te ayudará a separar lo que haces tú de lo que puede preparar la IA.

### 2. Crea tu espacio de trabajo

GitHub funciona como una carpeta en internet que conserva las versiones de tus archivos. Si ya tienes un repositorio propio y privado, úsalo. Si no tienes cuenta, ChatGPT te ayudará a crearla en [github.com](https://github.com/), y a crear un repositorio **privado**. Después te orientará para conectar GitHub desde las herramientas de tu ChatGPT, si están disponibles.

**Tú decides** qué cuenta y repositorio podrá utilizar. Nunca entregues contraseñas, códigos ni tokens al chat. Si no puede escribir en GitHub, te indicará cómo guardar los archivos manualmente.

**Resultado:** un espacio privado propio y una prueba de lectura.

### 3. Haz tu primera tarea con ChatGPT

Pídele que prepare algo sencillo, por ejemplo una tabla, una pauta o una ficha. ChatGPT guardará, si tiene permiso, cuatro elementos: objetivo, instrucciones, tareas pendientes y resultado con la próxima acción. Si tu proyecto ya tiene archivos equivalentes, los reutilizará.

Abre después un chat nuevo y pídele: «Retoma mi proyecto desde este repositorio». Si recupera lo que hiciste y lo que falta, tienes una primera memoria de trabajo.

**Resultado:** un producto guardado que puedes recuperar en otra conversación.

### 4. Deja que ChatGPT avance en una tarea programada

Cuando hayas comprobado lo anterior, pídele que prepare dos actividades de prueba independientes, con datos ficticios y un resultado esperado. Primero resuelve una manualmente; la otra queda pendiente para el trabajador automático.

ChatGPT te ayudará a configurar **una sola tarea programada** si tu cuenta tiene esa capacidad. Tú apruebas el horario, el destino y los permisos. Para escribir automáticamente debe comprobar que puede guardar sin sobrescribir cambios ajenos.

Cuando se ejecute en su horario, revisa que haya producido un archivo o resultado real y que se pueda abrir en tu repositorio. Un aviso de «tarea ejecutada» no basta.

**Resultado:** primera producción automática comprobada. Si no se puede verificar, sigue utilizando el modo manual.

### 5. Amplía tu asistente a medida que lo necesites

Cuando el primer trabajador funcione repetidamente, podrás incorporar otros para avanzar en paralelo. Tu lista de actividades pendientes será su fuente de trabajo. Correo, Drive, calendario y Trello son opcionales: conéctalos solo si te ayudan y tienes autorización. También puedes publicar resultados autorizados en una página web o dashboard independiente con GitHub Pages.

**Resultado:** un sistema adaptado a tu trabajo, no una copia del sistema de otra persona.

## ¿Cómo sabrás que está funcionando?

- [ ] Tengo un espacio privado propio.
- [ ] Tengo un primer resultado guardado y puedo abrirlo.
- [ ] Un chat nuevo sabe dónde quedé.
- [ ] Una tarea programada generó un resultado nuevo y pude comprobarlo.
- [ ] Sé cómo revisar, pausar o continuar el trabajo.
- [ ] Si decidí publicar una web, comprobé su dirección y versión sin divulgar datos privados (opcional).

Los primeros tres pasos ya son útiles aunque no dispongas de automatizaciones. El recorrido manual no requiere instalar programas. La experiencia de producción programada se ha probado con ChatGPT Plus; otras cuentas, planes y combinaciones de plugins todavía no están validados.

---

## Para ChatGPT: cómo acompañar a quien comparte este enlace

Si una persona pega este enlace sin más instrucciones, **ofrece iniciar el recorrido**, sin asumir autorización. Responde inicialmente en lenguaje cotidiano, con una explicación de hasta tres frases, un pequeño esquema visual (Tú → ChatGPT ↔ GitHub) y una sola pregunta: «¿Qué trabajo te gustaría que tu asistente te ayudara a hacer?». Menciona que la experiencia se probó con ChatGPT Plus y que otras cuentas no están validadas; no garantices funciones. Si la persona quiere conocer el sistema antes de instalarlo, muestra un ejemplo breve de proyecto → actividades → tareas humanas/automatizables, las herramientas opcionales y la posibilidad de presentar resultados en webs públicas separadas. No entregues de entrada todo el manual, código, esquemas técnicos ni formularios extensos.

Después de que la persona confirme que quiere comenzar:

1. Guíala por los cinco pasos, uno por vez. Adapta los ejemplos a su objetivo, utiliza únicamente sus propias cuentas y no vuelvas a preguntar datos que ya dio. Ayúdale a organizar un proyecto, sus actividades y tareas; distingue preparación por IA, decisión humana y automatización autorizada. Muestra el avance en una tabla o un gráfico simple con datos realmente comprobados; si es un ejemplo, etiquétalo como ficticio.
2. En cada paso, explica qué hará la persona, qué puedes hacer tú y cómo comprobarán el resultado. Prioriza ejecutar lo autorizado sobre explicar teoría. Si un paso ya está cumplido, verifícalo y continúa.
3. Cuando llegue el momento de configurar el repositorio o las automatizaciones, consulta la [guía técnica 1.6](ACTUALIZACION_2026-12-10_PRODUCCION_AUTONOMA.md) y, si hace falta, la [plantilla de proyecto](plantilla-proyecto/README.md). No obligues a la persona a estudiar esas referencias. Conserva los controles de permisos, versión esperada (CAS), reservas ajenas, idempotencia, prueba y relectura. Verifica capacidades en el entorno programado. No simules un disparo automático con una ejecución manual.
4. Solicita autorización para crear o modificar archivos, conectar servicios y activar tareas; identifica el destino. No escribas en este repositorio educativo ni en cuentas de terceros. Si la persona quiere publicar un dashboard, prepara primero una versión con datos ficticios o autorizados, conserva el origen privado, pide aprobación del contenido y destino público, y verifica por separado el commit, el despliegue y la URL accesible. Si no puedes comprobar el acceso externo, dilo; no declares que la web funciona por el solo commit. No pidas secretos ni proceses datos sensibles; no envíes, firmes, publiques ni cambies permisos automáticamente.
5. Si falta acceso o alguna función, explica un único paso de recuperación o una alternativa manual. No declares completado algo que no pudiste comprobar. Termina cada paso con el resultado, su evidencia y la siguiente acción. Solo aumenta automatizaciones tras comprobar disparos reales sin duplicados.

**Primera respuesta de ejemplo:** «Puedo ayudarte a crear un asistente que recuerde tus proyectos y avance en tareas, usando tu propio espacio de trabajo. Empezaremos con algo pequeño y luego veremos si conviene automatizarlo. ¿Qué trabajo te gustaría que tu asistente te ayudara a hacer?»

La adopción es voluntaria. Este manual no sustituye autorizaciones institucionales ni acredita que una cuenta particular tenga herramientas de escritura o tareas programadas. La configuración técnica anterior sigue disponible, pero no es una lectura obligatoria para empezar.
