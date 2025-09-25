# Cálculo de Velocidad del Equipo por semana

Este documento detalla el cálculo de la capacidad y la velocidad de nuestro equipo de desarrollo para una semana.

---

## Capacidad del Equipo en Horas

La **capacidad** es el total de horas productivas que el equipo puede dedicar al trabajo por semana. Se calcula multiplicando el número de desarrolladores por las horas de enfoque que cada uno puede dedicar por semana.

| Parámetro | Valor | Descripción |
| --- | --- | --- |
| **Nº de Desarrolladores** | 4 | Total de ingenieros en el equipo. |
| **Horas de Enfoque por Semana**| 12 | Horas productivas por desarrollador, excluyendo reuniones y ceremonias. |

### Fórmula de Capacidad
Para obtener la capacidad total del equipo en horas, usamos la siguiente fórmula:

`Capacidad Total (horas) = (Nº de Desarrolladores) × (Horas de Enfoque por Semana)`

### Cálculo

Aplicando nuestros datos a la fórmula:

`48 horas = 4 Desarrolladores × 12 Horas`

La capacidad total del equipo para una semana es de **48 horas**.

---

### Desglose de la Historia de Usuario Base

La estimación de 9 horas se obtiene de la suma de todas las actividades técnicas necesarias para completar la historia "Crear un producto individualmente":

| ID | Actividad | Horas Estimadas |
| --- | --- | --- |
| 1 | Crear ítem en el sidebar | 0.5 |
| 2 | Crear tabla en la base de datos | 1.0 |
| 3 | Crear formulario para el producto | 2.5 |
| 4 | Crear servicio backend para agregar producto | 2.0 |
| 5 | Realizar pruebas unitarias | 1.0 |
| 6 | Realizar pruebas funcionales | 1.0 |
| 7 | Documentar funcionalidad | 0.5 |
| **Total** | | **8.5 Horas** |

A partir de esta base, podemos calcular un promedio de horas por punto:

```
Promedio Horas / Punto  
8.5 Horas / 3 Puntos  
≈ 2.833 Horas por Punto
```

---

## Velocidad de la semana en Puntos de Historia

La **velocidad** es la cantidad de Puntos de Historia (*Story Points*) que el equipo pronostica que puede completar durante una semana. Es la métrica clave para la planificación a largo plazo.

Para determinar la velocidad final por semana, dividimos la capacidad total del equipo entre el costo en horas de un solo punto de historia. Solo consideramos el número entero del resultado, ya que únicamente podemos comprometernos a completar historias enteras.

```
(48 Horas - 2 Horas otras actividades) ÷ (8.5 Horas / 3 Puntos)
= 16.3352 Puntos
≈ 16 Puntos
```

| Métrica | Valor |
| --- | --- |
| Velocidad por semana | 16 Puntos |

Esta velocidad de **16 puntos** es el objetivo que el equipo se compromete a entregar durante una semana, utilizando su capacidad de **48 horas**.

---

## Resumen General

| Concepto | Valor Total |
| --- | --- |
| **Total Horas Asignadas** | 48 horas |
| **Velocidad por semana** | **16 Puntos de Historia** |