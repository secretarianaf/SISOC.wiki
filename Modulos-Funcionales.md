# Módulos

Documentación completa y extensiva de los módulos funcionales del sistema SISOC.

## Tabla de Contenidos

1. [Descripción General](#descripción-general)
2. [Módulos Disponibles](#módulos-disponibles)
3. [Arquitectura de Módulos](#arquitectura-de-módulos)
4. [Flujos de Datos](#flujos-de-datos)
5. [Casos de Uso](#casos-de-uso)
6. [Endpoints API Detallados](#endpoints-api-detallados)
7. [Modelos de Datos](#modelos-de-datos)
8. [Permisos y Roles](#permisos-y-roles)
9. [Configuración](#configuración)
10. [Performance](#performance)
11. [Seguridad](#seguridad)
12. [Troubleshooting](#troubleshooting)
13. [Ejemplos de Código](#ejemplos-de-código)
14. [Contacto y Soporte](#contacto-y-soporte)

---

## Descripción General

El sistema BACKOFFICE está organizado en módulos independientes, cada uno responsable de una funcionalidad específica del negocio. Esta arquitectura modular permite:

- **Mantenibilidad**: Cada módulo es independiente y fácil de mantener
- **Escalabilidad**: Nuevos módulos pueden agregarse sin afectar los existentes
- **Reutilización**: Componentes comunes se comparten entre módulos
- **Testing**: Cada módulo tiene sus propias pruebas automáticas
- **Despliegue**: Los módulos pueden desplegarse de forma independiente

---

## Módulos Disponibles

### 1. 🍽️ Comedores
**Ubicación**: `apps/comedores/`

**Descripción**: Sistema de gestión integral de comedores comunitarios.

**Funcionalidades principales**:
- Gestión de comedores y sucursales
- Control de asistencia de beneficiarios
- Gestión de menús y planificación de comidas
- Reportes de asistencia y consumo
- Integración con proveedores de alimentos
- Control de inventario

**Entidades principales**:
- Comedor
- Asistencia
- Menú
- Proveedor

**Usuarios típicos**: Coordinadores de comedores, administradores

**Estado**: Estable

**Versión**: 1.0.0

---

### 2. 📊 Relevamientos
**Ubicación**: `apps/relevamientos/`

**Descripción**: Sistema de relevamientos y encuestas para recopilación de datos.

**Funcionalidades principales**:
- Creación de relevamientos y encuestas
- Recopilación de datos en línea
- Análisis de resultados
- Exportación de reportes en múltiples formatos
- Validación de datos
- Seguimiento de respuestas

**Entidades principales**:
- Relevamiento
- Pregunta
- Respuesta
- Beneficiario

**Usuarios típicos**: Investigadores, coordinadores de programas

**Estado**: Estable

**Versión**: 1.0.0

---

### 3. 👥 Users
**Ubicación**: `apps/users/`

**Descripción**: Gestión centralizada de usuarios, roles y permisos del sistema.

**Funcionalidades principales**:
- Autenticación de usuarios (local y OAuth)
- Gestión de roles y permisos granulares
- Control de acceso basado en roles (RBAC)
- Auditoría de acciones de usuarios
- Gestión de sesiones
- Recuperación de contraseñas
- Perfil de usuario

**Entidades principales**:
- Usuario
- Rol
- Permiso
- Grupo
- AuditoríaAcción

**Usuarios típicos**: Administradores del sistema

**Estado**: Estable

**Versión**: 1.0.0

**Seguridad**: 
- Contraseñas hasheadas con bcrypt
- Autenticación de dos factores (2FA) disponible
- Logs de acceso y cambios

---

### 4. 🧬 Celiaquía
**Ubicación**: `apps/celiquia/`

**Descripción**: Sistema completo de gestión de expedientes para el programa de asistencia alimentaria para personas celíacas.

**Funcionalidades principales**:
- Gestión de expedientes por provincia
- Carga masiva de beneficiarios
- Validación técnica de documentación
- Cruces con organismos externos (SINTYS, RENAPER, Salud)
- Gestión de cupos provinciales
- Procesamiento de pagos
- Subsanación de documentos
- Reportes y auditoría

**Entidades principales**:
- Expediente
- ExpedienteCiudadano (Legajo)
- ProvinciaCupo
- PagoExpediente
- ValidacionTecnica
- CruceResultado

**Usuarios típicos**: Técnicos de validación, coordinadores provinciales, administradores

**Estado**: Estable (v1.2.0)

**Integraciones**:
- SINTYS: Cruce de beneficiarios
- RENAPER: Validación de identidad
- Ministerio de Salud: Validación de diagnósticos

Para más detalles, ver [Documentación de Celiaquía](../Celiquia/README.md)

---

### 5. 👁️ Ver Para Ser Libre
**Ubicación**: `apps/ver_para_ser_libre/`

**Descripción**: Sistema de gestión del programa de asistencia visual y oftalmológica.

**Funcionalidades principales**:
- Inscripción de beneficiarios
- Registro de prestaciones oftalmológicas
- Gestión de cupos
- Asignación de proveedores
- Seguimiento post-prestación
- Generación de reportes

**Entidades principales**:
- Beneficiario
- Prestación
- Proveedor
- Cupo

**Usuarios típicos**: Coordinadores del programa, proveedores oftalmológicos

**Estado**: Estable

**Versión**: 1.0.0

---

## Arquitectura de Módulos

### Estructura Estándar

Cada módulo sigue esta estructura:

```
app_name/
├── migrations/          # Migraciones de base de datos
├── templates/           # Plantillas HTML específicas del módulo
├── static/              # Archivos estáticos (CSS, JS, imágenes)
├── tests/               # Pruebas automáticas
├── services/            # Lógica de negocio
├── admin.py             # Configuración de admin
├── apps.py              # Configuración de la aplicación
├── forms.py             # Formularios Django
├── models.py            # Modelos de datos
├── urls.py              # Rutas de la aplicación
├── views.py             # Vistas (Class Based Views)
└── __init__.py
```

### Convenciones

**Modelos**:
- Nombres en singular: `Expediente`, `Usuario`
- Docstrings descriptivos
- `verbose_name` en Meta
- Timestamps: `created_at`, `updated_at`

**Vistas**:
- Class Based Views (CBV)
- Sin lógica de negocio (delegada a services)
- Nombres descriptivos: `ExpedienteListView`, `ExpedienteCreateView`
- Decoradores de permisos: `@login_required`, `@permission_required`

**Servicios**:
- Lógica de negocio centralizada
- Métodos reutilizables
- Manejo de excepciones
- Logging de operaciones

**Templates**:
- Nombres descriptivos
- Reutilización de componentes
- Separación por entidad
- Uso de Bootstrap para estilos

---

## Flujos de Datos

### Flujo General del Sistema

```
Usuario → Autenticación (Users) → Módulo Específico → Base de Datos
                                        ↓
                                   Integraciones Externas
                                        ↓
                                   Reportes/Exportación
```

### Flujo Celiaquía (Detallado)

```
1. Carga de Expediente
   Excel → Validación → Ciudadanos → Legajos → BD

2. Validación Técnica
   Legajo → Técnico → Revisión → Aprobado/Rechazado → Historial

3. Cruces
   Legajo → SINTYS → Resultado → BD
   Legajo → RENAPER → Validación → BD
   Legajo → Salud → Verificación → BD

4. Gestión de Cupos
   Legajo → Verificar Cupo → Asignar/Rechazar → Movimiento

5. Pago
   Legajo Aprobado → Expediente Pago → Archivo → SINTYS → Respuesta
```

### Flujo Comedores

```
Beneficiario → Asistencia → Registro → Reporte → Análisis
                                ↓
                          Integración Relevamientos
```

---

## Casos de Uso

### Celiaquía

**Caso 1: Crear y Procesar Expediente**
1. Coordinador provincial crea expediente
2. Carga archivo Excel con ciudadanos
3. Sistema valida y crea legajos
4. Técnico revisa documentación
5. Se realizan cruces con organismos
6. Se asignan cupos
7. Se genera expediente de pago
8. Se envía a SINTYS

**Caso 2: Subsanación de Documentos**
1. Técnico rechaza legajo por documentación incompleta
2. Sistema solicita subsanación
3. Beneficiario carga documentos faltantes
4. Técnico revisa nuevamente
5. Legajo es aprobado o rechazado

### Comedores

**Caso 1: Registrar Asistencia**
1. Coordinador accede al módulo
2. Selecciona comedor y fecha
3. Registra asistencia de beneficiarios
4. Sistema genera reporte automático

**Caso 2: Planificar Menú**
1. Coordinador crea menú para la semana
2. Asigna alimentos y cantidades
3. Sistema calcula costos
4. Se integra con proveedores

### Relevamientos

**Caso 1: Crear Encuesta**
1. Investigador crea relevamiento
2. Define preguntas y opciones
3. Asigna beneficiarios
4. Beneficiarios responden en línea
5. Sistema analiza resultados

---

## Endpoints API Detallados

### Celiaquía

```
# Expedientes
GET    /api/celiquia/expedientes/                    # Listar expedientes
POST   /api/celiquia/expedientes/                    # Crear expediente
GET    /api/celiquia/expedientes/{id}/               # Obtener expediente
PUT    /api/celiquia/expedientes/{id}/               # Actualizar expediente
DELETE /api/celiquia/expedientes/{id}/               # Eliminar expediente

# Legajos
GET    /api/celiquia/legajos/                        # Listar legajos
POST   /api/celiquia/legajos/                        # Crear legajo
GET    /api/celiquia/legajos/{id}/                   # Obtener legajo
PUT    /api/celiquia/legajos/{id}/                   # Actualizar legajo
PATCH  /api/celiquia/legajos/{id}/validar/           # Validar legajo

# Cupos
GET    /api/celiquia/cupos/                          # Listar cupos
GET    /api/celiquia/cupos/{provincia}/              # Cupo por provincia
POST   /api/celiquia/cupos/{provincia}/asignar/      # Asignar cupo

# Pagos
GET    /api/celiquia/pagos/                          # Listar expedientes de pago
POST   /api/celiquia/pagos/                          # Crear expediente de pago
GET    /api/celiquia/pagos/{id}/nomina/              # Obtener nómina de pago
```

### Comedores

```
# Comedores
GET    /api/comedores/comedores/                     # Listar comedores
POST   /api/comedores/comedores/                     # Crear comedor
GET    /api/comedores/comedores/{id}/                # Obtener comedor

# Asistencia
GET    /api/comedores/asistencia/                    # Listar asistencias
POST   /api/comedores/asistencia/                    # Registrar asistencia
GET    /api/comedores/asistencia/{fecha}/            # Asistencia por fecha

# Menús
GET    /api/comedores/menus/                         # Listar menús
POST   /api/comedores/menus/                         # Crear menú
GET    /api/comedores/menus/{id}/                    # Obtener menú
```

### Users

```
# Usuarios
GET    /api/users/usuarios/                          # Listar usuarios
POST   /api/users/usuarios/                          # Crear usuario
GET    /api/users/usuarios/{id}/                     # Obtener usuario
PUT    /api/users/usuarios/{id}/                     # Actualizar usuario

# Autenticación
POST   /api/users/login/                             # Login
POST   /api/users/logout/                            # Logout
POST   /api/users/refresh-token/                     # Refrescar token

# Roles y Permisos
GET    /api/users/roles/                             # Listar roles
GET    /api/users/permisos/                          # Listar permisos
```

---

## Modelos de Datos

### Celiaquía - Tablas Principales

**Expediente**
```
- id (PK)
- numero_expediente (UNIQUE)
- provincia (FK)
- estado (FK a EstadoExpediente)
- usuario_provincia (FK a User)
- excel_masivo (File)
- fecha_creacion (DateTime)
- fecha_modificacion (DateTime)
- fecha_cierre (DateTime)
```

**ExpedienteCiudadano (Legajo)**
```
- id (PK)
- expediente (FK)
- ciudadano (FK)
- estado (FK a EstadoLegajo)
- revision_tecnico (ENUM)
- resultado_sintys (ENUM)
- estado_cupo (ENUM)
- es_titular_activo (Boolean)
- archivo1, archivo2, archivo3 (File)
- fecha_creacion (DateTime)
```

**ProvinciaCupo**
```
- id (PK)
- provincia (FK)
- total_asignado (Integer)
- usados (Integer)
- disponibles (Integer, computed)
```

### Comedores - Tablas Principales

**Comedor**
```
- id (PK)
- nombre (String)
- direccion (String)
- provincia (FK)
- coordinador (FK a User)
- capacidad (Integer)
- activo (Boolean)
```

**Asistencia**
```
- id (PK)
- comedor (FK)
- beneficiario (FK)
- fecha (Date)
- presente (Boolean)
- observaciones (Text)
```

---

## Permisos y Roles

### Roles Disponibles

**Administrador**
- Acceso total a todos los módulos
- Gestión de usuarios y roles
- Configuración del sistema
- Auditoría completa

**Coordinador Provincial**
- Gestión de expedientes en su provincia
- Asignación de técnicos
- Generación de reportes
- Gestión de cupos

**Técnico de Validación**
- Revisión de legajos asignados
- Solicitud de subsanación
- Aprobación/rechazo de documentación
- Comentarios en legajos

**Coordinador de Comedores**
- Gestión de comedores
- Registro de asistencia
- Planificación de menús
- Reportes de asistencia

**Investigador**
- Creación de relevamientos
- Análisis de resultados
- Exportación de reportes

### Matriz de Permisos

| Acción | Admin | Coordinador | Técnico | Coordinador Comedores | Investigador |
|--------|-------|-------------|---------|----------------------|--------------|
| Ver Expedientes | ✓ | ✓ | ✓ | - | - |
| Crear Expediente | ✓ | ✓ | - | - | - |
| Validar Legajo | ✓ | ✓ | ✓ | - | - |
| Gestionar Cupos | ✓ | ✓ | - | - | - |
| Registrar Asistencia | ✓ | - | - | ✓ | - |
| Crear Relevamiento | ✓ | - | - | - | ✓ |
| Gestionar Usuarios | ✓ | - | - | - | - |

---

## Configuración

### Variables de Entorno por Módulo

**Celiaquía**
```
CELIQUIA_ENABLED=True
CELIQUIA_MAX_UPLOAD_SIZE=10485760  # 10MB
CELIQUIA_BATCH_SIZE=100
SINTYS_API_URL=https://api.sintys.gov.ar
SINTYS_API_KEY=<key>
RENAPER_API_URL=https://api.renaper.gov.ar
RENAPER_API_KEY=<key>
SALUD_API_URL=https://api.salud.gov.ar
SALUD_API_KEY=<key>
```

**Comedores**
```
COMEDORES_ENABLED=True
COMEDORES_MAX_BENEFICIARIOS=5000
COMEDORES_REPORT_FORMAT=pdf,excel
```

**Relevamientos**
```
RELEVAMIENTOS_ENABLED=True
RELEVAMIENTOS_MAX_QUESTIONS=100
RELEVAMIENTOS_RESPONSE_TIMEOUT=3600
```

**Users**
```
AUTH_METHOD=local  # local, oauth, ldap
2FA_ENABLED=True
SESSION_TIMEOUT=3600
PASSWORD_MIN_LENGTH=8
PASSWORD_REQUIRE_SPECIAL=True
```

### Configuración de Base de Datos

```python
# settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'sisoc_db',
        'USER': 'sisoc_user',
        'PASSWORD': '<password>',
        'HOST': 'mysql',
        'PORT': '3306',
        'OPTIONS': {
            'charset': 'utf8mb4',
        }
    }
}
```

---

## Performance

### Optimizaciones por Módulo

**Celiaquía**
- Índices en: `expediente_id`, `estado`, `provincia`, `fecha_creacion`
- Paginación: 50 legajos por página
- Caché de cupos: 5 minutos
- Batch processing para cruces: 100 registros por lote

**Comedores**
- Índices en: `comedor_id`, `fecha`, `beneficiario_id`
- Agregación de asistencia: diaria
- Caché de reportes: 1 hora

**Relevamientos**
- Índices en: `relevamiento_id`, `beneficiario_id`
- Análisis incremental de resultados
- Caché de estadísticas: 30 minutos

### Consultas Optimizadas

```python
# ❌ Malo - N+1 queries
legajos = ExpedienteCiudadano.objects.all()
for legajo in legajos:
    print(legajo.expediente.numero)

# ✓ Bueno - Select related
legajos = ExpedienteCiudadano.objects.select_related('expediente')
for legajo in legajos:
    print(legajo.expediente.numero)

# ✓ Bueno - Prefetch related
legajos = ExpedienteCiudadano.objects.prefetch_related('comentarios')
```

### Monitoreo

```bash
# Monitorear queries
django-extensions shell_plus --print-sql

# Profiling
python manage.py runprofileserver

# Logs de performance
tail -f logs/performance.log
```

---

## Seguridad

### Medidas de Seguridad por Módulo

**Celiaquía**
- Validación de documentos: antivirus + análisis de contenido
- Encriptación de datos sensibles: AES-256
- Auditoría completa de cambios
- Validación de integridad de archivos

**Users**
- Contraseñas: bcrypt con salt
- 2FA: TOTP (Google Authenticator)
- Rate limiting: 5 intentos fallidos = bloqueo 15 min
- Logs de acceso: IP, navegador, timestamp

**Comedores**
- Validación de entrada: sanitización de datos
- CSRF protection en formularios
- XSS prevention: escape de HTML

**Relevamientos**
- Validación de respuestas: tipos de datos
- Protección de privacidad: anonimización opcional
- Encriptación de datos sensibles

### Checklist de Seguridad

- [ ] HTTPS habilitado en producción
- [ ] CORS configurado correctamente
- [ ] SQL injection prevention (ORM)
- [ ] CSRF tokens en formularios
- [ ] Rate limiting en APIs
- [ ] Validación de entrada en todos los endpoints
- [ ] Logs de auditoría habilitados
- [ ] Backups encriptados
- [ ] Secrets en variables de entorno
- [ ] Dependencias actualizadas

---

## Troubleshooting

### Problemas Comunes

**Celiaquía**

| Problema | Causa | Solución |
|----------|-------|----------|
| Error al cargar Excel | Formato incorrecto | Validar estructura del archivo |
| Cruce SINTYS falla | API no disponible | Verificar conectividad y credenciales |
| Cupo insuficiente | Límite alcanzado | Solicitar aumento de cupo |
| Legajo no se valida | Documentación incompleta | Solicitar subsanación |

**Comedores**

| Problema | Causa | Solución |
|----------|-------|----------|
| Asistencia no se registra | Beneficiario no existe | Crear beneficiario primero |
| Reporte vacío | Sin datos en período | Verificar fechas |
| Menú no se crea | Campos requeridos faltantes | Completar todos los campos |

**Users**

| Problema | Causa | Solución |
|----------|-------|----------|
| No puedo iniciar sesión | Contraseña incorrecta | Usar "Olvidé contraseña" |
| 2FA no funciona | Reloj desincronizado | Sincronizar hora del dispositivo |
| Permiso denegado | Rol insuficiente | Contactar administrador |

### Logs Útiles

```bash
# Ver logs de aplicación
tail -f logs/django.log

# Ver logs de errores
tail -f logs/error.log

# Ver logs de auditoría
tail -f logs/audit.log

# Buscar errores específicos
grep "ERROR" logs/django.log | tail -20
```

---

## Ejemplos de Código

### Crear un Expediente (Celiaquía)

```python
from apps.celiquia.models import Expediente, EstadoExpediente
from apps.celiquia.services import ExpedienteService

# Crear expediente
estado = EstadoExpediente.objects.get(nombre='CREADO')
expediente = Expediente.objects.create(
    numero_expediente='EXP-2024-001',
    provincia_id=1,
    usuario_provincia_id=request.user.id,
    estado=estado
)

# Usar servicio para lógica de negocio
service = ExpedienteService()
service.procesar_excel(expediente, archivo_excel)
```

### Registrar Asistencia (Comedores)

```python
from apps.comedores.models import Asistencia
from datetime import date

# Registrar asistencia
asistencia = Asistencia.objects.create(
    comedor_id=1,
    beneficiario_id=123,
    fecha=date.today(),
    presente=True,
    observaciones='Asistencia normal'
)

# Generar reporte
from apps.comedores.services import AsistenciaService
service = AsistenciaService()
reporte = service.generar_reporte_diario(comedor_id=1, fecha=date.today())
```

### Crear Relevamiento (Relevamientos)

```python
from apps.relevamientos.models import Relevamiento, Pregunta

# Crear relevamiento
relevamiento = Relevamiento.objects.create(
    titulo='Encuesta de Satisfacción',
    descripcion='Evaluación del programa',
    activo=True
)

# Agregar preguntas
Pregunta.objects.create(
    relevamiento=relevamiento,
    texto='¿Está satisfecho con el servicio?',
    tipo='multiple_choice',
    orden=1
)
```

### Validar Legajo (Celiaquía)

```python
from apps.celiquia.models import ExpedienteCiudadano
from apps.celiquia.services import ValidacionTecnicaService

# Obtener legajo
legajo = ExpedienteCiudadano.objects.get(id=123)

# Validar
service = ValidacionTecnicaService()
resultado = service.validar_legajo(
    legajo=legajo,
    usuario=request.user,
    aprobado=True,
    observaciones='Documentación completa'
)
```

### Consultar API

```bash
# Listar expedientes
curl -X GET http://localhost:8000/api/celiquia/expedientes/ \
  -H "Authorization: Bearer <token>"

# Crear legajo
curl -X POST http://localhost:8000/api/celiquia/legajos/ \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "expediente": 1,
    "ciudadano": 123,
    "estado": 1
  }'

# Obtener cupo de provincia
curl -X GET http://localhost:8000/api/celiquia/cupos/buenos-aires/ \
  -H "Authorization: Bearer <token>"
```

---

## Desarrollo de Nuevos Módulos

### Pasos para crear un módulo

1. **Crear la aplicación**:
   ```bash
   python manage.py startapp nombre_modulo
   ```

2. **Registrar en `config/settings.py`**:
   ```python
   INSTALLED_APPS = [
       ...,
       'apps.nombre_modulo',
   ]
   ```

3. **Crear modelos** en `models.py`

4. **Crear migraciones**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Crear vistas** en `views.py`

6. **Crear URLs** en `urls.py`

7. **Crear tests** en `tests/`

8. **Crear templates** en `templates/`

---

## Testing

Cada módulo debe tener cobertura de tests:

```bash
# Ejecutar tests de un módulo
pytest apps/nombre_modulo/tests/

# Ejecutar todos los tests
pytest -n auto

# Con cobertura
pytest --cov=apps/nombre_modulo

# Tests específicos
pytest apps/nombre_modulo/tests/test_models.py::TestExpediente
```

---

## Despliegue

Todos los módulos se despliegan juntos mediante Docker:

```bash
docker-compose up
```

Para más detalles, ver [Guía de Despliegue](../Guias/despliegue-local.md)

---

## Contacto y Soporte

Para dudas sobre módulos específicos:

| Módulo | Responsable | Email | Slack |
|--------|-------------|-------|-------|
| Celiaquía | Juani | juani@example.com | @juani |
| Comedores | Coordinador | coord@example.com | @coordinador |
| Users | Admin | admin@example.com | @admin |
| Ver Para Ser Libre | Coordinador | vpsb@example.com | @vpsb |
| Relevamientos | Investigador | research@example.com | @investigador |

---

**Última actualización**: Hoy  
**Responsable**: Equipo de Desarrollo  
**Versión de Documentación**: 2.0
