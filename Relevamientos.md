# Relevamientos

Documentación completa del módulo de relevamientos de comedores comunitarios.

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

El módulo de Relevamientos gestiona la recopilación de información detallada sobre comedores comunitarios. Incluye datos sobre infraestructura, funcionamiento, recursos, prestaciones, colaboradores y clasificación de comedores.

**Ubicación**: `apps/relevamientos/`

**Estado**: Estable

**Versión**: 1.0.0

**Características principales**:
- Relevamientos de comedores
- Recopilación de datos de infraestructura
- Registro de prestaciones
- Gestión de colaboradores
- Gestión de recursos
- Clasificación de comedores
- Auditoría de cambios
- Generación de reportes

---

## Estructura del Módulo

```
relevamientos/
├── management/
│   └── commands/                # Comandos personalizados
├── migrations/                  # Migraciones de BD
├── templates/                   # Plantillas HTML
├── urls/
│   ├── api_urls.py              # URLs API
│   └── web_urls.py              # URLs web
├── views/
│   ├── api_views.py             # Vistas API
│   └── web_views.py             # Vistas web
├── __init__.py
├── admin.py                     # Configuración de admin
├── apps.py                      # Configuración de app
├── conftest.py                  # Configuración de tests
├── form.py                      # Formularios
├── helpers.py                   # Funciones auxiliares
├── models.py                    # Modelos de datos
├── serializer.py                # Serializadores API
├── service.py                   # Lógica de negocio
├── signals.py                   # Señales Django
├── tasks.py                     # Tareas Celery
├── tests.py                     # Tests unitarios
├── urls.py                      # Rutas
└── utils.py                     # Utilidades
```

---

## Entidades Principales

### 1. Relevamiento ⭐⭐⭐
**Propósito**: Entidad central que representa un relevamiento de comedor.

**Campos principales**:
- `comedor`: Comedor relevado (FK a Comedor)
- `estado`: Estado del relevamiento
- `fecha_visita`: Fecha de la visita
- `fecha_creacion`: Fecha de creación
- `territorial_nombre`: Nombre del territorial
- `territorial_uid`: UID del territorial
- `funcionamiento`: Funcionamiento (FK a FuncionamientoPrestacion)
- `espacio`: Espacio físico (FK a Espacio)
- `colaboradores`: Colaboradores (FK a Colaboradores)
- `recursos`: Fuentes de recursos (FK a FuenteRecursos)
- `compras`: Fuentes de compras (FK a FuenteCompras)
- `prestacion`: Prestaciones (FK a Prestacion)
- `anexo`: Anexo (FK a Anexo)
- `excepcion`: Excepción (FK a Excepcion)
- `punto_entregas`: Punto de entregas (FK a PuntoEntregas)
- `responsable_es_referente`: Indica si responsable es referente
- `responsable_relevamiento`: Referente responsable (FK a Referente)
- `observacion`: Observaciones
- `imagenes`: Imágenes (JSON)

**Relaciones**:
- Muchos a uno con Comedor
- Uno a uno con FuncionamientoPrestacion
- Uno a uno con Espacio
- Uno a uno con Colaboradores
- Uno a uno con FuenteRecursos
- Uno a uno con FuenteCompras
- Uno a uno con Prestacion
- Uno a uno con Anexo
- Uno a uno con Excepcion
- Uno a uno con PuntoEntregas
- Muchos a uno con Referente
- Uno a muchos con ClasificacionComedor

### 2. FuncionamientoPrestacion
**Propósito**: Información sobre funcionamiento del comedor.

**Campos principales**:
- `modalidad_prestacion`: Modalidad (FK a TipoModalidadPrestacion)
- `servicio_por_turnos`: Indica si funciona por turnos
- `cantidad_turnos`: Cantidad de turnos (1-3)

### 3. Espacio
**Propósito**: Información sobre espacio físico del comedor.

**Campos principales**:
- `tipo_espacio_fisico`: Tipo de espacio (FK a TipoEspacio)
- `espacio_fisico_otro`: Otro tipo de espacio
- `cocina`: Espacio de cocina (FK a EspacioCocina)
- `prestacion`: Espacio de prestación (FK a EspacioPrestacion)

### 4. EspacioCocina
**Propósito**: Información sobre cocina y almacenamiento.

**Campos principales**:
- `espacio_elaboracion_alimentos`: Boolean
- `almacenamiento_alimentos_secos`: Boolean
- `heladera`: Boolean
- `freezer`: Boolean
- `recipiente_residuos_organicos`: Boolean
- `abastecimiento_combustible`: M2M a TipoCombustible
- `abastecimiento_agua`: FK a TipoAgua
- `instalacion_electrica`: Boolean

### 5. EspacioPrestacion
**Propósito**: Información sobre espacio de prestación.

**Campos principales**:
- `espacio_equipado`: Boolean
- `tiene_ventilacion`: Boolean
- `tiene_salida_emergencia`: Boolean
- `tiene_equipacion_incendio`: Boolean
- `tiene_botiquin`: Boolean
- `tiene_buena_iluminacion`: Boolean
- `tiene_sanitarios`: Boolean
- `desague_hinodoro`: FK a TipoDesague
- `gestion_quejas`: FK a TipoGestionQuejas
- `frecuencia_limpieza`: FK a FrecuenciaLimpieza

### 6. Colaboradores
**Propósito**: Información sobre colaboradores del comedor.

**Campos principales**:
- `cantidad_colaboradores`: FK a CantidadColaboradores
- `colaboradores_capacitados_alimentos`: Boolean
- `colaboradores_capacitados_salud_seguridad`: Boolean
- `colaboradores_recibieron_capacitacion_emergencias`: Boolean
- `colaboradores_recibieron_capacitacion_violencia`: Boolean

### 7. FuenteRecursos
**Propósito**: Información sobre fuentes de recursos.

**Campos principales**:
- `recibe_donaciones_particulares`: Boolean
- `frecuencia_donaciones_particulares`: FK a FrecuenciaRecepcionRecursos
- `recursos_donaciones_particulares`: M2M a TipoRecurso
- `recibe_estado_nacional`: Boolean
- `recibe_estado_provincial`: Boolean
- `recibe_estado_municipal`: Boolean
- `recibe_otros`: Boolean

### 8. FuenteCompras
**Propósito**: Información sobre fuentes de compras.

**Campos principales**:
- `almacen_cercano`: Boolean
- `verduleria`: Boolean
- `granja`: Boolean
- `carniceria`: Boolean
- `pescaderia`: Boolean
- `supermercado`: Boolean
- `mercado_central`: Boolean
- `ferias_comunales`: Boolean
- `mayoristas`: Boolean
- `otro`: Boolean

### 9. Prestacion
**Propósito**: Información sobre prestaciones por día y comida.

**Campos principales**:
- `lunes_desayuno_actual`, `lunes_desayuno_espera`: Integer
- `lunes_almuerzo_actual`, `lunes_almuerzo_espera`: Integer
- `lunes_merienda_actual`, `lunes_merienda_espera`: Integer
- `lunes_cena_actual`, `lunes_cena_espera`: Integer
- (Repetido para martes a domingo)

### 10. Anexo
**Propósito**: Información adicional del relevamiento.

**Campos principales**:
- `tipo_insumo`: FK a TipoInsumos
- `frecuencia_insumo`: FK a TipoFrecuenciaInsumos
- `tecnologia`: FK a TipoTecnologia
- `acceso_comedor`: FK a TipoAccesoComedor
- `distancia_transporte`: FK a TipoDistanciaTransporte
- `actividades_jardin_maternal`: Boolean
- `actividades_jardin_infantes`: Boolean
- `apoyo_escolar`: Boolean
- `capacitaciones_talleres`: Boolean
- `promocion_salud`: Boolean
- `actividades_recreativas`: Boolean
- `actividades_culturales`: Boolean
- `emprendimientos_productivos`: Boolean
- `actividades_huerta`: Boolean

### 11. Excepcion
**Propósito**: Excepciones en el relevamiento.

**Campos principales**:
- `motivo`: FK a MotivoExcepcion
- `descripcion`: Descripción
- `latitud`, `longitud`: Coordenadas
- `adjuntos`: JSON
- `firma`: Firma

### 12. PuntoEntregas
**Propósito**: Información sobre punto de entregas.

**Campos principales**:
- `tipo_comedor`: FK a TipoDeComedor
- `frecuencia_entrega_bolsones`: FK a TipoFrecuenciaBolsones
- `tipo_modulo_bolsones`: FK a TipoModuloBolsones
- `existe_punto_entregas`: Boolean
- `funciona_punto_entregas`: Boolean
- `registran_entrega_bolsones`: Boolean

### 13. ClasificacionComedor
**Propósito**: Clasificación del comedor basada en puntuación.

**Campos principales**:
- `puntuacion_total`: Integer
- `categoria`: FK a CategoriaComedor
- `comedor`: FK a Comedor
- `relevamiento`: FK a Relevamiento
- `fecha`: DateTime

---

## Relaciones con Otros Módulos

### 1. Relación con Comedores ⭐⭐⭐
```
Relevamiento ←→ Comedor
  ↓
  Datos de comedor
  Clasificación
  Reportes
```

### 2. Relación con Ciudadanos ⭐
```
Relevamiento ←→ Ciudadano (a través de Comedor)
  ↓
  Beneficiarios del comedor
```

### 3. Relación con Referentes ⭐⭐
```
Relevamiento ←→ Referente
  ↓
  Responsable del relevamiento
  Contacto
```

---

## Flujos de Datos

### Flujo de Relevamiento

```
1. Crear Relevamiento
   ↓
2. Asignar Comedor
   ↓
3. Registrar Funcionamiento
   ↓
4. Registrar Espacio Físico
   ↓
5. Registrar Colaboradores
   ↓
6. Registrar Recursos
   ↓
7. Registrar Compras
   ↓
8. Registrar Prestaciones
   ↓
9. Registrar Anexo
   ↓
10. Registrar Excepciones (si aplica)
   ↓
11. Registrar Punto de Entregas (si aplica)
   ↓
12. Calcular Clasificación
   ↓
13. Generar Reporte
```

---

## Casos de Uso

### Caso 1: Relevamiento Completo

**Actores**: Territorial, Coordinador

**Pasos**:
1. Territorial crea relevamiento
2. Asigna comedor
3. Completa información de funcionamiento
4. Registra espacio físico
5. Registra colaboradores
6. Registra fuentes de recursos
7. Registra fuentes de compras
8. Registra prestaciones por día
9. Registra anexo con actividades
10. Sistema calcula clasificación
11. Genera reporte

**Resultado**: Relevamiento completado y clasificado

### Caso 2: Relevamiento con Excepción

**Actores**: Territorial

**Pasos**:
1. Territorial inicia relevamiento
2. Identifica excepción
3. Registra motivo de excepción
4. Adjunta documentación
5. Registra firma
6. Sistema marca como excepción

**Resultado**: Excepción registrada

---

## Endpoints API

### Relevamientos

```
GET    /api/relevamientos/relevamientos/             # Listar relevamientos
POST   /api/relevamientos/relevamientos/             # Crear relevamiento
GET    /api/relevamientos/relevamientos/{id}/        # Obtener relevamiento
PUT    /api/relevamientos/relevamientos/{id}/        # Actualizar relevamiento
DELETE /api/relevamientos/relevamientos/{id}/        # Eliminar relevamiento
```

### Clasificaciones

```
GET    /api/relevamientos/clasificaciones/           # Listar clasificaciones
POST   /api/relevamientos/clasificaciones/           # Crear clasificación
GET    /api/relevamientos/clasificaciones/{id}/      # Obtener clasificación
```

---

## Modelos de Datos

### Tabla: Relevamiento

```sql
CREATE TABLE relevamientos_relevamiento (
  id INT PRIMARY KEY AUTO_INCREMENT,
  comedor_id INT NOT NULL,
  estado VARCHAR(255),
  fecha_visita DATETIME,
  fecha_creacion DATETIME,
  territorial_nombre VARCHAR(255),
  territorial_uid VARCHAR(255),
  funcionamiento_id INT,
  espacio_id INT,
  colaboradores_id INT,
  recursos_id INT,
  compras_id INT,
  prestacion_id INT,
  anexo_id INT,
  excepcion_id INT,
  punto_entregas_id INT,
  responsable_es_referente BOOLEAN DEFAULT TRUE,
  responsable_relevamiento_id INT,
  observacion TEXT,
  imagenes JSON,
  FOREIGN KEY (comedor_id) REFERENCES comedores_comedor(id),
  FOREIGN KEY (funcionamiento_id) REFERENCES relevamientos_funcionamientoprestacion(id),
  FOREIGN KEY (espacio_id) REFERENCES relevamientos_espacio(id),
  FOREIGN KEY (colaboradores_id) REFERENCES relevamientos_colaboradores(id),
  FOREIGN KEY (recursos_id) REFERENCES relevamientos_fuenterecursos(id),
  FOREIGN KEY (compras_id) REFERENCES relevamientos_fuentecompras(id),
  FOREIGN KEY (prestacion_id) REFERENCES relevamientos_prestacion(id),
  FOREIGN KEY (anexo_id) REFERENCES relevamientos_anexo(id),
  FOREIGN KEY (excepcion_id) REFERENCES relevamientos_excepcion(id),
  FOREIGN KEY (punto_entregas_id) REFERENCES relevamientos_puntoentregas(id),
  FOREIGN KEY (responsable_relevamiento_id) REFERENCES comedores_referente(id),
  INDEX idx_comedor (comedor_id),
  UNIQUE KEY unique_comedor_fecha (comedor_id, fecha_visita)
);
```

---

## Permisos y Roles

### Matriz de Permisos

| Acción | Admin | Territorial | Coordinador | Técnico |
|--------|-------|-------------|-------------|---------|
| Crear Relevamiento | ✓ | ✓ | ✓ | - |
| Editar Relevamiento | ✓ | ✓ | ✓ | - |
| Ver Relevamiento | ✓ | ✓ | ✓ | ✓ |
| Registrar Prestaciones | ✓ | ✓ | ✓ | - |
| Calcular Clasificación | ✓ | - | - | - |
| Ver Clasificación | ✓ | ✓ | ✓ | ✓ |
| Generar Reporte | ✓ | ✓ | ✓ | ✓ |

---

## Configuración

### Variables de Entorno

```
RELEVAMIENTOS_ENABLED=True
RELEVAMIENTOS_MAX_UPLOAD_SIZE=10485760  # 10MB
RELEVAMIENTOS_CACHE_TIMEOUT=3600
RELEVAMIENTOS_BATCH_SIZE=50
```

---

## Servicios

### RelevamientoService
- `crear_relevamiento()`: Crear relevamiento
- `completar_relevamiento()`: Completar datos
- `calcular_clasificacion()`: Calcular clasificación
- `generar_reporte()`: Generar reporte

### ClasificacionService
- `calcular_puntuacion()`: Calcular puntuación
- `asignar_categoria()`: Asignar categoría
- `generar_clasificacion()`: Generar clasificación

---

## Performance

### Optimizaciones

**Índices**:
- `idx_comedor`: Búsquedas por comedor
- `unique_comedor_fecha`: Unicidad de relevamientos

**Caché**:
- Relevamientos: 1 hora
- Clasificaciones: 30 minutos

**Paginación**:
- 50 relevamientos por página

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
| No se puede crear relevamiento | Comedor sin referente | Asignar referente al comedor |
| Clasificación no se calcula | Datos incompletos | Completar todos los campos |
| Reporte vacío | Sin relevamientos | Crear relevamientos primero |

---

## Ejemplos de Código

### Crear Relevamiento

```python
from apps.relevamientos.models import Relevamiento
from apps.comedores.models import Comedor

comedor = Comedor.objects.get(id=1)

relevamiento = Relevamiento.objects.create(
    comedor=comedor,
    estado='Pendiente',
    territorial_nombre='Territorial 1'
)
```

### Calcular Clasificación

```python
from apps.relevamientos.models import ClasificacionComedor, CategoriaComedor

relevamiento = Relevamiento.objects.get(id=1)
puntuacion = 85

categoria = CategoriaComedor.objects.get(
    puntuacion_min__lte=puntuacion,
    puntuacion_max__gte=puntuacion
)

clasificacion = ClasificacionComedor.objects.create(
    puntuacion_total=puntuacion,
    categoria=categoria,
    comedor=relevamiento.comedor,
    relevamiento=relevamiento
)
```

---

## Testing

```bash
# Ejecutar tests de relevamientos
pytest apps/relevamientos/tests/

# Tests específicos
pytest apps/relevamientos/tests/test_relevamiento_model.py

# Con cobertura
pytest --cov=apps/relevamientos apps/relevamientos/tests/
```

---

## Contacto

Para dudas sobre el módulo de Relevamientos:

| Rol | Responsable | Email |
|-----|-------------|-------|
| Tech Lead | Juani | juani@example.com |
| Coordinador | Coordinador Relevamientos | coord@example.com |
| Soporte | Equipo DevOps | devops@example.com |

---

**Última actualización**: Hoy  
**Responsable**: Equipo de Desarrollo  
**Versión de Documentación**: 1.0
