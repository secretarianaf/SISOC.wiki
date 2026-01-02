# Admisiones

Documentación completa del módulo de gestión de admisiones de organizaciones.

## Tabla de Contenidos

1. [Descripción General](#descripción-general)
2. [Estructura del Módulo](#estructura-del-módulo)
3. [Entidades Principales](#entidades-principales)
4. [Relaciones con Otros Módulos](#relaciones-con-otros-módulos)
5. [Flujos de Datos](#flujos-de-datos)
6. [Estados y Transiciones](#estados-y-transiciones)
7. [Casos de Uso](#casos-de-uso)
8. [Endpoints API](#endpoints-api)
9. [Modelos de Datos](#modelos-de-datos)
10. [Permisos y Roles](#permisos-y-roles)
11. [Configuración](#configuración)
12. [Servicios](#servicios)
13. [Performance](#performance)
14. [Seguridad](#seguridad)
15. [Troubleshooting](#troubleshooting)
16. [Ejemplos de Código](#ejemplos-de-código)
17. [Contacto](#contacto)

---

## Descripción General

El módulo de Admisiones gestiona el proceso completo de admisión de organizaciones (comedores, merenderos, puntos de entrega) al sistema. Incluye validación técnica, gestión de documentación, informes técnicos, procesos legales y seguimiento.

**Ubicación**: `apps/admisiones/`

**Estado**: Estable

**Versión**: 1.0.0

**Características principales**:
- Gestión de admisiones (incorporación y renovación)
- Validación técnica de organizaciones
- Gestión de documentación
- Generación de informes técnicos
- Procesos legales y jurídicos
- Seguimiento de expedientes
- Auditoría de cambios
- Generación de convenios y disposiciones

---

## Estructura del Módulo

```
admisiones/
├── forms/
│   └── admisiones_forms.py      # Formularios
├── migrations/                  # Migraciones de BD
├── models/
│   └── admisiones.py            # Modelos de datos
├── services/
│   ├── admisiones_service.py    # Lógica de admisiones
│   ├── docx_service.py          # Generación de documentos
│   ├── informes_service.py      # Generación de informes
│   └── legales_service.py       # Procesos legales
├── templates/
│   ├── admisiones/              # Plantillas
│   └── partials/                # Componentes
├── tests/                       # Tests unitarios
├── urls/
│   └── web_urls.py              # Rutas
├── views/
│   └── web_views.py             # Vistas
├── admin.py                     # Configuración de admin
├── apps.py                      # Configuración de app
├── signals.py                   # Señales Django
└── utils.py                     # Utilidades
```

---

## Entidades Principales

### 1. Admision ⭐⭐⭐
**Propósito**: Entidad central que representa una admisión de organización.

**Campos principales**:
- `comedor`: Comedor asociado (FK a Comedor)
- `estado`: Estado actual (FK a EstadoAdmision)
- `tipo`: Tipo (INCORPORACION, RENOVACION)
- `tipo_convenio`: Tipo de convenio (FK a TipoConvenio)
- `num_expediente`: Número de expediente
- `num_if`: Número de IF
- `estado_admision`: Estado de admisión (iniciada, convenio_seleccionado, etc.)
- `estado_legales`: Estado legal (Enviado a Legales, Validado, Rechazado, etc.)
- `intervencion_juridicos`: Intervención jurídica (validado, rechazado)
- `enviado_legales`: Indica si fue enviado a legales
- `enviado_acompaniamiento`: Indica si fue enviado a acompañamiento
- `activa`: Indica si está activa
- `creado`, `modificado`: Timestamps

**Estados de Admisión**:
- INICIADA
- CONVENIO_SELECCIONADO
- DOCUMENTACION_EN_PROCESO
- DOCUMENTACION_FINALIZADA
- DOCUMENTACION_APROBADA
- EXPEDIENTE_CARGADO
- INFORME_TECNICO_EN_PROCESO
- INFORME_TECNICO_EN_REVISION
- INFORME_TECNICO_EN_SUBSANACION
- INFORME_TECNICO_APROBADO
- IF_INFORME_TECNICO_CARGADO
- ENVIADO_A_LEGALES
- ENVIADO_A_ACOMPANIAMIENTO
- INACTIVADA
- DESCARTADO

**Relaciones**:
- Muchos a uno con Comedor
- Muchos a uno con EstadoAdmision
- Muchos a uno con TipoConvenio
- Uno a muchos con ArchivoAdmision
- Uno a muchos con InformeTecnico
- Uno a muchos con Anexo
- Uno a muchos con AdmisionHistorial
- Uno a muchos con HistorialEstadosAdmision
- Uno a muchos con FormularioProyectoDisposicion
- Uno a muchos con FormularioProyectoDeConvenio
- Uno a muchos con DocumentosExpediente
- Uno a muchos con InformeComplementario
- Uno a uno con InformeTecnicoPDF

### 2. InformeTecnico
**Propósito**: Informe técnico de la admisión.

**Campos principales**:
- `admision`: Admisión (FK)
- `tipo`: Tipo (BASE, JURIDICO)
- `estado_formulario`: Estado (BORRADOR, FINALIZADO)
- `estado`: Estado del informe (Iniciado, Para revisión, Validado, A subsanar)
- `expediente_nro`: Número de expediente
- `nombre_organizacion`: Nombre de la organización
- `domicilio_organizacion`: Domicilio
- `tipo_espacio`: Tipo (Comedor, Merendero, Punto de Entrega)
- `nombre_espacio`: Nombre del espacio
- `representante_nombre`: Nombre del representante
- `responsable_tarjeta_nombre`: Responsable de tarjeta
- `solicitudes_*`: Solicitudes por día y comida
- `aprobadas_*`: Prestaciones aprobadas
- `conclusiones`: Conclusiones del informe
- `creado`, `modificado`: Timestamps
- `creado_por`, `modificado_por`: Auditoría (FK a User)

**Relaciones**:
- Muchos a uno con Admision
- Uno a muchos con CampoASubsanar
- Uno a uno con ObservacionGeneralInforme

### 3. ArchivoAdmision
**Propósito**: Archivos de la admisión.

**Campos principales**:
- `admision`: Admisión (FK)
- `documentacion`: Documentación (FK a Documentacion)
- `nombre_personalizado`: Nombre personalizado
- `archivo`: Archivo
- `estado`: Estado (PENDIENTE, DOCUMENTO_ADJUNTO, A_VALIDAR_ABOGADO, RECTIFICAR, ACEPTADO)
- `rectificar`: Indica si debe rectificarse
- `observaciones`: Observaciones
- `num_if`: Número de IF
- `numero_gde`: Número de GDE
- `creado`, `modificado`: Timestamps
- `creado_por`, `modificado_por`: Auditoría (FK a User)

**Relaciones**:
- Muchos a uno con Admision
- Muchos a uno con Documentacion
- Muchos a uno con User

### 4. Documentacion
**Propósito**: Tipos de documentación requerida.

**Campos principales**:
- `nombre`: Nombre del documento
- `convenios`: Convenios asociados (M2M a TipoConvenio)
- `obligatorio`: Indica si es obligatorio
- `orden`: Orden de presentación

### 5. Anexo
**Propósito**: Anexo con información de prestaciones.

**Campos principales**:
- `admision`: Admisión (FK)
- `expediente`: Número de expediente
- `efector`: Nombre del efector
- `tipo_espacio`: Tipo (Comedor, Merendero, Comedor y Merendero)
- `domicilio`: Domicilio
- `responsable_*`: Datos del responsable
- `desayuno_*`, `almuerzo_*`, `merienda_*`, `cena_*`: Prestaciones por día

**Relaciones**:
- Muchos a uno con Admision

### 6. FormularioProyectoDisposicion
**Propósito**: Formulario de proyecto de disposición.

**Campos principales**:
- `admision`: Admisión (FK)
- `tipo`: Tipo (INCORPORACION, RENOVACION)
- `archivo`: Archivo PDF
- `archivo_docx`: Archivo DOCX
- `numero_if`: Número de IF
- `creado`: Fecha de creación
- `creado_por`: Usuario que creó (FK a User)

### 7. FormularioProyectoDeConvenio
**Propósito**: Formulario de proyecto de convenio.

**Campos principales**:
- `admision`: Admisión (FK)
- `archivo`: Archivo PDF
- `archivo_docx`: Archivo DOCX
- `numero_if`: Número de IF
- `creado`: Fecha de creación
- `creado_por`: Usuario que creó (FK a User)

### 8. InformeComplementario
**Propósito**: Informe complementario solicitado.

**Campos principales**:
- `admision`: Admisión (FK)
- `informe_tecnico`: Informe técnico (FK)
- `pdf`: Archivo PDF
- `estado`: Estado (BORRADOR, ENVIADO_VALIDACION, VALIDADO, RECTIFICAR)
- `observaciones_legales`: Observaciones de legales
- `creado`, `modificado`: Timestamps
- `creado_por`: Usuario que creó (FK a User)

**Relaciones**:
- Muchos a uno con Admision
- Muchos a uno con InformeTecnico
- Uno a muchos con InformeComplementarioCampos

### 9. AdmisionHistorial
**Propósito**: Historial de cambios en admisión.

**Campos principales**:
- `admision`: Admisión (FK)
- `campo`: Campo modificado
- `valor_anterior`: Valor anterior
- `valor_nuevo`: Valor nuevo
- `usuario`: Usuario que realizó cambio (FK a User)
- `fecha`: Fecha del cambio

### 10. HistorialEstadosAdmision
**Propósito**: Historial de cambios de estado.

**Campos principales**:
- `admision`: Admisión (FK)
- `estado_anterior`: Estado anterior
- `estado_nuevo`: Estado nuevo
- `usuario`: Usuario que realizó cambio (FK a User)
- `fecha`: Fecha del cambio

---

## Relaciones con Otros Módulos

### 1. Relación con Comedores ⭐⭐⭐
```
Admision ←→ Comedor
  ↓
  Admisión de comedor
  Validación de comedor
  Seguimiento
```

**Flujo**:
- Comedor se crea
- Se inicia admisión
- Se valida información
- Se genera convenio
- Comedor se activa

### 2. Relación con Ciudadanos ⭐⭐
```
Admision ←→ Ciudadano (a través de Comedor)
  ↓
  Beneficiarios del comedor
  Asistencia
```

### 3. Relación con Users ⭐⭐⭐
```
Admision ←→ User
  ↓
  Auditoría de cambios
  Responsables de procesos
  Creación y modificación
```

**Campos**:
- `creado_por` en InformeTecnico
- `modificado_por` en InformeTecnico
- `creado_por` en ArchivoAdmision
- `usuario` en AdmisionHistorial
- `usuario` en HistorialEstadosAdmision

### 4. Relación con Acompañamientos ⭐⭐
```
Admision ←→ Acompañamiento
  ↓
  Envío a acompañamiento
  Seguimiento post-admisión
```

### 5. Relación con Intervenciones ⭐
```
Admision ←→ Intervención
  ↓
  Registro de intervenciones
  Seguimiento de casos
```

---

## Flujos de Datos

### Flujo Principal de Admisión

```
1. Crear Admisión
   ↓
2. Seleccionar Tipo de Convenio
   ↓
3. Cargar Documentación
   ↓
4. Validar Documentación
   ↓
5. Crear Informe Técnico
   ↓
6. Revisar Informe Técnico
   ↓
7. Generar Proyecto de Convenio
   ↓
8. Generar Proyecto de Disposición
   ↓
9. Enviar a Legales
   ↓
10. Validación Jurídica
   ↓
11. Firmar Convenio y Disposición
   ↓
12. Enviar a Acompañamiento
   ↓
13. Finalizar Admisión
```

### Flujo de Validación Técnica

```
1. Admisión en estado DOCUMENTACION_FINALIZADA
   ↓
2. Técnico crea InformeTecnico
   ↓
3. Completa información de organización
   ↓
4. Registra solicitudes de prestaciones
   ↓
5. Marca como FINALIZADO
   ↓
6. Estado cambia a INFORME_TECNICO_EN_REVISION
   ↓
7. Revisor valida o solicita subsanación
   ↓
8. Si VALIDADO → INFORME_TECNICO_APROBADO
   ↓
9. Si A_SUBSANAR → INFORME_TECNICO_EN_SUBSANACION
```

### Flujo de Proceso Legal

```
1. Admisión en estado ENVIADO_A_LEGALES
   ↓
2. Legales revisan documentación
   ↓
3. Validan o rechazan
   ↓
4. Si VALIDADO:
   - Generan Convenio Firmado
   - Generan Disposición Firmada
   - Estado → CONVENIO_FIRMADO
   ↓
5. Si RECHAZADO:
   - Registran motivo
   - Estado → JURIDICOS_RECHAZADO
   - Notifican a coordinador
```

### Flujo de Informe Complementario

```
1. Legales solicitan informe complementario
   ↓
2. complementario_solicitado = True
   ↓
3. Técnico crea InformeComplementario
   ↓
4. Completa campos solicitados
   ↓
5. Marca como ENVIADO_VALIDACION
   ↓
6. Legales validan
   ↓
7. Si VALIDADO → Admisión continúa
   ↓
8. Si RECTIFICAR → Técnico rectifica
```

---

## Estados y Transiciones

### Estados de Admisión

```
INICIADA
  ↓
CONVENIO_SELECCIONADO
  ↓
DOCUMENTACION_EN_PROCESO
  ↓
DOCUMENTACION_FINALIZADA
  ↓
DOCUMENTACION_APROBADA
  ↓
EXPEDIENTE_CARGADO
  ↓
INFORME_TECNICO_EN_PROCESO
  ↓
INFORME_TECNICO_EN_REVISION
  ├→ INFORME_TECNICO_EN_SUBSANACION
  │   ↓
  │   INFORME_TECNICO_EN_REVISION
  │
  └→ INFORME_TECNICO_APROBADO
      ↓
      IF_INFORME_TECNICO_CARGADO
      ↓
      ENVIADO_A_LEGALES
      ├→ JURIDICOS_VALIDADO
      │   ↓
      │   ENVIADO_A_ACOMPANIAMIENTO
      │   ↓
      │   FINALIZADO
      │
      └→ JURIDICOS_RECHAZADO
          ↓
          DESCARTADO

INACTIVADA (en cualquier momento)
DESCARTADO (en cualquier momento)
```

---

## Casos de Uso

### Caso 1: Admisión Completa (Incorporación)

**Actores**: Coordinador, Técnico, Abogado

**Pasos**:
1. Coordinador crea admisión
2. Selecciona tipo de convenio
3. Carga documentación requerida
4. Técnico valida documentación
5. Técnico crea informe técnico
6. Revisor valida informe
7. Sistema genera proyecto de convenio
8. Sistema genera proyecto de disposición
9. Envía a legales
10. Abogado valida
11. Convenio y disposición se firman
12. Envía a acompañamiento
13. Admisión finalizada

**Resultado**: Comedor admitido y activo

### Caso 2: Subsanación de Informe Técnico

**Actores**: Técnico, Revisor

**Pasos**:
1. Revisor solicita subsanación
2. Registra campos a subsanar
3. Técnico rectifica informe
4. Marca como FINALIZADO nuevamente
5. Revisor valida cambios
6. Si OK → INFORME_TECNICO_APROBADO

**Resultado**: Informe técnico aprobado

### Caso 3: Rechazo Jurídico

**Actores**: Abogado, Coordinador

**Pasos**:
1. Abogado revisa documentación
2. Identifica problemas
3. Rechaza admisión
4. Registra motivo de rechazo
5. Estado → JURIDICOS_RECHAZADO
6. Notifica a coordinador
7. Coordinador puede rectificar o descartar

**Resultado**: Admisión rechazada o descartada

---

## Endpoints API

### Admisiones

```
GET    /api/admisiones/admisiones/                  # Listar admisiones
POST   /api/admisiones/admisiones/                  # Crear admisión
GET    /api/admisiones/admisiones/{id}/             # Obtener admisión
PUT    /api/admisiones/admisiones/{id}/             # Actualizar admisión
DELETE /api/admisiones/admisiones/{id}/             # Eliminar admisión
PATCH  /api/admisiones/admisiones/{id}/cambiar-estado/ # Cambiar estado
```

### Informes Técnicos

```
GET    /api/admisiones/informes-tecnicos/           # Listar informes
POST   /api/admisiones/informes-tecnicos/           # Crear informe
GET    /api/admisiones/informes-tecnicos/{id}/      # Obtener informe
PUT    /api/admisiones/informes-tecnicos/{id}/      # Actualizar informe
```

### Archivos

```
GET    /api/admisiones/archivos/                    # Listar archivos
POST   /api/admisiones/archivos/                    # Cargar archivo
GET    /api/admisiones/archivos/{id}/               # Obtener archivo
DELETE /api/admisiones/archivos/{id}/               # Eliminar archivo
```

---

## Modelos de Datos

### Tabla: Admision

```sql
CREATE TABLE admisiones_admision (
  id INT PRIMARY KEY AUTO_INCREMENT,
  comedor_id INT,
  estado_id INT,
  tipo VARCHAR(20),
  tipo_convenio_id INT,
  num_expediente VARCHAR(255),
  num_if VARCHAR(100),
  estado_admision VARCHAR(40),
  estado_legales VARCHAR(40),
  intervencion_juridicos VARCHAR(20),
  enviado_legales BOOLEAN DEFAULT FALSE,
  enviado_acompaniamiento BOOLEAN DEFAULT FALSE,
  activa BOOLEAN DEFAULT TRUE,
  creado DATE,
  modificado DATE,
  FOREIGN KEY (comedor_id) REFERENCES comedores_comedor(id),
  FOREIGN KEY (estado_id) REFERENCES admisiones_estadoadmision(id),
  FOREIGN KEY (tipo_convenio_id) REFERENCES admisiones_tipoconvenio(id),
  INDEX idx_comedor (comedor_id),
  INDEX idx_estado_admision (estado_admision)
);
```

### Tabla: InformeTecnico

```sql
CREATE TABLE admisiones_informetecnico (
  id INT PRIMARY KEY AUTO_INCREMENT,
  admision_id INT,
  tipo VARCHAR(20),
  estado_formulario VARCHAR(20),
  estado VARCHAR(20),
  expediente_nro VARCHAR(100),
  nombre_organizacion VARCHAR(255),
  tipo_espacio VARCHAR(50),
  nombre_espacio VARCHAR(255),
  representante_nombre VARCHAR(255),
  responsable_tarjeta_nombre VARCHAR(255),
  conclusiones TEXT,
  creado DATE,
  modificado DATE,
  creado_por_id INT,
  modificado_por_id INT,
  FOREIGN KEY (admision_id) REFERENCES admisiones_admision(id),
  FOREIGN KEY (creado_por_id) REFERENCES users_user(id),
  FOREIGN KEY (modificado_por_id) REFERENCES users_user(id),
  INDEX idx_admision (admision_id)
);
```

---

## Permisos y Roles

### Matriz de Permisos

| Acción | Admin | Coordinador | Técnico | Abogado |
|--------|-------|-------------|---------|---------|
| Crear Admisión | ✓ | ✓ | - | - |
| Editar Admisión | ✓ | ✓ | - | - |
| Ver Admisión | ✓ | ✓ | ✓ | ✓ |
| Cargar Documentación | ✓ | ✓ | - | - |
| Crear Informe Técnico | ✓ | ✓ | - | - |
| Revisar Informe | ✓ | ✓ | - | - |
| Validar Jurídicamente | ✓ | - | - | ✓ |
| Generar Convenio | ✓ | - | - | - |
| Cambiar Estado | ✓ | ✓ | - | - |
| Ver Historial | ✓ | ✓ | ✓ | ✓ |

---

## Configuración

### Variables de Entorno

```
ADMISIONES_ENABLED=True
ADMISIONES_MAX_UPLOAD_SIZE=10485760  # 10MB
ADMISIONES_BATCH_SIZE=50
ADMISIONES_CACHE_TIMEOUT=3600
DOCX_GENERATION_ENABLED=True
PDF_GENERATION_ENABLED=True
```

---

## Servicios

### AdmisionesService
- `crear_admision()`: Crear nueva admisión
- `cambiar_estado()`: Cambiar estado
- `validar_documentacion()`: Validar documentos
- `generar_informe_tecnico()`: Generar informe

### InformesService
- `crear_informe_tecnico()`: Crear informe
- `validar_informe()`: Validar informe
- `generar_pdf()`: Generar PDF
- `generar_docx()`: Generar DOCX

### LegalesService
- `validar_juridicamente()`: Validar jurídicamente
- `generar_convenio()`: Generar convenio
- `generar_disposicion()`: Generar disposición
- `firmar_documentos()`: Firmar documentos

---

## Performance

### Optimizaciones

**Índices**:
- `idx_comedor`: Búsquedas por comedor
- `idx_estado_admision`: Búsquedas por estado
- `idx_admision`: Búsquedas por admisión

**Caché**:
- Admisiones por estado: 1 hora
- Informes técnicos: 30 minutos
- Documentación: 15 minutos

**Paginación**:
- 50 admisiones por página
- 100 archivos por página

---

## Seguridad

### Medidas de Seguridad

- Validación de documentos
- Auditoría completa de cambios
- Logs de acceso
- Encriptación de archivos sensibles
- CSRF protection
- XSS prevention

---

## Troubleshooting

### Problemas Comunes

| Problema | Causa | Solución |
|----------|-------|----------|
| No se puede cambiar estado | Estado inválido | Verificar transiciones permitidas |
| Archivo no se carga | Tamaño excedido | Reducir tamaño del archivo |
| Informe no se genera | Datos incompletos | Completar todos los campos requeridos |
| Documento no se firma | Formato incorrecto | Verificar formato del documento |

---

## Ejemplos de Código

### Crear Admisión

```python
from apps.admisiones.models import Admision, EstadoAdmision, TipoConvenio
from apps.comedores.models import Comedor

comedor = Comedor.objects.get(id=1)
estado = EstadoAdmision.objects.get(nombre='Iniciada')
tipo_convenio = TipoConvenio.objects.get(id=1)

admision = Admision.objects.create(
    comedor=comedor,
    estado=estado,
    tipo='incorporacion',
    tipo_convenio=tipo_convenio,
    estado_admision='iniciada'
)
```

### Cambiar Estado

```python
from apps.admisiones.models import Admision, HistorialEstadosAdmision

admision = Admision.objects.get(id=1)
estado_anterior = admision.estado_admision

admision.estado_admision = 'documentacion_finalizada'
admision.save()

# Registrar en historial
HistorialEstadosAdmision.objects.create(
    admision=admision,
    estado_anterior=estado_anterior,
    estado_nuevo='documentacion_finalizada',
    usuario_id=request.user.id
)
```

### Crear Informe Técnico

```python
from apps.admisiones.models import InformeTecnico

informe = InformeTecnico.objects.create(
    admision_id=1,
    tipo='base',
    estado_formulario='borrador',
    estado='Iniciado',
    expediente_nro='EXP-2024-001',
    nombre_organizacion='Comedor Central',
    tipo_espacio='Comedor',
    nombre_espacio='Comedor Central',
    representante_nombre='Juan García',
    creado_por_id=request.user.id
)
```

---

## Testing

```bash
# Ejecutar tests de admisiones
pytest apps/admisiones/tests/

# Tests específicos
pytest apps/admisiones/tests/test_admision_model.py

# Con cobertura
pytest --cov=apps/admisiones apps/admisiones/tests/
```

---

## Contacto

Para dudas sobre el módulo de Admisiones:

| Rol | Responsable | Email |
|-----|-------------|-------|
| Tech Lead | Juani | juani@example.com |
| Coordinador | Coordinador Admisiones | coord@example.com |
| Soporte | Equipo DevOps | devops@example.com |

---

**Última actualización**: Hoy  
**Responsable**: Equipo de Desarrollo  
**Versión de Documentación**: 1.0
