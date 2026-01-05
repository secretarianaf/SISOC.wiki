# Ver Para Ser Libre

Módulo de gestión del programa "Ver Para Ser Libre".

## Descripción General

El módulo "Ver Para Ser Libre" es un sistema de gestión para el programa de asistencia visual y oftalmológica.

## Estructura del Módulo

**Ubicación**: `apps/ver_para_ser_libre/`

```
ver_para_ser_libre/
├── models.py           # Modelos de datos
├── views.py            # Vistas del módulo
├── urls.py             # Rutas
├── forms.py            # Formularios
├── services/           # Lógica de negocio
├── templates/          # Plantillas HTML
├── static/             # Archivos estáticos
└── tests/              # Pruebas automáticas
```

## Funcionalidades Principales

- Gestión de beneficiarios
- Registro de prestaciones oftalmológicas
- Control de cupos
- Generación de reportes
- Integración con proveedores

## Entidades Principales

### 1. Análisis funcional V1 

---

## 1. Alcance y propósito del documento

Este documento describe el flujo inicial del expediente VPSL dentro de SISOC, desde el ingreso del usuario de Subsecretaría al sistema hasta el cierre de la coordinación del itinerario con aprobación provincial. Se delimita el proceso en dos fases:

La **Fase 1** comprende la creación y tramitación de la **Carta de Adhesión**, mediante la cual la jurisdicción (provincia) acepta o rechaza la adhesión al programa. Esta fase culmina cuando el expediente queda formalmente aceptado o rechazado.

La **Fase 2** comienza únicamente si la adhesión fue aceptada y corresponde a la **coordinación del operativo**, centrada en la construcción, validación y ajuste iterativo de una propuesta de itinerario (móviles, semanas y jornadas operativas) entre el técnico de la Subsecretaría y la provincia. Esta fase finaliza cuando la coordinación queda aprobada, habilitando el paso a fases posteriores (preparación/ejecución).

---

## 2. Actores y responsabilidades

El proceso involucra tres actores principales, diferenciados por su rol y por el tipo de acciones que realizan dentro de SISOC.

El **usuario de Subsecretaría (Nación)** es el actor iniciador. En Fase 1 dispara el inicio del expediente de adhesión y selecciona la provincia destinataria. En Fase 2, asume el rol técnico de coordinación: construye la propuesta de itinerario, la envía a validación, responde observaciones y genera nuevas versiones hasta alcanzar la aprobación final.

El **usuario de Provincia** es el actor validador. En Fase 1 responde a la solicitud/carta de adhesión, aceptando o rechazando. En Fase 2 revisa el itinerario propuesto, valida si es correcto o solicita subsanaciones mediante observaciones. Es importante destacar que, por diseño, la provincia no “edita” directamente la propuesta técnica: aporta observaciones y pedidos de cambio sin sobrescribir el contenido original, preservando trazabilidad.

El **Sistema SISOC** cumple el rol de garante y registrador. Valida credenciales, habilita módulos, crea registros internos, versiona información, registra observaciones, y ejecuta cambios de estado del expediente. Estas acciones, aunque disparadas por usuarios, son “eventos técnicos internos” relevantes para auditoría, control y consistencia.

---

## 3. Artefactos y entidades del proceso

El objeto rector es el **Expediente VPSL**, entidad que encapsula el proceso administrativo y operativo. Sobre él se aplican estados y se anexan o vinculan elementos auxiliares.

Dentro del expediente aparece el artefacto documental **Carta de Adhesión VPSL**, que formaliza la solicitud/manifestación de adhesión de la jurisdicción. En términos de contenido, esta nota incluye membrete jurisdiccional, referencias normativas, manifestación explícita de adhesión, compromisos de coordinación y provisión de recursos, y cierre con autoridad firmante, firma y sello. 

En la Fase 2 se introduce la entidad **Coordinación**, que representa la propuesta de itinerario y su historial. La coordinación se expresa mediante **Versiones de Coordinación**, donde cada versión contiene la estructura de móviles, semanas y jornadas. La unidad mínima operativa es la **Jornada Operativa**, que se define por fecha y sede, pudiendo existir múltiples jornadas en una misma fecha (por ejemplo “mañana/tarde”), y que incorpora datos como departamento, localidad, sede, ubicación (Maps), cantidad de escuelas y referente local.

Finalmente, aparecen las **Observaciones**, que son registros generados por la provincia, vinculados a jornadas y/o a la coordinación, y que alimentan el bucle de subsanaciones sin borrar versiones previas.

---

## 4. Estados del expediente y su significado

El expediente utiliza un conjunto de estados que permiten gobernar el proceso de punta a punta. La narrativa del proceso se apoya en los siguientes:

El estado **BORRADOR** representa un expediente creado pero aún no formalmente remitido a la provincia. Es un estado transitorio que existe desde el momento en que Subsecretaría inicia la adhesión hasta que envía la solicitud/carta.

El estado **ENVIADO** indica que la carta de adhesión fue generada y remitida a provincia, quedando pendiente de respuesta. En este estado la provincia puede aceptar o rechazar.

El estado **ACEPTADO** es el resultado formal de la adhesión aprobada por la provincia. Su existencia habilita el pasaje a la coordinación (Fase 2).

El estado **RECHAZADO** es el resultado formal de adhesión denegada. En este camino el proceso no continúa hacia coordinación.

El estado **EN COORDINACIÓN** marca el inicio de Fase 2, habilitando la carga/edición de propuesta de itinerario.

El estado **EN VALIDACIÓN** indica que la coordinación fue enviada a provincia para revisión. En este estado la provincia evalúa y define si aprueba o observa.

El estado **OBSERVADO** implica que provincia no está conforme y registró observaciones. En este estado el técnico debe ajustar, generar nueva versión y reenviar.

El estado **APROBADO** (de coordinación) indica cierre exitoso de Fase 2. A partir de aquí se habilitan fases posteriores.

---

## 5. Fase 1 – Adhesión al programa (narrativa completa)

La Fase 1 inicia con el ingreso del usuario de Subsecretaría a SISOC. El sistema presenta la pantalla de login y el usuario completa sus credenciales. En este punto ocurre una validación determinante: si las credenciales no son válidas, SISOC no permite continuar y mantiene al usuario en el circuito de autenticación. Si las credenciales son válidas, SISOC habilita el dashboard correspondiente, desde el cual el usuario accede al módulo “Ver Para Ser Libres”.

Una vez dentro del módulo, el usuario de Subsecretaría ejecuta la acción “Iniciar Adhesión”. SISOC solicita como dato mínimo la **provincia destinataria**. Esta selección es el elemento que determina a qué jurisdicción se remite la solicitud. En términos técnicos, en este momento SISOC ejecuta un evento interno: **crea el Expediente VPSL** y lo deja inicialmente en estado **BORRADOR**. Este detalle es importante porque ya hay un objeto persistente sobre el cual se va a registrar todo lo demás, aun cuando la provincia todavía no fue notificada.

Tras confirmar la provincia, SISOC genera el artefacto “Carta de Adhesión”, y el expediente cambia de estado desde **BORRADOR** hacia **ENVIADO**. Este cambio representa que la solicitud quedó formalmente emitida, y que el expediente está ahora pendiente de una decisión de la provincia. La carta generada debe responder al formato institucional esperado, incluyendo referencias normativas, compromiso de coordinación territorial y cierre con firma y sello, conforme al modelo de nota. 

A partir de este punto, la provincia puede ingresar a SISOC con su usuario, acceder al módulo VPSL y visualizar la solicitud. La Fase 1 converge en una decisión binaria explícita, tomada por la provincia: aceptar o rechazar la adhesión. Si la provincia rechaza, SISOC registra la decisión y ejecuta el cambio de estado **ENVIADO → RECHAZADO**, concluyendo el flujo en Fase 1. Si la provincia acepta, la aceptación se acompaña de la carga de información requerida (según el formulario que defina el negocio), y SISOC ejecuta el cambio de estado **ENVIADO → ACEPTADO**. Con este evento se marca la Fase 1 como completada y se habilita formalmente la Fase 2.

---

## 6. Fase 2 – Coordinación del operativo (narrativa completa)

La Fase 2 solo existe si el expediente se encuentra en estado **ACEPTADO**. Al ingresar al expediente, SISOC habilita la sección “Coordinación del Operativo” y registra el cambio de estado **ACEPTADO → EN COORDINACIÓN**. Desde ese momento, el expediente queda en una fase operativa de diseño y validación de itinerario.

El técnico de Subsecretaría ingresa al expediente y el sistema determina si existe una propuesta previa de coordinación. Si no existe, el técnico crea una nueva propuesta. Si existe, el técnico puede editar la propuesta vigente o generar una nueva versión según la lógica definida. En ambos escenarios, SISOC debe persistir un **Registro de Coordinación** con un identificador de **Versión N**, que permita reconstruir el historial de ida y vuelta sin sobrescribir lo anterior.

A continuación, el técnico carga la estructura de coordinación siguiendo la lógica del itinerario: define móviles operativos, agrupa por semanas y carga jornadas operativas. Cada jornada, como unidad mínima, debe almacenar fecha y sede, y puede incluir franja horaria para representar casos donde una misma fecha tiene dos jornadas (por ejemplo “mañana” y “tarde”), evitando ambigüedades. En cada jornada se registran además el departamento, localidad, sede, link de ubicación, cantidad de escuelas estimadas y referente local.

Durante esta carga, SISOC introduce un control de calidad esencial: valida que la jornada esté completa y sea consistente. Si la jornada no es válida, el sistema informa errores y no permite continuar a la etapa de validación provincial hasta que se corrijan los campos. Este punto es crítico porque evita que el expediente pase a revisión con información incompleta o inconsistente.

Cuando el técnico completa la propuesta, ejecuta la acción “Enviar a Provincia”. SISOC registra el evento técnico y cambia el estado **EN COORDINACIÓN → EN VALIDACIÓN**. Esto significa que la propuesta está formalmente sometida a revisión provincial, y el circuito de “ida y vuelta” queda activo.

La provincia ingresa al expediente y revisa la coordinación. Aquí se abre el segundo punto decisorio del proceso: la provincia puede estar conforme y aprobar, o puede requerir cambios. Si la provincia está conforme, SISOC registra la aprobación y ejecuta el cambio de estado **EN VALIDACIÓN → APROBADO**, concluyendo la Fase 2 y habilitando el avance a la fase siguiente.

Si la provincia no está conforme, no modifica la propuesta directamente. En su lugar, realiza una acción explícita de sistema: “Ingresar Observaciones”. En este momento, SISOC ejecuta un evento técnico interno: registra las observaciones asociándolas a jornadas específicas o al conjunto, y preserva el contenido técnico de la propuesta enviada. Luego, SISOC cambia el estado **EN VALIDACIÓN → OBSERVADO**, indicando que existe una devolución pendiente de resolución por parte de Subsecretaría.

El técnico visualiza las observaciones registradas, analiza los pedidos y ajusta la propuesta en consecuencia. Desde el punto de vista del sistema, el ajuste no es una edición destructiva de la versión anterior: se crea una **Nueva Versión de Coordinación**, de forma que el historial de propuestas y observaciones quede trazable. Una vez ajustada, el técnico reenvía a la provincia, retornando el expediente al estado de validación y repitiendo el ciclo. Este bucle puede repetirse tantas veces como sea necesario hasta lograr una aprobación final.

---

## 7. Camino ideal (happy path) de punta a punta

El camino ideal comienza con un login exitoso del usuario de Subsecretaría. Luego, Subsecretaría inicia adhesión, selecciona provincia y SISOC crea el expediente y genera la carta, cambiando el estado a ENVIADO. La provincia ingresa, acepta la adhesión, SISOC cambia el estado a ACEPTADO y habilita coordinación. El técnico carga itinerario completo, SISOC valida jornadas, el técnico envía a provincia, SISOC cambia a EN VALIDACIÓN, y la provincia aprueba sin observaciones. El expediente queda en APROBADO (coordinación), cerrando la Fase 2.

Este camino representa un proceso sin fricción, útil como referencia para diseño de UX y para definición de un “caso de éxito” en pruebas.

---

## 8. Caminos alternativos y excepciones

Existen tres grandes caminos alternativos relevantes.

El primero ocurre en autenticación: credenciales inválidas impiden avanzar y devuelven al usuario al login, lo cual es un flujo transversal que no altera el expediente, pero sí afecta la experiencia y debe estar contemplado en pruebas y soporte.

El segundo camino alternativo ocurre en Fase 1: la provincia rechaza la adhesión. El expediente cambia a RECHAZADO y el proceso se cierra en términos operativos. Este caso requiere que SISOC conserve el expediente y su trazabilidad, ya que es información útil para auditoría y reportería.

El tercer camino alternativo se da en Fase 2: la provincia no aprueba la coordinación y genera observaciones. Este camino no finaliza el proceso, sino que activa un bucle controlado. La provincia ingresa observaciones, SISOC las registra sin sobrescribir, el expediente pasa a OBSERVADO, el técnico ajusta y genera nueva versión, y se reenvía a EN VALIDACIÓN. Este ciclo se repite hasta que la provincia apruebe o se tome una decisión administrativa externa (no contemplada aún en estas fases).

Adicionalmente, se consideran excepciones de consistencia de datos: jornadas inválidas o incompletas impiden el envío a provincia, y SISOC debe informar errores y bloquear el cambio a EN VALIDACIÓN. Este control es un punto técnico fundamental para garantizar calidad y para evitar que el circuito de validación se convierta en un intercambio desordenado.

---

## 9. Observaciones de diseño que derivan del proceso

El diseño propuesto implica que la coordinación sea versionada. Esto no es un detalle “estético”, sino un requerimiento técnico para sostener el criterio funcional de “subsanaciones que no modifican lo hecho sino que agregan comentarios y disparan ajustes”. En sistemas con auditoría, la diferencia entre “editar el registro original” y “crear una nueva versión” es sustancial.

Asimismo, la existencia explícita de estados habilita permisos contextuales. Por ejemplo, en EN COORDINACIÓN el técnico debe poder editar; en EN VALIDACIÓN la edición debería estar bloqueada o controlada; en OBSERVADO el técnico vuelve a tener edición para responder; y la provincia sólo debería poder ingresar observaciones o aprobar, pero no reescribir la propuesta técnica.

---

![alt](https://www.figma.com/board/RALFJR5bVHHYJ7Q2Ijdfv2/SISOC-VPSL-%E2%80%93-Fase-1-y-2--detalle-t%C3%A9cnico-con-carga-de-observaciones-provinciales-?node-id=0-1&t=F7SgfFAPEE3zEJVe-1)

<iframe style="border: 1px solid rgba(0, 0, 0, 0.1);" width="800" height="450" src="https://embed.figma.com/board/RALFJR5bVHHYJ7Q2Ijdfv2/SISOC-VPSL-%E2%80%93-Fase-1-y-2--detalle-t%C3%A9cnico-con-carga-de-observaciones-provinciales-?node-id=0-1&embed-host=share" allowfullscreen></iframe>
