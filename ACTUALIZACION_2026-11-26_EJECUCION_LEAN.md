# De un chat a una tarea programada: ejecución Lean con ChatGPT y GitHub

**Versión 1.3.0 · 26/11/2026 · Guía educativa, adopción voluntaria.** No requiere Work, Codex, servidores ni programación para el patrón conversacional. La disponibilidad de tareas, conectores, límites y acciones depende de la cuenta y entorno; no se garantiza ejecución horaria, acceso ni ausencia de consumo de cuota.

## El aprendizaje

Una automatización debe trabajar como una conversación normal: recuperar una instrucción clara, ejecutar una unidad pequeña autorizada, guardar el resultado y dejar la próxima acción. No convertir cada disparo en una auditoría general o en una reconstrucción de toda la memoria. La simplificación de instrucciones y una ejecución material solicitada se han comprobado en una experiencia de referencia; la fiabilidad autónoma periódica requiere todavía demostración independiente. No confundimos configuración o lectura con producción.

## Configuración mínima reutilizable

Conserva el repositorio de trabajo privado propio, sus reglas y las tareas existentes. Una única ruta de entrada, por ejemplo `EJECUTAR.md`, indica dónde está la cola, cómo seleccionar una unidad y cómo guardar el resultado. Una cola puede ser Markdown, JSON o Issues si ya existe un mecanismo consistente; no mantener dos listas operativas. Cada unidad incluye seis datos: **acción, insumos, producto, destino, seguridad y aceptación**. Usa enlaces o versiones de antecedentes ya comprobados; no copies el historial.

En la tarea programada de ChatGPT pega una instrucción como esta, reemplazando los campos de ejemplo por tu repositorio autorizado:

> Continúa el trabajo pendiente. Abre con GitHub el repositorio ORGANIZACION/REPOSITORIO, rama main, archivo EJECUTAR.md y la cola que indica. Toma una unidad elegible y ejecútala ahora hasta guardar y verificar el producto. Usa los conectores habituales; no te limites a resumir. Respeta los permisos, prioridades, reservas propias e idempotencia. Si el origen no es elegible, sigue con otro autorizado. Informa el producto y registro reales o el impedimento concreto.

Empieza con un ejecutor y una frecuencia que tu cuenta permita. Si necesitas varios, identifica cada uno, separa activaciones y aplica exclusión mutua real: actualización condicionada a versión (CAS), reserva identificada, lock propio o alternativa atómica aprobada, comprobación posterior. Nunca liberar bloqueos ajenos por antigüedad. Si no puedes garantizar escritura segura, conserva solo lectura. Consulta [convivencia de chats y ejecutores](GUIA_CONVIVENCIA_CHATS_Y_EJECUTORES_V1.md).

## Entrada central (ejemplo para adaptar)

1. **Tomar:** leer cola actual, seleccionar una unidad autorizada según prioridades y dependencias; omitir trabajos terminados, reservados o pendientes de una decisión humana.
2. **Verificar:** contrastar permisos, estado vigente, fuentes, reglas pertinentes y ausencia de duplicados; leer solo lo necesario, no todo el archivo histórico. Si falta una condición indispensable, no escribir.
3. **Trabajar:** reservar con control de versión, producir en el origen competente y revalidar antes de persistir. No enviar mensajes, publicar, firmar, aprobar ni cambiar permisos sin autorización.
4. **Cerrar:** guardar producto, bitácora (RUN), criterios de calidad y versión; releer producto y estado; liberar exclusivamente reservas propias. Dejar la próxima instrucción concreta, sin crear una tarea artificial ni reescribir la historia.

Ejemplo ficticio: elaborar una ficha de un indicador de un proyecto de formación con una tabla de datos ya autorizada, guardarla en `productos/ficha-indicador.md`, verificar campos y fuentes y registrar la siguiente ficha pendiente. Una ficha sin fuente suficiente no se considera terminada.

## Cómo comprobar el funcionamiento

| Evidencia | Qué demuestra | Qué no demuestra |
|---|---|---|
| Tarea habilitada y horario guardado | Configuración | Que haya ejecutado o producido |
| Lectura de GitHub con versión | Recuperación de memoria | Que haya terminado el trabajo |
| Activación manual solicitada con producto releído | Ejecución material bajo demanda | Fiabilidad horaria |
| Disparo periódico real con producto, RUN y readback | Producción autónoma en esa muestra | Garantía de éxito futuro |
| Dos orígenes independientes y ejecutores distintos, con resultados | Convivencia en la muestra | Ausencia universal de conflictos |

Si una tarea se interrumpe, identificar la operación concreta fallida. Si solo reporta lectura, no contar avance. Evitar reauditorías, rediseños y nuevas dependencias si no existe evidencia que las justifique.

## Adoptar sin reconstruir

Pide a tu ChatGPT que compare estas cuatro acciones con tus instrucciones actuales y simplifique únicamente el camino crítico. Conserva permisos, reglas del proyecto, historial y prioridades. Prueba una unidad de trabajo real pequeña y comprueba su persistencia. No copies configuraciones personales ni compartas secretos o expedientes. La guía puede consultarse mediante el [mecanismo semanal optativo de novedades](docs/MEJORA_CONTINUA_SEMANAL.md); una nueva versión no se aplica automáticamente a terceros.
