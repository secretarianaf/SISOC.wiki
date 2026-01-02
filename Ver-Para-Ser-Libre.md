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

### 1. Beneficiario
Persona que accede al programa.

### 2. Prestación
Servicio oftalmológico brindado.

### 3. Proveedor
Entidad que brinda los servicios.

## Procesos de Negocio

1. **Inscripción**: Registro del beneficiario
2. **Validación**: Verificación de elegibilidad
3. **Asignación**: Asignación de proveedor
4. **Prestación**: Realización del servicio
5. **Seguimiento**: Control post-prestación

## Contacto

Para dudas sobre el módulo, contactar con el responsable del programa.
