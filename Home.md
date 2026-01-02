# Estructura de la Wiki - Documentación Detallada

## Árbol de Directorios

```
wiki/
├── Home.md                          # Página de inicio
├── Modulos/
│   └── README.md                    # Documentación de módulos
├── Celiquia/
│   ├── README.md                    # Descripción general del módulo
│   ├── base-datos.md                # Documentación de BD
│   ├── procesos-negocio.md          # Procesos del módulo
│   └── api.md                       # Endpoints API
├── Ver_Para_Ser_Libre/
│   ├── README.md                    # Descripción general del módulo
│   ├── funcionalidades.md           # Funcionalidades principales
│   └── api.md                       # Endpoints API
├── Integracion_DW/
│   ├── README.md                    # Descripción general
│   ├── sintys.md                    # Integración SINTYS
│   ├── renaper.md                   # Integración RENAPER
│   ├── salud.md                     # Integración Salud
│   └── manejo-errores.md            # Manejo de errores
└── Guias/
    ├── README.md                    # Índice de guías
    ├── configurar-entorno.md        # Setup inicial
    ├── ejecutar-tests.md            # Ejecución de tests
    ├── debugging-vscode.md          # Debugging
    ├── crear-modulo.md              # Crear módulo
    ├── agregar-modelo.md            # Agregar modelo
    ├── crear-vistas.md              # Crear vistas
    ├── escribir-tests.md            # Escribir tests
    ├── formateo-codigo.md           # Formateo
    ├── convenciones-nombres.md      # Convenciones
    ├── buenas-practicas-django.md   # Buenas prácticas
    ├── despliegue-local.md          # Despliegue local
    ├── despliegue-produccion.md     # Despliegue PRD
    ├── rollback.md                  # Rollback
    ├── celiquia-crear-expediente.md # Crear expediente
    ├── celiquia-cargar-ciudadanos.md# Cargar ciudadanos
    ├── celiquia-validacion-tecnica.md# Validación técnica
    ├── celiquia-gestionar-cupos.md  # Gestionar cupos
    ├── celiquia-procesar-pagos.md   # Procesar pagos
    ├── vpsb-inscribir-beneficiario.md# Inscribir beneficiario
    ├── vpsb-registrar-prestacion.md # Registrar prestación
    ├── admin-usuarios.md            # Gestión de usuarios
    ├── admin-permisos.md            # Gestión de permisos
    ├── admin-monitoreo.md           # Monitoreo
    ├── admin-backup.md              # Backup
    ├── problemas-comunes.md         # Problemas comunes
    ├── logs-debugging.md            # Logs y debugging
    └── contacto-soporte.md          # Contacto de soporte
```

## Descripción de Secciones

### 1. Home
Página de inicio con índice general de la wiki y navegación principal.

### 2. Módulos
Documentación de los módulos funcionales del sistema:
- **Comedores**: Gestión de comedores comunitarios
- **Relevamientos**: Sistema de encuestas y relevamientos
- **Users**: Gestión de usuarios y permisos
- **Celiaquía**: Gestión de expedientes para celíacos

### 3. Celiaquía
Módulo especializado en gestión de expedientes para personas celíacas:
- Descripción general del módulo
- Documentación de base de datos
- Procesos de negocio
- Endpoints de API

### 4. Ver Para Ser Libre
Módulo de gestión del programa oftalmológico:
- Descripción general
- Funcionalidades principales
- Endpoints de API

### 5. Integración DW
Documentación de integraciones con sistemas externos:
- SINTYS: Sistema de beneficiarios
- RENAPER: Registro de personas
- Salud: Validación de salud
- Manejo de errores y reintentos

### 6. Guías
Guías prácticas divididas en categorías:

#### Guías para Desarrolladores
- Configuración del entorno
- Ejecución de tests
- Debugging
- Creación de módulos y modelos
- Estándares de código
- Despliegue

#### Guías para Usuarios
- Procedimientos de Celiaquía
- Procedimientos de Ver Para Ser Libre

#### Guías de Administración
- Gestión de usuarios y permisos
- Monitoreo del sistema
- Backup y recuperación

#### Solución de Problemas
- Problemas comunes
- Logs y debugging
- Contacto de soporte

## Convenciones

### Nombres de Archivos
- Usar guiones bajos para separar palabras: `crear-modulo.md`
- Nombres descriptivos y en minúsculas
- Evitar caracteres especiales

### Estructura de Documentos
- Encabezado principal con `#`
- Tabla de contenidos para documentos largos
- Secciones con `##` y subsecciones con `###`
- Ejemplos de código en bloques de código
- Enlaces internos a otros documentos

### Actualización
- Indicar fecha de última actualización
- Mantener historial de cambios
- Revisar regularmente la información

## Navegación

- **Home**: Punto de entrada principal
- **Breadcrumbs**: Mostrar ruta actual
- **Enlaces internos**: Usar rutas relativas
- **Índices**: Cada sección tiene un README.md con índice

## Mantenimiento

- Revisar documentación cada mes
- Actualizar cuando hay cambios en el código
- Solicitar feedback de usuarios
- Mantener consistencia en formato y estilo

---

**Última actualización**: Hoy  
**Responsable**: Equipo de Desarrollo
