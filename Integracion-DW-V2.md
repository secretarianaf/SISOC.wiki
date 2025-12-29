# Solicitud de Construcción de Vistas por Programa  
**Data Warehouse: DW_sisoc**

---

## 1. Objetivo del pedido



- Programas actualmente modelados en el DW.  

---

## 2. Alcance general

El pedido se organiza en tres categorías:

- Programas con datos completos en el DW.  
- Programas con datos parciales.  
- Programas inexistentes en el DW.

---

## 4. Vistas solicitadas – Programas modelados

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

### 4.4 Vista Situación de Calle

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



### 4.5 Programa FCH – Formando Capital Humano

**Campos requeridos:**

- Estado en el programa  
- Fecha de registro  
- Último acceso  
- Cursos realizados  
- Fecha de inicio del curso  
- Fecha de fin del curso  
- Certificación  
- Tests realizados  
- Resultados de los tests  
