# Incentives Management

## Contexto
Modernización del aplicativo *legacy* `incentivos` actualmente en producción, para saldar la deuda técnica acumulada y habilitar nuevas funcionalidades solicitadas por el negocio, como mejorar la visibilidad al equipo integrando métricas visuales de cumplimiento en tiempo real mejorando la trazabilidad.

El alcance busca migrar el sistema local hacia una plataforma *cloud* manteniendo la continuidad operativa, mejorando la mantenibilidad e integración del sistema a un proceso eficiente de mejora continua (CI/CD).


## Limitaciones sistema legacy
* **Entorno aislado:** Al funcionar en un entorno local cerrado sin acceso remoto, impide que el administrador supervise el estado y avance de las actividades en tiempo real desde internet.
* **Planificación semanal:** El sistema actual permite la planificación de actividades recurrentes con frecuencia semanal, se requiere agregar capacidad mensual y anual.
* **Ausencia de métricas de cumplimiento:** Carece de indicadores visuales rápidos que permitan evaluar el rendimiento general por día y si las tareas se ejecutaron dentro de los bloques horarios esperados.
* **Falta de trazabilidad en omisiones:** El sistema actual solo persiste las actividades ejecutadas, sin dejar registro de las tareas planificadas que no se realizaron.


## Requerimientos (Versión LOCAL)
| ID / Código / Nombre | Descripción / Regla de negocio | Actual (Legacy) | Nuevo |
| :--- | :--- | :--- | :--- |
| **FR-01** / Planificación semanal | **Actividades semanales**: especifica días, bloque y valores. Al clicarla se muestra en hechas. | ✅ | ✅ |
| **FR-02** / Planificación anual | **Actividades anuales**: especifica meses, días y valores. Al clicarla se muestra en hechas. (12 meses=mensual) | ❌ | ✅ |
| **FR-03** / Planificación adicional | **Actividades adicionales**: especifica valor. Al clicarla se muestra en hechas y no desaparece. | ✅ | ✅ |
| **FR-04** / Planificación extra | **Actividades extra**: especifica valor. Pool global. Al clicarla se muestra en hechas y desaparece para todos. | ❌ | ✅ |
| **FR-05-old** / Semana actual (legacy) | Tabla ancho completo de semana actual con días y actividades, desde el domingo hasta día actual. Revertir a PENDING al borrar LOG. | ✅ | ❌ |
| **FR-05** / Semana actual | Tabla con ancho completo de semana actual con días y actividades, desde el domingo hasta el sábado. | ❌ | ✅ |
| **FR-06-old** / Componente actividades `día` (legacy) | Pasado: `hechas`; actual(btn): `planificadas` (no hechas), `botón más` y `hechas`. | ✅ | ❌ |
| **FR-06** / Componente actividades `día` | Pasado: `hechas` y `no hechas`; actual(btn): * `planificadas` (no hechas), `+MÁS` y `hechas`; futuro: `planificadas`. | ❌ | ✅ |
| **FR-07** / Actividades `planificadas` | Render GOALS semanal/anual de HOY como botón rainbow, agrupa X USER, clic pasa a `hechas` | ❌ | ✅ |
| **FR-08** / Mínimo extra | Configura n de actividades extra que USER debe realizar al día, excepto si es día libre. Vale 0, podrá ser 1. No genera NOT_DONE. | ❌ | ✅ |
| **FR-09** / Actividades extra | Renderiza max(0, min(minExtra − extraUserDoneToday, goalExtraPending)) boton/es que diga "Extra" con las actividades, clic abre popup +MAS. | ✅ | ✅ |
| **FR-10-old** / Totales (legacy) | Muestra los montos totales y directos; del mes anterior, semana anterior y semana actual. | ✅ | ❌ |
| **FR-10** / Totales (new) | Muestra totales (EarnedAmount) SOLO de mes "anterior" y "actual" (en curso), del usuario, dentro de popup +MÁS de cada usuario. | ❌ | ✅ |
| **FR-11** / Botón día libre | Protege racha, oculta HOY botones de actividades planificadas y EXTRA, no afecta +MÁS, mantiene LOGS. Eliminarlo muestra las ocultas de nuevo. | ❌ | ✅ |
| **FR-12** / Estado actividad | Muestra emoji según estado de la actividad `hecha a tiempo`, `hecha fuera de tiempo` o `no hecha`. | ❌ | ✅ |
| **FR-13** / Materialización | **`catchUpIdempotent(n)` (carga, `visibilitychange`, refresh, start/end, clic): genera `NOT_DONE` y `STATUS#TEAM` n días atrás. Día nuevo: clic solo re-renderiza. | ❌ | ✅ |
| **FR-14** / NOT_DONE | (idempotente) Genera NOT_DONE si no existe para GOALS (WEEKLY/ANNUAL ACTIVE) no hechos, excluye GOALS de USERS con **DAY_OFF, excluye ADDITIONAL/EXTRA. | ❌ | ✅ |
| **FR-15** / STATUS#TEAM | (idempotente) Genera STATUS#TEAM (si NOT_DONE>0 PARTIAL;sino si OUT_OF_TIME>0 ALL_DONE;sino ALL_DONE_ON_TIME), . | ❌ | ✅ |
| **FR-16** / Área estado día | Muestra emoji segun Status de los últimos 40 días de STATUS#TEAM, para ver mes anterior completo en el inicio del mes nuevo. WRAP en movil. | ❌ | ✅ |
| **FR-17** / Tooltip estado día | Muestra Tooltip con fecha formato DD/MM y tag Floreció/Germinó/Marchitó. | ❌ | ✅ |
| **FR-18** / Tooltip actividad hecha | Muestra tooltip con tag (según State) + HORA (CompletedAt) + EarnedAmount. | ❌ | ✅ |
| **FR-19** / Tooltip actividad no hecha | Muestra tooltip con lo que no se ganó: tag (según State) + LostAmount (Amount ó Amounts.onTime) + Description. | ❌ | ✅ |
| **FR-20** / Tooltip actividad planificada | Muestra * tooltip con (TimeBlock.start-TimeBlock.end) + Description + (Amount ó Amounts.onTime). | ❌ | ✅ |
| **FR-21** / Icono eliminar | Icono "basurero" junto a cada actividad hecha HOY (LOG), además si es GOAL#EXTRA cambia Status de DONE a PENDING nuevamente. | ❌ | ✅ |

*cuando exista TimeBlock.start: botón aria-disabled="true" (para conservar tooltip), frenado por js. Agrega "Disponible en {X}" al tooltip.
*permitir clic tras TimeBlock.end registrando OUT_OF_TIME.

**DAY_OFF solo aplica a hoy (sin mutar STATUS#TEAM previos).
**Setear catchUpIdempotent(3) porque solo por seguridad se comprueben los ultimos 3 días previos.
**Ya hay datos generados y la app se autoejecuta y actualiza en cada clic.

### Estado de log de actividad (Log Status): aplica por usuario
- ON_TIME (emoji:✅. tag: Hecha a tiempo) : Disciplina y precisión. Ejecutada dentro de su bloque horario. (entre start y end inclusive)
- OUT_OF_TIME (emoji:☑️. tag: Hecha fuera de tiempo) : Cumplimiento y compromiso. Ejecutada durante el día, pero fuera de su bloque horario.
- NOT_DONE (emoji:✖️. tag: No hecha) : Trazabilidad y ajuste. Actividad planificada no ejecutada al cierre del día.


### Estado día (Day Status): aplica a todo el equipo no por usuario

**si NOT_DONE>0: PARTIAL;sino si OUT_OF_TIME>0: ALL_DONE;sino: ALL_DONE_ON_TIME**
- ALL_DONE_ON_TIME (emoji: 🌻. tag: Floreció) : Disciplina y excelencia. Todas completadas en horario, dentro de su bloque establecido (ó todos DAY_OFF ó día sin atreas).
- ALL_DONE (emoji: 🌱. tag: Germinó) : Cumplimiento y compromiso. Todas completadas, alguna fuera de bloque establecido.
- PARTIAL (emoji: 🥀. tag: Marchitó) : Concientización y progreso : Se avanzó quedando alguna pendiente, calibrar planificación.


### Estado actividad extra (EXTRA)
-PENDING : Planificada, aún no ejecutada.
-DONE : Ejecutada ON_TIME.


## Wireframe prototipo LOCAL
Observaciones:
-Sin scroll de página.
-la pantalla debe tener 2 zonas: superior y central.
-superior: área de estado día (últimos 40 días, fondo gris mes impar).
-central: tabla con ancho completo de la semana actual (domingo a sábado) y sus actividades.
-Diseño responsivo, adaptable a escritorio y móvil.
-Móvil: mostrar solo el día activo, navegando entre días mediante swipe discreto o botones anterior/siguiente.
-Móvil tooltip: mostrar en pulsación larga (sin interferir con el clic de completar).
-visibilitychange + refresh cada 5 min (12/hora, 288/día).


```text
+-----------------------------------------------------------------------------------------------------------+
|  🥀🌱🌻🌻🌻🌻*🌻🌻🌻🌻🌻🌻🌻🌻🌻🌱🌻🌻🌻🌻🌱🌻🌻🌻🌱🌻🌻🌻🌻🌻🌻🌻🌱🌻🌻🌻🌻*🌻🌱🌻                    |<-Área estado día últimos 40. Wrap en mobile. (*fondo gris mes impar)
+-----------------------------------------------------------------------------------------------------------+

+-----------------------------------------------------------------------------------------------------------+
|   dom x/xx  |   lun x/xx  |   mar x/xx  |  *          miércoles x/xx     | jue x/xx | vie x/xx | sáb x/xx |
+-------------+-------------+-------------+--------------------------------+----------+----------+----------+
| ✅ GOAL (X) | ✅ GOAL (X) | ✅ GOAL (X) | [GOAL (X)] [GOAL (X)] [+MÁS]   | GOAL (X) | GOAL (X) | GOAL (X) |
|             | ☑️ GOAL (X) | ☑️ GOAL (X) |                                | GOAL (X) | GOAL (X) |          |
|             | ☑️ GOAL (X) | ☑️ GOAL (X) | ☑️ GOAL (X)                    |          |          |          |
|             | ☑️ GOAL (X) | ✖️ GOAL (X) | ☑️ GOAL (X)                    |          |          |          |
+-------------+-------------+-------------+--------------------------------+----------+----------+----------+
*columna de "hoy" se ensancha como en el wireframe para albergar botones GOAL, botones EXTRA (según config) y botón +MÁS (por cada uno).
```

### Actividades componente `día`:
```text
[GOAL (U1)] [GOAL (U1)]   <-Lista de botones/actividades diarias + anuales
[GOAL (U1)] [GOAL (U1)]
[GOAL (U1)] [+MÁS]     <-Botón +MÁS -por usuario- para ver todas las actividades adicionales del usuario y extra que son para todos los usuarios.

[GOAL (U2)] [GOAL (U2)] [+MÁS]

[GOAL (U3)] [GOAL (U3)] [+MÁS]
```

### POPUP +MÁS (CON CONTEXTO DEL USUARIO)
```text
[DÍA LIBRE] [BOTÓN CERRAR POPUP]

[GOAL (X)] [GOAL (X)]  <-Lista de botones/actividades EXTRA (rainbow colores invertidos), si hay.
[GOAL (X)] [GOAL (X)]
[GOAL (X)]

[GOAL (X)] [GOAL (X)]  <-Lista de botones/actividades ADDITIONAL, si hay para usuario.
[GOAL (X)] [GOAL (X)]

Noviembre N.NNN · Diciembre N.NNN  <-Totales mes anterior y mes actual en curso, con contexto del usuario.
```


### EFECTOS DE DÍA (inicio de jornada ó inicio de primera actividad diurna/matutina)
1. **Enero:** 🍉 lluvia de sandías
2. **Febrero:** 🍦 lluvia de helados
3. **Marzo:** 🍂 (lluvia de) "hojas de otoño" (mantener efecto original intacto)
4. **Abril:** 📚 lluvia de libros
5. **Mayo:** 🌷 lluvia de tulipanes
6. **Junio:** ☂️ lluvia de paraguas de colores
7. **Julio:** ☕ lluvia de cafés
8. **Agosto:** 🐱 lluvia de gatos
9. **Septiembre:** 🌼 lluvia de flores
10. **Octubre:** 🌸 lluvia de "pétalos de cerezo" (mantener efecto original intacto)
11. **Noviembre:** 🍓 lluvia de frutillas
12. **Diciembre:** ☀️ lluvia de soles
13. **Confetis:** 🎊 lluvia de confetis

-configuración: al marcar la primera actividad del dia, se debe configurar una hora maxima para la que se lanza el efecto que inicia el día, por ej "HoraMaximaParaElEfectoDeInicioDeLaJornada" pero mas breve , compacto y en ingles como toda la configuracion.


### EFECTOS DE NOCHE (inicio horario vespertino, cernano a hora dorada hora azul)
- fuegos artificiales + estrellas ó luciernagas
-configuracion por usuario:
  -hora de inicio que comienza a lanzarse un fuego por actividad completada, algo como "FireStartAt=20", sugerir nombres de configuracion mas apropiados. con delay en ms.
  -cantidad fuegos Adicionales por cumplimiento del día, al terminar actividades del día: todo a tiempo=3, algo no a tiempo=1, algo no hecho=0, con delay por ej: "delay=1000" (para que no se solape con el por actividad).
  -cantidad de fuegos Adicionales por Racha: 1 fuego artificial por cada día de racha, ej: si hay 2 día todo a tiempo y hoy tb serian 3. con su delay posibilidad de configurar un tiempo de delay.



## Modelado Objetos - EJEMPLOS

FR-01: Actividad Semanal (especifica bloque hora local, días y montos): GOAL#<GoalType>#<GoalId> y USER#<UserId> (omitir rango horario si falta algún dato de TimeBlock)
```
{
  "PK": "USER#U1",
  "SK": "GOAL#WEEKLY#a1b2c3",
  "Name": "Deep Work",
  "Description": "Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.",
  "TimeBlock": { "start": "09:30", "end": "13:30" },
  "Schedule": {
    "days": ["SU", "MO", "TU", "WE", "TH", "FR", "SA"]
  },
  "Amounts": { "onTime": 3000, "outOfTime": 1000 },
  "Status": "ACTIVE"
}
```

FR-02: Actividad Anual, especifica meses, días y montos, muestra en todas las combinaciones, si fecha no existe ej 31-feb no se muestra, (siempre ON_TIME sin TimeBlock): GOAL#<GoalType>#<GoalId> y USER#<UserId>
```
{
  "PK": "USER#U1",
  "SK": "GOAL#ANNUAL#d4e5f6",
  "Name": "Cierre trimestral",
  "Description": "Cierre trimestral con evaluación de estados financieros y desempeño",
  "Schedule": {
    "months": [1, 4, 7, 10],
    "daysOfMonth": [10, 15]
  },
  "Amount": 30000,
  "Status": "ACTIVE"
}
```

FR-03: Actividad Adicional, especifica monto (siempre ON_TIME sin TimeBlock): GOAL#<GoalType>#<GoalId> y USER#<UserId>
```
{
  "PK": "USER#U1",
  "SK": "GOAL#ADDITIONAL#g7h8i9j0",
  "Name": "Compras pro-objetivos",
  "Description": "Compras de insumos y materiales para cumplir objetivos",
  "Amount": 5000,
  "Status": "ACTIVE"
}
```

FR-04: Actividad Extra, especifica montos (siempre ON_TIME sin TimeBlock): KANBAN#GLOBAL GOAL#<GoalType>#<GoalId> y KANBAN= Actividad global para todos los usuarios, desaparece a todos tras completarse.
```
{
  "PK": "KANBAN#GLOBAL",
  "SK": "GOAL#EXTRA#j1k2l3M4",
  "Name": "Adquirir CCTV",
  "Description": "Seleccionar y comprar DVR y cámaras compatibles con Home Assistant",
  "Amount": 15000,
  "Status": "PENDING"
}
```


FR-08 / FR-09: Configuración de mínimo de incentivo extra (hora local): USER#<UserId> CONFIG#SETTINGS
```
{
  "PK": "USER#U1",
  "SK": "CONFIG#SETTINGS",
  "DailyQuota": {
    "minExtra": 0
  },
  "UpdatedAt": "2026-12-15T20:00:00.000"
}
```


FR-11: Log día libre (day off): USER#<UserId> LOG#<day>#DAY_OFF (se muestra junto con las actividades hechas ya que tiene la misma estructura que un LOG)
```
{
  "PK": "USER#U1",
  "SK": "LOG#2026-04-21#DAY_OFF",
  "Status": "DAY_OFF",
  "CreatedAt": "2026-04-21T13:13:13"
}
```

FR-12 / FR-08: Log de actividad ON_TIME (hora local): USER#<UserId> LOG#<date>#<GoalId>#<random> (sufijo nanoid(8) solo ADDITIONAL, porque no se ocultan al hacerlas puede repetir)
```
{
  "PK": "USER#U1",
  "SK": "LOG#2026-04-21#g7h8i9j0#x0y1z2a3",
  "GoalSK": "GOAL#ADDITIONAL#g7h8i9j0",
  "Name": "Compras pro-objetivos",
  "Description": "Compras de insumos y materiales para cumplir objetivos.",
  "Status": "ON_TIME",
  "EarnedAmount": 5000,
  "CompletedAt": "2026-04-21T13:13:13.000"
}
```

FR-12 / FR-08: Log de actividad NOT_DONE (hora local): USER#<UserId> LOG#<date>#<GoalId> (sufijo nanoid(8) solo ADDITIONAL, porque no se ocultan al hacerlas puede repetir)
```
{
  "PK": "USER#U1",
  "SK": "LOG#2026-10-15#d4e5f6g7",
  "GoalSK": "GOAL#ANNUAL#d4e5f6g7",
  "Name": "Cierre trimestral",
  "Description": "Cierre trimestral con evaluación de estados financieros y desempeño",
  "Status": "NOT_DONE",
  "LostAmount": 30000
}
```

FR-13: Log de sistema representa Status Day segun regla de negocio (hora y día local): STATUS#TEAM DAILY#<date>
```
{
  "PK": "STATUS#TEAM",
  "SK": "DAILY#2026-04-21",
  "Status": "ALL_DONE_ON_TIME"
}
```
