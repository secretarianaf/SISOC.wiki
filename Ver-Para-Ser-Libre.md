# Ver Para Ser Libre

Módulo de gestión del programa "Ver Para Ser Libre".

## Descripción General

El módulo "Ver Para Ser Libre" es un sistema de gestión para el programa de asistencia visual y oftalmológica, orientado a formalizar, trazar y optimizar el proceso administrativo y operativo entre Nación y las provincias. Su objetivo no es únicamente informatizar formularios, sino reflejar con precisión la dinámica real del programa en territorio, incorporando versionado, observaciones no destructivas, control de estados y trazabilidad logística.

---

## Estructura del Módulo

Antes de describir el flujo funcional, resulta relevante ubicar el módulo dentro de la arquitectura general del sistema SISOC. Esta sección define la organización técnica del módulo y anticipa que su diseño contempla una separación clara entre datos, vistas, lógica de negocio y pruebas automatizadas.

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

---

## Funcionalidades Principales

Las funcionalidades listadas a continuación no deben interpretarse como un backlog cerrado, sino como el núcleo mínimo que permite sostener el proceso administrativo y operativo del programa dentro de SISOC, garantizando control, trazabilidad y capacidad de evolución futura.

* Gestión de beneficiarios
* Registro de prestaciones oftalmológicas
* Control de cupos
* Generación de reportes
* Integración con proveedores
* Coordinación interjurisdiccional del operativo
* Versionado de propuestas
* Registro de observaciones
* Soporte de adjuntos (Drive u otros)
* Trazabilidad logística de lentes

---

## 1. Alcance y propósito del documento

Esta sección establece el marco conceptual del documento. No se trata de un manual de usuario ni de un detalle de implementación técnica, sino de una descripción funcional estructurada que busca alinear a negocio, tecnología y operación territorial bajo una misma lógica de proceso.

Este documento describe el flujo inicial del expediente VPSL dentro de SISOC, desde el ingreso del usuario de Subsecretaría al sistema hasta el cierre de la coordinación del itinerario con aprobación nacional. Se delimita el proceso en dos fases:

La **Fase 1** comprende la creación y tramitación de la **Carta de Adhesión**, mediante la cual la jurisdicción (provincia) acepta o rechaza la adhesión al programa. Esta fase culmina cuando el expediente queda formalmente aceptado o rechazado.

La **Fase 2** comienza únicamente si la adhesión fue aceptada y corresponde a la **coordinación del operativo**, centrada en la construcción, validación y ajuste iterativo de una propuesta de itinerario (móviles, semanas y jornadas operativas) entre la provincia y el equipo técnico de la Subsecretaría. Esta fase finaliza cuando la coordinación queda aprobada por Nación, habilitando el paso a fases posteriores (preparación, ejecución y logística).

---

## 2. Actores y responsabilidades

Antes de describir tareas puntuales, es fundamental dejar claro que este proceso no es simétrico entre las partes. Cada actor cumple un rol diferenciado y no intercambiable, lo cual impacta directamente en permisos, validaciones y sentido del circuito de observaciones.

El **usuario de Subsecretaría (Nación)** es el actor iniciador en Fase 1. Dispara el inicio del expediente de adhesión y selecciona la provincia destinataria. En Fase 2, asume el rol de **validador técnico**: evalúa la propuesta de itinerario presentada por la provincia, formula observaciones cuando corresponde y aprueba la coordinación una vez que resulta viable desde el punto de vista operativo y logístico.

El **usuario de Provincia** es el actor proponente. En Fase 1 responde a la solicitud/carta de adhesión, aceptando o rechazando. En Fase 2 es quien **origina la propuesta de itinerario**, cargando las jornadas operativas, sedes y fechas, y respondiendo a las observaciones técnicas formuladas por Nación. La provincia no edita propuestas nacionales, sino que ajusta su propia propuesta en función de devoluciones, preservando autoría y trazabilidad.

El **Sistema SISOC** cumple el rol de garante y registrador. Valida credenciales, habilita módulos, crea registros internos, versiona información, registra observaciones, soporta adjuntos externos (Drive u otros), y ejecuta cambios de estado del expediente. Estas acciones, aunque disparadas por usuarios, son eventos técnicos internos relevantes para auditoría, control y consistencia.

---

## 3. Artefactos y entidades del proceso

Esta sección define los “objetos de verdad” del sistema. La intención no es listar tablas, sino explicar qué piezas conceptuales existen, cómo se relacionan y por qué son necesarias para sostener trazabilidad y responsabilidad institucional.

El objeto rector es el **Expediente VPSL**, entidad que encapsula el proceso administrativo y operativo. Sobre él se aplican estados y se anexan o vinculan elementos auxiliares.

Dentro del expediente aparece el artefacto documental **Carta de Adhesión VPSL**, que formaliza la solicitud y aceptación de la jurisdicción. En términos de contenido, esta nota incluye membrete jurisdiccional, referencias normativas, manifestación explícita de adhesión, compromisos de coordinación territorial y provisión de recursos, y cierre con autoridad firmante, firma y sello.

En la Fase 2 se introduce la entidad **Coordinación**, que representa la propuesta de itinerario y su historial. La coordinación se expresa mediante **Versiones de Coordinación**, donde cada versión contiene la estructura de móviles, semanas y jornadas.

La unidad mínima operativa es la **Jornada Operativa**, que se define por fecha y sede, pudiendo existir múltiples jornadas en una misma fecha (por ejemplo “mañana” y “tarde”), e incorpora datos como:

* Departamento
* Localidad
* Sede
* Ubicación (Maps)
* Cantidad de escuelas estimadas
* Referente local

Adicionalmente, la propuesta puede expresarse como:

* Carga estructurada en formulario
* Archivo adjunto
* Link externo (por ejemplo, documento en Drive)

Finalmente, aparecen las **Observaciones**, que son registros generados por Nación, vinculados a jornadas específicas o al conjunto, y que alimentan el bucle de subsanaciones sin borrar versiones previas.

---

## 4. Estados del expediente y su significado

El uso de estados explícitos no responde a una necesidad estética de orden, sino a un requerimiento funcional y técnico para habilitar control de permisos, auditoría y gobierno del proceso. Cada estado delimita qué acciones están habilitadas y quién puede ejecutarlas.

El expediente utiliza un conjunto de estados que permiten gobernar el proceso de punta a punta:

* **BORRADOR**: Expediente creado por Nación, aún no remitido a la provincia.
* **ENVIADO**: Carta de adhesión generada y remitida a provincia.
* **ACEPTADO**: Adhesión aprobada por la provincia.
* **RECHAZADO**: Adhesión denegada.
* **EN COORDINACIÓN**: Provincia habilitada para cargar propuesta.
* **EN VALIDACIÓN**: Propuesta enviada a Nación para revisión.
* **OBSERVADO**: Nación solicita cambios.
* **APROBADO**: Coordinación cerrada exitosamente.

Cada transición deja explícito quién envía, quién observa y quién aprueba, alineando el flujo con la implementación real del programa.

---

## 5. Fase 1 – Adhesión al programa

Esta fase cumple una función institucional crítica: no es solo un trámite administrativo, sino el punto de entrada formal de una jurisdicción al programa. Por ello, el diseño prioriza claridad, trazabilidad y simplicidad operativa.

La Fase 1 inicia con el ingreso del usuario de Subsecretaría a SISOC. El sistema presenta la pantalla de login y valida credenciales. Si son inválidas, no permite continuar. Si son válidas, habilita el dashboard y el acceso al módulo “Ver Para Ser Libre”.

El usuario de Subsecretaría ejecuta la acción “Iniciar Adhesión”. SISOC solicita como dato mínimo la **provincia destinataria** y crea el **Expediente VPSL** en estado **BORRADOR**.

Tras confirmar la provincia, SISOC genera la **Carta de Adhesión VPSL** y cambia el estado **BORRADOR → ENVIADO**.

La provincia ingresa a SISOC, visualiza la solicitud y toma una decisión:

* Si rechaza: **ENVIADO → RECHAZADO** (fin del proceso).
* Si acepta: **ENVIADO → ACEPTADO** (habilita Fase 2).

---

## 6. Fase 2 – Coordinación del operativo

**(Provincia propone / Nación valida)**

Esta fase es el corazón operativo del sistema. Su diseño responde a una premisa clave: el itinerario no lo arma Nación desde cero, sino que surge de la contraparte provincial. El sistema debe reflejar esa realidad sin perder control técnico ni capacidad de validación.

La Fase 2 solo existe si el expediente se encuentra en estado **ACEPTADO**. Al ingresar al expediente, SISOC registra el cambio **ACEPTADO → EN COORDINACIÓN**.

La provincia ingresa y SISOC determina si existe una versión previa:

* Si no existe: crea **Versión 1**.
* Si existe: crea **Versión N** al ajustar.

La provincia carga la propuesta:

* Mediante formulario estructurado
* Y/o archivo adjunto
* Y/o link externo (Drive)

SISOC valida que las jornadas estén completas y consistentes. Si hay errores, bloquea el envío.

Cuando la provincia completa la propuesta, ejecuta “Enviar a Nación” y SISOC cambia el estado **EN COORDINACIÓN → EN VALIDACIÓN**.

Nación revisa la propuesta y decide:

* **Aprobar**:

  * **EN VALIDACIÓN → APROBADO** (fin de Fase 2).

* **Observar**:

  * Ingresa observaciones.
  * SISOC las registra sin sobrescribir.
  * **EN VALIDACIÓN → OBSERVADO**.

La provincia visualiza observaciones, ajusta la propuesta, SISOC crea una nueva versión y la provincia reenvía.
Este bucle se repite hasta lograr aprobación.

---

## 7. Camino ideal de punta a punta

Este apartado describe el escenario de referencia que el sistema debería permitir ejecutar sin fricciones. No implica que todos los casos reales se comporten así, pero sirve como base para diseño de UX, pruebas funcionales y definición de un “caso de éxito”.

1. Nación inicia adhesión.
2. SISOC crea expediente y genera carta.
3. Provincia acepta adhesión.
4. SISOC pasa a ACEPTADO.
5. Provincia carga propuesta de itinerario.
6. SISOC valida.
7. Provincia envía a Nación.
8. Nación aprueba sin observaciones.
9. SISOC pasa a APROBADO.

---

## 8. Caminos alternativos y excepciones

Este apartado identifica los principales desvíos del camino ideal y las situaciones excepcionales que el sistema debe poder manejar sin perder consistencia ni trazabilidad.

* Credenciales inválidas → vuelve a login.
* Provincia rechaza adhesión → RECHAZADO.
* Nación observa coordinación → bucle OBSERVADO.
* Jornadas incompletas → bloquea envío.

---

## 9. Trazabilidad de lentes (fase posterior conectada)

Aunque esta funcionalidad no forma parte estricta de las Fases 1 y 2, se incorpora conceptualmente desde ahora para asegurar continuidad del expediente y coherencia futura del diseño.

* Nación registra despacho desde CABA:

  * Fecha de despacho
  * Número de seguimiento de Correo Argentino

* Provincia registra:

  * Fecha de recepción
  * Fecha de entrega a destinatarios finales

(No requiere nominal ni acta en esta fase).

---

## 10. Observaciones de diseño que derivan del proceso

El diseño propuesto implica que la coordinación sea versionada. Esto no es un detalle “estético”, sino un requerimiento técnico para sostener el criterio funcional de subsanaciones que no modifican lo hecho sino que agregan comentarios y disparan ajustes. En sistemas con auditoría, la diferencia entre editar el registro original y crear una nueva versión es sustancial.

Asimismo, la existencia explícita de estados habilita permisos contextuales. Por ejemplo, en **EN COORDINACIÓN** la provincia debe poder editar; en **EN VALIDACIÓN** la edición debería estar bloqueada o controlada; en **OBSERVADO** la provincia vuelve a tener edición para responder; y Nación sólo debería poder ingresar observaciones o aprobar, pero no reescribir la propuesta técnica.

El soporte de archivos y links externos permite replicar la dinámica real del programa sin perder trazabilidad ni control.

Este diseño habilita además métricas de tiempo entre etapas, detección de cuellos de botella y mejora continua de procesos.

---

🔗 **Diagrama interactivo en Figma**
👉 [https://www.figma.com/board/RALFJR5bVHHYJ7Q2Ijdfv2/SISOC-VPSL-%E2%80%93-Fase-1-y-2--detalle-t%C3%A9cnico-con-carga-de-observaciones-provinciales-?node-id=0-1&t=F7SgfFAPEE3zEJVe-1](https://www.figma.com/board/RALFJR5bVHHYJ7Q2Ijdfv2/SISOC-VPSL-%E2%80%93-Fase-1-y-2--detalle-t%C3%A9cnico-con-carga-de-observaciones-provinciales-?node-id=0-1&t=F7SgfFAPEE3zEJVe-1)
