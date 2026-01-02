# Comedores

Documentación completa del módulo de gestión integral de comedores comunitarios.

## Tabla de Contenidos

1. [Descripción General](#descripción-general)
2. [Estructura del Módulo](#estructura-del-módulo)
3. [Entidades Principales](#entidades-principales)
4. [Relaciones con Otros Módulos](#relaciones-con-otros-módulos)
5. [Flujos de Datos](#flujos-de-datos)
6. [Casos de Uso](#casos-de-uso)
7. [Endpoints API](#endpoints-api)
8. [Modelos de Datos](#modelos-de-datos)
9. [Permisos y Roles](#permisos-y-roles)
10. [Configuración](#configuración)
11. [Servicios](#servicios)
12. [Performance](#performance)
13. [Seguridad](#seguridad)
14. [Troubleshooting](#troubleshooting)
15. [Ejemplos de Código](#ejemplos-de-código)
16. [Contacto](#contacto)

---

## Descripción General

El módulo de Comedores es el sistema central de gestión de comedores comunitarios del BACKOFFICE. Gestiona la información completa de comedores, asistencia de beneficiarios, menús, recursos, observaciones y validaciones.

**Ubicación**: `apps/comedores/`

**Estado**: Estable

**Versión**: 1.0.0

**Características principales**:
- Gestión integral de comedores y sucursales
- Control de asistencia de beneficiarios
- Gestión de menús y planificación de comidas
- Reportes de asistencia y consumo
- Integración con proveedores de alimentos
- Control de inventario
- Validación de comedores
- Auditoría de cambios
- Sincronización territorial

---

## Estructura del Módulo

```
comedores/
├── fixtures/                    # Datos iniciales (parametría)
├── forms/                       # Formularios
├── management/                  # Comandos personalizados
├── migrations/                  # Migraciones de BD
├── serializers/                 # Serializadores API
├── services/                    # Lógica de negocio
├── templates/                   # Plantillas HTML
├── admin.py                     # Configuración de admin
├── apps.py                      # Configuración de app
├── models.py                    # Modelos de datos
├── signals.py                   # Señales Django
├── tasks.py                     # Tareas Celery
├── tests.py                     # Tests unitarios
├── urls.py                      # Rutas
├── utils.py                     # Utilidades
└── views.py                     # Vistas principales
```

---

## Entidades Principales

### 1. Comedor
**Propósito**: Representa un comedor comunitario con toda su información.

**Campos principales**:
- `nombre`: Nombre del comedor
- `organizacion`: Organización responsable (FK a Organizacion)
- `programa`: Programa al que pertenece (FK a Programas)
- `dupla`: Dupla técnica asignada (FK a Dupla)
- `referente`: Referente del comedor (FK a Referente)
- `provincia`, `municipio`, `localidad`: Ubicación geográfica
- `tipocomedor`: Tipo de comedor (FK a TipoDeComedor)
- `estado`: Estado del comedor (Sin Ingreso / Asignado a Dupla Técnica)
- `estado_validacion`: Estado de validación (Pendiente / Validado / No Validado)
- `estado_general`: Estado general (a través de EstadoHistorial)
- `fecha_creacion`: Fecha de creación
- `fecha_validado`: Fecha de validación

**Relaciones**:
- Muchos a uno con Organizacion
- Muchos a uno con Programas
- Muchos a uno con Dupla
- Muchos a uno con Referente
- Muchos a uno con Provincia, Municipio, Localidad
- Muchos a uno con TipoDeComedor
- Uno a muchos con Nomina
- Uno a muchos con Observacion
- Uno a muchos con AuditComedorPrograma
- Uno a muchos con EstadoHistorial
- Uno a muchos con HistorialValidacion
- Uno a muchos con ImagenComedor

### 2. Nomina
**Propósito**: Registro de asistencia de beneficiarios a un comedor.

**Campos principales**:
- `comedor`: Comedor (FK)
- `ciudadano`: Beneficiario (FK a Ciudadano)
- `fecha`: Fecha de asistencia
- `estado`: Estado del registro (PENDIENTE / ACTIVO / BAJA)
- `observaciones`: Notas sobre la asistencia

**Relaciones**:
- Muchos a uno con Comedor
- Muchos a uno con Ciudadano

### 3. Observacion
**Propósito**: Registra observaciones y comentarios sobre comedores.

**Campos principales**:
- `comedor`: Comedor (FK)
- `observador`: Nombre del observador
- `fecha_visita`: Fecha de la visita
- `observacion`: Contenido de la observación

**Relaciones**:
- Muchos a uno con Comedor

### 4. AuditComedorPrograma
**Propósito**: Auditoría de cambios en la relación comedor-programa.

**Campos principales**:
- `comedor`: Comedor (FK)
- `from_programa`: Programa anterior (FK a Programas)
- `to_programa`: Programa nuevo (FK a Programas)
- `changed_by`: Usuario que realizó el cambio (FK a User)
- `changed_at`: Fecha del cambio

**Relaciones**:
- Muchos a uno con Comedor
- Muchos a uno con Programas (from)
- Muchos a uno con Programas (to)
- Muchos a uno con User

### 5. EstadoHistorial
**Propósito**: Historial de cambios de estado del comedor.

**Campos principales**:
- `comedor`: Comedor (FK)
- `estado_general`: Estado general (FK a EstadoGeneral)
- `usuario`: Usuario que realizó el cambio (FK a User)
- `fecha_cambio`: Fecha del cambio

### 6. HistorialValidacion
**Propósito**: Historial de validaciones del comedor.

**Campos principales**:
- `comedor`: Comedor (FK)
- `usuario`: Usuario que validó (FK a User)
- `estado_validacion`: Estado de validación
- `opciones_no_validar`: Opciones seleccionadas (JSON)
- `comentario`: Comentario de validación
- `fecha_validacion`: Fecha de validación

### 7. TerritorialCache
**Propósito**: Caché de información territorial de GESTIONAR.

**Campos principales**:
- `gestionar_uid`: UID de GESTIONAR
- `nombre`: Nombre del territorial
- `provincia`: Provincia (FK)
- `activo`: Indica si está activo
- `fecha_ultimo_sync`: Última sincronización

### 8. TerritorialSyncLog
**Propósito**: Log de sincronización territorial.

**Campos principales**:
- `fecha`: Fecha de sincronización
- `exitoso`: Indica si fue exitosa
- `territoriales_sincronizados`: Cantidad sincronizada
- `error_mensaje`: Mensaje de error si aplica
- `comedor_id`: ID del comedor (si aplica)

---

## Relaciones con Otros Módulos

### 1. Relación con Ciudadanos ⭐⭐⭐
```
Comedor ←→ Ciudadano (a través de Nomina)
  ↓
  Asistencia de beneficiarios
  Reportes de participación
  Historial de asistencia
```

**Flujo**:
- Ciudadano se registra en el sistema
- Se asigna a un comedor
- Se registra su asistencia en Nomina
- Se generan reportes de participación

### 2. Relación con Organizaciones ⭐⭐⭐
```
Comedor ←→ Organizacion
  ↓
  Comedor pertenece a una organización
  Gestión de responsabilidades
  Auditoría de cambios
```

**Campos**:
- `comedor.organizacion` (FK a Organizacion)

**Flujo**:
- Comedor se asigna a una organización
- Organización es responsable del comedor
- Se registran cambios en auditoría

### 3. Relación con Duplas ⭐⭐⭐
```
Comedor ←→ Dupla
  ↓
  Asignación de dupla técnica
  Seguimiento y supervisión
  Cambios de estado
```

**Campos**:
- `comedor.dupla` (FK a Dupla)
- `comedor.estado` (Sin Ingreso / Asignado a Dupla Técnica)

**Flujo**:
- Comedor se asigna a una dupla técnica
- Dupla realiza seguimiento
- Se registran cambios de estado
- Auditoría de cambios en AuditComedorPrograma

### 4. Relación con Programas ⭐⭐⭐
```
Comedor ←→ Programa
  ↓
  Comedor participa en programas
  Auditoría de cambios de programa
  Historial de programas
```

**Campos**:
- `comedor.programa` (FK a Programas)

**Auditoría**:
- `AuditComedorPrograma`: Registra cambios de programa
- `from_programa`: Programa anterior
- `to_programa`: Programa nuevo
- `changed_by`: Usuario que realizó el cambio
- `changed_at`: Fecha del cambio

**Flujo**:
1. Comedor se asigna a un programa
2. Sistema registra cambio en AuditComedorPrograma
3. Se notifica a coordinadores
4. Se actualiza estado del comedor

### 5. Relación con Referentes ⭐⭐
```
Comedor ←→ Referente
  ↓
  Contacto principal del comedor
  Información de referente
  Comunicación
```

**Campos**:
- `comedor.referente` (FK a Referente)

**Información del Referente**:
- Nombre, apellido
- Email, celular
- Documento
- Función

### 6. Relación con Core (Provincia, Municipio, Localidad) ⭐⭐⭐
```
Comedor ←→ Provincia
Comedor ←→ Municipio
Comedor ←→ Localidad
  ↓
  Ubicación geográfica
  Filtrado territorial
  Sincronización territorial
```

**Campos**:
- `comedor.provincia` (FK a Provincia)
- `comedor.municipio` (FK a Municipio)
- `comedor.localidad` (FK a Localidad)

**Sincronización Territorial**:
- `TerritorialCache`: Caché de territoriales
- `TerritorialSyncLog`: Log de sincronización

### 7. Relación con Users (Coordinador) ⭐⭐
```
Comedor ←→ User (Coordinador)
  ↓
  Asignación de coordinador
  Responsabilidad del comedor
  Auditoría de cambios
```

**Campos**:
- Coordinador en EstadoHistorial
- Usuario en AuditComedorPrograma
- Usuario en HistorialValidacion

### 8. Relación con Relevamientos
```
Comedor ←→ Relevamiento
  ↓
  Datos de comedores para encuestas
  Análisis de satisfacción
  Recopilación de información
```

### 9. Relación con Admisiones
```
Comedor ←→ Admision
  ↓
  Asignación de beneficiarios
  Validación de elegibilidad
  Seguimiento de admisiones
```

### 10. Relación con Centro de Familia
```
Comedor ←→ Centro de Familia
  ↓
  Beneficiarios comunes
  Coordinación de servicios
  Derivaciones
```

### 11. Relación con Acompañamientos
```
Comedor ←→ Acompañamiento
  ↓
  Seguimiento de beneficiarios
  Hitos de progreso
  Intervenciones
```

---

## Flujos de Datos

### Flujo de Creación de Comedor

```
1. Coordinador crea comedor
   ↓
2. Sistema valida datos
   ↓
3. Se asigna a provincia/municipio/localidad
   ↓
4. Se asigna organización y programa
   ↓
5. Se registra en auditoría
   ↓
6. Se sincroniza con territorial
   ↓
7. Comedor disponible para asignación de beneficiarios
```

### Flujo de Asignación de Dupla

```
1. Comedor creado (estado: Sin Ingreso)
   ↓
2. Administrador asigna dupla técnica
   ↓
3. Sistema registra cambio en AuditComedorPrograma
   ↓
4. Estado cambia a "Asignado a Dupla Técnica"
   ↓
5. Se notifica a dupla
   ↓
6. Dupla comienza seguimiento
```

### Flujo de Cambio de Programa

```
1. Comedor asignado a programa A
   ↓
2. Administrador cambia a programa B
   ↓
3. Sistema registra en AuditComedorPrograma:
   - from_programa: A
   - to_programa: B
   - changed_by: usuario
   - changed_at: timestamp
   ↓
4. Se notifica a coordinadores
   ↓
5. Se actualiza estado del comedor
```

### Flujo de Registro de Asistencia

```
1. Coordinador accede a módulo
   ↓
2. Selecciona comedor y fecha
   ↓
3. Registra asistencia de beneficiarios
   ↓
4. Sistema valida datos
   ↓
5. Se registran en Nomina
   ↓
6. Se genera reporte automático
   ↓
7. Se sincroniza con territorial
```

### Flujo de Validación de Comedor

```
1. Comedor creado (estado: Pendiente)
   ↓
2. Administrador revisa información
   ↓
3. Valida o rechaza
   ↓
4. Se registra en HistorialValidacion
   ↓
5. Se actualiza estado (Validado/No Validado)
   ↓
6. Se notifica al coordinador
```

---

## Casos de Uso

### Caso 1: Crear y Configurar Comedor

**Actores**: Administrador, Coordinador Provincial

**Pasos**:
1. Administrador accede a "Crear Comedor"
2. Completa información básica
3. Selecciona provincia, municipio, localidad
4. Asigna organización
5. Asigna programa
6. Asigna referente
7. Define tipo de comedor
8. Sistema valida datos
9. Comedor se crea en estado Pendiente
10. Administrador revisa y valida
11. Comedor pasa a estado Validado

**Resultado**: Comedor disponible para asignación de beneficiarios

### Caso 2: Asignar Dupla Técnica

**Actores**: Administrador

**Pasos**:
1. Seleccionar comedor validado
2. Asignar dupla técnica
3. Sistema registra cambio
4. Estado cambia a "Asignado a Dupla Técnica"
5. Se notifica a dupla

**Resultado**: Dupla comienza seguimiento del comedor

### Caso 3: Registrar Asistencia Diaria

**Actores**: Coordinador de Comedor

**Pasos**:
1. Coordinador accede a "Registrar Asistencia"
2. Selecciona comedor y fecha
3. Marca beneficiarios presentes/ausentes
4. Agrega observaciones si es necesario
5. Sistema valida datos
6. Se registran en Nomina
7. Se genera reporte automático

**Resultado**: Asistencia registrada y reportes generados

---

## Endpoints API

### Comedores

```
GET    /api/comedores/comedores/                    # Listar comedores
POST   /api/comedores/comedores/                    # Crear comedor
GET    /api/comedores/comedores/{id}/               # Obtener comedor
PUT    /api/comedores/comedores/{id}/               # Actualizar comedor
DELETE /api/comedores/comedores/{id}/               # Eliminar comedor
PATCH  /api/comedores/comedores/{id}/validar/       # Validar comedor
```

### Nómina (Asistencia)

```
GET    /api/comedores/nomina/                       # Listar asistencias
POST   /api/comedores/nomina/                       # Registrar asistencia
GET    /api/comedores/nomina/{id}/                  # Obtener asistencia
PUT    /api/comedores/nomina/{id}/                  # Actualizar asistencia
GET    /api/comedores/nomina/reporte/               # Reporte de asistencia
```

### Observaciones

```
GET    /api/comedores/observaciones/                # Listar observaciones
POST   /api/comedores/observaciones/                # Crear observación
GET    /api/comedores/observaciones/{id}/           # Obtener observación
PUT    /api/comedores/observaciones/{id}/           # Actualizar observación
DELETE /api/comedores/observaciones/{id}/           # Eliminar observación
```

---

## Modelos de Datos

### Tabla: Comedor

```sql
CREATE TABLE comedores_comedor (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nombre VARCHAR(255) NOT NULL,
  organizacion_id INT,
  programa_id INT,
  dupla_id INT,
  referente_id INT,
  provincia_id INT NOT NULL,
  municipio_id INT,
  localidad_id INT,
  tipocomedor_id INT,
  estado VARCHAR(50),
  estado_validacion VARCHAR(20),
  fecha_creacion DATETIME,
  fecha_validado DATETIME,
  FOREIGN KEY (organizacion_id) REFERENCES organizaciones_organizacion(id),
  FOREIGN KEY (programa_id) REFERENCES comedores_programas(id),
  FOREIGN KEY (dupla_id) REFERENCES duplas_dupla(id),
  FOREIGN KEY (referente_id) REFERENCES comedores_referente(id),
  FOREIGN KEY (provincia_id) REFERENCES core_provincia(id),
  FOREIGN KEY (municipio_id) REFERENCES core_municipio(id),
  FOREIGN KEY (localidad_id) REFERENCES core_localidad(id),
  FOREIGN KEY (tipocomedor_id) REFERENCES comedores_tipodecomedor(id),
  INDEX idx_provincia (provincia_id),
  INDEX idx_estado (estado),
  INDEX idx_validacion (estado_validacion)
);
```

### Tabla: Nomina

```sql
CREATE TABLE comedores_nomina (
  id INT PRIMARY KEY AUTO_INCREMENT,
  comedor_id INT,
  ciudadano_id INT,
  fecha DATETIME,
  estado VARCHAR(20),
  observaciones TEXT,
  FOREIGN KEY (comedor_id) REFERENCES comedores_comedor(id),
  FOREIGN KEY (ciudadano_id) REFERENCES ciudadanos_ciudadano(id),
  INDEX idx_comedor (comedor_id),
  INDEX idx_ciudadano (ciudadano_id)
);
```

### Tabla: AuditComedorPrograma

```sql
CREATE TABLE comedores_auditcomedorprograma (
  id INT PRIMARY KEY AUTO_INCREMENT,
  comedor_id INT NOT NULL,
  from_programa_id INT,
  to_programa_id INT,
  changed_by_id INT,
  changed_at DATETIME,
  FOREIGN KEY (comedor_id) REFERENCES comedores_comedor(id),
  FOREIGN KEY (from_programa_id) REFERENCES comedores_programas(id),
  FOREIGN KEY (to_programa_id) REFERENCES comedores_programas(id),
  FOREIGN KEY (changed_by_id) REFERENCES users_user(id),
  INDEX idx_comedor_fecha (comedor_id, changed_at)
);
```

---

## Permisos y Roles

### Matriz de Permisos

| Acción | Admin | Coordinador Provincial | Coordinador Comedor | Técnico |
|--------|-------|----------------------|---------------------|---------|
| Crear Comedor | ✓ | ✓ | - | - |
| Editar Comedor | ✓ | ✓ | - | - |
| Validar Comedor | ✓ | - | - | - |
| Asignar Dupla | ✓ | ✓ | - | - |
| Cambiar Programa | ✓ | ✓ | - | - |
| Registrar Asistencia | ✓ | ✓ | ✓ | - |
| Ver Reportes | ✓ | ✓ | ✓ | ✓ |
| Agregar Observación | ✓ | ✓ | ✓ | ✓ |
| Eliminar Comedor | ✓ | - | - | - |
| Ver Auditoría | ✓ | ✓ | - | - |

---

## Configuración

### Variables de Entorno

```
COMEDORES_ENABLED=True
COMEDORES_MAX_BENEFICIARIOS=5000
COMEDORES_REPORT_FORMAT=pdf,excel
COMEDORES_CACHE_TIMEOUT=3600
COMEDORES_BATCH_SIZE=100
COMEDORES_SYNC_INTERVAL=300
```

---

## Servicios

### ComedorService
- `crear_comedor()`: Crear nuevo comedor
- `actualizar_comedor()`: Actualizar información
- `validar_comedor()`: Validar comedor
- `asignar_dupla()`: Asignar dupla técnica
- `cambiar_programa()`: Cambiar programa
- `obtener_comedores_provincia()`: Listar por provincia
- `generar_reporte_asistencia()`: Generar reportes

### NominaService
- `registrar_asistencia()`: Registrar asistencia
- `obtener_asistencia_comedor()`: Obtener asistencias
- `generar_estadisticas()`: Calcular estadísticas
- `exportar_nomina()`: Exportar a Excel

### ValidacionService
- `validar_datos_comedor()`: Validar información
- `verificar_duplicados()`: Verificar duplicados
- `validar_ubicacion()`: Validar ubicación geográfica

### TerritorialService
- `sincronizar_comedor()`: Sincronizar cambios
- `actualizar_cache()`: Actualizar caché
- `registrar_sincronizacion()`: Registrar en log

---

## Performance

### Optimizaciones

**Índices**:
- `idx_provincia`: Búsquedas por provincia
- `idx_estado`: Búsquedas por estado
- `idx_validacion`: Búsquedas por validación
- `idx_comedor_fecha`: Asistencia por comedor y fecha

**Caché**:
- Comedores por provincia: 1 hora
- Reportes de asistencia: 30 minutos
- Estadísticas: 15 minutos

**Paginación**:
- 50 comedores por página
- 100 registros de asistencia por página

---

## Seguridad

### Medidas de Seguridad

- Validación de entrada en todos los formularios
- CSRF protection en formularios
- XSS prevention: escape de HTML
- SQL injection prevention: ORM
- Rate limiting en APIs
- Auditoría completa de cambios
- Logs de acceso

---

## Troubleshooting

### Problemas Comunes

| Problema | Causa | Solución |
|----------|-------|----------|
| Comedor no aparece en lista | Filtros incorrectos | Limpiar filtros y recargar |
| Asistencia no se registra | Beneficiario no existe | Crear beneficiario primero |
| Reporte vacío | Sin datos en período | Verificar fechas y comedor |
| Error de validación | Datos incompletos | Completar todos los campos requeridos |
| Cambio de programa no se registra | Auditoría deshabilitada | Verificar signals |

---

## Ejemplos de Código

### Crear un Comedor

```python
from apps.comedores.models import Comedor
from apps.comedores.services import ComedorService

comedor = Comedor.objects.create(
    nombre='Comedor Central',
    provincia_id=1,
    municipio_id=1,
    localidad_id=1,
    organizacion_id=1,
    programa_id=1,
    tipocomedor_id=1,
    estado_validacion='Pendiente'
)

service = ComedorService()
service.validar_comedor(comedor)
```

### Asignar Dupla Técnica

```python
from apps.comedores.models import Comedor
from apps.duplas.models import Dupla

comedor = Comedor.objects.get(id=1)
dupla = Dupla.objects.get(id=1)

comedor.dupla = dupla
comedor.estado = 'Asignado a Dupla Técnica'
comedor.save()
```

### Registrar Asistencia

```python
from apps.comedores.models import Nomina
from datetime import datetime

nomina = Nomina.objects.create(
    comedor_id=1,
    ciudadano_id=123,
    fecha=datetime.now(),
    estado='activo',
    observaciones='Asistencia normal'
)
```

---

## Testing

```bash
# Ejecutar tests de comedores
pytest apps/comedores/tests/

# Tests específicos
pytest apps/comedores/tests/test_comedor_model.py

# Con cobertura
pytest --cov=apps/comedores apps/comedores/tests/
```

---

## Contacto

Para dudas sobre el módulo de Comedores:

| Rol | Responsable | Email |
|-----|-------------|-------|
| Tech Lead | Juani | juani@example.com |
| Coordinador | Coordinador Comedores | coord@example.com |
| Soporte | Equipo DevOps | devops@example.com |

---

**Última actualización**: Hoy  
**Responsable**: Equipo de Desarrollo  
**Versión de Documentación**: 2.0
