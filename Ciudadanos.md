# Ciudadanos

Documentación completa del módulo transversal de gestión de ciudadanos.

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

El módulo de Ciudadanos es el módulo **transversal más importante** del BACKOFFICE. Gestiona la información completa de todos los ciudadanos/beneficiarios del sistema, incluyendo datos personales, familiares, programas, transferencias e interacciones.

**Ubicación**: `apps/ciudadanos/`

**Estado**: Estable

**Versión**: 1.0.0

**Características principales**:
- Gestión integral de datos de ciudadanos
- Estructura familiar y relaciones
- Asignación a programas
- Historial de transferencias
- Registro de interacciones
- Auditoría de cambios
- Integración con RENAPER
- Búsqueda avanzada por documento

---

## Estructura del Módulo

```
ciudadanos/
├── migrations/                  # Migraciones de BD
├── templates/                   # Plantillas HTML
├── __init__.py
├── admin.py                     # Configuración de admin
├── apps.py                      # Configuración de app
├── forms.py                     # Formularios
├── models.py                    # Modelos de datos
├── urls.py                      # Rutas
├── views.py                     # Vistas
└── api_views.py                 # Vistas API
```

---

## Entidades Principales

### 1. Ciudadano ⭐⭐⭐
**Propósito**: Entidad central que representa a un ciudadano/beneficiario.

**Campos principales**:
- `apellido`, `nombre`: Identificación
- `fecha_nacimiento`: Fecha de nacimiento
- `tipo_documento`: Tipo (DNI, CUIT, PASAPORTE, LE)
- `documento`: Número de documento (UNIQUE con tipo)
- `sexo`: Sexo (FK a Sexo)
- `nacionalidad`: Nacionalidad (FK a Nacionalidad)
- `estado_civil`: Estado civil
- `cuil_cuit`: CUIL/CUIT
- `calle`, `altura`, `piso_departamento`, `barrio`: Dirección
- `provincia`, `municipio`, `localidad`: Ubicación (FK)
- `codigo_postal`: Código postal
- `latitud`, `longitud`: Coordenadas geográficas
- `telefono`, `telefono_alternativo`: Contacto
- `email`: Email
- `origen_dato`: Origen (ANSES, RENAPER, Manual, Migración)
- `observaciones`: Notas
- `foto`: Foto del ciudadano
- `creado_por`, `modificado_por`: Auditoría (FK a User)
- `creado`, `modificado`: Timestamps
- `activo`: Indica si está activo

**Propiedades calculadas**:
- `edad`: Calcula edad actual
- `nombre_completo`: Nombre y apellido
- `monto_total_mes`: Total de transferencias activas

**Relaciones**:
- Muchos a muchos con Ciudadano (a través de GrupoFamiliar)
- Uno a muchos con GrupoFamiliar
- Uno a muchos con Interaccion
- Uno a muchos con CiudadanoPrograma
- Uno a muchos con HistorialCiudadanoProgramas
- Uno a muchos con HistorialTransferencia
- Uno a muchos con ProgramaTransferencia
- Muchos a uno con Sexo, Nacionalidad, Provincia, Municipio, Localidad
- Muchos a uno con User (creado_por, modificado_por)

### 2. GrupoFamiliar
**Propósito**: Relación entre ciudadanos (estructura familiar).

**Campos principales**:
- `ciudadano_1`: Ciudadano origen (FK)
- `ciudadano_2`: Ciudadano destino (FK)
- `vinculo`: Tipo de relación (PADRE/MADRE, HIJO/A, PAREJA, HERMANO/A, TUTOR/A, OTRO)
- `estado_relacion`: Estado (BUENO, REGULAR, CONFLICTIVO)
- `conviven`: Indica si conviven
- `cuidador_principal`: Indica si es cuidador principal
- `observaciones`: Notas
- `creado`, `modificado`: Timestamps

**Relaciones**:
- Muchos a uno con Ciudadano (ciudadano_1)
- Muchos a uno con Ciudadano (ciudadano_2)

### 3. Interaccion
**Propósito**: Registro de interacciones con el ciudadano.

**Campos principales**:
- `ciudadano`: Ciudadano (FK)
- `tipo`: Tipo de interacción (Rendición de cuentas, Contacto por teléfono, Relevamiento)
- `fecha`: Fecha de interacción
- `responsable`: Usuario responsable (FK a User)
- `estado`: Estado (COMPLETO, EN_PLAN, PENDIENTE)
- `notas`: Notas de la interacción
- `creado`, `modificado`: Timestamps

**Relaciones**:
- Muchos a uno con Ciudadano
- Muchos a uno con User

### 4. CiudadanoPrograma
**Propósito**: Asignación de ciudadano a programa.

**Campos principales**:
- `ciudadano`: Ciudadano (FK)
- `programas`: Programa (FK)
- `fecha_creado`: Fecha de asignación
- `creado_por`: Usuario que asignó (FK a User)

**Relaciones**:
- Muchos a uno con Ciudadano
- Muchos a uno con Programa
- Muchos a uno con User

### 5. HistorialCiudadanoProgramas
**Propósito**: Auditoría de cambios en asignación de programas.

**Campos principales**:
- `ciudadano`: Ciudadano (FK)
- `programa`: Programa (FK)
- `usuario`: Usuario que realizó cambio (FK a User)
- `accion`: Acción (AGREGADO, ELIMINADO)
- `fecha`: Fecha del cambio

**Relaciones**:
- Muchos a uno con Ciudadano
- Muchos a uno con Programa
- Muchos a uno con User

### 6. HistorialTransferencia
**Propósito**: Historial mensual de transferencias.

**Campos principales**:
- `ciudadano`: Ciudadano (FK)
- `mes`: Mes (1-12)
- `anio`: Año
- `monto_auh`: Monto AUH
- `monto_prestacion_alimentar`: Monto prestación alimentar
- `monto_centro_familia`: Monto centro de familia
- `monto_comedor`: Monto comedor
- `creado`, `modificado`: Timestamps

**Propiedad calculada**:
- `total_mes`: Suma de todos los montos

**Relaciones**:
- Muchos a uno con Ciudadano

### 7. ProgramaTransferencia
**Propósito**: Programas de transferencia activos del ciudadano.

**Campos principales**:
- `ciudadano`: Ciudadano (FK)
- `tipo`: Tipo (AUH, PRESTACION_ALIMENTAR, CENTRO_FAMILIA, COMEDOR, ADUANA)
- `categoria`: Categoría (DIRECTA, INDIRECTA)
- `monto`: Monto de transferencia
- `cantidad_texto`: Descripción (Ej: "2 colchones")
- `activo`: Indica si está activo
- `creado`, `modificado`: Timestamps

**Relaciones**:
- Muchos a uno con Ciudadano

---

## Relaciones con Otros Módulos

### 1. Relación con Comedores ⭐⭐⭐
```
Ciudadano ←→ Comedor (a través de Nomina)
  ↓
  Asistencia a comedores
  Reportes de participación
  Historial de asistencia
```

**Flujo**:
- Ciudadano se asigna a comedor
- Se registra asistencia en Nomina
- Se generan reportes de participación

### 2. Relación con Admisiones ⭐⭐⭐
```
Ciudadano ←→ Admision
  ↓
  Proceso de admisión
  Validación de elegibilidad
  Asignación de servicios
```

**Flujo**:
- Ciudadano inicia proceso de admisión
- Se valida información
- Se asignan servicios
- Se registra en historial

### 3. Relación con Centro de Familia ⭐⭐⭐
```
Ciudadano ←→ Centro de Familia
  ↓
  Participación en actividades
  Beneficiarios y responsables
  Seguimiento
```

**Flujo**:
- Ciudadano se inscribe en centro
- Participa en actividades
- Se registra asistencia
- Se generan reportes

### 4. Relación con Celiaquía ⭐⭐
```
Ciudadano ←→ Celiaquía (a través de ExpedienteCiudadano)
  ↓
  Expedientes de celíacos
  Validación técnica
  Gestión de cupos
```

**Flujo**:
- Ciudadano celíaco se registra
- Se crea expediente
- Se valida documentación
- Se asigna cupo

### 5. Relación con Relevamientos ⭐⭐
```
Ciudadano ←→ Relevamiento
  ↓
  Participación en encuestas
  Recopilación de datos
  Análisis de resultados
```

### 6. Relación con Acompañamientos ⭐⭐
```
Ciudadano ←→ Acompañamiento
  ↓
  Seguimiento personalizado
  Hitos de progreso
  Intervenciones
```

### 7. Relación con Intervenciones ⭐⭐
```
Ciudadano ←→ Intervención
  ↓
  Registro de intervenciones
  Seguimiento de casos
  Auditoría
```

### 8. Relación con Duplas ⭐⭐
```
Ciudadano ←→ Dupla (a través de Acompañamiento)
  ↓
  Asignación de dupla técnica
  Seguimiento
  Reportes
```

### 9. Relación con Core (Provincia, Municipio, Localidad) ⭐⭐⭐
```
Ciudadano ←→ Provincia
Ciudadano ←→ Municipio
Ciudadano ←→ Localidad
  ↓
  Ubicación geográfica
  Filtrado territorial
  Reportes por zona
```

**Campos**:
- `ciudadano.provincia` (FK)
- `ciudadano.municipio` (FK)
- `ciudadano.localidad` (FK)

### 10. Relación con Users ⭐⭐
```
Ciudadano ←→ User
  ↓
  Auditoría de cambios
  Responsables de interacciones
  Creación y modificación
```

**Campos**:
- `creado_por`: Usuario que creó
- `modificado_por`: Usuario que modificó
- `responsable` en Interaccion
- `creado_por` en CiudadanoPrograma

### 11. Relación con Programas ⭐⭐⭐
```
Ciudadano ←→ Programa (a través de CiudadanoPrograma)
  ↓
  Asignación a programas
  Historial de programas
  Transferencias
```

**Flujo**:
- Ciudadano se asigna a programa
- Se registra en CiudadanoPrograma
- Se audita en HistorialCiudadanoProgramas
- Se registran transferencias

### 12. Relación con Sexo y Nacionalidad ⭐
```
Ciudadano ←→ Sexo
Ciudadano ←→ Nacionalidad
  ↓
  Datos demográficos
  Reportes estadísticos
```

---

## Flujos de Datos

### Flujo de Creación de Ciudadano

```
1. Usuario crea ciudadano
   ↓
2. Sistema valida documento (UNIQUE con tipo)
   ↓
3. Se asigna provincia/municipio/localidad
   ↓
4. Se registra creado_por y fecha
   ↓
5. Ciudadano disponible para asignación a programas
```

### Flujo de Asignación a Programa

```
1. Ciudadano creado
   ↓
2. Usuario asigna programa
   ↓
3. Se crea CiudadanoPrograma
   ↓
4. Se registra en HistorialCiudadanoProgramas (AGREGADO)
   ↓
5. Se notifica a coordinadores
   ↓
6. Se registran transferencias en ProgramaTransferencia
```

### Flujo de Estructura Familiar

```
1. Ciudadano 1 creado
   ↓
2. Ciudadano 2 creado
   ↓
3. Usuario crea relación GrupoFamiliar
   ↓
4. Se especifica vinculo (PADRE/MADRE, HIJO/A, etc.)
   ↓
5. Se indica si conviven
   ↓
6. Se registra estado de relación
```

### Flujo de Interacción

```
1. Usuario registra interacción
   ↓
2. Se especifica tipo (Rendición, Contacto, Relevamiento)
   ↓
3. Se asigna responsable
   ↓
4. Se establece estado (PENDIENTE, EN_PLAN, COMPLETO)
   ↓
5. Se registran notas
   ↓
6. Se audita cambio
```

### Flujo de Historial de Transferencias

```
1. Ciudadano asignado a programas
   ↓
2. Sistema calcula transferencias mensuales
   ↓
3. Se crea HistorialTransferencia
   ↓
4. Se registran montos por tipo
   ↓
5. Se calcula total_mes
   ↓
6. Se genera reporte
```

---

## Casos de Uso

### Caso 1: Crear Ciudadano y Asignar a Programa

**Actores**: Coordinador, Administrador

**Pasos**:
1. Coordinador accede a "Crear Ciudadano"
2. Completa datos personales
3. Selecciona provincia, municipio, localidad
4. Carga foto (opcional)
5. Sistema valida documento
6. Ciudadano se crea
7. Coordinador asigna programa
8. Se registra en CiudadanoPrograma
9. Se audita en HistorialCiudadanoProgramas
10. Se registran transferencias

**Resultado**: Ciudadano asignado a programa con transferencias activas

### Caso 2: Registrar Estructura Familiar

**Actores**: Coordinador

**Pasos**:
1. Seleccionar ciudadano principal
2. Buscar familiar
3. Crear relación GrupoFamiliar
4. Especificar vinculo (PADRE/MADRE, HIJO/A, etc.)
5. Indicar si conviven
6. Registrar estado de relación
7. Agregar observaciones

**Resultado**: Estructura familiar registrada

### Caso 3: Registrar Interacción

**Actores**: Coordinador, Técnico

**Pasos**:
1. Seleccionar ciudadano
2. Crear interacción
3. Especificar tipo (Rendición, Contacto, Relevamiento)
4. Asignar responsable
5. Establecer estado (PENDIENTE, EN_PLAN, COMPLETO)
6. Agregar notas
7. Sistema audita cambio

**Resultado**: Interacción registrada y auditada

### Caso 4: Consultar Historial de Transferencias

**Actores**: Coordinador, Administrador

**Pasos**:
1. Seleccionar ciudadano
2. Seleccionar mes y año
3. Sistema busca HistorialTransferencia
4. Muestra desglose por tipo
5. Calcula total_mes
6. Permite exportar

**Resultado**: Reporte de transferencias disponible

---

## Endpoints API

### Ciudadanos

```
GET    /api/ciudadanos/ciudadanos/                  # Listar ciudadanos
POST   /api/ciudadanos/ciudadanos/                  # Crear ciudadano
GET    /api/ciudadanos/ciudadanos/{id}/             # Obtener ciudadano
PUT    /api/ciudadanos/ciudadanos/{id}/             # Actualizar ciudadano
DELETE /api/ciudadanos/ciudadanos/{id}/             # Eliminar ciudadano
GET    /api/ciudadanos/ciudadanos/buscar/           # Buscar por documento
```

### Grupo Familiar

```
GET    /api/ciudadanos/grupo-familiar/              # Listar relaciones
POST   /api/ciudadanos/grupo-familiar/              # Crear relación
GET    /api/ciudadanos/grupo-familiar/{id}/         # Obtener relación
PUT    /api/ciudadanos/grupo-familiar/{id}/         # Actualizar relación
DELETE /api/ciudadanos/grupo-familiar/{id}/         # Eliminar relación
```

### Interacciones

```
GET    /api/ciudadanos/interacciones/               # Listar interacciones
POST   /api/ciudadanos/interacciones/               # Crear interacción
GET    /api/ciudadanos/interacciones/{id}/          # Obtener interacción
PUT    /api/ciudadanos/interacciones/{id}/          # Actualizar interacción
DELETE /api/ciudadanos/interacciones/{id}/          # Eliminar interacción
```

### Programas

```
GET    /api/ciudadanos/ciudadano-programa/          # Listar asignaciones
POST   /api/ciudadanos/ciudadano-programa/          # Asignar programa
DELETE /api/ciudadanos/ciudadano-programa/{id}/     # Desasignar programa
```

### Transferencias

```
GET    /api/ciudadanos/historial-transferencia/     # Listar historial
GET    /api/ciudadanos/programa-transferencia/      # Listar programas activos
```

---

## Modelos de Datos

### Tabla: Ciudadano

```sql
CREATE TABLE ciudadanos_ciudadano (
  id INT PRIMARY KEY AUTO_INCREMENT,
  apellido VARCHAR(255) NOT NULL,
  nombre VARCHAR(255) NOT NULL,
  fecha_nacimiento DATE NOT NULL,
  tipo_documento VARCHAR(20),
  documento BIGINT,
  sexo_id INT,
  nacionalidad_id INT,
  estado_civil VARCHAR(20),
  cuil_cuit VARCHAR(13),
  calle VARCHAR(255),
  altura VARCHAR(10),
  piso_departamento VARCHAR(50),
  barrio VARCHAR(100),
  provincia_id INT,
  municipio_id INT,
  localidad_id INT,
  codigo_postal VARCHAR(12),
  latitud DECIMAL(9,6),
  longitud DECIMAL(9,6),
  telefono VARCHAR(30),
  telefono_alternativo VARCHAR(30),
  email VARCHAR(255),
  origen_dato VARCHAR(20),
  observaciones TEXT,
  foto VARCHAR(255),
  creado_por_id INT,
  modificado_por_id INT,
  creado DATETIME,
  modificado DATETIME,
  activo BOOLEAN DEFAULT TRUE,
  FOREIGN KEY (sexo_id) REFERENCES core_sexo(id),
  FOREIGN KEY (nacionalidad_id) REFERENCES core_nacionalidad(id),
  FOREIGN KEY (provincia_id) REFERENCES core_provincia(id),
  FOREIGN KEY (municipio_id) REFERENCES core_municipio(id),
  FOREIGN KEY (localidad_id) REFERENCES core_localidad(id),
  FOREIGN KEY (creado_por_id) REFERENCES users_user(id),
  FOREIGN KEY (modificado_por_id) REFERENCES users_user(id),
  UNIQUE KEY unique_documento (tipo_documento, documento),
  INDEX idx_apellido_nombre (apellido, nombre),
  INDEX idx_documento (documento)
);
```

### Tabla: GrupoFamiliar

```sql
CREATE TABLE ciudadanos_grupofamiliar (
  id INT PRIMARY KEY AUTO_INCREMENT,
  ciudadano_1_id INT NOT NULL,
  ciudadano_2_id INT NOT NULL,
  vinculo VARCHAR(20),
  estado_relacion VARCHAR(20),
  conviven BOOLEAN DEFAULT FALSE,
  cuidador_principal BOOLEAN DEFAULT FALSE,
  observaciones TEXT,
  creado DATETIME,
  modificado DATETIME,
  FOREIGN KEY (ciudadano_1_id) REFERENCES ciudadanos_ciudadano(id),
  FOREIGN KEY (ciudadano_2_id) REFERENCES ciudadanos_ciudadano(id),
  UNIQUE KEY unique_relacion (ciudadano_1_id, ciudadano_2_id),
  INDEX idx_ciudadano_1 (ciudadano_1_id),
  INDEX idx_ciudadano_2 (ciudadano_2_id)
);
```

### Tabla: CiudadanoPrograma

```sql
CREATE TABLE ciudadanos_ciudadanoprograma (
  id INT PRIMARY KEY AUTO_INCREMENT,
  ciudadano_id INT NOT NULL,
  programas_id INT NOT NULL,
  fecha_creado DATETIME,
  creado_por_id INT,
  FOREIGN KEY (ciudadano_id) REFERENCES ciudadanos_ciudadano(id),
  FOREIGN KEY (programas_id) REFERENCES core_programa(id),
  FOREIGN KEY (creado_por_id) REFERENCES users_user(id),
  UNIQUE KEY unique_ciudadano_programa (ciudadano_id, programas_id)
);
```

---

## Permisos y Roles

### Matriz de Permisos

| Acción | Admin | Coordinador | Técnico |
|--------|-------|-------------|---------|
| Crear Ciudadano | ✓ | ✓ | - |
| Editar Ciudadano | ✓ | ✓ | - |
| Ver Ciudadano | ✓ | ✓ | ✓ |
| Asignar Programa | ✓ | ✓ | - |
| Crear Relación Familiar | ✓ | ✓ | - |
| Registrar Interacción | ✓ | ✓ | ✓ |
| Ver Transferencias | ✓ | ✓ | ✓ |
| Eliminar Ciudadano | ✓ | - | - |
| Ver Auditoría | ✓ | ✓ | - |

---

## Configuración

### Variables de Entorno

```
CIUDADANOS_ENABLED=True
CIUDADANOS_MAX_SEARCH_RESULTS=10
CIUDADANOS_CACHE_TIMEOUT=3600
CIUDADANOS_BATCH_SIZE=100
RENAPER_ENABLED=True
RENAPER_API_URL=https://api.renaper.gov.ar
RENAPER_API_KEY=<key>
```

---

## Servicios

### CiudadanoService
- `crear_ciudadano()`: Crear nuevo ciudadano
- `actualizar_ciudadano()`: Actualizar información
- `buscar_por_documento()`: Búsqueda por documento
- `obtener_edad()`: Calcular edad
- `obtener_monto_total_mes()`: Calcular transferencias

### GrupoFamiliarService
- `crear_relacion()`: Crear relación familiar
- `obtener_familia()`: Obtener estructura familiar
- `actualizar_relacion()`: Actualizar relación

### InteraccionService
- `registrar_interaccion()`: Registrar interacción
- `obtener_historial()`: Obtener historial
- `cambiar_estado()`: Cambiar estado

### ProgramaService
- `asignar_programa()`: Asignar programa
- `desasignar_programa()`: Desasignar programa
- `obtener_programas_activos()`: Listar programas activos

---

## Performance

### Optimizaciones

**Índices**:
- `unique_documento`: Búsqueda rápida por documento
- `idx_apellido_nombre`: Búsqueda por nombre
- `idx_ciudadano_1`, `idx_ciudadano_2`: Relaciones familiares

**Caché**:
- Ciudadanos por provincia: 1 hora
- Estructura familiar: 30 minutos
- Programas activos: 15 minutos

**Paginación**:
- 50 ciudadanos por página
- 100 interacciones por página

---

## Seguridad

### Medidas de Seguridad

- Validación de documento (UNIQUE)
- Encriptación de datos sensibles
- Auditoría de cambios (creado_por, modificado_por)
- Logs de acceso
- CSRF protection
- XSS prevention

---

## Troubleshooting

### Problemas Comunes

| Problema | Causa | Solución |
|----------|-------|----------|
| Documento duplicado | Ciudadano ya existe | Buscar ciudadano existente |
| No se asigna programa | Ciudadano inactivo | Activar ciudadano |
| Edad incorrecta | Fecha nacimiento mal | Verificar fecha |
| Búsqueda no funciona | Documento < 4 dígitos | Ingresar más dígitos |

---

## Ejemplos de Código

### Crear Ciudadano

```python
from apps.ciudadanos.models import Ciudadano

ciudadano = Ciudadano.objects.create(
    apellido='García',
    nombre='Juan',
    fecha_nacimiento='1990-05-15',
    tipo_documento='DNI',
    documento=12345678,
    provincia_id=1,
    municipio_id=1,
    localidad_id=1,
    creado_por_id=request.user.id
)
```

### Asignar Programa

```python
from apps.ciudadanos.models import CiudadanoPrograma, HistorialCiudadanoProgramas
from apps.core.models import Programa

ciudadano = Ciudadano.objects.get(id=1)
programa = Programa.objects.get(id=1)

# Crear asignación
asignacion = CiudadanoPrograma.objects.create(
    ciudadano=ciudadano,
    programas=programa,
    creado_por_id=request.user.id
)

# Auditar cambio
HistorialCiudadanoProgramas.objects.create(
    ciudadano=ciudadano,
    programa=programa,
    usuario_id=request.user.id,
    accion='agregado'
)
```

### Registrar Interacción

```python
from apps.ciudadanos.models import Interaccion

interaccion = Interaccion.objects.create(
    ciudadano_id=1,
    tipo='Rendición de cuentas',
    fecha='2024-01-15',
    responsable_id=request.user.id,
    estado='completo',
    notas='Rendición exitosa'
)
```

---

## Testing

```bash
# Ejecutar tests de ciudadanos
pytest apps/ciudadanos/tests/

# Tests específicos
pytest apps/ciudadanos/tests/test_ciudadano_model.py

# Con cobertura
pytest --cov=apps/ciudadanos apps/ciudadanos/tests/
```

---

## Contacto

Para dudas sobre el módulo de Ciudadanos:

| Rol | Responsable | Email |
|-----|-------------|-------|
| Tech Lead | Juani | juani@example.com |
| Coordinador | Coordinador General | coord@example.com |
| Soporte | Equipo DevOps | devops@example.com |

---

**Última actualización**: Hoy  
**Responsable**: Equipo de Desarrollo  
**Versión de Documentación**: 1.0
