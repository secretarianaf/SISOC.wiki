# Centro de Familia

Documentación completa del módulo de gestión de centros de familia.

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

El módulo de Centro de Familia gestiona la información de centros comunitarios, actividades, participantes, beneficiarios y responsables. Incluye gestión de informes CABAL y datos de RENAPER.

**Ubicación**: `apps/centrodefamilia/`

**Estado**: Estable

**Versión**: 1.0.0

**Características principales**:
- Gestión de centros de familia
- Gestión de actividades y categorías
- Inscripción de participantes
- Gestión de beneficiarios y responsables
- Procesamiento de informes CABAL
- Integración con RENAPER
- Auditoría de cambios
- Historial de inscripciones

---

## Estructura del Módulo

```
centrodefamilia/
├── management/
│   └── commands/                # Comandos personalizados
├── migrations/                  # Migraciones de BD
├── services/                    # Lógica de negocio
├── templates/                   # Plantillas HTML
├── tests/                       # Tests unitarios
├── views/
│   ├── actividad.py             # Vistas de actividades
│   ├── beneficiarios.py         # Vistas de beneficiarios
│   ├── centro.py                # Vistas de centros
│   ├── informecabal.py          # Vistas de informes CABAL
│   ├── orientador.py            # Vistas de orientadores
│   └── participante.py          # Vistas de participantes
├── admin.py                     # Configuración de admin
├── apps.py                      # Configuración de app
├── api_urls.py                  # URLs API
├── api_views.py                 # Vistas API
├── forms.py                     # Formularios
├── models.py                    # Modelos de datos
├── serializers.py               # Serializadores API
├── tests.py                     # Tests unitarios
└── urls.py                      # Rutas
```

---

## Entidades Principales

### 1. Centro ⭐⭐⭐
**Propósito**: Representa un centro de familia.

**Campos principales**:
- `nombre`: Nombre del centro
- `referente`: Referente del centro (FK a User)
- `tipo`: Tipo (FARO, ADHERIDO)
- `faro_asociado`: Centro FARO asociado (FK a Centro)
- `codigo`: Código único
- `organizacion_asociada`: Organización (FK a Organizacion)
- `provincia`, `municipio`, `localidad`: Ubicación
- `domicilio_actividad`: Domicilio
- `telefono`, `celular`, `correo`: Contacto
- `nombre_referente`, `apellido_referente`: Datos del referente
- `activo`: Indica si está activo

**Relaciones**:
- Muchos a uno con User (referente)
- Muchos a uno con Centro (faro_asociado)
- Muchos a uno con Organizacion
- Uno a muchos con ActividadCentro
- Uno a muchos con InformeCabalRegistro

### 2. Actividad ⭐⭐
**Propósito**: Define una actividad disponible.

**Campos principales**:
- `nombre`: Nombre de la actividad
- `categoria`: Categoría (FK a Categoria)

**Relaciones**:
- Muchos a uno con Categoria
- Uno a muchos con ActividadCentro
- Muchos a muchos con Beneficiario

### 3. Categoria
**Propósito**: Categoría de actividades.

**Campos principales**:
- `nombre`: Nombre de la categoría

**Relaciones**:
- Uno a muchos con Actividad

### 4. ActividadCentro ⭐⭐
**Propósito**: Actividad específica en un centro.

**Campos principales**:
- `centro`: Centro (FK)
- `actividad`: Actividad (FK)
- `cantidad_personas`: Cantidad estimada
- `dias`: Días de la semana (M2M a Dia)
- `sexoact`: Sexo dirigido (M2M a Sexo)
- `horariosdesde`, `horarioshasta`: Horarios
- `precio`: Precio (opcional)
- `estado`: Estado (PLANIFICADA, EN_CURSO, FINALIZADA)

**Relaciones**:
- Muchos a uno con Centro
- Muchos a uno con Actividad
- Muchos a muchos con Dia
- Muchos a muchos con Sexo
- Uno a muchos con ParticipanteActividad

### 5. ParticipanteActividad ⭐⭐
**Propósito**: Participante inscrito en una actividad.

**Campos principales**:
- `actividad_centro`: Actividad del centro (FK)
- `ciudadano`: Ciudadano (FK)
- `estado`: Estado (INSCRITO, LISTA_ESPERA, DADO_BAJA)
- `fecha_registro`: Fecha de registro
- `fecha_modificacion`: Fecha de modificación

**Relaciones**:
- Muchos a uno con ActividadCentro
- Muchos a uno con Ciudadano
- Uno a muchos con ParticipanteActividadHistorial

### 6. ParticipanteActividadHistorial
**Propósito**: Historial de cambios de estado de participante.

**Campos principales**:
- `participante`: Participante (FK)
- `estado_anterior`: Estado anterior
- `estado_nuevo`: Estado nuevo
- `fecha_cambio`: Fecha del cambio
- `usuario`: Usuario que realizó cambio (FK a User)

**Relaciones**:
- Muchos a uno con ParticipanteActividad
- Muchos a uno con User

### 7. Beneficiario ⭐⭐⭐
**Propósito**: Beneficiario del centro de familia.

**Campos principales**:
- `cuil`, `dni`: Identificación (UNIQUE)
- `apellido`, `nombre`: Nombre
- `genero`: Género
- `fecha_nacimiento`: Fecha de nacimiento
- `domicilio`: Domicilio
- `provincia`, `municipio`, `localidad`: Ubicación
- `calle`, `altura`, `piso_vivienda`, `departamento_vivienda`: Dirección
- `prefijo_celular`, `numero_celular`: Celular
- `correo_electronico`: Email
- `estado_academico`: Indica si está en educación
- `nivel_educativo_actual`: Nivel actual
- `maximo_nivel_educativo`: Máximo nivel alcanzado
- `institucion_academica`: Institución
- `actividad_preferida`: Actividades preferidas (JSON)
- `actividades_extracurriculares`: Indica si participa
- `responsable`: Responsable (FK)
- `creado_por`: Usuario que creó (FK a User)

**Relaciones**:
- Muchos a uno con Responsable
- Muchos a muchos con Actividad
- Muchos a uno con User (creado_por)
- Uno a muchos con BeneficiarioResponsable

### 8. Responsable ⭐⭐
**Propósito**: Responsable de beneficiarios.

**Campos principales**:
- `vinculo_parental`: Vínculo (PADRE/MADRE, TUTOR/TUTORA)
- `cuil`, `dni`: Identificación (UNIQUE)
- `apellido`, `nombre`: Nombre
- `genero`: Género
- `fecha_nacimiento`: Fecha de nacimiento
- `provincia`, `municipio`, `localidad`: Ubicación
- `calle`, `altura`: Dirección
- `numero_celular`, `numero_telefono_fijo`: Contacto
- `correo_electronico`: Email
- `creado_por`: Usuario que creó (FK a User)

**Relaciones**:
- Uno a muchos con Beneficiario
- Uno a muchos con BeneficiarioResponsable
- Muchos a uno con User (creado_por)

### 9. BeneficiarioResponsable
**Propósito**: Vínculo entre beneficiario y responsable.

**Campos principales**:
- `beneficiario`: Beneficiario (FK)
- `responsable`: Responsable (FK)
- `vinculo_parental`: Vínculo

**Relaciones**:
- Muchos a uno con Beneficiario
- Muchos a uno con Responsable

### 10. CabalArchivo
**Propósito**: Archivo CABAL subido.

**Campos principales**:
- `archivo`: Archivo
- `nombre_original`: Nombre original
- `usuario`: Usuario que subió (FK a User)
- `fecha_subida`: Fecha de subida
- `total_filas`: Total de filas
- `total_validas`: Filas válidas
- `total_invalidas`: Filas inválidas

**Relaciones**:
- Muchos a uno con User
- Uno a muchos con InformeCabalRegistro

### 11. InformeCabalRegistro
**Propósito**: Registro de transacción CABAL.

**Campos principales**:
- `archivo`: Archivo CABAL (FK)
- `centro`: Centro (FK, nullable)
- `nro_tarjeta`, `nro_auto`: Datos de transacción
- `nro_comercio`: Número de comercio
- `importe`, `fecha_trx`: Monto y fecha
- `no_coincidente`: Indica si no coincide con centro

**Relaciones**:
- Muchos a uno con CabalArchivo
- Muchos a uno con Centro

### 12. BeneficiariosResponsablesRenaper
**Propósito**: Datos de RENAPER de beneficiarios y responsables.

**Campos principales**:
- `dni`: DNI
- `apellido`, `nombres`: Nombre
- `fechaNacimiento`: Fecha de nacimiento
- `cuil`: CUIL
- `calle`, `numero`, `piso`, `departamento`: Dirección
- `ciudad`, `municipio`, `provincia`: Ubicación
- `tipo`: Tipo (Beneficiario o Responsable)
- `codigoError`, `descripcionError`: Errores

**Relaciones**:
- Ninguna (tabla de referencia)

### 13. PadronBeneficiarios
**Propósito**: Padrón de beneficiarios (tabla externa).

**Campos principales**:
- `cuil`, `dni`: Identificación
- `genero`: Género
- `provincia_tabla`, `municipio_tabla`, `localidad_tabla`: Ubicación

**Relaciones**:
- Ninguna (tabla de referencia)

---

## Relaciones con Otros Módulos

### 1. Relación con Ciudadanos ⭐⭐⭐
```
Centro ←→ Ciudadano (a través de ParticipanteActividad)
  ↓
  Participación en actividades
  Beneficiarios
```

### 2. Relación con Organizaciones ⭐⭐
```
Centro ←→ Organizacion
  ↓
  Centro asociado a organización
```

### 3. Relación con Users ⭐⭐
```
Centro ←→ User (referente)
  ↓
  Responsable del centro
  Auditoría
```

### 4. Relación con Core (Provincia, Municipio, Localidad) ⭐⭐
```
Centro ←→ Provincia, Municipio, Localidad
  ↓
  Ubicación geográfica
```

---

## Flujos de Datos

### Flujo de Inscripción a Actividad

```
1. Ciudadano selecciona actividad
   ↓
2. Se crea ParticipanteActividad
   ↓
3. Estado inicial: INSCRITO o LISTA_ESPERA
   ↓
4. Se registra en historial
   ↓
5. Notificación al centro
```

### Flujo de Procesamiento CABAL

```
1. Subir archivo CABAL
   ↓
2. Crear CabalArchivo
   ↓
3. Procesar registros
   ↓
4. Buscar coincidencia con Centro (nro_comercio)
   ↓
5. Crear InformeCabalRegistro
   ↓
6. Marcar no_coincidente si no hay match
```

---

## Casos de Uso

### Caso 1: Inscribir Ciudadano en Actividad

**Actores**: Ciudadano, Coordinador

**Pasos**:
1. Ciudadano selecciona actividad
2. Sistema verifica disponibilidad
3. Se crea ParticipanteActividad
4. Se asigna estado (INSCRITO o LISTA_ESPERA)
5. Se registra en historial
6. Se notifica al centro

**Resultado**: Ciudadano inscrito en actividad

### Caso 2: Procesar Archivo CABAL

**Actores**: Administrador

**Pasos**:
1. Subir archivo CABAL
2. Sistema valida formato
3. Procesa cada registro
4. Busca coincidencia con Centro
5. Crea InformeCabalRegistro
6. Genera reporte

**Resultado**: Archivo procesado y registros creados

---

## Endpoints API

### Centros

```
GET    /api/centrodefamilia/centros/                # Listar centros
POST   /api/centrodefamilia/centros/                # Crear centro
GET    /api/centrodefamilia/centros/{id}/           # Obtener centro
PUT    /api/centrodefamilia/centros/{id}/           # Actualizar centro
```

### Actividades

```
GET    /api/centrodefamilia/actividades/            # Listar actividades
POST   /api/centrodefamilia/actividades/            # Crear actividad
GET    /api/centrodefamilia/actividades/{id}/       # Obtener actividad
```

### Participantes

```
GET    /api/centrodefamilia/participantes/          # Listar participantes
POST   /api/centrodefamilia/participantes/          # Inscribir participante
GET    /api/centrodefamilia/participantes/{id}/     # Obtener participante
```

### Beneficiarios

```
GET    /api/centrodefamilia/beneficiarios/          # Listar beneficiarios
POST   /api/centrodefamilia/beneficiarios/          # Crear beneficiario
GET    /api/centrodefamilia/beneficiarios/{id}/     # Obtener beneficiario
```

---

## Modelos de Datos

### Tabla: Centro

```sql
CREATE TABLE centrodefamilia_centro (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nombre VARCHAR(200) NOT NULL,
  referente_id INT,
  tipo VARCHAR(20),
  faro_asociado_id INT,
  codigo VARCHAR(20) UNIQUE,
  organizacion_asociada_id INT,
  provincia_id INT,
  municipio_id INT,
  localidad_id INT,
  domicilio_actividad VARCHAR(255),
  telefono VARCHAR(50),
  celular VARCHAR(50),
  correo VARCHAR(100),
  nombre_referente VARCHAR(100),
  apellido_referente VARCHAR(100),
  activo BOOLEAN DEFAULT TRUE,
  FOREIGN KEY (referente_id) REFERENCES users_user(id),
  FOREIGN KEY (faro_asociado_id) REFERENCES centrodefamilia_centro(id),
  FOREIGN KEY (organizacion_asociada_id) REFERENCES organizaciones_organizacion(id),
  FOREIGN KEY (provincia_id) REFERENCES core_provincia(id),
  FOREIGN KEY (municipio_id) REFERENCES core_municipio(id),
  FOREIGN KEY (localidad_id) REFERENCES core_localidad(id),
  INDEX idx_codigo (codigo),
  INDEX idx_tipo (tipo)
);
```

### Tabla: Beneficiario

```sql
CREATE TABLE centrodefamilia_beneficiario (
  id INT PRIMARY KEY AUTO_INCREMENT,
  cuil BIGINT UNIQUE,
  dni INT UNIQUE,
  apellido VARCHAR(100),
  nombre VARCHAR(100),
  genero VARCHAR(20),
  fecha_nacimiento DATE,
  domicilio VARCHAR(255),
  provincia_id INT,
  municipio_id INT,
  localidad_id INT,
  calle VARCHAR(150),
  altura INT,
  piso_vivienda VARCHAR(10),
  departamento_vivienda VARCHAR(10),
  barrio VARCHAR(100),
  numero_celular VARCHAR(12),
  correo_electronico VARCHAR(150),
  estado_academico BOOLEAN DEFAULT FALSE,
  nivel_educativo_actual VARCHAR(20),
  maximo_nivel_educativo VARCHAR(50),
  institucion_academica VARCHAR(150),
  actividad_preferida JSON,
  responsable_id INT NOT NULL,
  creado_por_id INT,
  fecha_creado DATETIME,
  fecha_modificado DATETIME,
  FOREIGN KEY (provincia_id) REFERENCES core_provincia(id),
  FOREIGN KEY (responsable_id) REFERENCES centrodefamilia_responsable(id),
  FOREIGN KEY (creado_por_id) REFERENCES users_user(id),
  INDEX idx_dni (dni),
  INDEX idx_cuil (cuil)
);
```

---

## Permisos y Roles

### Matriz de Permisos

| Acción | Admin | Referente | Coordinador | Técnico |
|--------|-------|-----------|-------------|---------|
| Crear Centro | ✓ | - | - | - |
| Editar Centro | ✓ | ✓ | - | - |
| Ver Centro | ✓ | ✓ | ✓ | ✓ |
| Crear Actividad | ✓ | ✓ | ✓ | - |
| Inscribir Participante | ✓ | ✓ | ✓ | - |
| Crear Beneficiario | ✓ | ✓ | ✓ | - |
| Procesar CABAL | ✓ | - | - | - |
| Ver Reportes | ✓ | ✓ | ✓ | ✓ |

---

## Configuración

### Variables de Entorno

```
CENTRODEFAMILIA_ENABLED=True
CENTRODEFAMILIA_MAX_UPLOAD_SIZE=10485760  # 10MB
CENTRODEFAMILIA_CACHE_TIMEOUT=3600
```

---

## Servicios

### CentroService
- `crear_centro()`: Crear centro
- `actualizar_centro()`: Actualizar información
- `obtener_centros_provincia()`: Listar por provincia

### ActividadService
- `crear_actividad()`: Crear actividad
- `obtener_actividades_centro()`: Listar actividades

### ParticipanteService
- `inscribir_participante()`: Inscribir en actividad
- `cambiar_estado()`: Cambiar estado de inscripción
- `obtener_participantes_actividad()`: Listar participantes

### BeneficiarioService
- `crear_beneficiario()`: Crear beneficiario
- `actualizar_beneficiario()`: Actualizar información
- `obtener_beneficiarios_responsable()`: Listar por responsable

### CabalService
- `procesar_archivo_cabal()`: Procesar archivo
- `validar_registros()`: Validar registros
- `generar_reporte()`: Generar reporte

---

## Performance

### Optimizaciones

**Índices**:
- `idx_codigo`: Búsqueda por código
- `idx_tipo`: Búsqueda por tipo
- `idx_dni`, `idx_cuil`: Búsqueda de beneficiarios

**Caché**:
- Centros: 1 hora
- Actividades: 30 minutos
- Beneficiarios: 15 minutos

**Paginación**:
- 50 centros por página
- 100 participantes por página

---

## Seguridad

### Medidas de Seguridad

- Validación de entrada
- Auditoría de cambios
- Logs de acceso
- Encriptación de datos sensibles
- CSRF protection

---

## Troubleshooting

### Problemas Comunes

| Problema | Causa | Solución |
|----------|-------|----------|
| No se puede inscribir | Actividad llena | Agregar a lista de espera |
| Archivo CABAL no procesa | Formato incorrecto | Validar formato del archivo |
| Beneficiario duplicado | DNI/CUIL duplicado | Verificar datos |

---

## Ejemplos de Código

### Crear Centro

```python
from apps.centrodefamilia.models import Centro

centro = Centro.objects.create(
    nombre='Centro Familia Central',
    codigo='CF001',
    tipo='faro',
    provincia_id=1,
    municipio_id=1,
    localidad_id=1,
    domicilio_actividad='Calle 123',
    telefono='1234567890',
    celular='1234567890',
    correo='centro@example.com',
    nombre_referente='Juan',
    apellido_referente='García'
)
```

### Inscribir Participante

```python
from apps.centrodefamilia.models import ParticipanteActividad

participante = ParticipanteActividad.objects.create(
    actividad_centro_id=1,
    ciudadano_id=123,
    estado='inscrito'
)
```

---

## Testing

```bash
# Ejecutar tests
pytest apps/centrodefamilia/tests/

# Con cobertura
pytest --cov=apps/centrodefamilia apps/centrodefamilia/tests/
```

---

## Contacto

Para dudas sobre el módulo de Centro de Familia:

| Rol | Responsable | Email |
|-----|-------------|-------|
| Tech Lead | Juani | juani@example.com |
| Coordinador | Coordinador Centro | coord@example.com |
| Soporte | Equipo DevOps | devops@example.com |

---

**Última actualización**: Hoy  
**Responsable**: Equipo de Desarrollo  
**Versión de Documentación**: 1.0
