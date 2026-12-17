# Requerimientos (Alcance)

| ID / Código / Nombre | Descripción / Regla de negocio | Actual (Legacy) | Nuevo |
| :--- | :--- | :--- | :--- |
| **FR-01** / Planificación semanal | Permite ingresar **actividades recurrentes** indicando días de la semana, bloques de horario y valores. | ✅ | ✅ |
| **FR-02** / Planificación adicional | Permite ingresar **actividades adicionales** y su valor. | ✅ | ✅ |
| **FR-03** / Planificación anual | Permite ingresar **actividades recurrentes** indicando meses, días del mes y valores. | ❌ | ✅ |
| **FR-04** / Planificación puntual | Permite ingresar **actividades puntuales** (kanban), indicando fecha de inicio y su valor. | ❌ | ✅ |
| **FR-05-old** / Semana actual (legacy) | Tabla en dashboard con actividades de cada `día` de la semana actual, desde el inicio hasta el día actual. | ✅ | ❌ |
| **FR-05** / Semana actual (new) | Muestra en dashboard con actividades de cada `día` de la semana actual completa, de inicio a fin. | ❌ | ✅ |
| **FR-06-old** / Componente `día` (old) | Pasado: actividades `hechas`; actual: actividades `planificadas` (no hechas), `botón más` y `hechas`; ó futuro: nada. | ✅ | ❌ |
| **FR-06** / Componente `día` (new) | Pasado: actividades `hechas` y `no hechas`; actual: actividades `planificadas` (no hechas), `botón más` y `hechas`; ó futuro: `actividades planificadas`. | ❌ | ✅ |
| **FR-07** / Ejecución de actividad | Las actividades `planificadas` para el día actual se muestran como botones que se presionan y pasan al listado de actividades `hechas`. | ✅ | ✅ |
| **FR-08** / Representación actividad registrada | Muestra representación visual del estado de cada actividad : `hecha a tiempo`, `hecha fuera de tiempo` o `no hecha` (día pasado). | ❌ | ✅ |
| **FR-09** / Representación día | Muestra una representación visual de cada estado de los últimos días pasados. | ❌ | ✅ |
| **FR-10** / Representación mes | Muestra una representación visual de cada estado de los últimos meses pasados. | ❌ | ✅ |
| **FR-11-old** / Totales (legacy) | Muestra en dashboard los montos totales y directos; del mes anterior, semana anterior y semana actual. | ✅ | ❌ |
| **FR-11** / Totales (new) | Muestra en dashboard los montos totales del mes anterior y mes actual. | ❌ | ✅ |
| **FR-12** / Acceso web autenticado | Permitir acceder al sistema de forma autenticada a través de internet. | ❌ | ✅ |
| **FR-13** / Botón día libre | Marcar día libre evita actividades no hechas ese día. | ❌ | ✅ |
| **FR-14** / Botón más | Muestra botón día libres, actividades puntuales y adicionales. | ❌ | ✅ |
| **FR-15** / Configuración mínimos | Configura el número mínimo de actividades adicionales o puntual que debe realizar un usuario en un día, excepto si es día libre. | ❌ | ✅ |
