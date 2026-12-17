# Incentives Management

## Contexto
Modernización del aplicativo *legacy* `incentivos` actualmente en producción, para saldar la deuda técnica acumulada y habilitar nuevas funcionalidades solicitadas por el negocio, como mejorar la visibilidad al equipo integrando métricas visuales de cumplimiento en tiempo real mejorando la trazabilidad.

El alcance busca migrar el sistema local hacia una plataforma *cloud* manteniendo la continuidad operativa, mejorando la mantenibilidad e integración del sistema a un proceso eficiente de mejora continua (CI/CD).

## Limitaciones sistema legacy
* **Entorno aislado:** Al funcionar en un entorno local cerrado sin acceso remoto, impide que el administrador supervise el estado y avance de las actividades en tiempo real desde internet.
* **Planificación semanal:** El sistema actual permite la planificación de actividades recurrentes con frecuencia semanal, se requiere agregar capacidad mensual y anual.
* **Ausencia de métricas de cumplimiento:** Carece de indicadores visuales rápidos que permitan evaluar el rendimiento general por día y si las tareas se ejecutaron dentro de los bloques horarios esperados.
* **Falta de trazabilidad en omisiones:** El sistema actual solo persiste las actividades ejecutadas, sin dejar registro de las tareas planificadas que no se realizaron.

## Indicadores

### Indicador actividad
- ✅ Hecha a tiempo: Ejecutada dentro de su bloque horario.
- ☑️ Hecha fuera de tiempo: Ejecutada durante el día, pero fuera de su bloque horario.
- ✖️ No hecha: Actividad planificada que no se ejecutó al cierre del día.

### Indicador actividad (Alternativo)
- 💰 Hecha a tiempo: Ejecutada dentro de su bloque horario.
- 🪙 Hecha fuera de tiempo: Ejecutada durante el día, pero fuera de su bloque horario.
- ✖️ No hecha: Actividad planificada que no se ejecutó al cierre del día.

### Indicador día
- 🌻(Floreció) ; En horario: Se completaron todas las actividades dentro de su bloque horario establecido. (disciplina y excelencia).
- 🌱(Germinó) Fuera de horario : Compromiso cumplido, completadas todas las actividades, con alguna fuera de bloque. (Cumplimiento sobre perfección).
- 🥀(Marchitó) Con margen : Se avanzó con la jornada, quedando alguna actividad pendiente para calibrar en la planificación. (Concientización y progreso).

> ### Indicador mes (sprint 2)
> - 👑(Impecable) Todo en horario : Todo el equipo cumplió el 100% de las tareas en horario. (Máximo estatus y reconocimiento).
> - 🪙(Cumplido) Algo fuera de horario : Se completó todo el trabajo del mes, aunque algún día hubo entregas fuera de horario. (Buen desempeño, meta lograda sin el estatus perfecto).
> - 📝(Observaciones) Con observaciones : Se avanzó con el plan, quedó algún punto no hecho para ajustar en el próximo ciclo si existe patrón. (Enfoque en mejora continua).


## Desktop view

```text
+--------------------------------------------------------------------------------------------------------------+
|  (                                últimos 40 días                                    )  | (ultimos 3 meses)  |
|  🌱🌻🌻🌻🌻🌻(🌻🌻🌻🌻🌻🌻🌻🌻🌻🌱🌻🌻🌻🌻🌱🌻🌻🌻🥀🌻🌻🌻🌻🌻🌻🌻🌱🌻🌻🌻🌻)🌻🌱🥀  |     👑  💎  🪙     |
+--------------------------------------------------------------------------------------------------------------+
|   dom x/xx  |   lun x/xx  |   mar x/xx  |            miércoles x/xx         | jue x/xx | vie x/xx | sáb x/xx |
+-------------+-------------+-------------+-----------------------------------+----------+----------+----------+
| ✅ GOAL (X) | ✅ GOAL (X) | ✅ GOAL (X) | [GOAL (X)]  [GOAL (X)]  (FF)  [+] | GOAL (X) | GOAL (X) | GOAL (X) |
| ✅ GOAL (X) | ✅ GOAL (X) | ✅ GOAL (X) | [GOAL (X)]  [GOAL (X)]  (MM)  [+] | GOAL (X) | GOAL (X) | GOAL (X) |
| ✅ GOAL (X) | ✅ GOAL (X) | ✅ GOAL (X) | [GOAL (X)]  [GOAL (X)]  (JJ)  [+] | GOAL (X) | GOAL (X) | GOAL (X) |
|             | ☑️ GOAL (X) | ☑️ GOAL (X) |                                   | GOAL (X) | GOAL (X) |          |
|             | ☑️ GOAL (X) | ☑️ GOAL (X) | ☑️ GOAL (X)                       | GOAL (X) | GOAL (X) |          |
|             | ☑️ GOAL (X) | ✔️ GOAL (X) | ☑️ GOAL (X)                       |          |          |          |
|             | ✔️ GOAL (X) | ✖️ GOAL (X) | ✔️ GOAL (X)                       |          |          |          |
+-------------+-------------+-------------+-----------------------------------+----------+----------+----------+
```

## Mobile view
```text
+------------------------------------+
|  <       últimos   40  días     >  |
|  <       ultimos    3  meses    >  |
+------------------------------------+
|           wednesday 4/11           |
+------------------------------------+
| [GOAL (X)]  [GOAL (X)]  (FF)  [+]  |
| [GOAL (X)]  [GOAL (X)]  (MM)  [ ]  |
| [GOAL (X)]  [GOAL (X)]  (JJ)  [ ]  |
|                                    |
| ☑️ GOAL (X)                        |
| ☑️ GOAL (X)                        |
| ✔️ GOAL (X)                        |
+------------------------------------+
```
