# Architecture Decision Records (ADRs)

## Index

| ID | Decisión | Estado |
| :--- | :--- | :--- |
| [ADR-001](#adr-001-generación-y-rotación-de-identificadores-de-acceso-en-el-servidor) | Generación y rotación de identificadores de acceso en el servidor | Aceptada |
| [ADR-002](#adr-002-almacenamiento-seguro-del-identificador-passwordless-mediante-cookies-endurecidas) | Almacenamiento seguro del identificador *passwordless* mediante cookies endurecidas | Aceptada |
| [ADR-003](#adr-003-verificación-continua-y-mínimo-privilegio-en-el-backend-mediante-zero-trust) | Verificación continua y mínimo privilegio en el backend mediante *Zero Trust* | Aceptada |
| [ADR-004](#adr-004-minimización-de-datos-y-pseudonimización-mediante-privacy-by-design) | Minimización de datos y pseudonimización mediante *Privacy by Design* | Aceptada |

---

### ADR-001: Generación y rotación de identificadores de acceso en el servidor

* **Estado:** Aceptada

**Contexto:** Con foco en **Seguridad por Diseño (*Security by Design*)** y una experiencia *passwordless* sin fricción, el servidor gobierna el nacimiento, renovación y revocación de cada llave desde el registro (*sign-up*), sin exponerla jamás al cliente.

**Decisión:** Centralizar el ciclo de vida completo del identificador en el backend (AWS Lambda):
* **Emisión en servidor:** El backend genera el UUID criptográficamente seguro (`crypto.randomUUID()`), lo firma con HMAC y lo entrega directamente mediante una cookie `HttpOnly`.
* **Rotación ante sospecha:** La acción de "Borrar / Regenerar acceso" invoca un *endpoint* dedicado (`POST /reset-access`) que emite un nuevo UUID firmado, sobrescribiendo la cookie anterior e invalidando el identificador previo en base de datos.

**Consecuencias y Mitigaciones:**
* **Beneficios:** Garantiza que la llave nunca transite por la memoria de JavaScript (ni al crearse ni al rotarse), evita ataques de pre-generación de claves y mantiene el control total de identidad en el servidor.
* **Alternativa descartada (JWT):** Se descarta JSON Web Tokens en favor de una firma HMAC nativa (`uuid.firma`), evitando sobrecarga de tamaño (*payload* innecesario), dependencias externas y manejo de expiraciones cortas.
* **Requisitos arquitectónicos:** Implementar control de tasa (*Rate Limiting* en API Gateway) sobre los *endpoints* de inicialización y rotación para prevenir generación masiva automatizada de identificadores.

---

### ADR-002: Almacenamiento seguro del identificador *passwordless* mediante cookies endurecidas

* **Estado:** Aceptada

**Contexto:** Una vez emitida la llave de acceso desde el servidor, el navegador debe persistirla y enviarla en cada petición sin exponerla a lectura maliciosa mediante scripts en el cliente.

**Decisión:** Delegar el almacenamiento al **motor de red del navegador** mediante cookies endurecidas (`HttpOnly`, `Secure`, `SameSite=Strict`), aislando el identificador de JavaScript (anti-XSS), exigiendo cifrado HTTPS y bloqueando envíos desde orígenes externos (anti-CSRF).

**Consecuencias y Mitigaciones:**
* **Beneficios:** Anula la exfiltración del identificador desde el navegador y elimina lógica de almacenamiento en el frontend.
* **Requisitos arquitectónicos:** Alinear frontend y API bajo un mismo dominio raíz y configurar el intercambio de cookies en CORS (`Access-Control-Allow-Credentials: true`).

---

### ADR-003: Verificación continua y mínimo privilegio en el backend mediante *Zero Trust*

* **Estado:** Aceptada

**Contexto:** El servidor nunca debe asumir confianza implícita por el origen de una petición ni por la persistencia de una sesión. Es necesario validar la autenticidad del identificador recibido y acotar estrictamente el radio de acción de cada ejecución en la nube.

**Decisión:** Aplicar principios de ***Zero Trust*** en la capa de cómputo y datos:
* **Validación criptográfica en el borde:** Verificar la firma HMAC e integridad del identificador en cada invocación antes de procesar lógica de negocio.
* **Mínimo privilegio (IAM):** Restringir los roles de ejecución para operar exclusivamente sobre las acciones y particiones de datos estrictamente necesarias en DynamoDB.

**Consecuencias y Mitigaciones:**
* **Beneficios:** Mitiga falsificación o enumeración de identificadores (IDOR), escalamiento de privilegios y movimientos laterales dentro de la infraestructura.
* **Requisitos arquitectónicos:** Gestionar llaves de firma de forma segura (ej. AWS Secrets Manager / KMS) y mantener políticas IAM granulares por función.

---

### ADR-004: Minimización de datos y pseudonimización mediante *Privacy by Design*

* **Estado:** Aceptada

**Contexto:** El sistema registra marcas de tiempo (*timestamps*) de actividad operativa. Aunque no se solicitan datos de contacto, el cruce de horarios con una referencia de usuario en un entorno acotado puede generar identificabilidad indirecta.

**Decisión:** Adoptar **Privacidad por Diseño (*Privacy by Design*)** aplicando minimización radical y pseudonimización: sustituir nombres completos, correos o contraseñas por un identificador aleatorio interno y una única inicial visual en la interfaz.

**Consecuencias y Mitigaciones:**
* **Beneficios:** Reduce drásticamente la superficie de exposición legal y el impacto ante eventuales brechas, alineándose con normativas modernas de protección de datos (como la Ley N° 21.719).
* **Requisitos arquitectónicos:** Implementar mecanismos de retención y purga automática de registros históricos (ej. TTL en DynamoDB) para evitar acumulación innecesaria de trazabilidad.
