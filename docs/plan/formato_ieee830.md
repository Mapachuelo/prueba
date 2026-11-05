# Especificación de Requisitos de Software (ERS)

**Proyecto:** Sistema de Gestión de Peluquería (SGP)

**Versión:** 4.0

**Fecha:** 03/11/2026

**Autores:** [Nombres de los Autores / Equipo de Desarrollo]

**Organización:** [Nombre de la Empresa u Organización]

| Campo | Valor |
|-------|-------|
| Estándar | IEEE Std 830-1998, *Software Requirements Specification* |
| Estado | Borrador para revisión (pendiente completar 1.3) |
| Versión anterior | [`../old/formato_ieee830-v3.0.md`](../old/formato_ieee830-v3.0.md) (congelada) |
| Documentos relacionados | [`../diseno-tecnico.md`](../diseno-tecnico.md), [`casos-uso.drawio`](casos-uso.drawio), [`../modelos-uml.drawio`](../modelos-uml.drawio), [`../diagrama.drawio`](../diagrama.drawio), [`../modelo-datos.md`](../modelo-datos.md), [`../plan-pruebas.md`](../plan-pruebas.md), [`../../README.md`](../../README.md) |

---

## 1. Introducción

### 1.1 Propósito

Este documento especifica los requisitos funcionales y no funcionales del **Sistema de Gestión de Peluquería (SGP)**. Su audiencia son el equipo de desarrollo, los responsables de negocio del salón, el equipo de pruebas y quien evalúe la conformidad del software con IEEE 830.

Es la referencia única para el diseño, la implementación, las pruebas y la verificación del entregable. Cada requisito tiene un código estable (`RF#`, `RNF#`, `UI#`, `API#`, `COM#`) y trazabilidad hacia las funcionalidades `F#`, los casos de uso `CU-##`, los módulos del código y las pruebas que lo verifican (Apéndice E).

### 1.2 Alcance

El SGP es una aplicación web fullstack desplegable con Podman que permite:

- Registro y gestión de clientes con verificación de cuenta por OTP.
- Portada pública en `/` con presentación del salón, carrusel de servicios, detalle de servicio, sedes y llamadas a la acción para reservar o iniciar sesión.
- Gestión de sedes físicas con nombre, dirección, departamento, ciudad y coordenadas geográficas.
- Reserva de citas en línea con calendario interactivo, selección de sede, categoría, uno o varios servicios, estilista por servicio y cantidad de personas, con generación de código QR único.
- Catálogo jerárquico de servicios: categoría, servicio con portada, precio y duración, y galería de hasta 6 imágenes; el detalle se abre en un modal con carrusel.
- Validación de ingreso por QR, cola de atención y registro de cobro en un solo paso atómico.
- Pago digital con pasarela **Wompi** (tarjeta crédito/débito, PSE, Nequi y Botón Bancolombia) mediante widget embebido o QR en el celular del cliente; pago físico (efectivo) registrado en el local. El monto se recalcula en el servidor, el webhook valida firma SHA256 y la operación es idempotente.
- Reembolso automático de pagos con tarjeta cuando el empleado reporta un imprevisto que cancela el día; los demás métodos quedan pendientes de gestión.
- Cola de atención para citas con hora: llegada por QR, inicio anticipado dentro de la ventana de 30 minutos, finalización y paso al siguiente cliente.
- Teléfonos internacionales en formato E.164, con Colombia (`+57`) como opción por defecto.
- Paneles diferenciados para cliente, empleado y administrador, incluido un planificador de horarios multi-sede.
- Panel del cliente con próxima cita, pestañas de próximas/historial/canceladas, mapa de la sede, QR descargable y pago en línea de reservas activas impagas.
- Reportes administrativos de ventas, ocupación y clientes recurrentes.
- Gestión de logs del sistema (`logs.txt` y `errores.txt`).
- Presentación pública administrable desde Admin → Presentación, con textos, imágenes y videos en una base separada.
- Preferencias de ubicación, rango horario y granularidad del calendario, y tema claro/oscuro/sistema.
- Interfaz siempre en español, sin conmutador de idioma.

**El sistema no incluye** (fuera de alcance en esta versión):

- Aplicación móvil nativa; la experiencia móvil se resuelve con la web responsive.
- Multi-idioma o conmutador de idioma.
- Facturación electrónica ante la DIAN ni contabilidad formal.
- Domicilios a casa del cliente, inventario de productos o venta de retail.
- Nómina contable: el reporte de comisiones es operativo, no un comprobante de pago.
- Reservas sin registro de usuario ni pagos con métodos distintos de Wompi y efectivo.

**Objetivos y metas:** reducir el ausentismo con recordatorios y QR, eliminar el doble cobro, dar visibilidad en tiempo real de la ocupación por sede y permitir que el salón opere con varias sedes y estilistas sin planillas manuales.

### 1.3 Personal involucrado

| Nombre | Rol | Categoría profesional | Responsabilidades | Información de contacto |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

### 1.4 Definiciones, Acrónimos y Abreviaturas

| Sigla | Significado |
|-------|-------------|
| SGP | Sistema de Gestión de Peluquería |
| QR | Quick-Response (código QR) |
| UI | User Interface (interfaz de usuario) |
| API | Application Programming Interface |
| BD | Base de Datos |
| JWT | JSON Web Token |
| OTP | One-Time Password (código de verificación) |
| RBAC | Role-Based Access Control |
| E.164 | Formato internacional de numeración telefónica |
| RF | Requisito Funcional |
| RNF | Requisito No Funcional |
| CU | Caso de Uso |
| Wompi | Pasarela de pagos en línea usada por el SGP |
| PSE | Pago Seguro en Línea (método de pago de Wompi) |

El glosario ampliado está en el Apéndice D.

### 1.5 Referencias

- IEEE Std 830-1998, *IEEE Recommended Practice for Software Requirements Specifications*.
- ISO/IEC 18004 — especificación de códigos QR.
- ISO 8601 — representación de fechas y horas.
- RFC 5322 — formato de correo electrónico.
- RFC 7519 — JSON Web Token.
- [`../../README.md`](../../README.md) — documentación de despliegue, API y reglas de negocio.
- [`../diseno-tecnico.md`](../diseno-tecnico.md) — arquitectura, patrones y modelos UML.
- [`../modelo-datos.md`](../modelo-datos.md) — modelo entidad-relación y diccionario de datos.
- [`../plan-pruebas.md`](../plan-pruebas.md) — estrategia, matriz y resultados de pruebas.
- [`casos-uso.drawio`](casos-uso.drawio) — diagrama UML de casos de uso (Apéndice A).
- [`../modelos-uml.drawio`](../modelos-uml.drawio) — clases, secuencias, estados, despliegue y modelo ER.
- [`../diagrama.drawio`](../diagrama.drawio) — flujo actual, pago Wompi, portada pública y autoservicio del empleado.
- [`../mockups.md`](../mockups.md) — capturas por rol.
- [`../../db/init.sql`](../../db/init.sql) — esquema canónico de la base operativa.

### 1.6 Resumen del Documento

- **Sección 1 — Introducción.** Propósito, alcance, personal, definiciones, referencias y esta guía de lectura.
- **Sección 2 — Descripción general.** Perspectiva del producto, funciones `F1–F18`, perfiles de usuario, restricciones, suposiciones y requisitos futuros. No presupone detalles técnicos.
- **Sección 3 — Requisitos específicos.** Los 18 requisitos funcionales agrupados en 7 módulos con entradas, proceso, salidas y prioridad; los requisitos no funcionales en 5 categorías; las interfaces externas; las restricciones de diseño y los atributos de calidad.
- **Sección 4 — Apéndices.** A: casos de uso (diagrama y tabla `CU ↔ RF`). B: modelo de datos. C: prototipos. D: glosario. E: matriz de trazabilidad `RF ↔ F ↔ CU ↔ módulo ↔ prueba`.

---

## 2. Descripción General

### 2.1 Perspectiva del Producto

El SGP es un producto **independiente** desplegable con Podman (aplicación + PostgreSQL 17) y sin integraciones externas obligatorias salvo el envío de correo de verificación (Brevo API v3) y el pago en línea (Wompi). La arquitectura es de tres capas:

```
┌───────────────────────────────────────┐
│ Frontend Web (React + Vite)           │  Nginx sirve la SPA y proxya /api y /ws
├───────────────────────────────────────┤
│ API Node.js/Express (REST + WS)       │  JWT + RBAC + Pino + WebSocket
├───────────────────────────────────────┤
│ PostgreSQL 17 (SQL directo)           │  19 tablas operativas + 3 de presentación
└───────────────────────────────────────┘
```

La base principal `sgp` contiene 19 tablas operativas. La portada pública usa una base separada `sgp_presentacion` con 3 tablas (`presentacion_config`, `presentacion_media` y `presentacion_fuente`) y el volumen `sgp-presentacion-media`; no comparte tablas de reservas, pagos ni usuarios.

**Sistemas externos:**

| Sistema | Función | Modo de fallo |
|---------|---------|---------------|
| Wompi | Intención de pago, widget, QR, webhook y reembolsos | La reserva queda `pendiente` y admite pago en efectivo |
| Brevo API v3 | Envío del OTP y notificaciones de cancelación | La cuenta se conserva para reintentar el reenvío |
| OpenStreetMap / Nominatim | Mapas Leaflet y geocodificación inversa | Se muestra la dirección textual sin mapa |
| PostgreSQL 17 | Persistencia operativa y de presentación | El sistema no opera sin base disponible |

### 2.2 Funciones del Producto

| ID | Función | Descripción |
|----|---------|-------------|
| **F1** | Gestión de Clientes | Registro, verificación OTP, actualización, preferencias, bloqueo/desbloqueo y borrado. |
| **F2** | Reservas en Línea | Selección de sede, categoría, uno o varios servicios, estilista por servicio, fecha/hora y personas; generación de QR. |
| **F3** | Validación en Entrada y Cola | Escaneo/ingreso del token QR con control de estado, ventana horaria, llegada, inicio y finalización. |
| **F4** | Cobro | Registro del cobro en el mismo paso de validación o desde el panel; método `fisico` u `online`; sin doble cobro. |
| **F5** | Reportes Administrativos | Ventas por día, ocupación por sede, clientes recurrentes y nómina con PDF (solo admin). |
| **F6** | Login Unificado | Formulario único en `/login` con redirección según rol. |
| **F7** | Gestión de Ubicaciones | CRUD de sedes con nombre, dirección, departamento, ciudad y coordenadas lat/lng. |
| **F8** | Panel de Citas del Cliente | Próxima cita, pestañas de próximas/historial/canceladas, mapa lateral de la sede, QR, descarga, pago en línea y cancelación. |
| **F9** | Gestión de Disponibilidad | Kanban semanal del empleado por sede (una sede fija por día), horario, descansos múltiples, cambios temporales con retorno automático, festivos de Colombia y opt-in para trabajar. |
| **F10** | Panel del Empleado | Cola de hoy, agenda/timeline de citas, colores por estado, mapa de la sede, resumen del día y acciones rápidas de validación, cobro, inicio y finalización. |
| **F11** | Panel del Administrador | KPIs, timeline general, agenda/planificador de horarios y secciones de gestión en páginas independientes. |
| **F12** | Gestión de Logs | `logs.txt` y `errores.txt` con búsqueda, filtros y exportación `.txt`. |
| **F13** | Verificación de Cuenta | OTP de 6 dígitos enviado por correo; login bloqueado hasta verificar. |
| **F14** | Portada Pública y Presentación | Página pública `/` con textos, imágenes/videos y catálogo; edición desde Admin → Presentación en base separada. |
| **F15** | Pago en Línea Wompi | Intención de pago, widget/QR, webhook firmado, verificación, conciliación y reembolsos. |
| **F16** | Autoservicio del Empleado | Perfil, foto opcional, “Mis servicios” y edición de duración; el precio lo define el administrador. |
| **F17** | Preferencias y Tema | Ubicación preferida, rango horario, granularidad del calendario y tema claro/oscuro/sistema. |
| **F18** | Catálogo Público y Sedes Alternativas | Catálogo público por categoría, detalle con galería y sedes alternativas con mapa cuando no hay estilista. |

### 2.3 Características de los Usuarios

| Tipo | Perfil y nivel técnico | Frecuencia de uso | Acciones principales |
|------|------------------------|-------------------|----------------------|
| Cliente | Persona sin formación técnica; navega desde el celular. Requiere flujo guiado, textos en español y confirmaciones claras. | Esporádica: al reservar, antes de la cita y al pagar. | Registrarse, verificar la cuenta, reservar (hasta 5 activas), consultar y cancelar citas, descargar el QR, pagar en línea, editar perfil, definir preferencias y tema. |
| Empleado | Estilista con manejo básico de aplicaciones móviles; opera de pie y con prisa. | Diaria, durante toda la jornada. | Ver cola y agenda del día, validar QR, cobrar, iniciar y finalizar servicios, gestionar disponibilidad y descansos, cambios temporales, festivos, “Mis servicios”, foto, perfil y reportar un imprevisto. |
| Administrador | Perfil técnico-administrativo medio-alto; conoce el negocio y usa escritorio. | Diaria, en horario de oficina. | KPIs, timeline multi-sede, agenda y planificador, CRUD de empleados/categorías/servicios/sedes, imágenes, máximo de servicios, jornadas, presentación pública, reportes, moderación de clientes y logs. |

### 2.4 Restricciones

- Navegadores soportados: Chrome ≥ 80, Firefox ≥ 75, Edge ≥ 80 y Safari ≥ 14.
- Backend sobre Linux (contenedor Node 22 Alpine); base PostgreSQL 17.
- API RESTful con JSON; autenticación JWT con expiración de 30 minutos.
- QR conforme a ISO/IEC 18004 (librería `qrcode`).
- Despliegue exclusivamente con Podman (`kube play`), sin Docker.
- Sin ORM: SQL directo con `pg`.
- Sin TypeScript: JavaScript (React) y CommonJS (Express).
- Interfaz siempre en español; no hay conmutador de idioma ni preferencia de idioma por usuario.
- El pago en línea depende de Wompi y de los métodos habilitados en la cuenta del comercio; la demo local puede usar sandbox.
- La cámara para leer QR requiere HTTPS o `localhost`.
- La portada pública usa una base y un volumen separados del resto del sistema.
- Ningún monto, total o comisión se calcula en el navegador: el servidor es la única fuente de verdad.

### 2.5 Suposiciones y Dependencias

- El establecimiento dispone de conexión a internet para el envío de OTP y notificaciones por correo (Brevo).
- El cliente presenta el QR (imagen o token) al llegar; el empleado puede ingresarlo manualmente.
- El cobro digital depende de Wompi (sandbox o producción según las llaves configuradas) y de que el comercio tenga habilitados los métodos de pago en su cuenta.
- El administrador configura sedes, jornadas, servicios, precios, duraciones, disponibilidad y presentación antes de operar.
- Zona horaria de operación: `America/Bogota`.
- Los festivos de Colombia se calculan con el calendario oficial y se cierran por defecto salvo apertura del admin y opt-in del empleado.
- El volumen `sgp-presentacion-media` está montado y respaldado junto con la base de presentación.
- Los navegadores de los clientes permiten `localStorage` para persistir el tema y las preferencias.

### 2.6 Requisitos Futuros

1. Aplicación móvil nativa para cliente y empleado.
2. Reembolso automático para métodos de pago distintos de tarjeta (PSE, Nequi y Botón Bancolombia); hoy el reembolso automático cubre tarjeta y los demás quedan pendientes de gestión.
3. Notificaciones por WhatsApp y recordatorios push antes de la cita.
4. Búsqueda avanzada de clientes/empleados y segmentación por recurrencia.
5. Bloqueo automático de cuentas por intentos fallidos reiterados o mal uso.
6. Programa de fidelización y paquetes de servicios prepagados.
7. Conciliación contable y exportación a formatos de facturación electrónica.
8. Multi-sucursal con transferencia de citas entre sedes.

---

## 3. Requisitos Específicos

### 3.1 Requisitos Funcionales

#### 3.1.1 Acceso y cuentas

* **RF13: Verificación de Cuenta**
* **Descripción:** Al registrarse se crea la cuenta, se genera un OTP de 6 dígitos (hash SHA-256) y se envía por correo (Brevo API v3). El registro no emite JWT hasta verificar. La cuenta sin verificar se elimina al expirar y el correo queda libre; si el correo existe sin verificar, un nuevo registro lo reemplaza; si está verificado, responde 409. Los empleados creados por el administrador nacen verificados.
* **Entradas:** Nombre, apellido, teléfono E.164, correo y contraseña en el registro; `{ email, codigo }` en la verificación; solicitud de reenvío.
* **Proceso:** Validar formatos → crear cuenta con `verificado = false` → generar OTP → almacenar su hash y la expiración (5 minutos, `REGISTRO_TTL_MINUTOS`) → enviar por Brevo → purgar cada 60 s y al arrancar las cuentas vencidas → al verificar, comparar el hash, marcar la cuenta y emitir el JWT. El reenvío admite máximo 3 solicitudes cada 15 minutos.
* **Salidas:** `201` con mensaje de verificación sin token; `200` con JWT al verificar; `409` si el correo ya está verificado; `403` en login sin verificar; `410` con código expirado; correo con el código.
* **Prioridad:** Alta.

* **RF0: Login Unificado**
* **Descripción:** Formulario único en `/login` (correo y contraseña); el backend responde el `rol` y el frontend redirige a `/cliente`, `/empleado` o `/admin`.
* **Entradas:** Correo y contraseña.
* **Proceso:** Buscar el usuario → comparar la contraseña con bcrypt → verificar que la cuenta esté verificada y activa → aplicar rate limiting (10 intentos fallidos cada 15 minutos) → emitir JWT de 30 minutos con el rol.
* **Salidas:** `{ ok: true, data: { token, rol, usuario } }`; `401` con credenciales inválidas; `403` si la cuenta no está verificada o está bloqueada.
* **Prioridad:** Alta.

* **RF1: Registro y Perfil de Cliente**
* **Descripción:** El cliente se registra con nombre, apellido, teléfono internacional en formato E.164 (Colombia `+57` + 10 dígitos por defecto), correo y contraseña. El teléfono se cifra en reposo. Desde su perfil actualiza nombre, apellido y teléfono, define preferencias y elimina su cuenta; el correo de acceso no se edita.
* **Entradas:** Datos personales, contraseña, token de sesión y datos de perfil.
* **Proceso:** Validar correo y teléfono → cifrar el teléfono con AES-256-CBC → aplicar bcrypt (12 rounds) a la contraseña → crear el usuario con rol `cliente` y sus preferencias → en el perfil, validar propiedad del recurso y actualizar solo los campos permitidos → en el borrado, pedir confirmación y eliminar en cascada.
* **Salidas:** Cuenta creada (pendiente de OTP); perfil actualizado; cuenta eliminada; `409` si el correo ya existe; `400` por formato inválido.
* **Prioridad:** Alta.

* **RF7: Perfil de Empleado**
* **Descripción:** El empleado ve y edita nombre, apellido y teléfono; el correo de acceso no se edita desde el perfil. Puede subir o quitar una foto opcional. El administrador también puede subir, cambiar o quitar la foto desde Equipo. La identificación y los datos laborales los gestiona el administrador, que además administra todos los empleados (CRUD, sedes, horarios y servicios con duración).
* **Entradas:** Campos de perfil, archivo de imagen y datos laborales enviados por el administrador.
* **Proceso:** Validar propiedad y formato → validar tipo y tamaño de la imagen → guardar en el volumen de medios → actualizar el registro → si no hay foto, usar las iniciales del nombre.
* **Salidas:** Perfil y foto actualizados; foto visible en la selección de estilista, la cita próxima y el detalle; `403` si el empleado intenta editar datos laborales.
* **Prioridad:** Media.

#### 3.1.2 Catálogo y reservas

* **RF18: Catálogo Público y Sedes Alternativas**
* **Descripción:** El catálogo público permite consultar categorías y servicios con portada, precio, duración y total de imágenes; el detalle se abre en modal con carrusel de hasta 6 imágenes y flechas laterales. La galería se carga bajo demanda.
* **Entradas:** Sede, categoría, identificador de servicio y de imagen.
* **Proceso:** Consultar el catálogo activo → devolver solo la portada y `total_imagenes` → cargar la galería con `GET /api/reservas/servicios/:id/imagenes` → si la sede elegida no tiene estilista para el servicio, calcular sedes alternativas y sus distancias → devolverlas con coordenadas para el mapa.
* **Salidas:** JSON de categorías y servicios; galería del servicio; sedes alternativas con mapa y opción de cambiar de sede o quitar el servicio; `404` si el servicio no existe o está inactivo.
* **Prioridad:** Media.

* **RF6: Gestión de Ubicaciones**
* **Descripción:** CRUD de sedes con nombre, dirección, departamento, ciudad y lat/lng (validación de rangos); las coordenadas alimentan los mapas Leaflet de cliente y empleado; la sede es obligatoria al reservar. Cada sede admite hasta 6 imágenes del local con portada, editable solo por el admin y visible para clientes y empleados; al hacer clic se abre una galería en modal con carrusel.
* **Entradas:** Datos de la sede, imágenes, portada y orden.
* **Proceso:** Validar rangos de latitud/longitud y campos obligatorios → guardar imágenes en el volumen de medios → garantizar una sola portada → ordenar la galería → al eliminar, verificar que no existan reservas futuras ni disponibilidad asociada.
* **Salidas:** Sede creada, actualizada o eliminada; galería pública y administrativa; `400` por coordenadas inválidas; `409` si la sede tiene dependencias.
* **Prioridad:** Alta.

* **RF2: Reserva de Cita**
* **Descripción:** Flujo guiado: (1) sede, con filtro por departamento/ciudad y preferencias del cliente; (2) categorías y servicios con búsqueda, precio y duración, con detalle en modal y carrito de 1..N servicios (máximo configurable); (3) equipo propuesto por servicio con posibilidad de cambiar estilista; (4) calendario combinado con slots donde la secuencia completa cabe y cada estilista está libre; (5) confirmación con desglose; (6) pago con QR único. Si no hay estilista en la sede, se muestran sedes alternativas con mapa.
* **Entradas:** Sede, servicios seleccionados, estilista por servicio, fecha y hora, personas (1–5) y datos de contacto del cliente autenticado.
* **Proceso:** Validar máximo configurable de servicios, máximo 5 reservas activas, anticipación ≥ 60 minutos y que cada estilista ofrezca el servicio → comprobar disponibilidad semanal, cambios temporales, descansos y festivos → calcular la duración desde `empleado_tiempo_servicio` multiplicada por personas → detectar solapes por segmento con locks por estilista/día → validar jornada y cierre de sede → congelar precios y duraciones en `reserva_servicio` → generar el `qr_token`.
* **Salidas:** Reserva creada con desglose de servicios, estilistas, horarios, personas, total calculado en servidor y QR; `409` con el motivo y la hora límite si excede turno o cierre; sedes alternativas cuando no hay estilista.
* **Prioridad:** Alta.

#### 3.1.3 Pagos y cobro

* **RF15: Pago en Línea Wompi**
* **Descripción:** El cliente paga en línea desde el paso final de la reserva o desde el panel de citas; el empleado genera un QR de pago para que el cliente pague desde su celular. Se admiten tarjeta, PSE, Nequi y Botón Bancolombia. Las llaves privadas nunca se exponen al frontend.
* **Entradas:** Reserva a pagar, método de pago, datos del pagador y evento del webhook.
* **Proceso:** Recalcular el monto en el servidor desde `reserva_servicio` → crear el `pago` en estado pendiente con referencia única → firmar la integridad → devolver `checkout_url`, `qr_data_url` y configuración del widget → validar la firma SHA256 del webhook y la idempotencia por transacción → actualizar el pago y vincular o crear el cobro → en imprevisto, anular con tarjeta y marcar el reembolso.
* **Salidas:** Intención con URL y QR; pago aprobado que confirma la reserva; pago declinado o con error que deja la reserva `pendiente`; cobro vinculado; reembolso registrado; `400` por firma inválida.
* **Prioridad:** Alta.

* **RF4: Registro de Cobro**
* **Descripción:** El cobro se registra con `UNIQUE(reserva_id)`, monto ≥ 0 y `registrado_por`; si es online queda vinculado a `pago_id` y `pagado_antes`. El empleado cobra por QR (cliente paga en su celular) o efectivo antes de iniciar; el administrador conserva su modal de cobro.
* **Entradas:** Reserva, método (`fisico` u `online`), monto y usuario que registra.
* **Proceso:** Verificar que la reserva esté activa y sin cobro previo → abrir transacción → insertar el cobro con el monto congelado → vincular el pago en línea si existe → marcar la reserva como `cobrado` al finalizar el servicio → rechazar duplicados.
* **Salidas:** Cobro registrado y reserva actualizada; `409` si la reserva ya tiene cobro; `403` si el usuario no tiene permiso sobre la sede o el turno.
* **Prioridad:** Alta.

#### 3.1.4 Operación del local

* **RF3: Validación en Entrada y Cola**
* **Descripción:** `POST /api/checkin/consultar` devuelve cliente, servicio, hora, estado de pago y total. `llegada` registra el ingreso por QR y pone al cliente en la cola. `cobro-efectivo` registra el pago físico antes de iniciar. `confirmar-pago` concilia un pago en línea sin finalizar. `iniciar` exige pago aprobado o efectivo, llegada registrada y que falten 30 minutos o menos para la cita; valida turno, jornada, descansos, duración y cruces. `finalizar` deja la reserva en `cobrado` y habilita al siguiente cliente. Se conserva `validar` como atajo atómico.
* **Entradas:** `qr_token` o identificador de reserva, empleado autenticado y método de pago cuando aplica.
* **Proceso:** Buscar por `qr_token` indexado → validar ventana de ±120 minutos y estado → registrar la llegada y encolar → verificar el pago → iniciar con las validaciones de llegada, turno, jornada, descansos, duración y cruces → finalizar y avanzar la cola.
* **Salidas:** Ficha del cliente con estado y total; cola actualizada; reserva `en_curso` o `cobrado`; `409` con el motivo cuando no procede iniciar; `404` si el token no existe.
* **Prioridad:** Alta.

* **RF10: Panel del Empleado**
* **Descripción:** El empleado ve la Cola de hoy con citas en servicio, en espera y programadas, y una agenda/timeline del día con color por estado (`pendiente` gris, `en curso` azul, `cobrado` verde, `cancelada` rojo). Dispone de botones rápidos `[Escanear QR]`, `[Validar]`, `[Cobrar]`, `[Atender]` y `[Finalizar]`, resumen del día y mapa de la sede. La tarjeta Mi desempeño muestra, para el mes navegable, los cortes realizados y lo ganado según su comisión.
* **Entradas:** Empleado autenticado, fecha y mes consultado.
* **Proceso:** Consultar la agenda del empleado → agrupar por estado → calcular el desempeño con el mismo criterio de la nómina → refrescar por WebSocket cuando cambie la disponibilidad o una reserva.
* **Salidas:** Cola y timeline del día, resumen y KPIs personales, mapa de la sede; `403` si consulta datos de otro empleado.
* **Prioridad:** Alta.

#### 3.1.5 Agenda y disponibilidad

* **RF9: Disponibilidad del Empleado**
* **Descripción:** El empleado autogestiona su semana en un kanban de 7 columnas: por cada día asigna una sola sede fija, un horario y uno o más descansos. Los descansos se guardan automáticamente, con modo todo el día o varios rangos de horas. Se elige Fijo semanal o Solo esta fecha; el temporal se guarda en `empleado_descanso_temporal` y no cambia la plantilla fija. Si el descanso se cruza con citas futuras, se listan las afectadas, se confirma la cancelación, se notifica al cliente y se reutiliza el flujo de reembolso. Los festivos de Colombia se cierran por defecto; el admin puede abrir sedes y cada empleado decide si trabaja mediante opt-in. Al cambiar la sede de un día se advierte y se cancelan las reservas futuras de la sede anterior con motivo `"El empleado cambió de sede"`. También puede reportar un imprevisto de un día: se cancela la cita de cada cliente, se bloquea la fecha, se notifica por correo y se intenta reembolsar el pago online.
* **Entradas:** Empleado, día, sede, horario, descansos, rango de fechas, tipo de cambio (fijo o temporal) y motivo del imprevisto.
* **Proceso:** Validar solapes y jornada → guardar la plantilla o el cambio temporal → detectar citas afectadas → cancelar con el motivo → notificar → iniciar el reembolso → recalcular festivos y disponibilidad pública → emitir el evento en tiempo real.
* **Salidas:** Plantilla y cambios temporales persistidos; citas canceladas y notificadas; reembolsos iniciados; calendario público con las franjas marcadas como Descanso; `409` si el horario no cabe en la jornada.
* **Prioridad:** Alta.

* **RF16: Autoservicio del Empleado**
* **Descripción:** El empleado gestiona su perfil (nombre, apellido, teléfono y foto opcional), elige los servicios que realiza en Mis servicios y ajusta su duración entre 5 y 480 minutos; el precio solo lo modifica el administrador.
* **Entradas:** Servicio, duración en minutos, datos de perfil e imagen.
* **Proceso:** Validar el rango de duración y que el servicio exista → insertar o actualizar en `empleado_tiempo_servicio` → invalidar la caché de disponibilidad → usar la duración en la próxima reserva.
* **Salidas:** Servicios y duraciones actualizados; duración efectiva aplicada en el cálculo de reservas; `400` si la duración está fuera de rango.
* **Prioridad:** Media.

#### 3.1.6 Administración

* **RF11: Panel del Administrador**
* **Descripción:** Pantalla fija con (a) 4 KPIs (ingresos del día, citas del día, ocupación promedio por sede y citas sin pago), (b) timeline “El día en el salón” por sede con filtros de departamento, ciudad, sede y fecha, (c) agenda del día con acciones de validación y cobro, (d) tarjetas Requiere atención, Resumen por sede y Pagos del día, y (e) sidebar a las páginas independientes: Hoy, Agenda, Equipo, Servicios, Presentación, Sedes, Horarios, Clientes, Reportes y Actividad. Horarios integra el planificador por empleado y la pestaña Jornada por sede; Equipo crea cuentas con rol fijo.
* **Entradas:** Administrador autenticado, filtros de ubicación y fecha, y formularios de cada sección.
* **Proceso:** Consultar agregados por sede y fecha → aplicar filtros → ejecutar el CRUD de la sección → validar el rol en cada operación → refrescar por WebSocket.
* **Salidas:** Dashboard y secciones con datos actualizados; registros creados, editados o eliminados; `403` fuera del rol `admin`.
* **Prioridad:** Alta.

* **RF5: Generación de Reportes**
* **Descripción:** El administrador visualiza ventas por día (total y desglose proporcional por servicio en reservas multi-servicio), ocupación con porcentaje por sede, clientes recurrentes y nómina por empleado o consolidada, con filtro de sede y período, porcentaje de comisión y PDF descargable. La nómina usa solo servicios completados y pagados.
* **Entradas:** Rango de fechas, sede y empleado.
* **Proceso:** Agregar cobros de servicios completados y pagados → prorratear el monto en reservas multi-servicio → calcular ocupación sobre la jornada configurada → aplicar el porcentaje de comisión → generar el PDF.
* **Salidas:** Reportes en pantalla y PDF descargable; `403` fuera del rol `admin`.
* **Prioridad:** Media.

* **RF12: Gestión de Logs**
* **Descripción:** El administrador accede a `logs.txt` (actividad) y `errores.txt` (fallos) con búsqueda por palabra clave, filtro por fecha (día Bogotá), filtro por severidad exacta (`INFO`, `WARN`, `ERROR`), visor con nivel y formato, y exportación `.txt` por rango de líneas. El logger Pino escribe ambos archivos automáticamente.
* **Entradas:** Palabra clave, fecha, severidad y rango de líneas.
* **Proceso:** Leer los archivos con límites de tamaño → filtrar y paginar → serializar la vista → exportar la selección.
* **Salidas:** Líneas filtradas en el visor; archivo `.txt` descargable; `403` fuera del rol `admin`.
* **Prioridad:** Media.

* **RF14: Portada Pública y Presentación**
* **Descripción:** La ruta pública `/` muestra hero, “cómo funciona”, carrusel de servicios con detalle, galería de imágenes y videos del salón, sedes y cierre con CTA. El contenido se obtiene de `/api/presentacion` y del catálogo público. El administrador edita textos y medios en Admin → Presentación, con vista previa, orden, visibilidad, carga de imágenes y videos y varias fuentes por video. La información vive en `sgp_presentacion` y el volumen `sgp-presentacion-media`.
* **Entradas:** Textos, imágenes, videos, orden, visibilidad y fuentes alternativas.
* **Proceso:** Guardar en la base separada → validar tipo y tamaño → servir los medios desde el volumen → aplicar orden y visibilidad → tolerar fallos parciales del catálogo.
* **Salidas:** Portada pública actualizada y vista previa; medios servidos; la operación de reservas y pagos no se ve afectada.
* **Prioridad:** Alta.

#### 3.1.7 Experiencia del cliente

* **RF8: Panel de Citas del Cliente**
* **Descripción:** El cliente ve su próxima cita y sus reservas en pestañas Próximas, Historial y Canceladas; la tarjeta principal muestra estado, estado de pago, fecha, servicios, estilista, sede, personas, duración y total. Al abrir el detalle se muestra el mapa de la sede, la galería de fotos, el QR y su descarga; permite cancelar y pagar en línea las reservas activas impagas. Dispone de un buzón persistente en `/cliente/mensajes` con avisos de cancelación, motivo y estado del reembolso, y un contador de no leídos.
* **Entradas:** Cliente autenticado, reserva seleccionada y acción solicitada.
* **Proceso:** Consultar las reservas por estado → cargar el detalle y la galería → validar reglas de cancelación → cancelar y notificar → generar o descargar el QR → marcar los mensajes como leídos.
* **Salidas:** Panel con pestañas, detalle con mapa y QR, QR descargable, buzón y contador; `409` si la reserva ya no admite la acción.
* **Prioridad:** Media.

* **RF17: Preferencias y Tema**
* **Descripción:** El cliente y el empleado definen departamento/ciudad preferidos, rango horario y granularidad del calendario (15/30/60 min); las preferencias se usan para prefiltrar sedes y slots. El tema claro/oscuro/sistema se persiste en `localStorage` (`sgp_tema`) y el modelo `preferencia_usuario` conserva el campo `tema`; el QR siempre se muestra sobre blanco.
* **Entradas:** Departamento, ciudad, hora desde, hora hasta, granularidad y tema.
* **Proceso:** Validar valores → persistir en `preferencia_usuario` → aplicar el prefilto en la reserva → aplicar el tema con `data-theme` y respetar `prefers-color-scheme` cuando el valor es `sistema`.
* **Salidas:** Preferencias guardadas; sedes y slots prefiltrados; tema aplicado y persistido; QR sobre fondo blanco.
* **Prioridad:** Media.

### 3.2 Requisitos No Funcionales

#### 3.2.1 Rendimiento

* **RNF1:** Consultas indexadas (`qr_token`, `inicia_en`, `empleado_id`, entre otras) y paginación implícita por fecha; la validación de un QR se resuelve en menos de 0.5 s. El listado de catálogo devuelve solo la portada y `total_imagenes`; la galería se carga bajo demanda. La portada pública obtiene catálogo y presentación en paralelo y tolera fallos parciales. Los agregados de reportes se calculan en el servidor con SQL, no en el navegador.

#### 3.2.2 Seguridad

* **RNF2:** Contraseñas con bcrypt (12 rounds); teléfono cifrado en reposo con AES-256-CBC (`AES_SECRET`); JWT de 30 minutos; RBAC por rol y por sede/turno; rate limiting (10 intentos fallidos cada 15 minutos en autenticación, 3 reenvíos de OTP cada 15 minutos); Helmet; CORS restringido; SQL parametrizado; webhook de Wompi con firma SHA256; llaves privadas solo en backend. HTTPS obligatorio en producción (la demo local usa HTTP y `localhost` para la cámara).

#### 3.2.3 Fiabilidad y Disponibilidad

* **RNF3:** Transacciones (`withTransaction`), locks por empleado/día y `UNIQUE(reserva_id)` evitan dobles cobros y solapes; el webhook de Wompi es idempotente; manejo centralizado de errores PostgreSQL (23505, 23503, 23514, 22P02) con mensajes claros. Ninguna operación de cobro o cancelación deja estados intermedios.
* **RNF4:** Despliegue por pods independientes (`sgp-db`, `sgp-app`) con volumen persistente; el reinicio del backend no pierde datos. La base y el volumen de presentación son independientes de la operación de reservas y pagos. Los logs se escriben en archivo y sobreviven al reinicio del proceso.

#### 3.2.4 Usabilidad

* **RNF7:** Interfaz en español, responsive desde 320 px, con foco visible, contraste AA, etiquetas asociadas, `aria-live` en avisos y diálogos con `role="dialog"`, `aria-modal`, cierre con Escape y foco atrapado y devuelto. Tema claro, oscuro y sistema respetando `prefers-color-scheme`, con persistencia en `sgp_tema`. Movimiento discreto y respeto de `prefers-reduced-motion`. Los formularios largos y las acciones de reserva usan barras sticky; las listas extensas usan buscadores, no `<select>` con decenas de opciones.

#### 3.2.5 Mantenibilidad y Portabilidad

* **RNF5:** Arquitectura feature-based (`routes → controller → service → model`), frontend modular por funcionalidad y secciones; ESLint limpio; suites de integración (69), datos (18), esquema (101), unitarias (63), E2E (47), regresión 10x10 (129), verificación semanal (≈70, varía según el día) y presentación (6); cobertura ≥ 80 % de líneas; documentación de API autogenerada (Swagger en `/api/docs`).
* **RNF6:** Backend Node.js/Express compatible con Podman y Kubernetes (manifiestos YAML de pods); dos bases PostgreSQL 17 y un volumen de medios independiente; configuración por variables de entorno sin cambios de código.

### 3.3 Requisitos de Interfaz Externa

#### 3.3.1 Interfaz de Usuario

| ID | Requisito | Descripción |
|----|-----------|-------------|
| UI1 | Responsividad | Usable en móvil (≥ 320 px), tablet y escritorio; menú hamburguesa, tablas con scroll interno y planificador con scroll horizontal. |
| UI2 | Accesibilidad | Diálogos con `role="dialog"`, `aria-modal`, cierre con Escape, foco atrapado y retorno; labels asociados, aria-labels en iconos, `aria-live` en avisos y contraste AA. |
| UI3 | Idioma | Interfaz siempre en español; no hay conmutador de idioma ni preferencia por usuario. |
| UI4 | Tema | Tema claro, oscuro o “sistema”, persistido en `localStorage` (`sgp_tema`) y con soporte de `prefers-color-scheme`; el QR siempre se muestra sobre fondo blanco. |
| UI5 | Preferencias de interfaz | El usuario puede definir departamento/ciudad preferidos, rango horario y granularidad del calendario (15/30/60 min); se usan para prefiltrar sedes y slots. |
| UI6 | Movimiento | Transiciones discretas, sin gradientes ni sombras decorativas; se respeta `prefers-reduced-motion` y no hay desplazamiento horizontal en ningún breakpoint. |

Flujos de navegación principales:

- **Público:** `/` (portada) → detalle de servicio (modal) → `/login` o `/registro`.
- **Cliente:** `/login` → `/cliente` → nueva reserva (sede → servicios → estilista → calendario → confirmación → pago) → `/cliente/mensajes`.
- **Empleado:** `/login` → `/empleado` → cola del día → escanear/validar QR → cobrar → iniciar → finalizar → `/empleado/mi-disponibilidad`, `/empleado/mis-servicios`, `/empleado/mi-perfil`.
- **Administrador:** `/login` → `/admin` → secciones Hoy, Agenda, Equipo, Servicios, Presentación, Sedes, Horarios, Clientes, Reportes y Actividad.

El shell de empleado y administrador es fijo: sidebar y barra superior no scrollean, el contenido sí. Solo cobro, QR y acciones puntuales usan ventana flotante.

#### 3.3.2 Interfaz de Hardware

| ID | Requisito | Descripción |
|----|-----------|-------------|
| HW1 | Lectura QR | Entrada manual del token y vista de cámara con solicitud de permisos; procesamiento de validación en menos de 0.5 s (consulta indexada por `qr_token`). Requiere HTTPS o `localhost`. |
| HW2 | Dispositivos de operación | El cliente usa teléfono o computador con navegador moderno; el empleado y el administrador pueden operar desde escritorio o tablet. No se exige hardware especializado ni impresora térmica. |

#### 3.3.3 Interfaz de Software

| ID | Requisito | Descripción |
|----|-----------|-------------|
| API1 | Endpoints REST | `/api/auth/*`, `/api/clientes/*`, `/api/ubicaciones/*`, `/api/reservas/*` (catálogo, categorías, servicios, imágenes, disponibilidad, disponibilidad-combo, empleados por servicio/sede, jornada, festivos, configuración, agenda, `me`, empleado/día, cancelar-día y empleado-tiempos-servicio), `/api/checkin/*` (consultar, llegada, cobro-efectivo, confirmar-pago, iniciar, finalizar y validar), `/api/pagos/*` (intención, consulta, verificación y webhook), `/api/reportes/*` (incluido `/mi-resumen` del empleado), `/api/empleados/disponibilidad/*` (todas, temporales, festivos y `/descansos`), `/api/logs/*`, `/api/preferencias`, `/api/presentacion/*` (pública, admin, configuración, media, orden y fuentes) y `/api/healthcheck`. La especificación OpenAPI de `/api/docs` cubre auth, clientes, ubicaciones, reservas, checkin, pagos, reportes, disponibilidad básica, logs y preferencias; presentación y las extensiones de disponibilidad se documentan en `README.md` y en este SRS. |
| API2 | Autenticación JWT | Tokens con expiración de 30 minutos (`JWT_EXPIRES_IN=30m`). |
| API3 | Contrato de respuesta | `{ "ok": true, "data": {...} }` o `{ "ok": false, "error": "mensaje" }`. |
| API4 | Integraciones externas | Wompi (intención, webhook, verificación y anulación), Brevo API v3 (OTP y notificaciones) y OpenStreetMap/Nominatim (mapas y geocodificación). Todas se invocan desde el backend; ninguna llave privada llega al navegador. |

#### 3.3.4 Interfaz de Comunicaciones

| ID | Requisito | Descripción |
|----|-----------|-------------|
| COM1 | WebSocket | Canal `/ws` con eventos `conexion`, `disponibilidad.actualizada` y `reserva.actualizada` para refrescar paneles y notificar cancelaciones. |
| COM2 | HTTP/HTTPS | API REST sobre HTTP en desarrollo y HTTPS obligatorio en producción; cuerpos y respuestas en JSON UTF-8. |
| COM3 | Correo saliente | Envío transaccional por Brevo API v3 (OTP y avisos de cancelación); remitente y plantillas configurables por entorno. |

### 3.4 Restricciones de Diseño

- **Despliegue:** Podman con `kube play`, dos pods (`sgp-db` y `sgp-app`) en la red `sgp-net`; sin Docker ni orquestadores adicionales.
- **Persistencia:** PostgreSQL 17 con SQL directo y `pg`; prohibido introducir ORM. Esquema canónico en `db/init.sql`.
- **Lenguaje:** JavaScript sin TypeScript; React 19 + Vite en el frontend y CommonJS en el backend.
- **Arquitectura backend:** feature-based con `routes → controller → service → model`; toda regla de negocio vive en el servicio, nunca en el controlador.
- **Frontend:** componentes base propios en `frontend/src/componentes/ui/`; los tokens visuales viven en `frontend/src/index.css` y no se usan colores sueltos.
- **Separación de datos:** la portada pública usa la base `sgp_presentacion` y el volumen `sgp-presentacion-media`; no comparte tablas con la operación.
- **Cálculos:** totales, comisiones y prorrateos se ejecutan en el servidor; el navegador solo presenta.
- **Logs:** Pino escribe `logs.txt` y `errores.txt`; no se permite `console.log` como mecanismo de auditoría.

### 3.5 Atributos del Sistema de Software

| Atributo | Requisito |
|----------|-----------|
| **Flexibilidad** | El máximo de servicios por reserva se configura en `configuracion.max_servicios_reserva` (1 a 10) sin recompilar; las sedes, jornadas, servicios y duraciones son datos, no código. |
| **Reusabilidad** | Los componentes de `frontend/src/componentes/ui/` y los servicios de cada feature se reutilizan entre los paneles de cliente, empleado y administrador. |
| **Portabilidad** | La configuración se inyecta por variables de entorno; los manifiestos de pod son independientes de la máquina anfitriona. |
| **Auditabilidad** | Cada cobro registra `registrado_por`; los logs separan actividad y errores; la matriz de trazabilidad enlaza requisito, módulo y prueba. |
| **Escalabilidad** | El modelo multi-sede y multi-estilista no requiere cambios de esquema para agregar sedes o empleados; las consultas están indexadas por fecha y empleado. |
| **Interoperabilidad** | API REST con contrato uniforme y OpenAPI publicado en `/api/docs`; integraciones externas encapsuladas en `integrations/`. |
| **Privacidad** | Minimización de datos, cifrado del teléfono en reposo y borrado de cuenta a solicitud del cliente. |
| **Mantenibilidad evolutiva** | Versionado del esquema y de la ERS; la documentación anterior se conserva congelada en `docs/old/`. |

---

## 4. Apéndices

### Apéndice A: Diagramas de Casos de Uso

El diagrama editable está en [`casos-uso.drawio`](casos-uso.drawio) (página única). Contiene la frontera del sistema, tres actores primarios (Cliente, Empleado, Administrador), tres actores secundarios (Wompi, Brevo, OpenStreetMap) y 32 casos de uso con su requisito asociado.

| CU | Caso de uso | Actor(es) | RF | Relaciones |
|----|-------------|-----------|----|------------|
| CU-01 | Registrarse | Cliente | RF1 | `«include»` → CU-02 |
| CU-02 | Verificar cuenta (OTP) | Cliente | RF13 | incluido por CU-01 |
| CU-03 | Iniciar sesión | Cliente, Empleado, Administrador | RF0 | — |
| CU-04 | Consultar catálogo y sedes | Cliente | RF18, RF6 | incluido por CU-05 |
| CU-05 | Reservar cita | Cliente | RF2 | `«include»` → CU-04, CU-06; extendido por CU-07 |
| CU-06 | Consultar disponibilidad | Cliente | RF9 | incluido por CU-05 |
| CU-07 | Pagar en línea | Cliente | RF15 | `«extend»` → CU-05 |
| CU-08 | Ver mis citas | Cliente | RF8 | extendido por CU-09 |
| CU-09 | Cancelar reserva | Cliente | RF8 | `«extend»` → CU-08 |
| CU-10 | Editar perfil y preferencias | Cliente | RF1, RF17 | — |
| CU-11 | Ver panel del día | Empleado | RF10 | — |
| CU-12 | Validar QR y registrar llegada | Empleado | RF3 | — |
| CU-13 | Registrar cobro | Empleado | RF4 | extendido por CU-14 |
| CU-14 | Generar QR de pago | Empleado | RF15 | `«extend»` → CU-13 |
| CU-15 | Iniciar y finalizar servicio | Empleado | RF3 | — |
| CU-16 | Gestionar disponibilidad y descansos | Empleado | RF9 | — |
| CU-17 | Reportar imprevisto | Empleado | RF9 | `«include»` → CU-18 |
| CU-18 | Reembolsar pago | Empleado | RF15 | incluido por CU-17 |
| CU-19 | Gestionar mis servicios | Empleado | RF16 | — |
| CU-20 | Ver dashboard | Administrador | RF11 | — |
| CU-21 | Planificar horarios | Administrador | RF11, RF9 | — |
| CU-22 | Gestionar equipo | Administrador | RF7, RF16 | — |
| CU-23 | Gestionar catálogo | Administrador | RF11 | — |
| CU-24 | Gestionar sedes | Administrador | RF6 | — |
| CU-25 | Editar presentación | Administrador | RF14 | — |
| CU-26 | Ver reportes | Administrador | RF5 | — |
| CU-27 | Ver logs | Administrador | RF12 | — |
| CU-28 | Moderar clientes | Administrador | RF11 | — |
| CU-29 | Validar QR y cobrar | Administrador | RF3, RF4 | — |
| CU-30 | Conciliar webhook de pago | Wompi | RF15 | — |
| CU-31 | Enviar OTP y notificaciones | Brevo | RF13 | — |
| CU-32 | Mostrar mapas y geocodificar | OpenStreetMap | RF6, RF8 | — |

### Apéndice B: Modelos de Datos / Entidad-Relación

El modelo entidad-relación editable está en [`../modelos-uml.drawio`](../modelos-uml.drawio), página **Modelo ER**. La correspondencia entre el diagrama y el esquema real se documenta en [`../modelo-datos.md`](../modelo-datos.md) y se verifica automáticamente con `tests/esquema.sh`.

| Base | Contenido |
|------|-----------|
| `sgp` | 19 tablas operativas: usuarios, perfiles, sedes, catálogo, reservas por segmento, disponibilidad, jornadas, pagos, cobros, logs y preferencias. |
| `sgp_presentacion` | 3 tablas: `presentacion_config`, `presentacion_media` y `presentacion_fuente`. |

Entidades principales y relaciones: `usuario` 1:1 `preferencia_usuario`; `reserva` 1:N `reserva_servicio` (cada segmento congela servicio, estilista, horario y precio); `reserva` 1:0..1 `cobro` y 1:0..1 `pago`; `servicio_categoria` 1:N `servicio_catalogo` 1:N `servicio_imagen`; `empleado` 1:N `empleado_disponibilidad`, `empleado_descanso_temporal`, `empleado_tiempo_servicio` y `empleado_cambio_temporal`.

### Apéndice C: Prototipos de Pantalla / Mockups

Las capturas por rol están documentadas en [`../mockups.md`](../mockups.md), con vistas de login, registro y verificación, panel y reserva del cliente, panel del empleado, dashboard, planificador, jornada, reportes y logs del administrador.

> **Deuda documental:** los archivos PNG de `docs/img/` fueron eliminados del repositorio en el commit `88025cb` (2026-10-29) y aún no se han regenerado; los enlaces de `mockups.md` no resuelven. La regeneración prevista usa Chromium/Playwright a 1440, 768 y 390 px en tema claro y oscuro.

### Apéndice D: Glosario

| Término | Definición |
|---------|------------|
| Activas (reservas) | Reservas en estado `pendiente`, `confirmada` o `en_curso`. |
| Cobro | Registro de pago asociado 1:1 a una reserva (`fisico` u `online`). |
| Disponibilidad | Plantilla semanal `(empleado, sede, día, hora_inicio, hora_fin, descansos)`; una sede por día por empleado, cambios temporales y opt-in de festivos. |
| Imprevisto | Cancelación de un día reportada por el empleado; bloquea la fecha, cancela las citas, notifica y gestiona el reembolso. |
| Jornada | Horario de atención de una sede en una fecha (`jornada`). |
| Kanban de disponibilidad | Tablero semanal del empleado con 7 columnas (LUN–DOM), una sede fija por día, horario y descansos. |
| Panel de citas | Vista del cliente con próxima cita y pestañas de próximas, historial y canceladas. |
| Pago Wompi | Intento de pago digital con referencia única, estado, monto, método y transacción; se concilia con webhook o verificación. |
| Planificador | Matriz administrador empleados × días con sede, turno y citas. |
| Portada pública | Página `/` con presentación del salón, servicios, sedes y CTA; se edita en Admin → Presentación. |
| Preferencias | Departamento/ciudad, rango horario y granularidad del calendario por usuario. |
| QR token | UUID único por reserva usado para validar el ingreso. |
| Reembolso | Anulación o devolución de un pago Wompi; automática para tarjeta en imprevisto y pendiente para otros métodos. |
| Seed demo | Dataset masivo reproducible (`semillar-demo.js`) con sedes, empleados, clientes, reservas y cobros. |
| Segmento | Cada servicio de una reserva multi-servicio, con su estilista, horario y precio congelado en `reserva_servicio`. |
| Tema | Preferencia visual claro/oscuro/sistema, persistida en `sgp_tema`. |
| Ventana de validación | Intervalo ±120 minutos alrededor de la hora de la cita; el inicio se permite hasta 30 minutos antes. |

### Apéndice E: Matriz de Trazabilidad (RF ↔ F ↔ CU ↔ módulo ↔ prueba)

| RF | F | CU | Módulo backend | Módulo frontend | Prueba |
|----|---|----|----------------|-----------------|--------|
| RF0 | F6 | CU-03 | `features/auth/*` | `funcionalidades/auth/login-page.jsx` | `tests/api.sh` (login admin/empleado), `tests/e2e.py` |
| RF1 | F1 | CU-01, CU-10 | `features/auth/*`, `shared/utils/telefono.js` | `auth/registro-page.jsx` | `tests/api.sh` (registro 201), E2E, unitarias auth |
| RF2 | F2 | CU-04, CU-05, CU-06 | `features/reservas/*` | `cliente/nueva-reserva.jsx` | E2E (reserva, duración, solape 409), unitarias reservas, regresión 10x10, verificación semanal |
| RF3 | F3 | CU-12, CU-15, CU-29 | `features/checkin/*` | `empleado/empleado-dashboard.jsx` | `tests/regresion_10x10.py` (llegada, inicio, finalización, acceso por empleado), E2E (cobrado y doble cobro), unitarias checkin |
| RF4 | F4 | CU-13, CU-29 | `features/checkin/*`, `features/pagos/*` | `empleado/empleado-dashboard.jsx`, `componentes/pagos/*` | `tests/regresion_10x10.py` (QR, webhook, efectivo, pago vinculado), E2E, unitarias pagos/checkin |
| RF5 | F5 | CU-26 | `features/reportes/*` | `admin/secciones/reportes-seccion.jsx` | `tests/api.sh` (ocupación admin), E2E (ventas/ocupación), unitarias reportes |
| RF6 | F7 | CU-04, CU-24, CU-32 | `features/ubicaciones/*` | `admin/secciones/sedes-seccion.jsx`, `cliente/nueva-reserva.jsx`, `empleado/empleado-dashboard.jsx` | `tests/api.sh` (catálogo público), E2E (crear/eliminar sede), unitarias ubicaciones y pruebas de imagen de sede |
| RF7 | F6, F1 | CU-22 | `features/clientes/*`, `features/auth/*` | `empleado/mi-perfil.jsx`, `admin/secciones/empleados-seccion.jsx`, `cliente/nueva-reserva.jsx` | Unitarias (`auth.service`, `clientes.service`), manual |
| RF8 | F8 | CU-08, CU-09 | `features/reservas/*` (me), `features/notificaciones/*` | `cliente/cliente-dashboard.jsx`, `cliente/mensajes.jsx` | Capturas (`docs/mockups.md`), E2E (`/reservas/me`), unitarias notificaciones, Playwright del buzón |
| RF9 | F9 | CU-06, CU-16, CU-17, CU-21 | `features/disponibilidad/*` | `admin/secciones/planificador-horarios.jsx`, `empleado/mi-disponibilidad.jsx` | E2E (cancelación con motivo exacto), `tests/datos.sh`, unitarias disponibilidad, verificación semanal |
| RF10 | F10 | CU-11 | `features/reservas/*` | `empleado/empleado-dashboard.jsx` | Capturas, E2E |
| RF11 | F11 | CU-20, CU-21, CU-23, CU-28 | `features/*` | `admin/admin-dashboard.jsx` + `admin/secciones/*` | Capturas (dashboard/planificador), `tests/api.sh` (agenda y cuentas), verificación semanal |
| RF12 | F12 | CU-27 | `features/logs/*` | `admin/secciones/logs-seccion.jsx` | `tests/api.sh` (actividad 200/401, export text/plain), unitarias logs |
| RF13 | F13 | CU-02, CU-31 | `features/auth/*`, `integrations/email/mailer.js` | `auth/verificar-page.jsx` | `tests/api.sh` (registro, re-registro sin verificar, 403, código incorrecto), unitarias (reemplazo y purga de expirados) |
| RF14 | F14 | CU-25 | `features/presentacion/*` | `presentacion/presentacion-page.jsx`, `admin/secciones/presentacion-seccion.jsx` | `tests/presentacion.sh`, `tests/verificacion_semana.py`, capturas |
| RF15 | F15 | CU-07, CU-14, CU-18, CU-30 | `features/pagos/*`, `features/checkin/*`, `features/reservas/*` | `componentes/pagos/*`, `cliente/cliente-dashboard.jsx`, `empleado/empleado-dashboard.jsx` | `tests/api.sh` (RBAC, webhook firma inválida), `tests/e2e.py`, `tests/regresion_10x10.py`, unitarias `wompi`/`pagos` |
| RF16 | F16 | CU-19, CU-22 | `features/reservas/*`, `features/clientes/*` | `empleado/mis-servicios.jsx`, `empleado/mi-perfil.jsx` | Unitarias (`reservas`, `clientes`), manual |
| RF17 | F17 | CU-10 | `features/preferencias/*` | `cliente/mi-perfil.jsx`, `cliente/nueva-reserva.jsx`, `contexto/tema-context.jsx` | `tests/regresion_10x10.py` (preferencias), unitarias preferencias, manual/capturas |
| RF18 | F18 | CU-04 | `features/reservas/*` | `cliente/nueva-reserva.jsx`, `componentes/servicios/*` | Unitarias reservas, `tests/api.sh` (catálogo/galería), `tests/verificacion_semana.py` |
| UI1–UI6 | F1–F18 | — | — | `componentes/*`, `contexto/tema-context.jsx` | Capturas en español y móvil (`docs/mockups.md`), revisión manual |
| API1–API4 | — | — | `routes/api.routes.js`, `backend/src/docs/openapi.js` | — | `tests/api.sh` (docs/openapi 200, RBAC, contrato) |
| COM1–COM3 | — | — | `integrations/realtime/ws-hub.js`, `integrations/email/mailer.js` | `hooks/use-websocket.js` | E2E (RF9 emite `reserva.actualizada`) |
| RNF2 | — | — | `shared/utils/*`, middlewares | — | `tests/unit/*` (encriptación/telefono), revisión de cabeceras |
| RNF5 | — | — | — | — | `tests/unit/*` con cobertura, `tests/api.sh`, `tests/datos.sh`, `tests/esquema.sh`, `tests/e2e.py`, `tests/regresion_10x10.py`, `tests/verificacion_semana.py`, `tests/presentacion.sh` |

> Estado general: todos los RF0–RF18 están implementados y verificados por al menos un tipo de prueba; las funciones sin prueba automatizada se validan manualmente o con capturas. Ver `docs/plan-pruebas.md` para la estrategia y el reporte de cobertura.
