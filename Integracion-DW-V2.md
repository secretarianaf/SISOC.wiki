# Solicitud de Construcción de Vistas por Programa  
**Data Warehouse: DW_sisoc**

---

## 1. Objetivo del pedido

El pedido contempla explícitamente:

- Programas actualmente **modelados en el DW**.  
- Programas **no modelados**
- La provisión de un **identificador de ciudadano** que permita la relación directa con el modelo `Ciudadano` del sistema.

---

## 2. Alcance general

El pedido se organiza en tres categorías:

1. **Programas con datos completos en el DW**, para los cuales es posible construir vistas en una primera fase.  
2. **Programas con datos parciales**, cuya vista tendrá un alcance limitado.  


---

## 3. Identificador de Ciudadano y Relación con el Sistema

Dado que el sistema SiSOC cuenta con un modelo propio de ciudadano (`Ciudadano`), se solicita que **todas las vistas por programa incluyan un identificador técnico de ciudadano** que permita la vinculación directa con dicho modelo.

### Identificador requerido

Las vistas deberán incluir obligatoriamente alguno de los siguientes identificadores (en orden de preferencia):

1. **ID interno de ciudadano del DW**  
   - Ejemplo: `ciudadano_key` (proveniente de `DIM_Ciudadanos_Ciudadano`).  
   - Será utilizado como clave técnica principal de integración.

2. **Documento del ciudadano**  
   - Tipo de documento.  
   - Número de documento.  

### Reglas de integración

- El identificador debe ser **estable en el tiempo**.  
- No debe reutilizarse entre personas distintas.  
- Toda vista solicitada en este documento deberá incluir el campo `ciudadano_key` o equivalente.  
- En los casos donde la vista no sea de tipo ciudadano (por ejemplo, institucional), deberá indicarse explícitamente el mecanismo de relación o aclarar que no aplica.

---

## 4. Vistas solicitadas – Programas modelados (Fase 1)

### 4.1 Vista Programa de Acompañamiento Social (PAS)

**Campos requeridos:**

- Estado del programa PAS  
- Fecha de inicio del programa  
- Fecha de baja (si aplica)  
- Motivo de baja  
- Período de liquidación  
- Último período liquidado  
- Monto liquidado  
- Aviso de liquidación  
- Datos del ciudadano:
  - Documento  
  - Nombre  
  - Apellido  
  - Género  
  - Fecha de nacimiento  
- Ubicación:
  - Provincia  
  - Municipio  
  - Localidad  
- Fecha de última actualización  

---

### 4.2 Vista Prestación Alimentar (PA)

**Campos requeridos:**

- Período de liquidación  
- Monto liquidado  
- Tipo de vínculo  
- Estado de la prestación  
- Datos del ciudadano  
- Ubicación  
- Fecha de actualización  

---

### 4.3 Vista Situación de Calle

**Campos requeridos:**

- Fecha de relevamiento  
- Provincia y localidad del operativo  
- Estado del registro  
- Identificación del ciudadano (con o sin DNI)  
- Nivel educativo  
- Condición de discapacidad / CUD  
- Tiempo en situación de calle  
- Motivos declarados  
- Actividad económica  
- Ingresos adicionales  

---

## 5. Programas no modelados – Definición funcional requerida (Fase 2)


### 5.1 Programa FCH – Formando Capital Humano

**Estado actual:**  
El programa no se encuentra modelado en el DW ni se identificaron fuentes integradas.

**Datos requeridos :**

- Estado en el programa  
- Fecha de registro  
- Último acceso  
- Cursos realizados  
- Fecha de inicio del curso  
- Fecha de fin del curso  
- Certificación  
- Tests realizados  
- Resultados de los tests  

---

## 6. Programas contemplados en el Legajo Ciudadano (Roadmap de Integración)

En el marco del documento **“SiSOC – Legajo Ciudadano”**, se deja constancia del orden de integración previsto para los programas dentro del legajo.

### Estado actual

Se encuentran **finalizados los ajustes de los detalles específicos del Legajo Ciudadano**, quedando el modelo preparado para integrar información proveniente del Data Warehouse.

### Orden de integración

1. **PAS – Programa de Acompañamiento Social**  
   - Primer programa a integrarse.  

2. **Prestación Alimentar**  
   - Integración posterior a PAS.  

3. **Alimentar Comunidad**  
   - Programa no identificado actualmente como dominio específico en el DW.  
   - Requiere evaluación de fuente y modelado.  

4. **PNUD tradicional**  
   - Programa no modelado actualmente en el DW.  
   - Requiere confirmación de disponibilidad de datos y esquema de integración.  

