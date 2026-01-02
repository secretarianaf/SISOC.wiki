# Core Module

Módulo transversal que proporciona configuraciones, catálogos y utilidades globales para todo el sistema SISOC.

## 1. Descripción

Core es el módulo de configuración centralizada del sistema. Contiene catálogos maestros (provincias, municipios, localidades, programas) y datos de referencia utilizados por todos los demás módulos.

## 2. Estructura

```
core/
├── models.py          # 8 entidades de catálogos
├── admin.py           # Configuración admin
├── views.py           # Vistas (si aplica)
├── urls.py            # Rutas
└── migrations/        # Migraciones
```

## 3. Entidades

| Entidad | Descripción | Campos Clave |
|---------|-------------|--------------|
| **Nacionalidad** | Catálogo de nacionalidades | nacionalidad |
| **Programa** | Programas sociales del sistema | nombre, estado, observaciones |
| **Provincia** | Provincias de Argentina | nombre |
| **Municipio** | Municipios por provincia | nombre, provincia (FK) |
| **Localidad** | Localidades por municipio | nombre, municipio (FK) |
| **Mes** | Catálogo de meses | nombre |
| **Dia** | Catálogo de días | nombre |
| **Turno** | Catálogo de turnos | nombre |
| **Sexo** | Catálogo de sexos | sexo |

## 4. Relaciones

```
Provincia (1) ──→ (N) Municipio
Municipio (1) ──→ (N) Localidad
```

**Módulos que consumen Core:**
- Ciudadanos (Provincia, Municipio, Localidad, Sexo, Nacionalidad)
- Comedores (Programa, Provincia, Municipio, Localidad)
- Admisiones (Programa, Provincia, Municipio, Localidad)
- Relevamientos (Programa, Provincia, Municipio, Localidad)
- Centro de Familia (Programa, Provincia, Municipio, Localidad)
- Celiaquía (Programa, Provincia, Municipio, Localidad)

## 5. Flujos Principales

### Inicialización del Sistema
1. Cargar catálogos de Nacionalidad, Sexo, Mes, Dia, Turno
2. Cargar Provincias
3. Cargar Municipios por Provincia
4. Cargar Localidades por Municipio
5. Crear Programas disponibles

### Consulta de Ubicación
1. Usuario selecciona Provincia
2. Sistema carga Municipios de esa Provincia
3. Usuario selecciona Municipio
4. Sistema carga Localidades de ese Municipio
5. Usuario selecciona Localidad

## 6. Casos de Uso

| Caso de Uso | Actor | Descripción |
|-------------|-------|-------------|
| Crear Programa | Admin | Crear nuevo programa social |
| Listar Provincias | Sistema | Cargar provincias para formularios |
| Filtrar por Ubicación | Usuario | Seleccionar provincia/municipio/localidad |
| Consultar Catálogos | Sistema | Obtener valores de referencia |

## 7. API Endpoints

```
GET    /api/core/nacionalidades/          # Listar nacionalidades
GET    /api/core/programas/               # Listar programas activos
GET    /api/core/provincias/              # Listar provincias
GET    /api/core/municipios/?provincia=X  # Municipios de provincia
GET    /api/core/localidades/?municipio=X # Localidades de municipio
GET    /api/core/meses/                   # Listar meses
GET    /api/core/dias/                    # Listar días
GET    /api/core/turnos/                  # Listar turnos
GET    /api/core/sexos/                   # Listar sexos
```

## 8. Modelos SQL

```sql
-- Nacionalidad
CREATE TABLE core_nacionalidad (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nacionalidad VARCHAR(50) NOT NULL
);

-- Programa
CREATE TABLE core_programa (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) UNIQUE NOT NULL,
    estado BOOLEAN DEFAULT TRUE,
    observaciones VARCHAR(500)
);

-- Provincia
CREATE TABLE core_provincia (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) UNIQUE NOT NULL
);

-- Municipio
CREATE TABLE core_municipio (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL,
    provincia_id INT,
    FOREIGN KEY (provincia_id) REFERENCES core_provincia(id),
    UNIQUE KEY (nombre, provincia_id)
);

-- Localidad
CREATE TABLE core_localidad (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL,
    municipio_id INT,
    FOREIGN KEY (municipio_id) REFERENCES core_municipio(id),
    UNIQUE KEY (nombre, municipio_id)
);

-- Mes, Dia, Turno, Sexo (estructura similar)
CREATE TABLE core_mes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(255) NOT NULL
);
```

## 9. Matriz de Permisos

| Rol | Crear | Leer | Actualizar | Eliminar |
|-----|-------|------|-----------|----------|
| Admin | ✓ | ✓ | ✓ | ✓ |
| Coordinador | ✗ | ✓ | ✗ | ✗ |
| Usuario Provincial | ✗ | ✓ | ✗ | ✗ |
| Usuario Técnico | ✗ | ✓ | ✗ | ✗ |

## 10. Configuración

### Variables de Entorno
```bash
# No requiere configuración específica
# Usa configuración global de Django
```

### Settings Django
```python
# settings.py
INSTALLED_APPS = [
    'core',
    ...
]
```

## 11. Servicios

### Carga de Catálogos
```python
# Obtener todas las provincias
provincias = Provincia.objects.all().order_by('nombre')

# Obtener municipios de una provincia
municipios = Municipio.objects.filter(provincia_id=provincia_id)

# Obtener localidades de un municipio
localidades = Localidad.objects.filter(municipio_id=municipio_id)

# Obtener programas activos
programas = Programa.objects.filter(estado=True)
```

## 12. Optimización de Performance

- **Índices**: Provincia.nombre, Municipio.nombre, Localidad.nombre (UNIQUE)
- **Caché**: Cachear catálogos estáticos (Mes, Dia, Turno, Sexo, Nacionalidad)
- **Queries**: Usar select_related() para Municipio→Provincia, Localidad→Municipio
- **Paginación**: No aplica (catálogos pequeños)

```python
# Optimizado
municipios = Municipio.objects.select_related('provincia').filter(provincia_id=X)
localidades = Localidad.objects.select_related('municipio').filter(municipio_id=X)
```

## 13. Seguridad

- **Validación**: Nombres únicos en catálogos
- **Integridad**: Restricciones de clave foránea
- **Auditoría**: No requiere (datos de referencia estáticos)
- **Permisos**: Solo Admin puede crear/editar catálogos

## 14. Troubleshooting

| Problema | Causa | Solución |
|----------|-------|----------|
| Municipios no cargan | Provincia sin municipios | Verificar datos en BD |
| Programa no aparece | estado=False | Activar programa en admin |
| Localidad duplicada | Mismo nombre en municipio | Verificar constraint UNIQUE |

## 15. Ejemplos de Código

### Cargar Ubicación Completa
```python
from core.models import Provincia, Municipio, Localidad

provincia = Provincia.objects.get(id=1)
municipios = Municipio.objects.filter(provincia=provincia)
localidades = Localidad.objects.filter(municipio__in=municipios)
```

### Crear Programa
```python
from core.models import Programa

programa = Programa.objects.create(
    nombre="Comedores Comunitarios",
    estado=True,
    observaciones="Programa principal"
)
```

### Filtrar por Ubicación
```python
from ciudadanos.models import Ciudadano
from core.models import Localidad

localidad = Localidad.objects.get(id=5)
ciudadanos = Ciudadano.objects.filter(localidad=localidad)
```

## 16. Contacto

- **Responsable**: Tech Lead SISOC
- **Slack**: #sisoc-backend
- **Documentación**: Ver `docs/core.md`


# Users Module

Módulo de gestión de usuarios, autenticación, perfiles y control de acceso del sistema SISOC.

## 1. Descripción

Users gestiona la autenticación, perfiles de usuario y control de acceso. Extiende el modelo User de Django con información específica del sistema (provincia, rol, coordinación de duplas).

## 2. Estructura

```
users/
├── models.py          # Profile (extiende User)
├── admin.py           # Configuración admin
├── services.py        # UserPermissionService
├── views.py           # Vistas de autenticación
├── urls.py            # Rutas
└── migrations/        # Migraciones
```

## 3. Entidades

| Entidad | Descripción | Campos Clave |
|---------|-------------|--------------|
| **User** (Django) | Usuario del sistema | username, email, password, is_staff, groups |
| **Profile** | Perfil extendido de usuario | user (1:1), dark_mode, es_usuario_provincial, provincia, rol, es_coordinador, duplas_asignadas, fecha_creacion |

## 4. Relaciones

```
User (1) ──→ (1) Profile
Profile (N) ──→ (N) Dupla (duplas_asignadas)
Profile (N) ──→ (1) Provincia
```

**Módulos que consumen Users:**
- Comedores (Auditoría de cambios)
- Admisiones (Auditoría de cambios)
- Relevamientos (Auditoría de cambios)
- Duplas (Coordinadores de duplas)
- Todos (Control de acceso)

## 5. Flujos Principales

### Autenticación
1. Usuario ingresa credenciales
2. Sistema valida contra User de Django
3. Sistema carga Profile asociado
4. Sistema verifica permisos según groups y Profile
5. Usuario accede según su rol

### Asignación de Coordinador
1. Admin crea usuario y lo marca como coordinador
2. Admin agrega usuario a grupo "Coordinador Gestion"
3. Admin asigna duplas en Profile.duplas_asignadas
4. Coordinador accede a comedores de esas duplas (solo lectura)

### Restricción Provincial
1. Admin marca es_usuario_provincial=True
2. Admin asigna provincia específica
3. Usuario solo ve datos de esa provincia
4. Filtros automáticos aplican restricción

## 6. Casos de Uso

| Caso de Uso | Actor | Descripción |
|-------------|-------|-------------|
| Crear Usuario | Admin | Crear nuevo usuario del sistema |
| Asignar Rol | Admin | Asignar rol mediante groups |
| Crear Coordinador | Admin | Crear coordinador y asignar duplas |
| Restringir por Provincia | Admin | Limitar acceso a provincia específica |
| Cambiar Tema | Usuario | Alternar entre modo claro/oscuro |
| Listar Comedores | Coordinador | Ver comedores de duplas asignadas (solo lectura) |

## 7. API Endpoints

```
POST   /api/auth/login/                   # Autenticación
POST   /api/auth/logout/                  # Cerrar sesión
GET    /api/auth/profile/                 # Obtener perfil actual
PUT    /api/auth/profile/                 # Actualizar perfil
GET    /api/users/                        # Listar usuarios (Admin)
POST   /api/users/                        # Crear usuario (Admin)
GET    /api/users/{id}/                   # Obtener usuario
PUT    /api/users/{id}/                   # Actualizar usuario
DELETE /api/users/{id}/                   # Eliminar usuario (Admin)
GET    /api/users/{id}/permisos/          # Obtener permisos del usuario
```

## 8. Modelos SQL

```sql
-- User (Django built-in)
CREATE TABLE auth_user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(150) UNIQUE NOT NULL,
    email VARCHAR(254),
    password VARCHAR(128) NOT NULL,
    is_staff BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    is_superuser BOOLEAN DEFAULT FALSE,
    first_name VARCHAR(150),
    last_name VARCHAR(150),
    date_joined DATETIME,
    last_login DATETIME
);

-- Profile
CREATE TABLE users_profile (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT UNIQUE NOT NULL,
    dark_mode BOOLEAN DEFAULT TRUE,
    es_usuario_provincial BOOLEAN DEFAULT FALSE,
    provincia_id INT,
    rol VARCHAR(100),
    es_coordinador BOOLEAN DEFAULT FALSE,
    fecha_creacion DATETIME AUTO_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES auth_user(id),
    FOREIGN KEY (provincia_id) REFERENCES core_provincia(id)
);

-- Profile duplas_asignadas (M2M)
CREATE TABLE users_profile_duplas_asignadas (
    id INT PRIMARY KEY AUTO_INCREMENT,
    profile_id INT NOT NULL,
    dupla_id INT NOT NULL,
    FOREIGN KEY (profile_id) REFERENCES users_profile(id),
    FOREIGN KEY (dupla_id) REFERENCES duplas_dupla(id),
    UNIQUE KEY (profile_id, dupla_id)
);

-- User groups (Django built-in)
CREATE TABLE auth_group (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(150) UNIQUE NOT NULL
);

CREATE TABLE auth_user_groups (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    group_id INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES auth_user(id),
    FOREIGN KEY (group_id) REFERENCES auth_group(id),
    UNIQUE KEY (user_id, group_id)
);
```

## 9. Matriz de Permisos

### Roles Principales

| Rol | Descripción | Permisos |
|-----|-------------|----------|
| **Admin** | Administrador del sistema | Acceso total a todos los módulos |
| **Coordinador Gestión** | Supervisa duplas técnicas | Solo lectura de comedores/admisiones de duplas asignadas |
| **Usuario Provincial** | Acceso limitado a provincia | Acceso según rol pero solo a su provincia |
| **Usuario Técnico** | Técnico de campo | Acceso a comedores/admisiones asignados |
| **Abogado** | Profesional legal | Acceso a admisiones y documentación |

### Matriz de Acceso

| Recurso | Admin | Coordinador | Provincial | Técnico | Abogado |
|---------|-------|-------------|-----------|---------|---------|
| Usuarios | CRUD | R | R | - | - |
| Comedores | CRUD | R* | CRUD | R | - |
| Admisiones | CRUD | R* | CRUD | R | CRUD |
| Relevamientos | CRUD | R* | CRUD | R | - |
| Reportes | CRUD | R* | R | - | - |

*Solo de duplas asignadas

## 10. Configuración

### Variables de Entorno
```bash
# .env
SECRET_KEY=<secret_key>
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1

# Autenticación
AUTH_PASSWORD_VALIDATORS=django.contrib.auth.password_validation.UserAttributeSimilarityValidator
SESSION_COOKIE_AGE=86400  # 24 horas
SESSION_COOKIE_SECURE=True
SESSION_COOKIE_HTTPONLY=True
```

### Settings Django
```python
# settings.py
INSTALLED_APPS = [
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'users',
    ...
]

AUTH_USER_MODEL = 'auth.User'  # Usar User de Django

AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',
]

# Grupos del sistema
SYSTEM_GROUPS = [
    'Coordinador Gestion',
    'Usuario Tecnico',
    'Abogado',
    'Admin',
]
```

## 11. Servicios

### UserPermissionService
```python
from users.services import UserPermissionService

service = UserPermissionService(user)

# Verificar si es coordinador
if service.es_coordinador():
    duplas = service.get_duplas_asignadas()

# Verificar restricción provincial
if service.es_usuario_provincial():
    provincia = service.get_provincia()

# Obtener permisos
permisos = service.get_permisos()

# Verificar acceso a recurso
if service.puede_acceder_comedor(comedor_id):
    # Permitir acceso
```

### Crear Usuario
```python
from django.contrib.auth.models import User, Group
from users.models import Profile

# Crear usuario
user = User.objects.create_user(
    username='usuario1',
    email='usuario@example.com',
    password='secure_password'
)

# Crear perfil
profile = Profile.objects.create(
    user=user,
    rol='Técnico',
    es_usuario_provincial=False
)

# Asignar grupo
grupo = Group.objects.get(name='Usuario Tecnico')
user.groups.add(grupo)
```

### Crear Coordinador
```python
from duplas.models import Dupla

# Crear usuario coordinador
user = User.objects.create_user(
    username='coordinador1',
    email='coord@example.com',
    password='secure_password',
    is_staff=True
)

# Crear perfil
profile = Profile.objects.create(
    user=user,
    rol='Coordinador',
    es_coordinador=True
)

# Asignar grupo
grupo = Group.objects.get(name='Coordinador Gestion')
user.groups.add(grupo)

# Asignar duplas
dupla1 = Dupla.objects.get(id=1)
dupla2 = Dupla.objects.get(id=2)
profile.duplas_asignadas.add(dupla1, dupla2)
```

## 12. Optimización de Performance

- **Índices**: User.username (UNIQUE), Profile.user_id (UNIQUE)
- **Caché**: Cachear permisos de usuario por sesión
- **Queries**: Usar select_related('user', 'provincia') en Profile
- **Sesiones**: Usar cache backend para sesiones

```python
# Optimizado
user = User.objects.select_related('profile__provincia').get(id=user_id)
duplas = user.profile.duplas_asignadas.select_related('comedores')
```

## 13. Seguridad

- **Contraseñas**: Usar PBKDF2 (Django default)
- **Sesiones**: HTTPS obligatorio en producción
- **CSRF**: Token CSRF en todos los formularios
- **Permisos**: Verificar permisos en cada vista
- **Auditoría**: Registrar cambios de usuario en logs
- **2FA**: Implementar si es requerido

```python
# Verificar permisos en vista
from django.contrib.auth.decorators import login_required, permission_required

@login_required
@permission_required('comedores.view_comedor')
def ver_comedor(request, comedor_id):
    # Verificar acceso provincial
    if request.user.profile.es_usuario_provincial:
        comedor = Comedor.objects.filter(
            id=comedor_id,
            localidad__municipio__provincia=request.user.profile.provincia
        ).first()
    else:
        comedor = Comedor.objects.get(id=comedor_id)
    
    return render(request, 'comedor_detail.html', {'comedor': comedor})
```

## 14. Troubleshooting

| Problema | Causa | Solución |
|----------|-------|----------|
| Usuario no puede acceder | Grupo no asignado | Asignar grupo en admin |
| Coordinador no ve comedores | Duplas no asignadas | Asignar duplas en Profile |
| Acceso denegado a provincia | es_usuario_provincial=True | Verificar provincia asignada |
| Sesión expira rápido | SESSION_COOKIE_AGE bajo | Aumentar en settings |
| Contraseña no funciona | Contraseña incorrecta | Usar reset password |

## 15. Ejemplos de Código

### Verificar Acceso a Comedor
```python
from comedores.models import Comedor

def puede_acceder_comedor(user, comedor_id):
    comedor = Comedor.objects.get(id=comedor_id)
    
    # Admin accede a todo
    if user.is_superuser:
        return True
    
    # Usuario provincial
    if user.profile.es_usuario_provincial:
        return comedor.localidad.municipio.provincia == user.profile.provincia
    
    # Coordinador
    if user.profile.es_coordinador:
        duplas = user.profile.duplas_asignadas.all()
        return comedor.dupla in duplas
    
    return False
```

### Listar Comedores Accesibles
```python
from comedores.models import Comedor

def get_comedores_accesibles(user):
    if user.is_superuser:
        return Comedor.objects.all()
    
    if user.profile.es_usuario_provincial:
        return Comedor.objects.filter(
            localidad__municipio__provincia=user.profile.provincia
        )
    
    if user.profile.es_coordinador:
        duplas = user.profile.duplas_asignadas.all()
        return Comedor.objects.filter(dupla__in=duplas)
    
    return Comedor.objects.none()
```

### Cambiar Tema
```python
def toggle_dark_mode(request):
    profile = request.user.profile
    profile.dark_mode = not profile.dark_mode
    profile.save()
    return redirect('dashboard')
```

## 16. Contacto

- **Responsable**: Tech Lead SISOC
- **Slack**: #sisoc-backend
- **Documentación**: Ver `docs/users.md`
- **Soporte**: Contactar a Andy (Dueño de GESCOM)
