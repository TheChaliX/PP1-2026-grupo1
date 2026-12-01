# Entrega final: Exposición

**Materia:** Práctica Profesionalizante I (PP1) — 2026
**Proyecto:** AlojAR — Sistema de reservas de alojamientos
**Grupo:** Grupo 1 — Sarco Thiago, Nanzer Benjamin, Chalita Antonio y Hernandes German Mateo
**Fecha de la mesa:** 01/12/2026 (final del 2do llamado de diciembre)

Este README parte de lo entregado en la [Entrega 4](../4ta-entrega/README.md) y suma lo que fuimos cambiando para la exposición final, a partir de la devolución del docente.

## Cómo levantarlo

1. **Base (PostgreSQL en Neon):** la estructura está en `backend/db/schema.sql`. Se corre desde el SQL Editor de Neon. Usa `CREATE TABLE IF NOT EXISTS` y `ADD COLUMN IF NOT EXISTS`, así que sobre la base actual no borra nada y en una base vacía crea todas las tablas.
2. **Backend:** definir las variables de entorno y correr `OpenlodgeApplication`.
   - IntelliJ: *Run → Edit Configurations → Environment variables*.
   - `DB_URL`: dirección JDBC de la base de Neon.
   - `DB_USER`: usuario de la base.
   - `DB_PASSWORD`: contraseña de la base.
   - `MAIL_USER`: el Gmail desde el que salen los correos (confirmación de cuenta y código de recuperación).
   - `MAIL_PASSWORD`: una *contraseña de aplicación* de ese Gmail, no la contraseña normal. Se crea en la cuenta de Google: *Seguridad → Verificación en dos pasos → Contraseñas de aplicaciones* (hace falta tener activada la verificación en dos pasos).
   - `FRONTEND_URL` (opcional): solo si el link del correo da 404. Por defecto es `http://127.0.0.1:5500/frontend`; si Live Server abre directamente la carpeta `frontend`, usar `http://127.0.0.1:5500`.
   - Los valores los tiene cada integrante; ninguno está en el repo. Las tres de la base son obligatorias: si falta alguna, el backend no arranca. Sin las del correo el backend arranca, pero no se mandan los mails.
   - Después de un `git pull` que agregue dependencias, hacer *Reload* del proyecto Maven en IntelliJ.
   - Si las tablas están vacías, al arrancar el backend carga los datos iniciales.
3. **Frontend:** abrir `frontend/index.html` con Live Server (puerto 5500). La dirección del backend está en una sola constante: `API_BASE` en `assets/js/sesion.js`.

La estructura de la base la define el script; Hibernate corre con `ddl-auto=validate` y solo verifica que coincida con las entidades.

**Base:** se usa PostgreSQL alojado en Neon (en la nube) en lugar de MySQL local, con el visto bueno del docente.

## Pantallas y módulos

| Módulo | Pantalla | JS | Endpoints principales | Tablas |
|---|---|---|---|---|
| **Acceso** | `login.html`, `registro.html`, `verificar.html`, `recuperar.html` | `login.js`, `registro.js`, `verificar.js`, `recuperar.js`, `sesion.js` | `/api/auth/*`, `POST /api/usuarios/{id}/cambiar-modo` | `usuario`, `tipo_usuario` |
| **Buscar** | `catalogo.html` | `catalogo.js` | `GET /api/hospedajes`, `GET /api/servicios` | `hospedaje`, `ciudad`, `servicio_hospedaje`, `servicio`, `hospedaje_imagen`, `reserva`, `bloqueo` |
| **Detalle** | `detalle.html?id=N` | `detalle.js` | `GET /api/hospedajes/{id}`, `GET /api/reservas/hospedaje/{id}/ocupacion` | `hospedaje` (+ las de Buscar), `reserva`, `bloqueo` |
| **Reservar** | `detalle.html` (formulario) | `detalle.js` | `POST /api/reservas` | `reserva` |
| **Mis reservas (huésped)** | `reservas.html` | `reservas.js` | `GET /api/reservas/usuario/{id}`, `PUT /api/reservas/{id}/fechas`, `POST /api/reservas/{id}/cancelar` | `reserva` |
| **Reservas recibidas (anfitrión)** | `reservas-recibidas.html` | `reservas-recibidas.js` | `GET /api/reservas/anfitrion/{id}`, `POST /api/reservas/{id}/cancelar-anfitrion` | `reserva` ⨝ `hospedaje` ⨝ `usuario` |
| **Mis propiedades** | `mis-propiedades.html` | `mis-propiedades.js` | `GET /api/hospedajes/anfitrion/{id}`, `POST /api/hospedajes/{id}/estado`, `DELETE /api/hospedajes/{id}` | `hospedaje` |
| **Publicar / editar** | `publicar-alojamiento.html` | `publicar-alojamiento.js` | `POST` y `PUT /api/hospedajes`, `POST /api/imagenes`, `GET /api/ciudades` | `hospedaje`, `hospedaje_imagen`, `imagen`, `servicio_hospedaje` |
| **Bloquear fechas** | `calendario.html` | `calendario.js` | `/api/hospedajes/{id}/bloqueos`, `DELETE /api/bloqueos/{id}` | `bloqueo` |
| **Perfil** | `perfil.html` | `perfil.js` | `PUT /api/usuarios/{id}` | `usuario` |

## Contrato de la API

Base: `http://localhost:8080/api`. Todas las respuestas son JSON. Los errores devuelven `{ "mensaje": "..." }` con el código HTTP correspondiente.

### Acceso

| Método | Ruta | Body | Respuesta | Errores |
|---|---|---|---|---|
| POST | `/auth/registro` | `{ nombre, apellido, email, password, rol }` | `201` Usuario. La cuenta queda sin confirmar y se manda un correo con el link (vence en 24 hs) | `400` datos inválidos, `409` email ya registrado |
| POST | `/auth/verificar` | `{ token }` (viene en el link del correo) | `200` `{ mensaje }` | `400` link inválido, usado o vencido |
| POST | `/auth/reenviar-confirmacion` | `{ email }` | `200` `{ mensaje }` (la misma respuesta aunque el correo no exista o ya esté confirmado) | — |
| POST | `/auth/login` | `{ email, password }` | `200` Usuario | `401` correo o contraseña incorrectos, `403` falta confirmar el correo |
| POST | `/auth/recuperar` | `{ email }` | `200` `{ mensaje }`. El código de 6 dígitos (vence en 10 minutos) llega por correo, no viaja en la respuesta | — (la misma respuesta aunque el correo no tenga cuenta) |
| POST | `/auth/restablecer` | `{ email, codigo, password }` | `200` `{ mensaje }` | `400` código incorrecto o vencido |
| POST | `/usuarios/{id}/cambiar-modo` | `{ rol: "huesped" \| "anfitrion" }` | `200` Usuario | `400`, `404` |
| PUT | `/usuarios/{id}` | `{ nombre, apellido, passwordActual?, passwordNueva? }` (la contraseña solo si se quiere cambiar) | `200` Usuario | `400` datos inválidos, falta la contraseña actual o la nueva es igual a la actual, `401` contraseña actual incorrecta, `404` |

**Usuario:** `{ id, username, nombre, apellido, email, rol }`

### Alojamientos

| Método | Ruta | Body | Respuesta | Errores |
|---|---|---|---|---|
| GET | `/hospedajes` con filtros opcionales: `destino`, `precioMin`, `precioMax`, `servicios` (se repite, uno por extra), `entrada` y `salida` (`AAAA-MM-DD`). Ej: `?destino=cordoba&precioMax=50000&servicios=Wi-Fi&servicios=Pileta&entrada=2026-12-10&salida=2026-12-13` | — | `200` lista de Hospedaje activos que cumplen todos los filtros (con fechas, solo los libres) | `400` falta una fecha, la llegada es antes de hoy, la salida no es posterior, precio negativo o mínimo mayor que el máximo |
| GET | `/hospedajes/{id}` | — | `200` Hospedaje | `404` |
| GET | `/hospedajes/anfitrion/{anfitrionId}` | — | `200` lista de Hospedaje | — |
| POST | `/hospedajes` | `{ anfitrionId, nombre, descripcion, ciudad, tipo, precioPorNoche, capacidad, habitaciones?, camas?, banos?, servicios[], imagenes[] }` | `201` Hospedaje | `400`, `403` si no es anfitrión, `404` |
| GET | `/ciudades` | — | `200` lista de nombres | — |
| PUT | `/hospedajes/{id}` | igual que publicar | `200` Hospedaje | `400`, `403` no es tuyo, `404` |
| POST | `/imagenes` | `multipart/form-data`, campo `archivo` (JPG/PNG/WEBP, hasta 5 MB) | `201` `{ url }` | `400` formato o tamaño |
| GET | `/imagenes/{id}` | — | `200` la imagen | `404` |
| POST | `/hospedajes/{id}/estado` | `{ anfitrionId, activo }` | `200` Hospedaje | `403` no es tuyo, `404` |
| DELETE | `/hospedajes/{id}?anfitrionId=N` | — | `204`. No borra la fila: lo marca como eliminado y deja de verse en el catálogo y en Mis propiedades; sus reservas siguen en el historial | `403` no es tuyo, `404` ya eliminado, `409` tiene reservas confirmadas a futuro |
| GET | `/servicios` | — | `200` lista de nombres | — |
| POST | `/servicios` | `{ nombre }` | `201` `{ nombre }` | `400` nombre vacío, `409` ya existe |
| GET | `/hospedajes/{id}/bloqueos` | — | `200` lista de Bloqueo | — |
| POST | `/hospedajes/{id}/bloqueos` | `{ anfitrionId, fechaDesde, fechaHasta, motivo? }` | `201` Bloqueo | `400` fechas inválidas, `403` no es tuyo, `409` hay reservas o ya está bloqueado |
| DELETE | `/bloqueos/{id}?anfitrionId=N` | — | `204` | `403` no es tuyo, `404` |

**Hospedaje:** `{ id, nombre, descripcion, ciudad, tipo, precioPorNoche, capacidad, habitaciones, camas, banos, imagen, imagenes[], servicios[], calificacion, resenas, destacado, anfitrion, anfitrionId, activo }`

**Bloqueo:** `{ id, fechaDesde, fechaHasta, motivo }` (las dos fechas incluidas)

### Reservas

| Método | Ruta | Body | Respuesta | Errores |
|---|---|---|---|---|
| POST | `/reservas` | `{ hospedajeId, usuarioId, fechaCheckIn, fechaCheckOut, adultos, ninos, bebes, mascotas }` | `201` Reserva | `400` fechas o capacidad, `403` si no es huésped, `404`, `409` fechas ocupadas |
| GET | `/reservas/usuario/{usuarioId}` | — | `200` lista de Reserva | — |
| GET | `/reservas/anfitrion/{anfitrionId}` | — | `200` lista de Reserva | — |
| GET | `/reservas/hospedaje/{hospedajeId}/ocupacion` | — | `200` lista de `{ fechaCheckIn, fechaCheckOut, tipo: "reserva" \| "bloqueo" }` | — |
| PUT | `/reservas/{id}/fechas` | `{ usuarioId, fechaCheckIn, fechaCheckOut, motivo }` | `200` Reserva (importe recalculado) | `400` fechas o sin motivo, `403` no es tuya, `404`, `409` ocupado o a menos de 48 hs de la llegada |
| POST | `/reservas/{id}/cancelar` | `{ usuarioId, motivo }` | `200` Reserva | `403` no es tuya, `404`, `409` ya cancelada o a menos de 48 hs de la llegada |
| POST | `/reservas/{id}/cancelar-anfitrion` | `{ anfitrionId, motivo }` | `200` Reserva | `400` sin motivo, `403` no es de tus alojamientos, `404`, `409` ya cancelada o a menos de 48 hs de la llegada |

**Reserva:** `{ id, hospedajeId, hospedaje, ciudad, imagen, fechaCheckIn, fechaCheckOut, noches, huespedes, adultos, ninos, bebes, mascotas, importeTotal, estado: "CONFIRMADA" | "CANCELADA", fechaCreacion, huesped, motivoCancelacion, canceladaPor: "HUESPED" | "ANFITRION" | null, motivoCambioFechas }`

## Reglas de negocio de la reserva (`ReservaService.crear`)

- La salida tiene que ser posterior a la entrada, y la entrada no puede ser anterior a hoy.
- Estadía máxima: 30 noches.
- Solo un usuario en modo huésped puede reservar.
- No se puede superar la capacidad del alojamiento. Cuentan adultos, niños y bebés; las mascotas no (hasta 5). Tiene que haber al menos 1 adulto. `huespedes` es la suma de adultos, niños y bebés.
- La reserva nace `CONFIRMADA`: no hay paso de aceptar.
- Solo se puede reservar con mascotas si el alojamiento tiene el servicio "Mascotas permitidas" (`400` si no).
- **No se puede reservar en fechas que se pisan con otra reserva activa ni en días bloqueados por el anfitrión** (`409`).
- No se puede reservar un alojamiento pausado. Las variantes están probadas en `backend/src/test/.../service/ReservaServiceTest.java` (JUnit + Mockito, sin base de datos).
- Importe total = precio por noche × noches.
- La reserva es inmediata: si las fechas están libres, queda confirmada sin que el anfitrión la acepte. El anfitrión controla su disponibilidad bloqueando fechas, y puede cancelar una reserva con un motivo. El cambio de fechas del huésped funciona igual: si las fechas nuevas están libres, se aplica al momento, con un motivo obligatorio que ve el anfitrión.
- **Cancelar o cambiar las fechas se puede hasta 48 horas antes de la llegada** (2 días antes de la fecha de entrada), tanto para el huésped como para el anfitrión. Después, el backend responde `409` y la pantalla ya no muestra los botones, sino un aviso. Está probado en `ReservaServiceTest`.

## Modelo de datos

La materia dio un modelo de referencia para el TP de reservas: el documento *05 modelo explicado reservas* y el *script tp reservas*, con 8 tablas. Nuestra base tiene 12. Esta sección muestra cómo se traduce cada tabla del modelo a la nuestra, qué consulta usa cada pantalla y en qué nos apartamos del modelo, y por qué.

### Traducción del modelo

| Modelo de la materia | Nuestra tabla | Entidad Java | Atributos | Relaciones | Endpoint | Pantalla de nuestro frontend |
|---|---|---|---|---|---|---|
| `usuario` | `usuario` + `tipo_usuario` | `Usuario`, `TipoUsuario` | `id`, `username`, `password` (hash), `email`, `nombre`, `apellido`, `fechaNacimiento`, `emailVerificado`, `tipoUsuario` | muchos → un `TipoUsuario` | `/api/auth/*`, `/api/usuarios/{id}/cambiar-modo`, `/api/usuarios/{id}` | Login, Registro, Verificar correo, Recuperar contraseña, Perfil, barra (cambiar de modo) |
| `ciudad` | `ciudad` + `pais` | `Ciudad`, `Pais` | `id`, `nombre`, `pais` | muchas → un `Pais` | `/api/ciudades` | Publicar alojamiento (lista de ciudades) |
| `alojamiento` | `hospedaje` + `tipo_hospedaje` + `hospedaje_imagen` | `Hospedaje`, `TipoHospedaje` | `id`, `nombre`, `descripcion`, `precioPorNoche`, `capacidad`, `imagen`, `imagenes`, `habitaciones`, `camas`, `banos`, `activo`, `eliminado`, `ciudad`, `tipoHospedaje`, `anfitrion` | muchos → una `Ciudad`, → un `TipoHospedaje`, → un `Usuario` (anfitrión); muchos ↔ muchos `Servicio` | `/api/hospedajes` | Catálogo, Detalle, Mis propiedades, Publicar/editar |
| `servicio` | `servicio` | `Servicio` | `id`, `nombre` | — | `/api/servicios` | Catálogo (extras), Publicar/editar, Detalle (íconos) |
| `alojamiento_servicio` | `servicio_hospedaje` | — (es el `@JoinTable` de `Hospedaje.servicios`) | `id_hospedaje`, `id_servicio` (clave compuesta) | tabla puente sin atributos | viene adentro de `/api/hospedajes` (campo `servicios`) | Detalle, Publicar/editar |
| `bloqueo_disponibilidad` | `bloqueo` | `Bloqueo` | `id`, `hospedaje`, `fechaDesde`, `fechaHasta`, `motivo` | muchos → un `Hospedaje` | `/api/hospedajes/{id}/bloqueos`, `/api/bloqueos/{id}` | Calendario (bloquear fechas), Detalle (días en rojo) |
| `reserva` | `reserva` | `Reserva` | `id`, `hospedaje`, `usuario`, `fechaCheckIn`, `fechaCheckOut`, `cantAdultos`, `cantNinos`, `cantBebes`, `cantMascotas`, `importeTotal`, `estado`, `motivoCancelacion`, `canceladaPor`, `motivoCambioFechas` | muchas → un `Hospedaje`, → un `Usuario` (huésped) | `/api/reservas` | Detalle (reservar), Mis reservas, Reservas recibidas |
| `notificacion` | — | — | — | — | — | Fuera del alcance mínimo (el modelo la marca sin pantalla) |
| — | `imagen` | `Imagen` | `id`, `contenido`, `tipo` | — | `/api/imagenes` | Publicar/editar (subir fotos desde la compu) |
| *(consulta)* reservas recibidas | — | `ReservaDto` | `hospedaje`, `huesped`, `noches`, … | cruce 2 | `/api/reservas/anfitrion/{id}` | Reservas recibidas |

Igual que en el modelo, las noches no se guardan: se calculan en `ReservaDto` con la diferencia entre la salida y la entrada.

### Cruces

Los cuatro cruces del modelo de la materia y dónde están en nuestro código:

1. **El catálogo publicado, con su ciudad.** ¿Qué alojamientos puede ver un huésped y dónde quedan?
   `HospedajeRepository.findAll(HospedajeSpecs.catalogo(...))` arma **una sola consulta** con los filtros que llegan: solo activos, destino (en la ciudad, que viene por el `JOIN` con `ciudad`, o en el nombre, sin importar tildes), precio mínimo y máximo, un `EXISTS` por cada extra marcado y, si hay fechas, `NOT EXISTS` de reservas confirmadas y bloqueos que se pisen (la misma regla del cruce 3). Endpoint `GET /api/hospedajes`, pantalla **Catálogo** (`catalogo.js`). Cada búsqueda deja una línea en la consola del backend con los filtros y la cantidad de resultados.
2. **Reservas recibidas por un anfitrión.** ¿Quién reservó en mis propiedades?
   `ReservaRepository.findByHospedajeAnfitrionIdOrderByFechaCheckInDesc`: Spring arma el `JOIN` reserva → hospedaje → anfitrión a partir del nombre del método. Endpoint `GET /api/reservas/anfitrion/{id}`, pantalla **Reservas recibidas** (`reservas-recibidas.js`).
3. **¿Está libre?** ¿Se puede reservar entre estas fechas?
   `ReservaRepository.hayReservaSuperpuesta` y `BloqueoRepository.hayBloqueoSuperpuesto`. Dos estadías se pisan si una empieza antes de que la otra termine y termina después de que la otra empiece: `r.fechaCheckIn < :checkOut and r.fechaCheckOut > :checkIn`. Solo cuentan las reservas activas: una cancelada no ocupa la fecha. Lo aplica `ReservaService.crear` (responde `409` si está ocupado), y la pantalla **Detalle** pinta los días ocupados con `GET /api/reservas/hospedaje/{id}/ocupacion`, que junta reservas y bloqueos.
4. **Los servicios de un alojamiento.** ¿Qué ofrece este alojamiento?
   `Hospedaje.servicios` (`@ManyToMany` con `@JoinTable` sobre `servicio_hospedaje`). Viene dentro de `GET /api/hospedajes/{id}`, y lo usan **Detalle** (íconos) y **Publicar/editar** (los extras tildados).

### Divergencias con el modelo

**Las que se corrigen:**

| Modelo de la materia | Nuestra base | Estado |
|---|---|---|
| Tabla puente con clave propia | `servicio_hospedaje` no tenía clave: se podía cargar dos veces el mismo servicio | **Corregido:** clave compuesta `(id_hospedaje, id_servicio)` |
| Estado `CONFIRMADA` / `CANCELADA` ("la reserva nace CONFIRMADA") | Era `ACTIVA` / `CANCELADA` | **Corregido:** la reserva nace `CONFIRMADA` |
| `publicado = FALSE`: se retira del catálogo sin borrarlo | Eliminar borraba la fila y su historial de reservas | **Corregido:** eliminar marca `hospedaje.eliminado = true` y `activo = false`; no se borra nada |
| Solo roles huésped y anfitrión; sin reseñas | El seed cargaba el tipo `administrador` y calificaciones/reseñas | **Corregido:** ya no se cargan. Las columnas `calificacion` y `resenas` quedan vacías y el catálogo no muestra estrellas |

**Las que se mantienen, con su motivo:**

| Modelo de la materia | Nuestra base | Por qué |
|---|---|---|
| `alojamiento`, `alojamiento_servicio`, `bloqueo_disponibilidad` | `hospedaje`, `servicio_hospedaje`, `bloqueo` | Mismo concepto con otro nombre, desde la primera entrega. Renombrar ahora obliga a cambiar entidades, consultas, DTOs y frontend sin que cambie lo que hace el sistema. |
| PK `id_alojamiento`, `id_usuario`…; `correo`; `contrasena` | PK `id`; `email`; `password` | Mismo motivo. La contraseña se guarda con hash (BCrypt), no en texto plano. |
| `bloqueo_disponibilidad`: una fila por día, `UNIQUE (id_alojamiento, fecha)` | `bloqueo`: un rango `fecha_desde` – `fecha_hasta` | Lo central del modelo se respeta: la disponibilidad es una tabla propia y no un `boolean`. Con el rango, bloquear una semana es una fila y no siete; el control de superposición lo hace la consulta. |
| `reserva.cantidad_huespedes` | `cant_adultos`, `cant_ninos`, `cant_bebes`, `cant_mascotas` | Desglose más completo. El total (adultos + niños + bebés) se calcula y es el que se controla contra la capacidad; las mascotas solo se permiten si el alojamiento tiene el servicio "Mascotas permitidas". |
| `alojamiento.tipo` y `usuario.rol` como texto con `CHECK` | Tablas `tipo_hospedaje` y `tipo_usuario` | Normalizado: los valores posibles salen de una tabla. |
| `ciudad.provincia` | `ciudad.id_pais` (tabla `pais`) | Se eligió país en vez de provincia. Ninguna pantalla filtra por provincia. |
| Una `imagen` por alojamiento | `hospedaje.imagen` (portada) + `hospedaje_imagen` (galería) + `imagen` (fotos subidas) | Funcionalidad extra: galería en el detalle y subida de fotos desde la computadora. |
| `usuario.telefono`, `usuario.activo`, `reserva.solicitud_especial` | No están | No los usa ninguna pantalla. |
| `notificacion` | No existe | El modelo la marca fuera del alcance mínimo. Los avisos que tenemos (confirmación de cuenta, código de recuperación) salen por correo. |
| — | Columnas extra: motivos de cancelación y de cambio de fechas, quién canceló, verificación de correo, fechas de creación y modificación, habitaciones/camas/baños | Funcionalidad que sumamos sobre el modelo. |

### Preguntas de la defensa

El modelo de la materia dice que en la exposición tenemos que poder responder estas cuatro:

1. **¿Por qué la disponibilidad no es un `boolean` del alojamiento?**
   Porque un `boolean` dice "libre" o "no libre" para siempre. Nosotros necesitamos decir "libre en diciembre menos del 24 al 26". Por eso los días cerrados son filas de `bloqueo`, y "ocupado" se calcula cruzando reservas y bloqueos (cruce 3).
2. **¿Por qué se guarda `importe_total` si se puede calcular?**
   Porque es el precio pactado al reservar, un dato histórico y no derivado. Si el anfitrión sube la tarifa, las reservas ya hechas no cambian. Las noches, en cambio, sí se calculan. Cuando el huésped cambia las fechas, el importe se recalcula con el precio de ese momento, porque es una estadía nueva.
3. **¿Una reserva cancelada ocupa la fecha?**
   No. Las consultas de superposición solo cuentan las reservas activas (`estado = CONFIRMADA`). La cancelada queda guardada para el historial, con su motivo y quién la canceló.
4. **¿Por qué `reserva` tiene su propio id y no una clave `(id_hospedaje, id_usuario)`?**
   Porque el mismo huésped puede reservar el mismo alojamiento varias veces en distintas fechas. Con esa clave compuesta, la segunda reserva sería imposible.

## Cambios desde la Entrega 4

| Cambio | Qué se cambió |
|---|---|
| Confirmar al eliminar un alojamiento | En "Mis propiedades", el aviso del navegador ("localhost dice...") se reemplazó por un cartel propio de la página, igual al de pausar. También se arregló el botón "Eliminar", que al pasar el mouse dejaba el texto invisible. |
| Motivo al cambiar fechas | Cuando el huésped cambia las fechas de una reserva, tiene que escribir un motivo (obligatorio, hasta 500 caracteres). El anfitrión lo ve en "Reservas recibidas" y el huésped en "Mis reservas". Columna nueva `reserva.motivo_cambio_fechas`. |
| Estado de las reservas según las fechas | En "Mis reservas" y "Reservas recibidas" una reserva confirmada ahora dice "En curso" mientras dura la estadía y "Finalizada" cuando ya pasó (antes el anfitrión veía "Confirmada" en reservas pasadas). El filtro de estado de "Reservas recibidas" suma esas dos opciones. También se arregló el cartel de estado, que se estiraba al lado del botón "Cancelar reserva". |
| Contraseña de Neon | Se generó una contraseña nueva, porque la vieja seguía en el historial de git. `DB_URL` y `DB_USER` ya no tienen valor por defecto en `application.properties`: ahora las tres variables son obligatorias. |
| Confirmación de correo al crear cuenta | Al registrarse llega un correo con un link para confirmar la cuenta (pantalla nueva `verificar.html`); hasta confirmarla no se puede iniciar sesión, y desde el login se puede pedir que se reenvíe. Las cuentas que ya existían quedan como confirmadas. Columnas nuevas `usuario.email_verificado`, `token_verificacion` y `token_verificacion_vence`; dependencia nueva `spring-boot-starter-mail`. |
| Recuperar contraseña por correo | El código de recuperación llega por mail y ya no viaja en la respuesta del backend. Si el correo no tiene cuenta, la respuesta es la misma, para no revelar quién está registrado. |
| Arreglo del envío de correos | Los mails fallaban con "Not in multipart mode": el mensaje tiene versión texto y HTML, y `MimeMessageHelper` se creaba en modo simple. Se crea en modo multipart. |
| Cargando en el catálogo | Mientras se buscan alojamientos aparece una casita girando en el centro de la pantalla, y el botón "Buscar" queda desactivado hasta que responde el backend, así no se manda la misma búsqueda varias veces. |
| Adultos, niños, bebés y mascotas | Al reservar se elige cuántos adultos, niños, bebés y mascotas van, en vez de un solo número de huéspedes. Se guardan en las columnas que ya existían en `reserva` (`cant_adultos`, `cant_ninos`, `cant_bebes`, `cant_mascotas`) y se ven en "Mis reservas" y "Reservas recibidas". Las mascotas solo se habilitan si el alojamiento tiene el servicio "Mascotas permitidas": si no, el casillero aparece desactivado y el backend rechaza la reserva. En los datos de ejemplo se agregó ese servicio a "Casa en las montañas", "Casa quinta con pileta" y "Cabaña frente al lago". Se sumaron tres tests a `ReservaServiceTest`. |
| Barra de navegación | Sin sesión, en login y registro la barra se achicaba y mostraba una barra de scroll; ahora mide lo que sus tres links. Con sesión, los links quedan a la izquierda y el rol, "Modo anfitrión/huésped" y "Salir" a la derecha, en vez de todo amontonado a la izquierda. |
| Clave en `servicio_hospedaje` | La tabla de servicios de cada alojamiento no tenía clave y se podía cargar dos veces el mismo servicio. Ahora tiene clave compuesta `(id_hospedaje, id_servicio)`, como la tabla puente del modelo de la materia. Para la base que ya existía, `schema.sql` borra los repetidos y agrega la clave (se puede correr más de una vez). Se sumó la sección "Modelo de datos" a este README. |
| Estado `CONFIRMADA` | El estado `ACTIVA` de la reserva pasó a llamarse `CONFIRMADA`, como en el modelo de la materia: la reserva es inmediata y nace confirmada. Se cambió el enum `EstadoReserva`, las consultas y el `CHECK` de la columna. Para la base que ya existía, `schema.sql` pasa las reservas `ACTIVA` a `CONFIRMADA` y cambia la regla. |
| Eliminar sin borrar | Eliminar un alojamiento ya no lo borra de la base, ni a sus reservas y bloqueos: se marca `eliminado = true` y `activo = false` (columna nueva `hospedaje.eliminado`), como el `publicado = FALSE` del modelo de la materia. Deja de verse en el catálogo, en el detalle y en Mis propiedades, y las reservas viejas siguen en Mis reservas y Reservas recibidas. Test nuevo `HospedajeServiceTest` (3 casos). |
| Sin reseñas ni administrador | Los datos de ejemplo ya no cargan calificaciones ni reseñas (se habían recortado en el análisis), así que el catálogo y el detalle no muestran estrellas. El cartel "¡Mejor puntuado!" pasó a decir "Destacado", y las tarjetas del catálogo quedaron todas del mismo alto: el nombre va en una línea y los extras también (dos y "+N"). Tampoco se carga el tipo de usuario `administrador`. Para la base que ya existía, `schema.sql` vacía las reseñas y borra ese tipo si nadie lo usa. |
| Perfil que guarda | "Guardar cambios" en Mi perfil mostraba "¡Datos actualizados!" sin guardar nada. Ahora llama a `PUT /api/usuarios/{id}`, que cambia nombre y apellido, y la contraseña si se pide (verifica la actual, no deja repetirla y guarda la nueva con hash). La sesión se actualiza con los datos nuevos. El ojo para ver la contraseña quedó centrado en el campo. |
| Nombre del sistema | Todos los README del repo (raíz, entregas 1 a 4 y entrega final) dicen "AlojAR — Sistema de reservas de alojamientos". "Openlodge" es solo el nombre del paquete del backend (`com.openlodge.openlodge`). |
| Filtros del catálogo en el backend | Destino, precio, extras y fechas viajan a `GET /api/hospedajes` y se resuelven en una sola consulta con una *Specification* de Spring Data (`HospedajeSpecs`): cada filtro que llega suma una condición al `WHERE`. Antes, ciudad, precio y extras se filtraban en el navegador y la búsqueda por fechas hacía dos consultas por cada alojamiento. El destino busca en la ciudad y en el nombre sin importar mayúsculas ni tildes. Cada búsqueda queda en la consola del backend. Ahora la casita de "cargando" y el botón bloqueado funcionan con cualquier filtro. Tres tests nuevos de validación en `HospedajeServiceTest`. |
| Más tests | Tres clases nuevas: `AutenticacionServiceTest` (registro con hash y correo de confirmación, correo repetido, login con contraseña incorrecta o sin confirmar, link de confirmación vencido, recuperar sin revelar cuentas), `UsuarioServiceTest` (perfil y cambiar de modo) y `BloqueoServiceTest` (bloquear libres, no encima de una reserva, no días pasados, solo su anfitrión). En total, 30 tests, todos sin base de datos (Mockito). |
| Número rojo en Reservas recibidas | El anfitrión ve en la barra cuántas reservas confirmadas le entraron desde la última vez que abrió "Reservas recibidas". Usa el endpoint que ya existía (`GET /api/reservas/anfitrion/{id}`) y guarda en el navegador el id de la última reserva que vio; al abrir la pantalla, el número desaparece. |
| Verificación de los endpoints | Se probó cada endpoint del contrato contra el backend corriendo (59 pedidos: lecturas, filtros y todos los casos de error, sin escribir en la base). Todos respondieron el código esperado. Se corrigió que tres tipos de error (un parámetro con tipo equivocado como `/api/hospedajes/abc`, un JSON mal armado y una ruta inexistente) respondían el error por defecto de Spring en vez de `{ mensaje }`: ahora los maneja `ManejadorErrores`. Se sumó el `404` que faltaba en el contrato de cambiar fechas y cancelar. |
| Reserva nueva primero | "Mis reservas" y "Reservas recibidas" se ordenaban por fecha de entrada, y una reserva recién hecha podía quedar abajo de otras. Ahora se ordenan de la más nueva a la más vieja (`…OrderByIdDesc`). |
| Cancelar con 48 horas de anticipación | Antes se podía cancelar o cambiar las fechas hasta el día anterior a la llegada. Ahora, hasta 48 horas antes (`ReservaService.validarAnticipacion`, la misma regla para el huésped y el anfitrión). Si faltan menos, la pantalla muestra un aviso en vez de los botones. Dos tests nuevos en `ReservaServiceTest`. |

## Mejoras futuras: sesión con tokens (JWT)

**Cómo es hoy.** Las contraseñas se guardan con hash (BCrypt) y nunca se devuelven ni se guardan en claro. Al iniciar sesión, el frontend guarda los datos del usuario en `sessionStorage` y en cada pedido le manda al backend el `usuarioId` o `anfitrionId`. El backend controla que ese usuario exista y que sea dueño de lo que toca, pero confía en el id que le llega: alguien que modifique el pedido a mano podría hacerse pasar por otro usuario.

**Cómo sería con JWT.**

1. En el login, si el usuario y la contraseña son correctos, el backend arma un token firmado con una clave secreta que solo conoce él. Adentro van el id del usuario, el rol y la fecha de vencimiento.
2. El frontend guarda ese token y lo manda en cada pedido, en el header `Authorization: Bearer <token>`.
3. Un filtro del backend revisa la firma y el vencimiento antes de llegar al controller. Si el token falta, está vencido o fue modificado, responde `401`.
4. Los endpoints sacan el usuario del token y dejan de recibir `usuarioId` por parámetro o en el cuerpo. Así nadie puede cambiar un id para actuar como otro.

**Qué habría que tocar.** Una dependencia nueva para firmar tokens, el login, un filtro, todos los endpoints que hoy reciben el id del usuario, CORS (para permitir el header `Authorization`), cada `fetch` del frontend y los tests. Se dejó como mejora para después de esta entrega porque cambia cómo se identifica el usuario en todo el sistema.

## Guion de la demo

1. Registrar un usuario en vivo y confirmar la cuenta desde el correo (tener el mail abierto en otra pestaña).
2. Buscar un alojamiento (con fechas y filtros) y entrar al detalle.
3. Reservar y verlo en "Mis reservas".
4. Mostrar esa misma reserva del lado del anfitrión ("Reservas recibidas"), con la cuenta demo o cambiando de modo.
5. Mostrar una validación que rechace: fechas al revés, o más adultos, niños y bebés que la capacidad.
6. Recorrer un módulo de la pantalla a la tabla: botón → JS → endpoint → controller → service → repositorio → tabla.

## Declaración de uso de IA

Modo asistido. Se consultó a un asistente de IA (Claude) para organizar los pendientes de la devolución y armar este README.
