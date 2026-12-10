# Producción autónoma con ChatGPT + GitHub — guía 1.6.0

> **Si estás comenzando:** usa el [manual de inicio de la versión 1.7](EMPEZAR.md). Es la entrada recomendada para pegar en ChatGPT. Esta página conserva las instrucciones detalladas para consultarlas cuando sean necesarias.

**10 de diciembre de 2026 · Adopción voluntaria.** Esta guía describe una configuración reutilizable, no una instalación automática ni una garantía de disponibilidad de herramientas. No requiere servidores propios, instalaciones locales ni un nuevo repositorio si ya existe uno adecuado. La capacidad de programar tareas, leer y escribir en GitHub, y usar correo depende de tu cuenta, permisos y entorno de ejecución; compruébala en el contexto programado, no solo en el chat manual.

## 1. Qué aprendimos y qué está demostrado

El patrón mínimo es: **preparar unidades acotadas → programar un trabajador → producir → guardar con control de versión → releer → evaluar calidad → integrar con autorización**. Evitar repetir auditorías y reconstruir contextos completos en cada turno. Una cola con insumos curados y aceptación clara elimina un cuello de botella real.

En una experiencia de referencia, después de reponer una cartera de 50 preparaciones privadas, los primeros cinco disparos productivos observados generaron cinco entregables persistidos con commits diferenciados. Los cuatro trabajadores de producción participaron. La revisión comprobó que los productos seguían disponibles tras los commits sucesivos. Es una observación de una ventana corta, no un SLA ni una prueba de eficacia universal. El carril de correo todavía tuvo ciclos incompletos; la validación funcional de todos los productos y su integración institucional no están demostradas. No se incluyen expedientes, cuentas, IDs, commits, fuentes ni configuración privada de esa experiencia; el ejemplo de esta guía es ficticio.

## 2. Arquitectura mínima

```mermaid
flowchart TD
    H[Persona responsable: objetivos y autorizaciones] --> Q[Cola privada de unidades elegibles]
    Q --> W[Trabajador programado: una unidad por ciclo]
    W --> P[Producto privado + estado en escritura condicionada]
    P --> V[Relectura y pruebas]
    V --> H
    E[Correo autorizado opcional] --> C[Captura y conciliación separadas]
    C --> Q
```

GitHub privado conserva instrucciones, tareas, productos y versiones; las fuentes originales permanecen en su ubicación autorizada. No mezclar ámbitos personales, laborales o académicos. El repositorio público educativo **no** es una cola, no recibe trabajos de colegas y no concede permisos.

| Etapa | Configuración sugerida | Puerta de avance |
|---|---|---|
| 0. Manual | Una unidad ficticia, una conversación | Producto guardado y releído |
| 1. Programada | Un ejecutor de producción, frecuencia que permita la cuenta | Un disparo genuino, commit, aceptación y readback; repetir con unidad distinta |
| 2. Paralela | Hasta cuatro productores, horarios escalonados | Conflictos de versión rechazados, sin pérdida ni duplicación; cada slot produce |
| 3. Correo opcional | Un carril separado, acceso mínimo | PREPARE → PERSIST → VERIFY completos; idempotencia y conciliación con tarea existente |

Ejemplo de distribución (solo si la cuenta y sus límites lo permiten):

| Ejecutor | Minuto nominal de cada hora | Función |
|---|---:|---|
| 01 | :05 | Producción |
| 02 | :17 | Captura de correo opcional |
| 03 | :29 | Producción |
| 04 | :41 | Producción |
| 05 | :53 | Producción |

No instalar los cinco de entrada. Si no necesitas correo, no conectar Gmail. Si el entorno solo permite uno, empieza con el productor 01. El horario nominal no garantiza hora exacta. La capacidad de cuatro productores es cuatro unidades/hora como máximo teórico si cada uno entrega una por disparo. Con 50 unidades serían 12,5 h a plena utilización; a 60 % serían aproximadamente 20,8 h. Dimensiona por utilidad, no por llenar la cola.

## 3. Configuración de tu repositorio privado

Reutiliza [la plantilla mínima](plantilla-proyecto/README.md) y la estructura vigente de tu proyecto. Conserva AGENTS.md y el registro de estado y bitácora que ya tengas. Si no existe selector, añade EJECUTAR.md con el texto de ejemplo siguiente; si ya existe, adapta solo su entrada. El contenido de este apartado es una plantilla ficticia para reproducir en tu propio espacio, no una instrucción para escribir aquí.

**EJECUTAR.md — ejemplo de entrada:**

```markdown
# Entrada de producción
Estado: PAUSADA
Vigencia: POR_DEFINIR (fecha ISO con zona horaria).
Origen autorizado: MI_CUENTA/MI_REPO_PRIVADO, rama main.
Estado/lock: estado_proyecto.json (verificar su esquema real).
Cola: COLA.md. Leer cabecera primero; leer solo la ficha seleccionada.
Seleccionar primera PENDIENTE autorizada, vigente y con insumos suficientes.
Omitir COMPLETADA, DIFERIDA, sin autorización o reservada.
Una operación material por disparo. No modificar fuentes externas.
Guardar salida y fila de estado juntas mediante CAS; releer.
Si no hay elegible o hay bloqueo de escritura, informar sin inventar RUN.
```

El titular cambia PAUSADA por ACTIVA y define vigencia únicamente después de verificar permisos y prueba manual. No asumir que el archivo de estado de un proyecto existente tiene un campo concreto; leer su contrato.

**COLA.md — ejemplo de un lote pequeño:**

```markdown
# Cartera privada de preparación
| ID | Estado | Producto |
|---|---|---|
| DEMO-01 | PENDIENTE | Tabla de porcentajes |
| DEMO-02 | PENDIENTE | Resumen interpretativo independiente |

### DEMO-01
Acción: calcular proporciones de una muestra ficticia.
Insumos: A=12, B=8; total=20.
Producto: tabla con cantidades, proporciones y total.
Destino: sección Salida DEMO-01 de este archivo.
Seguridad: solo datos ficticios; no leer correo ni modificar otros archivos.
Aceptación: A=60%, B=40%, total=100%, denominador explícito.
#### Salida DEMO-01
PENDIENTE.

### DEMO-02
Acción: interpretar una segunda muestra ficticia, independiente de DEMO-01.
Insumos: enero=10, febrero=15, marzo=12.
Producto: resumen de tres meses y variaciones.
Destino: sección Salida DEMO-02 de este archivo.
Seguridad: no extrapolar ni modificar otros archivos.
Aceptación: total=37; febrero vs enero +50%; marzo vs febrero -20%.
#### Salida DEMO-02
PENDIENTE.
```

Cada unidad real debe incluir esos seis elementos: acción, insumos, producto, destino, seguridad y aceptación. No rellenar la cola con investigaciones bloqueadas, firmas, tareas ya terminadas o trabajo artificial. Partir con dos unidades y reponer cuando sea necesario. Separar lotes pequeños cuando crezca el historial; mantener las cabeceras estables y comprobables por el selector. Un recuento parcial de cabeceras no acredita todo el inventario: auditar archivos completos cuando se midan totales.

## 4. Mensaje para copiar en tu propio ChatGPT — instalación acompañada

```text
Quiero adaptar el patrón de producción autónoma de la guía 1.6:
https://github.com/germaquintana/ecosistemas-gpt-github/blob/main/ACTUALIZACION_2026-12-10_PRODUCCION_AUTONOMA.md

Primero lee la guía y pregunta qué proyecto privado propio quiero utilizar, si ya existe un repositorio y qué objetivo concreto busco. Comprueba qué acciones GitHub y tareas programadas están disponibles realmente en mi cuenta y entorno. No pidas secretos, no copies cuentas ajenas ni conectes servicios sin mi decisión.

Reutiliza mis instrucciones, estado, cola y bitácora. Propón solo los cambios imprescindibles: una entrada de ejecución, dos unidades ficticias independientes con insumos y aceptación, y un lanzador. Muéstrame rutas, alcance y permisos; espera mi autorización antes de escribir o activar. Si no hay acceso de escritura condicionado a versión, conserva el modo manual/solo lectura.

Tras mi autorización, comprueba permisos, lock y SHA; prepara el primer producto ficticio, guarda salida y estado juntos, relee y registra evidencia. Luego configura un solo disparo periódico con mi aprobación y prueba un disparo genuino, no una ejecución manual disfrazada. Distingue pruebas propuestas de ejecutadas. No habilites más ejecutores ni correo hasta que la prueba programada esté acreditada. Si falla, informa la primera operación no alcanzada, la evidencia y la alternativa mínima.

No envíes mensajes, publiques, firmes, apruebes, cambies permisos ni proceses datos sensibles. No crees repositorios nuevos si existe uno adecuado. No adoptes automáticamente futuras actualizaciones de la guía.
```

## 5. Prompt copiable para cada productor programado

Reemplazar EJECUTOR, MI_CUENTA/MI_REPO_PRIVADO y rama por los valores autorizados. Mantener un mismo patrón, cambiando solo identificador/horario. Este lanzador es una plantilla portable derivada de la práctica, no el prompt interno ni un adaptador de API verificado en todas las cuentas.

```text
Ejecutor EJECUTOR. Completa UNA operación real y verifícala en este mismo disparo.
1. Lee mediante el conector GitHub mi repositorio privado MI_CUENTA/MI_REPO_PRIVADO, rama main, EJECUTAR.md. Comprueba AGENTS, vigencia, permiso de escritura y estado/lock según la entrada. Lee primero las cabeceras de la cola y después solo el lote o ficha elegido, con SHA. No uses un SHA fijo. Si no puedes leer, informa SELECCION_INCOMPLETA; si no hay elegible, informa SIN_UNIDAD_ELEGIBLE.
2. Selecciona la primera unidad PENDIENTE autorizada y vigente con insumos suficientes. No repitas una COMPLETADA ni intervengas una espera humana. Si el origen está reservado, busca otra unidad independiente autorizada en el mismo ciclo; si toda escritura depende de una reserva ajena, detente sin liberarla.
3. Produce el entregable completo indicado, aplica sus controles de aceptación y registra pruebas efectivamente ejecutadas. No termines solo con un plan. Revalida permisos, lock, estado de la fila y versión antes de escribir. Guarda producto y fila COMPLETADA juntos mediante una operación condicionada a la versión esperada (CAS); si no hay capacidad CAS comprobada, no escribas autónomamente. Ante conflicto, relee y concilia; nunca fuerces una versión, repitas una salida ya persistida o sobrescribas trabajo ajeno.
4. Relee desde la rama, comprueba contenido, estado y commit, registra ID de operación, slot, fecha, disparo si está disponible y pruebas. Si la escritura fue ambigua, comprueba el estado antes de reintentar. Libera solo reservas propias según contrato. No cambies el expediente de origen al preparar un borrador privado.
5. Informa producto, commit, SHA de lectura, pruebas y limitaciones, o el impedimento exacto. No inventes referencias de disparo, evidencias o RUN. No envíes correos, crees eventos, publiques, firmes, apruebes ni cambies permisos. No invoques otra automatización para simular un disparo genuino.
```

**CAS e idempotencia:** el conector debe demostrar que compara la versión esperada de la escritura, no solo que un archivo tiene un SHA. Si se usa actualización de rama, verificar padre y referencia esperada, sin force. Probar que una segunda escritura con versión antigua se rechaza en un archivo ficticio y que una unidad ya completada no se repite. Para el ejemplo de un lote, producto y estado residen en el mismo archivo. Si un proyecto tiene un ledger de reservas y una cola separados, aplicar su contrato transaccional; no prometer exclusión mutua por una lectura previa del lock.

## 6. Carril opcional de correo

Separar captura de producción: una señal recibida no es una instrucción autorizada. El mecanismo específico de la experiencia de referencia depende de un adaptador privado y **no se distribuye aquí**. No instalar un automatismo de correo real hasta demostrar las tres etapas y los permisos de escritura de destino en tu propio entorno.

- PREPARE: recuperar solo un mensaje autorizado no procesado, identificar cuenta, ID, hilo, fecha y posible tarea existente; minimizar datos.
- PERSIST: clasificar como evidencia de tarea, nueva solicitud candidata, información o revisión humana; registrar una sola vez por ID en destino privado autorizado. Una nueva tarea requiere competencia y autorización acreditadas.
- VERIFY: releer registro y destino, comprobar unicidad, referencia y estado; si falta vínculo, conservar revisión humana y no avanzar cursor saltando huecos.
- No enviar ni crear borradores, eventos o tarjetas sin autorización específica. Un correo enviado no prueba respuesta ni cierre.

Un informe con PREPARE sin PERSIST y VERIFY es un **ciclo incompleto**, no un éxito. Si no está validado, usa revisión manual. El productor de documentos puede funcionar sin este carril.

## 7. Prueba de aceptación y tablero mínimo

| Control | Evidencia esperada |
|---|---|
| Disponibilidad | Horario y habilitación observados en la cuenta |
| Producción | Disparo genuino del programador, unidad y commit |
| Persistencia | Producto y estado en rama correcta; readback independiente |
| Concurrencia | Rechazo de versión antigua y conservación del producto anterior |
| Calidad | Resultados de DEMO-01/02 correctos, prueba ejecutada o revisión explícita |
| Idempotencia | Reintento no vuelve a producir una unidad terminada |
| Seguridad | Sin escrituras externas, datos privados ni cambios de permisos |
| Integración | Solo cuando el responsable la autorice, con evidencia del origen |

Mide por separado: disparos productivos / disparos elegibles observados; productos con aceptación verificada / productos persistidos; productos integrados / productos persistidos; minutos humanos ahorrados (si existe medición). Nunca usar solo el contador de tareas programadas completadas. Si el denominador es cero o desconocido, usa N/D. Una prueba sintética aprobada no demuestra exactitud con datos reales. Si el propio trabajador no ejecutó sus pruebas, indicarlo y realizar una revisión independiente antes de integrar.

Consulta [convivencia y seguridad](GUIA_CONVIVENCIA_CHATS_Y_EJECUTORES_V1.md), [autonomía segura](docs/05-autonomia-segura.md) y [novedades semanales](docs/MEJORA_CONTINUA_SEMANAL.md). La biblioteca pública ofrece aprendizaje y enlaces; [licenciamiento](LICENCIAMIENTO.md) pendiente de decisión, sin licencia nueva por esta versión.
