# Celiaquía

Sistema de gestión de expedientes para el programa de asistencia alimentaria para personas celíacas.

## Descripción General

El módulo de Celiaquía es un sistema completo de gestión de expedientes que maneja el ciclo completo desde la carga de beneficiarios hasta el pago de las prestaciones, incluyendo validaciones técnicas, cruces con organismos externos y gestión de cupos provinciales.

## Estructura del Módulo

**Ubicación**: `apps/celiquia/`

```
celiquia/
├── models.py           # Modelos de datos
├── views.py            # Vistas del módulo
├── urls.py             # Rutas
├── forms.py            # Formularios
├── services/           # Lógica de negocio
├── templates/          # Plantillas HTML
├── static/             # Archivos estáticos
└── tests/              # Pruebas automáticas
```

## Entidades Principales

### 1. Expediente
Contenedor principal que agrupa a todos los ciudadanos de una provincia para un período determinado.

**Estados**:
- CREADO
- PROCESADO
- EN_ESPERA
- ASIGNADO
- PROCESO_DE_CRUCE
- CRUCE_FINALIZADO
- PAGO_ABIERTO
- PAGO_CERRADO
- CONFIRMACION_DE_ENVIO

### 2. ExpedienteCiudadano (Legajo)
Representa la participación de un ciudadano específico en un expediente.

**Estados de Validación**:
- PENDIENTE
- APROBADO
- RECHAZADO
- SUBSANAR
- SUBSANADO

**Resultados de Cruce**:
- SIN_CRUCE
- MATCH
- NO_MATCH

### 3. ProvinciaCupo
Controla los cupos asignados y utilizados por cada provincia.

### 4. PagoExpediente
Gestiona los expedientes de pago mensuales por provincia.

## Procesos de Negocio

### Ciclo de Expediente

1. **Creación**: Se crea un expediente para una provincia
2. **Carga de Ciudadanos**: Se cargan ciudadanos mediante Excel masivo
3. **Validación Técnica**: Revisión de documentación y datos
4. **Cruces**: Se realizan cruces con SINTYS, RENAPER, Salud
5. **Gestión de Cupos**: Se valida disponibilidad de cupos
6. **Generación de Pago**: Se prepara el expediente de pago
7. **Envío**: Se envía a SINTYS para procesamiento
8. **Cierre**: Se cierra el expediente

### Validación Técnica

- Revisión de documentación completa
- Validación de datos personales
- Subsanación de documentos faltantes
- Aprobación o rechazo

### Cruces con Organismos

- **SINTYS**: Cruce principal de beneficiarios
- **RENAPER**: Validación de identidad
- **Salud**: Validación de estado de salud

## Tablas de Base de Datos

Para documentación detallada de todas las tablas, ver: `docs/celiaquia_database_documentation.md`

## Guías Prácticas

- [Crear un Expediente](./Guias/crear-expediente.md)
- [Cargar Ciudadanos Masivamente](./Guias/cargar-ciudadanos.md)
- [Realizar Validación Técnica](./Guias/validacion-tecnica.md)
- [Gestionar Cupos](./Guias/gestionar-cupos.md)
- [Procesar Pagos](./Guias/procesar-pagos.md)

## API

Endpoints disponibles:
- `GET /api/celiquia/expedientes/` - Listar expedientes
- `POST /api/celiquia/expedientes/` - Crear expediente
- `GET /api/celiquia/expedientes/{id}/` - Obtener expediente
- `GET /api/celiquia/legajos/` - Listar legajos
- `POST /api/celiquia/legajos/` - Crear legajo

Para más detalles, consultar la documentación de API en Postman.

## Contacto

- **Tech Lead**: Juani
- **Dueño de GESCOM**: Andy

Para dudas sobre el módulo, contactar con el tech lead o el dueño del módulo.

## Versiones

| Versión | Fecha | Cambios | Estado |
|---------|-------|---------|--------|
| 2.0.0 | 2024-04-05 | [Rediseño de gestión de cupos](./gestion-cupos-v2.md) | En desarrollo |


**Versión actual**: 1.2.0
