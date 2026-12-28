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

## JSON MOOCK DYNAMODB
const MOCK_INCENTIVES_TABLE = [
{"PK":"USER#U1","SK":"CONFIG#SETTINGS","DailyQuota":{"minExtra":0},"UpdatedAt":"2026-12-15T20:00:00.000"},
{"PK":"USER#U1","SK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","TimeBlock":{"start":"09:30","end":"13:30"},"Schedule":{"days":["SU","MO","TU","WE","TH","FR","SA"]},"Amounts":{"onTime":3000,"outOfTime":1000},"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","TimeBlock":{"start":"08:00","end":"10:00"},"Schedule":{"days":["MO","TU","WE","TH","FR","SA"]},"Amounts":{"onTime":2000,"outOfTime":800},"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","TimeBlock":{"start":"21:00","end":"23:00"},"Schedule":{"days":["SU","TU","TH","SA"]},"Amounts":{"onTime":1500,"outOfTime":500},"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","TimeBlock":{"start":"15:00","end":"18:00"},"Schedule":{"days":["MO","WE","FR"]},"Amounts":{"onTime":2500,"outOfTime":1000},"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","TimeBlock":{"start":"12:00","end":"14:00"},"Schedule":{"days":["MO","TH"]},"Amounts":{"onTime":2000,"outOfTime":800},"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#WEEKLY#73vdpm4m","Name":"Planificar semana","Description":"Definir prioridades y turnos.","TimeBlock":{"start":"18:00","end":"20:00"},"Schedule":{"days":["SU"]},"Amounts":{"onTime":4000,"outOfTime":1500},"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ANNUAL#y1mz2czg","Name":"Cierre trimestral","Description":"Cierre trimestral con evaluación de estados financieros y desempeño","Schedule":{"months":[1,4,7,10],"daysOfMonth":[10,15]},"Amount":30000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ANNUAL#0sfh5k6l","Name":"Cobro de arriendos","Description":"Revisar y gestionar cobros del mes.","Schedule":{"months":[1,2,3,4,5,6,7,8,9,10,11,12],"daysOfMonth":[5]},"Amount":10000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ANNUAL#h74rticl","Name":"Conciliar cuentas","Description":"Cuadrar ingresos y gastos del mes.","Schedule":{"months":[1,2,3,4,5,6,7,8,9,10,11,12],"daysOfMonth":[23]},"Amount":8000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ANNUAL#7b4n7hzy","Name":"Revisar contratos","Description":"Vencimientos y renovaciones.","Schedule":{"months":[3,6,9,12],"daysOfMonth":[1]},"Amount":15000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ANNUAL#4lt3u769","Name":"Declaración de renta","Description":"Preparar y enviar la declaración anual.","Schedule":{"months":[4],"daysOfMonth":[20]},"Amount":25000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ANNUAL#xk9fu1zp","Name":"Balance día 31","Description":"Solo aparece en meses que tienen día 31.","Schedule":{"months":[1,2,3,4,5,6,7,8,9,10,11,12],"daysOfMonth":[31]},"Amount":12000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ADDITIONAL#93543han","Name":"Compras pro-objetivos","Description":"Compras de insumos y materiales para cumplir objetivos","Amount":5000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ADDITIONAL#m6vbw05u","Name":"Atender visita","Description":"Mostrar habitación a un interesado.","Amount":4000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ADDITIONAL#kmrz0lxd","Name":"Firmar contrato","Description":"Preparar y firmar un contrato nuevo.","Amount":8000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ADDITIONAL#xjoh4t96","Name":"Atender urgencia","Description":"Resolver un imprevisto.","Amount":6000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ADDITIONAL#0e18b0w4","Name":"Trámite presencial","Description":"Gestión fuera de casa.","Amount":5000,"Status":"ACTIVE"},
{"PK":"USER#U1","SK":"GOAL#ADDITIONAL#feb57y1s","Name":"Renovar fotos","Description":"Tomar y publicar fotos nuevas.","Amount":3000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"CONFIG#SETTINGS","DailyQuota":{"minExtra":1},"UpdatedAt":"2026-12-15T20:00:00.000"},
{"PK":"USER#U2","SK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","TimeBlock":{"start":"09:00","end":"12:00"},"Schedule":{"days":["MO","TU","WE","TH","FR","SA"]},"Amounts":{"onTime":3000,"outOfTime":1000},"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","TimeBlock":{"start":"19:00","end":"21:00"},"Schedule":{"days":["SU","TU","TH"]},"Amounts":{"onTime":1000,"outOfTime":500},"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","TimeBlock":{"start":"10:00","end":"14:00"},"Schedule":{"days":["WE","SA"]},"Amounts":{"onTime":4000,"outOfTime":1500},"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","TimeBlock":{"start":"14:00","end":"17:00"},"Schedule":{"days":["MO","FR"]},"Amounts":{"onTime":2000,"outOfTime":800},"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","TimeBlock":{"start":"16:00","end":"18:00"},"Schedule":{"days":["FR"]},"Amounts":{"onTime":2000,"outOfTime":800},"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","TimeBlock":{"start":"21:00","end":"23:30"},"Schedule":{"days":["SU","MO","TU","WE","TH","FR","SA"]},"Amounts":{"onTime":1000,"outOfTime":300},"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ANNUAL#18m7zgi2","Name":"Limpiar vidrios","Description":"Ventanas interiores y exteriores.","Schedule":{"months":[1,2,3,4,5,6,7,8,9,10,11,12],"daysOfMonth":[1,16]},"Amount":8000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ANNUAL#tj1ymd14","Name":"Cambiar ropa de cama","Description":"Recambio general.","Schedule":{"months":[1,2,3,4,5,6,7,8,9,10,11,12],"daysOfMonth":[7,22]},"Amount":7000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ANNUAL#51kgu2y0","Name":"Limpiar refrigerador","Description":"Vaciar, limpiar y descartar vencidos.","Schedule":{"months":[1,2,3,4,5,6,7,8,9,10,11,12],"daysOfMonth":[12,26]},"Amount":5000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ANNUAL#gk5pzq8t","Name":"Preparar Navidad","Description":"Decoración y orden especial.","Schedule":{"months":[12],"daysOfMonth":[23,24]},"Amount":15000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ANNUAL#uz475zb2","Name":"Lavar cortinas","Description":"Desmontar, lavar y colgar.","Schedule":{"months":[3,9,12],"daysOfMonth":[15]},"Amount":12000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ANNUAL#sbpjhpzc","Name":"Revisión bisiesta","Description":"Solo aparece en años bisiestos.","Schedule":{"months":[2],"daysOfMonth":[29]},"Amount":10000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ADDITIONAL#s15h3n3t","Name":"Aseo por salida","Description":"Dejar lista una habitación desocupada.","Amount":7000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ADDITIONAL#e3cg5rz3","Name":"Lavado extra","Description":"Carga fuera de lo planificado.","Amount":3000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ADDITIONAL#o9rim1g4","Name":"Comprar insumos","Description":"Reponer artículos de aseo.","Amount":2000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ADDITIONAL#zxi523u0","Name":"Recibir encomienda","Description":"Recibir y avisar al destinatario.","Amount":1000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ADDITIONAL#i3rmza2f","Name":"Apoyar mudanza","Description":"Ayuda en ingreso o salida.","Amount":5000,"Status":"ACTIVE"},
{"PK":"USER#U2","SK":"GOAL#ADDITIONAL#n7g6gozk","Name":"Ordenar cocina","Description":"Orden fuera de turno.","Amount":2000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"CONFIG#SETTINGS","DailyQuota":{"minExtra":0},"UpdatedAt":"2026-12-15T20:00:00.000"},
{"PK":"USER#U3","SK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","TimeBlock":{"start":"07:00","end":"09:00"},"Schedule":{"days":["SU","MO","TU","WE","TH","FR","SA"]},"Amounts":{"onTime":1000,"outOfTime":500},"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","TimeBlock":{"start":"10:00","end":"12:00"},"Schedule":{"days":["MO","WE","FR"]},"Amounts":{"onTime":3000,"outOfTime":1000},"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","TimeBlock":{"start":"22:00","end":"23:30"},"Schedule":{"days":["SU","TH"]},"Amounts":{"onTime":2000,"outOfTime":800},"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","TimeBlock":{"start":"11:00","end":"13:00"},"Schedule":{"days":["SA"]},"Amounts":{"onTime":3500,"outOfTime":1500},"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","TimeBlock":{"start":"18:00","end":"20:00"},"Schedule":{"days":["TU","TH"]},"Amounts":{"onTime":2500,"outOfTime":1000},"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","TimeBlock":{"start":"15:00","end":"17:00"},"Schedule":{"days":["TU","SA"]},"Amounts":{"onTime":2000,"outOfTime":800},"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ANNUAL#ux14wdmx","Name":"Limpiar filtros","Description":"Campana y lavadora.","Schedule":{"months":[1,2,3,4,5,6,7,8,9,10,11,12],"daysOfMonth":[3]},"Amount":5000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ANNUAL#fzke0h0a","Name":"Mantención calefont","Description":"Coordinar servicio técnico.","Schedule":{"months":[4,10],"daysOfMonth":[12]},"Amount":20000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ANNUAL#ysfj2kim","Name":"Podar árboles","Description":"Poda y retiro de ramas.","Schedule":{"months":[6,11],"daysOfMonth":[14]},"Amount":18000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ANNUAL#dk1gyv9r","Name":"Revisar extintores","Description":"Carga y vigencia.","Schedule":{"months":[6,12],"daysOfMonth":[18]},"Amount":15000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ANNUAL#p9xjuatj","Name":"Fumigar","Description":"Control de plagas.","Schedule":{"months":[3,9,11],"daysOfMonth":[20]},"Amount":12000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ANNUAL#0tz6p1yp","Name":"Inventario anual","Description":"Muebles y equipos.","Schedule":{"months":[12],"daysOfMonth":[23]},"Amount":30000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ADDITIONAL#qfl4tl0z","Name":"Reparación menor","Description":"Arreglo no planificado.","Amount":6000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ADDITIONAL#zpfi6ov6","Name":"Cambiar ampolletas","Description":"Reponer luces quemadas.","Amount":1500,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ADDITIONAL#24syzt4c","Name":"Destapar desagüe","Description":"Lavaplatos o ducha.","Amount":5000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ADDITIONAL#0ze8aw2e","Name":"Recibir técnico","Description":"Acompañar una visita técnica.","Amount":3000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ADDITIONAL#94qo0nkg","Name":"Comprar en ferretería","Description":"Repuestos y materiales.","Amount":2000,"Status":"ACTIVE"},
{"PK":"USER#U3","SK":"GOAL#ADDITIONAL#ekibcln7","Name":"Retocar pintura","Description":"Muros y marcos.","Amount":8000,"Status":"ACTIVE"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#e138nl2q","Name":"Adquirir CCTV","Description":"Seleccionar y comprar DVR y cámaras compatibles con Home Assistant","Amount":15000,"Status":"PENDING"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#324nkacr","Name":"Instalar detectores de humo","Description":"Comprar e instalar en pasillos.","Amount":12000,"Status":"DONE"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#bxeh1jic","Name":"Manual de residentes","Description":"Documentar normas y datos útiles.","Amount":10000,"Status":"PENDING"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#778vo8gq","Name":"Automatizar luces","Description":"Sensores para pasillos.","Amount":15000,"Status":"PENDING"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#y7820mni","Name":"Cotizar seguro","Description":"Comparar tres seguros del inmueble.","Amount":8000,"Status":"PENDING"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#cs6n9qft","Name":"Mejorar WiFi","Description":"Eliminar zonas sin señal.","Amount":10000,"Status":"PENDING"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#iiiotv9q","Name":"Rotular tablero","Description":"Etiquetar circuitos eléctricos.","Amount":6000,"Status":"DONE"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#c3z9d5x9","Name":"Reorganizar bodega","Description":"Estantes y descarte.","Amount":9000,"Status":"PENDING"},
{"PK":"KANBAN#GLOBAL","SK":"GOAL#EXTRA#phbddhrp","Name":"Completar botiquín","Description":"Reponer faltantes y vencidos.","Amount":5000,"Status":"DONE"},
{"PK":"USER#U1","SK":"LOG#2026-10-24#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-24T09:44:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-24#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-24T13:23:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-24#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-10-24T22:51:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-25#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-25T09:35:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-25#xjoh4t96#eh3qv6ie","GoalSK":"GOAL#ADDITIONAL#xjoh4t96","Name":"Atender urgencia","Description":"Resolver un imprevisto.","Status":"ON_TIME","EarnedAmount":6000,"CompletedAt":"2026-10-25T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-25#73vdpm4m","GoalSK":"GOAL#WEEKLY#73vdpm4m","Name":"Planificar semana","Description":"Definir prioridades y turnos.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-10-25T18:03:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-25#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-10-25T22:57:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-26#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-26T08:09:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-26#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-26T09:48:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-26#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-26T12:23:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-26#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-10-26T16:27:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-27#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-27T08:22:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-27#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-27T10:01:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-27#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-10-27T21:29:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-28#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-28T08:35:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-28#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-28T10:14:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-28#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-10-28T16:53:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-29#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-29T10:27:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-29#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-29T13:02:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-29#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"OUT_OF_TIME","EarnedAmount":500,"CompletedAt":"2026-10-29T23:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-29#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U1","SK":"LOG#2026-10-30#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-30T09:01:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-30#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-30T10:40:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-30#kmrz0lxd#fqu9q976","GoalSK":"GOAL#ADDITIONAL#kmrz0lxd","Name":"Firmar contrato","Description":"Preparar y firmar un contrato nuevo.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-10-30T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-30#kmrz0lxd#xhvsil2c","GoalSK":"GOAL#ADDITIONAL#kmrz0lxd","Name":"Firmar contrato","Description":"Preparar y firmar un contrato nuevo.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-10-30T16:45:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-30#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-10-30T17:19:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-31#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-31T09:14:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-31#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-31T10:53:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-31#xk9fu1zp","GoalSK":"GOAL#ANNUAL#xk9fu1zp","Name":"Balance día 31","Description":"Solo aparece en meses que tienen día 31.","Status":"ON_TIME","EarnedAmount":12000,"CompletedAt":"2026-10-31T12:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-10-31#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-10-31T22:21:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-02#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-02T09:40:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-02#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-02T11:19:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-02#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-02T13:54:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-02#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-02T17:58:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-03#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-03T09:53:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-03#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-03T11:32:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-03#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-03T23:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-04#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-04T08:05:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-04#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-04T11:45:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-04#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-04T15:23:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-04#m6vbw05u#1rtsv8xl","GoalSK":"GOAL#ADDITIONAL#m6vbw05u","Name":"Atender visita","Description":"Mostrar habitación a un interesado.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-04T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-05#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-05T08:18:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-05#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-05T11:58:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-05#0sfh5k6l","GoalSK":"GOAL#ANNUAL#0sfh5k6l","Name":"Cobro de arriendos","Description":"Revisar y gestionar cobros del mes.","Status":"ON_TIME","EarnedAmount":10000,"CompletedAt":"2026-11-05T13:12:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-05#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-05T21:25:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-05#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U1","SK":"LOG#2026-11-06#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-06T08:31:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-06#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-06T12:11:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-06#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-06T15:49:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-07#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"OUT_OF_TIME","EarnedAmount":800,"CompletedAt":"2026-11-07T10:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-07#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-07T12:24:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-07#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-07T21:51:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-09#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-09T09:10:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-09#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-09T12:50:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-09#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-09T13:24:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-09#93543han#npkypu6i","GoalSK":"GOAL#ADDITIONAL#93543han","Name":"Compras pro-objetivos","Description":"Compras de insumos y materiales para cumplir objetivos","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-09T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-09#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-09T16:28:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-10#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-10T09:23:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-10#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-10T13:03:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-10#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-10T22:30:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-11#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-11T09:36:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-11#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-11T13:16:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-11#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-11T16:54:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-12#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-12T09:49:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-12#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-12T13:29:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-12#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-12T22:56:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-12#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U1","SK":"LOG#2026-11-13#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-13T08:01:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-13#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-13T09:41:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-13#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-13T17:20:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-14#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-14T08:14:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-14#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-14T09:54:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-14#feb57y1s#wey9tzf8","GoalSK":"GOAL#ADDITIONAL#feb57y1s","Name":"Renovar fotos","Description":"Tomar y publicar fotos nuevas.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-14T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-14#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-14T21:21:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-15#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-15T10:07:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-15#73vdpm4m","GoalSK":"GOAL#WEEKLY#73vdpm4m","Name":"Planificar semana","Description":"Definir prioridades y turnos.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-15T18:34:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-15#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-15T21:27:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-16#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-16T08:40:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-16#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-16T10:20:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-16#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"OUT_OF_TIME","EarnedAmount":800,"CompletedAt":"2026-11-16T14:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-16#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-16T17:59:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-17#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-17T08:53:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-17#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-17T10:33:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-17#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-17T22:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-18#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-18T09:06:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-18#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-18T10:46:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-18#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-18T15:24:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-19#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-19T09:19:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-19#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-19T10:59:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-19#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-19T13:33:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-19#0e18b0w4#mlcmfif2","GoalSK":"GOAL#ADDITIONAL#0e18b0w4","Name":"Trámite presencial","Description":"Gestión fuera de casa.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-19T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-19#0e18b0w4#a2nbyklg","GoalSK":"GOAL#ADDITIONAL#0e18b0w4","Name":"Trámite presencial","Description":"Gestión fuera de casa.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-19T16:45:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-19#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"NOT_DONE","LostAmount":1500},
{"PK":"USER#U1","SK":"LOG#2026-11-20#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-20T09:32:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-20#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-20T11:12:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-20#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-20T15:50:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-21#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-21T09:45:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-21#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-21T11:25:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-21#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-21T22:52:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-22#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-22T11:38:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-22#73vdpm4m","GoalSK":"GOAL#WEEKLY#73vdpm4m","Name":"Planificar semana","Description":"Definir prioridades y turnos.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-22T18:04:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-22#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-22T22:58:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-23#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-23T08:10:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-23#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-23T11:51:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-23#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-23T12:24:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-23#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-23T16:29:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-23#h74rticl","GoalSK":"GOAL#ANNUAL#h74rticl","Name":"Conciliar cuentas","Description":"Cuadrar ingresos y gastos del mes.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-11-23T17:06:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-25#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"OUT_OF_TIME","EarnedAmount":800,"CompletedAt":"2026-11-25T10:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-25#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-25T12:17:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-25#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-25T16:55:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-26#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-26T12:30:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-26#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-26T13:03:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-26#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-26T21:56:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-26#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U1","SK":"LOG#2026-11-27#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-27T09:02:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-27#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-27T12:43:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-27#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-27T17:21:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-28#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-28T09:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-28#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-28T12:56:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-28#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-28T22:22:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-29#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-29T13:09:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-29#kmrz0lxd#nf3so16v","GoalSK":"GOAL#ADDITIONAL#kmrz0lxd","Name":"Firmar contrato","Description":"Preparar y firmar un contrato nuevo.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-11-29T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-29#73vdpm4m","GoalSK":"GOAL#WEEKLY#73vdpm4m","Name":"Planificar semana","Description":"Definir prioridades y turnos.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-29T19:35:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-29#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-29T22:28:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-30#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-30T09:41:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-30#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-30T13:22:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-30#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-30T13:55:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-30#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-30T18:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-01#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-01T09:34:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-01#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-01T09:54:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-01#7b4n7hzy","GoalSK":"GOAL#ANNUAL#7b4n7hzy","Name":"Revisar contratos","Description":"Vencimientos y renovaciones.","Status":"ON_TIME","EarnedAmount":15000,"CompletedAt":"2026-12-01T10:43:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-01#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-01T21:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-02#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-02T08:06:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-02#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-02T09:47:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-02#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-02T15:25:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-03#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-03T08:19:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-03#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-03T12:33:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-03#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-03T21:26:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-03#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"NOT_DONE","LostAmount":3000},
{"PK":"USER#U1","SK":"LOG#2026-12-04#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-04T10:13:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-04#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"OUT_OF_TIME","EarnedAmount":800,"CompletedAt":"2026-12-04T10:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-04#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-04T15:51:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-04#m6vbw05u#czliwhbv","GoalSK":"GOAL#ADDITIONAL#m6vbw05u","Name":"Atender visita","Description":"Mostrar habitación a un interesado.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-04T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-05#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-05T08:45:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-05#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-05T10:26:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-05#0sfh5k6l","GoalSK":"GOAL#ANNUAL#0sfh5k6l","Name":"Cobro de arriendos","Description":"Revisar y gestionar cobros del mes.","Status":"ON_TIME","EarnedAmount":10000,"CompletedAt":"2026-12-05T11:35:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-05#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-05T21:52:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-06#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-06T10:39:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-06#73vdpm4m","GoalSK":"GOAL#WEEKLY#73vdpm4m","Name":"Planificar semana","Description":"Definir prioridades y turnos.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-06T19:05:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-06#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-06T21:58:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-07#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-07T09:11:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-07#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-07T10:52:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-07#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-07T13:25:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-07#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-07T16:30:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-09#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-09T09:37:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-09#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-09T11:18:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-09#93543han#3pyouwm1","GoalSK":"GOAL#ADDITIONAL#93543han","Name":"Compras pro-objetivos","Description":"Compras de insumos y materiales para cumplir objetivos","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-12-09T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-09#93543han#02nkv5yx","GoalSK":"GOAL#ADDITIONAL#93543han","Name":"Compras pro-objetivos","Description":"Compras de insumos y materiales para cumplir objetivos","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-12-09T16:45:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-09#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-09T16:56:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-10#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-10T09:50:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-10#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-10T11:31:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-10#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-10T22:57:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-10#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U1","SK":"LOG#2026-12-11#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-11T08:02:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-11#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-11T11:44:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-11#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-11T17:22:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-12#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-12T08:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-12#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-12T11:57:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-12#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-12T21:22:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-13#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-13T12:10:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-13#73vdpm4m","GoalSK":"GOAL#WEEKLY#73vdpm4m","Name":"Planificar semana","Description":"Definir prioridades y turnos.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-13T18:35:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-13#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"OUT_OF_TIME","EarnedAmount":500,"CompletedAt":"2026-12-13T23:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-14#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-14T08:41:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-14#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-14T12:23:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-14#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-14T12:55:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-14#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-14T15:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-14#feb57y1s#3slo4ng9","GoalSK":"GOAL#ADDITIONAL#feb57y1s","Name":"Renovar fotos","Description":"Tomar y publicar fotos nuevas.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-14T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-15#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-15T08:54:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-15#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-15T12:36:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-15#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-15T22:01:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-16#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-16T09:07:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-16#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-16T12:49:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-16#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-16T15:26:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-18#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-18T09:33:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-18#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-18T13:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-18#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-18T15:52:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-18#324nkacr","GoalSK":"GOAL#EXTRA#324nkacr","Name":"Instalar detectores de humo","Description":"Comprar e instalar en pasillos.","Status":"ON_TIME","EarnedAmount":12000,"CompletedAt":"2026-12-18T17:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-19#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-19T09:46:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-19#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-19T13:28:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-19#0e18b0w4#6g77ef3l","GoalSK":"GOAL#ADDITIONAL#0e18b0w4","Name":"Trámite presencial","Description":"Gestión fuera de casa.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-12-19T16:00:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-19#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-19T22:53:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-20#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-20T09:40:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-20#73vdpm4m","GoalSK":"GOAL#WEEKLY#73vdpm4m","Name":"Planificar semana","Description":"Definir prioridades y turnos.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-20T18:05:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-20#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-20T22:59:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-21#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-21T08:11:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-21#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-21T09:53:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-21#zvb211ht","GoalSK":"GOAL#WEEKLY#zvb211ht","Name":"Publicar disponibilidad","Description":"Actualizar avisos según habitaciones libres.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-21T12:25:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-21#qi9ncaar","GoalSK":"GOAL#WEEKLY#qi9ncaar","Name":"Registrar pagos","Description":"Registrar pagos recibidos y comprobantes.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-21T16:31:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-22#0sav162n","GoalSK":"GOAL#WEEKLY#0sav162n","Name":"Deep Work","Description":"Bloque de trabajo profundo usando tecnica pomodoro, revisión de objetivos y planificación de la semana.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-22T10:06:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-22#5i2le25g","GoalSK":"GOAL#WEEKLY#5i2le25g","Name":"Responder consultas","Description":"Contestar mensajes e interesados pendientes.","Status":"OUT_OF_TIME","EarnedAmount":800,"CompletedAt":"2026-12-22T10:15:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-12-22#a9rd1n72","GoalSK":"GOAL#WEEKLY#a9rd1n72","Name":"Revisar cámaras","Description":"Verificar grabaciones y accesos.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-22T21:31:00.000"},
{"PK":"USER#U1","SK":"LOG#2026-11-01#DAY_OFF","Date":"2026-11-01T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U1","SK":"LOG#2026-11-08#DAY_OFF","Date":"2026-11-08T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U1","SK":"LOG#2026-11-24#DAY_OFF","Date":"2026-11-24T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U1","SK":"LOG#2026-12-08#DAY_OFF","Date":"2026-12-08T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U1","SK":"LOG#2026-12-17#DAY_OFF","Date":"2026-12-17T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U2","SK":"LOG#2026-10-24#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-24T09:47:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-24#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-10-24T14:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-24#o9rim1g4#90j94wsc","GoalSK":"GOAL#ADDITIONAL#o9rim1g4","Name":"Comprar insumos","Description":"Reponer artículos de aseo.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-24T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-24#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-24T22:27:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-26#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-26T10:13:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-26#51kgu2y0","GoalSK":"GOAL#ANNUAL#51kgu2y0","Name":"Limpiar refrigerador","Description":"Vaciar, limpiar y descartar vencidos.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-10-26T10:55:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-26#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"OUT_OF_TIME","EarnedAmount":800,"CompletedAt":"2026-10-26T17:15:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-26#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-26T22:53:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-27#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-27T10:26:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-27#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-27T19:22:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-27#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"NOT_DONE","LostAmount":1000},
{"PK":"USER#U2","SK":"LOG#2026-10-28#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-28T10:39:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-28#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-10-28T10:51:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-28#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-28T23:19:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-29#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-29T10:52:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-29#e3cg5rz3#q02bwe0o","GoalSK":"GOAL#ADDITIONAL#e3cg5rz3","Name":"Lavado extra","Description":"Carga fuera de lo planificado.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-29T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-29#e3cg5rz3#njrn4qp9","GoalSK":"GOAL#ADDITIONAL#e3cg5rz3","Name":"Lavado extra","Description":"Carga fuera de lo planificado.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-29T16:45:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-29#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-29T19:48:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-29#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-29T21:01:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-30#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-30T11:05:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-30#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-30T16:12:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-30#3h9pwdlc","GoalSK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-30T17:08:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-30#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-30T21:21:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-31#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-31T11:18:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-31#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-10-31T11:30:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-10-31#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-31T21:27:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-01#18m7zgi2","GoalSK":"GOAL#ANNUAL#18m7zgi2","Name":"Limpiar vidrios","Description":"Ventanas interiores y exteriores.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-11-01T12:06:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-01#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-01T20:20:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-01#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-01T21:33:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-02#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-02T11:44:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-02#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-02T16:51:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-02#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-02T21:53:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-03#s15h3n3t#5cmedrvb","GoalSK":"GOAL#ADDITIONAL#s15h3n3t","Name":"Aseo por salida","Description":"Dejar lista una habitación desocupada.","Status":"ON_TIME","EarnedAmount":7000,"CompletedAt":"2026-11-03T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-03#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-03T20:53:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-03#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-03T22:06:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-03#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"NOT_DONE","LostAmount":3000},
{"PK":"USER#U2","SK":"LOG#2026-11-04#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-04T09:09:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-04#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"OUT_OF_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-04T14:15:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-04#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-04T22:19:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-05#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-05T09:22:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-05#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-05T19:18:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-05#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-05T22:32:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-06#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-06T09:35:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-06#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-06T14:42:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-06#3h9pwdlc","GoalSK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-06T16:38:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-06#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-06T22:52:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-07#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-07T09:48:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-07#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-07T13:01:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-07#tj1ymd14","GoalSK":"GOAL#ANNUAL#tj1ymd14","Name":"Cambiar ropa de cama","Description":"Recambio general.","Status":"ON_TIME","EarnedAmount":7000,"CompletedAt":"2026-11-07T13:31:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-07#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-07T22:58:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-09#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-09T10:14:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-09#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-09T15:21:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-09#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-09T23:24:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-10#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-10T10:27:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-10#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-10T21:06:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-10#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"NOT_DONE","LostAmount":1000},
{"PK":"USER#U2","SK":"LOG#2026-11-11#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-11T10:40:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-11#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-11T13:53:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-11#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-11T21:19:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-12#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-12T10:53:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-12#51kgu2y0","GoalSK":"GOAL#ANNUAL#51kgu2y0","Name":"Limpiar refrigerador","Description":"Vaciar, limpiar y descartar vencidos.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-12T14:36:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-12#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-12T20:49:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-12#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-12T21:32:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-13#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"OUT_OF_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-13T12:15:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-13#i3rmza2f#lmx6gcmd","GoalSK":"GOAL#ADDITIONAL#i3rmza2f","Name":"Apoyar mudanza","Description":"Ayuda en ingreso o salida.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-13T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-13#3h9pwdlc","GoalSK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-13T16:08:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-13#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-13T16:13:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-13#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-13T21:52:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-14#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-14T10:31:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-14#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-14T11:19:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-14#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-14T21:58:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-15#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-15T19:20:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-15#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-15T22:04:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-16#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-16T11:45:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-16#18m7zgi2","GoalSK":"GOAL#ANNUAL#18m7zgi2","Name":"Limpiar vidrios","Description":"Ventanas interiores y exteriores.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-11-16T15:28:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-16#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-16T16:52:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-16#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-16T22:24:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-18#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-18T09:10:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-18#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-18T11:23:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-18#zxi523u0#8yaale8p","GoalSK":"GOAL#ADDITIONAL#zxi523u0","Name":"Recibir encomienda","Description":"Recibir y avisar al destinatario.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-18T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-18#zxi523u0#zhgknwyl","GoalSK":"GOAL#ADDITIONAL#zxi523u0","Name":"Recibir encomienda","Description":"Recibir y avisar al destinatario.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-18T16:45:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-18#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-18T22:50:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-19#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-19T09:23:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-19#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-19T20:19:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-19#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-19T23:03:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-20#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-20T09:36:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-20#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-20T14:43:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-20#phbddhrp","GoalSK":"GOAL#EXTRA#phbddhrp","Name":"Completar botiquín","Description":"Reponer faltantes y vencidos.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-20T17:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-20#3h9pwdlc","GoalSK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-20T17:39:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-20#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-20T23:23:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-21#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-21T09:49:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-21#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-21T12:02:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-21#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-21T23:29:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-22#tj1ymd14","GoalSK":"GOAL#ANNUAL#tj1ymd14","Name":"Cambiar ropa de cama","Description":"Recambio general.","Status":"ON_TIME","EarnedAmount":7000,"CompletedAt":"2026-11-22T16:39:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-22#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-22T20:51:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-22#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"OUT_OF_TIME","EarnedAmount":300,"CompletedAt":"2026-11-22T23:45:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-23#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-23T10:15:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-23#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-23T15:22:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-23#o9rim1g4#e1x612up","GoalSK":"GOAL#ADDITIONAL#o9rim1g4","Name":"Comprar insumos","Description":"Reponer artículos de aseo.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-23T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-23#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-23T21:24:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-24#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-24T19:23:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-24#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-24T21:37:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-24#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"NOT_DONE","LostAmount":3000},
{"PK":"USER#U2","SK":"LOG#2026-11-25#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-25T10:41:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-25#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-25T12:54:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-25#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-25T21:50:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-26#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-26T10:54:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-26#51kgu2y0","GoalSK":"GOAL#ANNUAL#51kgu2y0","Name":"Limpiar refrigerador","Description":"Vaciar, limpiar y descartar vencidos.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-26T17:38:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-26#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-26T19:49:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-26#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-26T22:03:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-27#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-27T11:07:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-27#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-27T16:14:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-27#3h9pwdlc","GoalSK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-27T17:09:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-27#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-27T22:23:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-28#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-28T11:20:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-28#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-11-28T13:33:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-28#e3cg5rz3#4i5fll4r","GoalSK":"GOAL#ADDITIONAL#e3cg5rz3","Name":"Lavado extra","Description":"Carga fuera de lo planificado.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-28T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-28#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-28T22:29:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-29#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-29T20:21:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-29#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-29T22:35:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-30#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-30T11:46:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-30#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-30T16:53:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-11-30#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-30T22:55:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-01#18m7zgi2","GoalSK":"GOAL#ANNUAL#18m7zgi2","Name":"Limpiar vidrios","Description":"Ventanas interiores y exteriores.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-12-01T10:43:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-01#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"OUT_OF_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-01T12:15:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-01#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-01T20:54:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-01#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"NOT_DONE","LostAmount":1000},
{"PK":"USER#U2","SK":"LOG#2026-12-02#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-02T09:11:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-02#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-02T10:24:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-02#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-02T23:21:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-03#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-03T09:24:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-03#s15h3n3t#k7bki3hj","GoalSK":"GOAL#ADDITIONAL#s15h3n3t","Name":"Aseo por salida","Description":"Dejar lista una habitación desocupada.","Status":"ON_TIME","EarnedAmount":7000,"CompletedAt":"2026-12-03T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-03#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-03T19:19:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-03#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-03T21:03:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-04#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-04T09:37:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-04#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-04T14:44:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-04#3h9pwdlc","GoalSK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-04T16:39:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-04#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-04T21:23:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-05#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-05T09:50:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-05#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-05T11:03:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-05#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-05T21:29:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-06#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-06T19:51:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-06#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-06T21:35:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-07#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-07T10:16:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-07#tj1ymd14","GoalSK":"GOAL#ANNUAL#tj1ymd14","Name":"Cambiar ropa de cama","Description":"Recambio general.","Status":"ON_TIME","EarnedAmount":7000,"CompletedAt":"2026-12-07T12:01:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-07#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-07T15:23:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-07#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-07T21:55:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-09#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-09T10:42:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-09#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-09T11:55:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-09#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-09T22:21:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-11#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-11T11:08:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-11#3h9pwdlc","GoalSK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-11T16:09:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-11#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-11T16:15:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-11#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-11T22:54:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-12#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-12T11:21:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-12#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-12T12:34:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-12#51kgu2y0","GoalSK":"GOAL#ANNUAL#51kgu2y0","Name":"Limpiar refrigerador","Description":"Vaciar, limpiar y descartar vencidos.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-12-12T13:06:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-12#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-12T23:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-13#i3rmza2f#kkpyh06g","GoalSK":"GOAL#ADDITIONAL#i3rmza2f","Name":"Apoyar mudanza","Description":"Ayuda en ingreso o salida.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-12-13T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-13#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-13T19:21:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-13#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-13T23:06:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-14#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-14T11:47:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-14#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-14T16:54:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-14#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-14T23:26:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-15#uz475zb2","GoalSK":"GOAL#ANNUAL#uz475zb2","Name":"Lavar cortinas","Description":"Desmontar, lavar y colgar.","Status":"ON_TIME","EarnedAmount":12000,"CompletedAt":"2026-12-15T13:45:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-15#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-15T19:54:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-15#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-15T21:08:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-15#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"NOT_DONE","LostAmount":3000},
{"PK":"USER#U2","SK":"LOG#2026-12-16#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-16T09:12:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-16#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"ON_TIME","EarnedAmount":4000,"CompletedAt":"2026-12-16T13:26:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-16#18m7zgi2","GoalSK":"GOAL#ANNUAL#18m7zgi2","Name":"Limpiar vidrios","Description":"Ventanas interiores y exteriores.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-12-16T13:58:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-16#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-16T21:21:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-17#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-17T09:25:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-17#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-17T20:20:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-17#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-17T21:34:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-18#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-18T09:38:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-18#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-18T14:45:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-18#zxi523u0#ybmy5nb3","GoalSK":"GOAL#ADDITIONAL#zxi523u0","Name":"Recibir encomienda","Description":"Recibir y avisar al destinatario.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-18T16:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-18#3h9pwdlc","GoalSK":"GOAL#WEEKLY#3h9pwdlc","Name":"Inventario de insumos","Description":"Revisar stock y anotar faltantes.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-18T17:40:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-18#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-18T21:54:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-19#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-19T09:51:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-19#2vs520d7","GoalSK":"GOAL#WEEKLY#2vs520d7","Name":"Aseo profundo de baños","Description":"Desinfección completa.","Status":"OUT_OF_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-19T14:15:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-19#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-19T22:00:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-20#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-20T20:52:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-20#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-20T22:06:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-21#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-21T10:17:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-21#ddei4a1o","GoalSK":"GOAL#WEEKLY#ddei4a1o","Name":"Lavar toallas","Description":"Lavar, secar y doblar.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-21T15:24:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-21#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-21T22:26:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-22#tyhaeak9","GoalSK":"GOAL#WEEKLY#tyhaeak9","Name":"Aseo áreas comunes","Description":"Cocina, living y pasillos.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-22T10:30:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-22#cqn96ztd","GoalSK":"GOAL#WEEKLY#cqn96ztd","Name":"Sacar la basura","Description":"Dejar bolsas y reciclaje en el punto de retiro.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-22T19:24:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-22#ppcz3qy8","GoalSK":"GOAL#WEEKLY#ppcz3qy8","Name":"Revisión nocturna","Description":"Luces, llaves y puertas.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-22T22:39:00.000"},
{"PK":"USER#U2","SK":"LOG#2026-12-22#tj1ymd14","GoalSK":"GOAL#ANNUAL#tj1ymd14","Name":"Cambiar ropa de cama","Description":"Recambio general.","Status":"NOT_DONE","LostAmount":7000},
{"PK":"USER#U2","SK":"LOG#2026-10-25#DAY_OFF","Date":"2026-10-25T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U2","SK":"LOG#2026-11-08#DAY_OFF","Date":"2026-11-08T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U2","SK":"LOG#2026-11-17#DAY_OFF","Date":"2026-11-17T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U2","SK":"LOG#2026-12-08#DAY_OFF","Date":"2026-12-08T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U2","SK":"LOG#2026-12-10#DAY_OFF","Date":"2026-12-10T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U3","SK":"LOG#2026-10-24#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-24T08:37:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-24#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"ON_TIME","EarnedAmount":3500,"CompletedAt":"2026-10-24T12:44:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-24#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-24T16:51:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-25#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-25T08:50:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-25#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U3","SK":"LOG#2026-10-26#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-26T07:02:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-26#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-26T10:09:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-27#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-27T07:15:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-27#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-27T15:29:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-27#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-10-27T18:22:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-28#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-28T07:28:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-28#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-28T10:35:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-28#qfl4tl0z#39r8j0i3","GoalSK":"GOAL#ADDITIONAL#qfl4tl0z","Name":"Reparación menor","Description":"Arreglo no planificado.","Status":"ON_TIME","EarnedAmount":6000,"CompletedAt":"2026-10-28T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-28#qfl4tl0z#didp84f8","GoalSK":"GOAL#ADDITIONAL#qfl4tl0z","Name":"Reparación menor","Description":"Arreglo no planificado.","Status":"ON_TIME","EarnedAmount":6000,"CompletedAt":"2026-10-28T16:45:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-29#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-29T07:41:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-29#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-10-29T18:55:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-29#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-29T22:07:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-30#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-30T07:54:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-30#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-10-30T11:01:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-31#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-10-31T08:07:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-31#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"ON_TIME","EarnedAmount":3500,"CompletedAt":"2026-10-31T12:14:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-10-31#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-10-31T16:21:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-01#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"OUT_OF_TIME","EarnedAmount":800,"CompletedAt":"2026-11-01T23:45:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-01#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"NOT_DONE","LostAmount":1000},
{"PK":"USER#U3","SK":"LOG#2026-11-02#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-02T08:33:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-02#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-02T11:40:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-02#ekibcln7#sk6heehi","GoalSK":"GOAL#ADDITIONAL#ekibcln7","Name":"Retocar pintura","Description":"Muros y marcos.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-11-02T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-03#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-03T08:46:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-03#ux14wdmx","GoalSK":"GOAL#ANNUAL#ux14wdmx","Name":"Limpiar filtros","Description":"Campana y lavadora.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-03T12:39:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-03#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-03T17:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-03#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-03T19:53:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-04#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-04T08:59:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-04#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-04T10:05:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-05#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-05T07:11:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-05#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-05T18:25:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-05#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-05T22:07:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-06#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-06T07:24:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-06#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-06T10:31:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-07#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-07T07:37:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-07#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"ON_TIME","EarnedAmount":3500,"CompletedAt":"2026-11-07T11:44:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-07#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-07T15:51:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-07#94qo0nkg#nb1qdxfc","GoalSK":"GOAL#ADDITIONAL#94qo0nkg","Name":"Comprar en ferretería","Description":"Repuestos y materiales.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-07T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-09#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-09T08:03:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-09#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-09T11:10:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-11#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-11T08:29:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-11#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-11T11:36:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-12#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-12T08:42:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-12#0ze8aw2e#ixfn12g1","GoalSK":"GOAL#ADDITIONAL#0ze8aw2e","Name":"Recibir técnico","Description":"Acompañar una visita técnica.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-12T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-12#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-12T19:56:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-12#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-12T22:07:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-13#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-13T08:55:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-13#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-13T10:01:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-14#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-14T07:07:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-14#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"ON_TIME","EarnedAmount":3500,"CompletedAt":"2026-11-14T11:14:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-14#ysfj2kim","GoalSK":"GOAL#ANNUAL#ysfj2kim","Name":"Podar árboles","Description":"Poda y retiro de ramas.","Status":"ON_TIME","EarnedAmount":18000,"CompletedAt":"2026-11-14T15:02:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-14#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-14T15:21:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-15#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-15T22:46:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-15#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"NOT_DONE","LostAmount":1000},
{"PK":"USER#U3","SK":"LOG#2026-11-16#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-16T07:33:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-16#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-16T10:40:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-17#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-17T07:46:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-17#24syzt4c#5h6ztk3w","GoalSK":"GOAL#ADDITIONAL#24syzt4c","Name":"Destapar desagüe","Description":"Lavaplatos o ducha.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-17T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-17#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-17T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-17#24syzt4c#slsyg2vm","GoalSK":"GOAL#ADDITIONAL#24syzt4c","Name":"Destapar desagüe","Description":"Lavaplatos o ducha.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-11-17T16:45:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-17#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-17T18:53:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-18#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-18T07:59:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-18#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-18T11:06:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-19#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-19T08:12:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-19#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-19T19:26:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-19#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"OUT_OF_TIME","EarnedAmount":800,"CompletedAt":"2026-11-19T23:45:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-20#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-20T08:25:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-20#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-20T11:32:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-20#p9xjuatj","GoalSK":"GOAL#ANNUAL#p9xjuatj","Name":"Fumigar","Description":"Control de plagas.","Status":"ON_TIME","EarnedAmount":12000,"CompletedAt":"2026-11-20T16:13:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-21#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-21T08:38:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-21#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"ON_TIME","EarnedAmount":3500,"CompletedAt":"2026-11-21T12:45:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-21#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-21T16:52:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-22#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-22T08:51:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-22#zpfi6ov6#ji9t68bs","GoalSK":"GOAL#ADDITIONAL#zpfi6ov6","Name":"Cambiar ampolletas","Description":"Reponer luces quemadas.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-22T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-22#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U3","SK":"LOG#2026-11-23#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-23T07:03:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-23#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-23T10:10:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-24#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-24T07:16:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-24#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-24T15:30:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-24#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-24T18:23:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-25#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-25T07:29:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-25#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-25T10:36:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-26#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-26T07:42:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-26#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-11-26T18:56:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-26#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-26T22:07:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-27#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-27T07:55:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-27#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-27T11:02:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-27#qfl4tl0z#cftbrcsg","GoalSK":"GOAL#ADDITIONAL#qfl4tl0z","Name":"Reparación menor","Description":"Arreglo no planificado.","Status":"ON_TIME","EarnedAmount":6000,"CompletedAt":"2026-11-27T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-28#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-28T08:08:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-28#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"OUT_OF_TIME","EarnedAmount":1500,"CompletedAt":"2026-11-28T13:15:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-28#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-28T16:22:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-29#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-11-29T22:46:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-29#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"NOT_DONE","LostAmount":1000},
{"PK":"USER#U3","SK":"LOG#2026-11-30#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-11-30T08:34:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-30#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-11-30T11:41:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-01#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-01T08:47:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-01#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-01T15:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-01#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-01T19:54:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-02#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-02T09:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-02#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-02T10:06:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-02#ekibcln7#rb1o8icf","GoalSK":"GOAL#ADDITIONAL#ekibcln7","Name":"Retocar pintura","Description":"Muros y marcos.","Status":"ON_TIME","EarnedAmount":8000,"CompletedAt":"2026-12-02T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-04#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-04T07:25:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-04#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-04T10:32:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-05#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-05T07:38:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-05#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"ON_TIME","EarnedAmount":3500,"CompletedAt":"2026-12-05T11:45:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-05#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-05T15:52:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-06#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-06T07:51:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-06#iiiotv9q","GoalSK":"GOAL#EXTRA#iiiotv9q","Name":"Rotular tablero","Description":"Etiquetar circuitos eléctricos.","Status":"ON_TIME","EarnedAmount":6000,"CompletedAt":"2026-12-06T17:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-06#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U3","SK":"LOG#2026-12-07#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"OUT_OF_TIME","EarnedAmount":500,"CompletedAt":"2026-12-07T09:15:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-07#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-07T11:11:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-07#94qo0nkg#pix0w8r3","GoalSK":"GOAL#ADDITIONAL#94qo0nkg","Name":"Comprar en ferretería","Description":"Repuestos y materiales.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-07T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-07#94qo0nkg#cqdna5ux","GoalSK":"GOAL#ADDITIONAL#94qo0nkg","Name":"Comprar en ferretería","Description":"Repuestos y materiales.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-07T16:45:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-09#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-09T08:30:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-09#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-09T11:37:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-10#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-10T08:43:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-10#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-10T19:57:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-10#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-10T22:07:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-11#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-11T08:56:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-11#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-11T10:02:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-12#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-12T07:08:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-12#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"ON_TIME","EarnedAmount":3500,"CompletedAt":"2026-12-12T11:15:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-12#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-12T15:22:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-12#0ze8aw2e#f8878ckx","GoalSK":"GOAL#ADDITIONAL#0ze8aw2e","Name":"Recibir técnico","Description":"Acompañar una visita técnica.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-12T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-13#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-13T22:46:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-13#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"NOT_DONE","LostAmount":1000},
{"PK":"USER#U3","SK":"LOG#2026-12-14#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-14T07:34:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-14#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-14T10:41:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-15#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-15T07:47:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-15#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-15T16:01:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-15#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-15T18:54:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-16#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-16T08:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-16#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"OUT_OF_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-16T12:15:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-17#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-17T08:13:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-17#24syzt4c#n9pcc3h2","GoalSK":"GOAL#ADDITIONAL#24syzt4c","Name":"Destapar desagüe","Description":"Lavaplatos o ducha.","Status":"ON_TIME","EarnedAmount":5000,"CompletedAt":"2026-12-17T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-17#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-17T19:27:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-17#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-17T22:07:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-18#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-18T08:26:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-18#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-18T11:33:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-18#dk1gyv9r","GoalSK":"GOAL#ANNUAL#dk1gyv9r","Name":"Revisar extintores","Description":"Carga y vigencia.","Status":"ON_TIME","EarnedAmount":15000,"CompletedAt":"2026-12-18T14:17:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-19#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-19T08:39:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-19#kuusk1ec","GoalSK":"GOAL#WEEKLY#kuusk1ec","Name":"Revisar gas","Description":"Inspeccionar artefactos y conexiones.","Status":"ON_TIME","EarnedAmount":3500,"CompletedAt":"2026-12-19T12:46:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-19#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-19T16:53:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-20#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-20T08:52:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-20#hobgyxa5","GoalSK":"GOAL#WEEKLY#hobgyxa5","Name":"Respaldar datos","Description":"Copia de documentos y verificación.","Status":"NOT_DONE","LostAmount":2000},
{"PK":"USER#U3","SK":"LOG#2026-12-21#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-21T07:04:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-21#lcpcuis8","GoalSK":"GOAL#WEEKLY#lcpcuis8","Name":"Ronda de mantención","Description":"Detectar fallas visibles.","Status":"ON_TIME","EarnedAmount":3000,"CompletedAt":"2026-12-21T10:11:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-22#rn95ffip","GoalSK":"GOAL#WEEKLY#rn95ffip","Name":"Regar jardín","Description":"Riego de plantas y césped.","Status":"ON_TIME","EarnedAmount":1000,"CompletedAt":"2026-12-22T07:17:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-22#75b9b9u2","GoalSK":"GOAL#WEEKLY#75b9b9u2","Name":"Ordenar bodega","Description":"Herramientas y repuestos.","Status":"ON_TIME","EarnedAmount":2000,"CompletedAt":"2026-12-22T15:31:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-22#zpfi6ov6#36rynv9d","GoalSK":"GOAL#ADDITIONAL#zpfi6ov6","Name":"Cambiar ampolletas","Description":"Reponer luces quemadas.","Status":"ON_TIME","EarnedAmount":1500,"CompletedAt":"2026-12-22T16:00:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-12-22#6da6qc2d","GoalSK":"GOAL#WEEKLY#6da6qc2d","Name":"Estudio","Description":"Bloque de actualización técnica.","Status":"ON_TIME","EarnedAmount":2500,"CompletedAt":"2026-12-22T18:24:00.000"},
{"PK":"USER#U3","SK":"LOG#2026-11-08#DAY_OFF","Date":"2026-11-08T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U3","SK":"LOG#2026-11-10#DAY_OFF","Date":"2026-11-10T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U3","SK":"LOG#2026-12-03#DAY_OFF","Date":"2026-12-03T07:00:00","Status":"DAY_OFF"},
{"PK":"USER#U3","SK":"LOG#2026-12-08#DAY_OFF","Date":"2026-12-08T07:00:00","Status":"DAY_OFF"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-10-24","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-10-25","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-10-26","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-10-27","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-10-28","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-10-29","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-10-30","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-10-31","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-01","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-02","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-03","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-04","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-05","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-06","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-07","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-08","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-09","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-10","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-11","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-12","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-13","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-14","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-15","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-16","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-17","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-18","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-19","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-20","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-21","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-22","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-23","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-24","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-25","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-26","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-27","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-28","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-29","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-11-30","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-01","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-02","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-03","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-04","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-05","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-06","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-07","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-08","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-09","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-10","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-11","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-12","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-13","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-14","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-15","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-16","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-17","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-18","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-19","Status":"ALL_DONE"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-20","Status":"PARTIAL"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-21","Status":"ALL_DONE_ON_TIME"},
{"PK":"STATUS#TEAM","SK":"DAILY#2026-12-22","Status":"PARTIAL"}
];
