<html>
<body>
<!--StartFragment-->
<h1>Historias de Usuario — UniRide</h1>
<p>Este documento detalla las <strong>historias de usuario</strong> principales de la aplicación <strong>UniRide</strong>, enfocadas en los diferentes roles del sistema (conductor, pasajero y sistema).<br>
Cada historia se presenta con su descripción, criterios de aceptación y flujos asociados.</p>
<hr>

<h2>HU-01 — Publicar ruta como conductor</h2>
<p><strong>Rol:</strong> Conductor<br>
<strong>Descripción:</strong> Como conductor, quiero publicar mi ruta diaria para que los pasajeros puedan reservar un cupo.<br>
<strong>Prioridad:</strong> Alta</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Permite ingresar origen, destino, hora de salida y número de cupos.</li>
<li>La ruta publicada aparece de inmediato en el listado de viajes.</li>
<li>Solo conductores verificados pueden publicar.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Usuario autenticado y verificado.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>El conductor inicia sesión.</li>
<li>Abre “Publicar viaje”.</li>
<li>Ingresa origen, destino, hora y cupos.</li>
<li>Presiona “Publicar”.</li>
<li>El sistema guarda y lista el viaje.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Faltan datos obligatorios → mensaje de error.</li>
<li>Falla de red → opción de reintento.</li>
</ul>
<hr>

<h2>HU-02 — Editar o cancelar una ruta publicada</h2>
<p><strong>Rol:</strong> Conductor<br>
<strong>Descripción:</strong> Como conductor, quiero editar o cancelar una ruta publicada para mantener la información actualizada.<br>
<strong>Prioridad:</strong> Alta</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Se puede modificar hora, origen/destino y cupos si no hay reservas afectadas.</li>
<li>Al cancelar, se notifica automáticamente a los pasajeros.</li>
<li>Se registra el histórico de cambios.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Viaje publicado por el mismo conductor.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>El conductor entra a “Mis viajes”.</li>
<li>Selecciona el viaje.</li>
<li>Edita o cancela.</li>
<li>Guarda cambios.</li>
<li>El sistema actualiza la publicación y notifica si aplica.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Intento de editar con reservas → bloqueo parcial.</li>
<li>Falla de red → reintento.</li>
</ul>
<hr>

<h2>HU-03 — Ver lista de pasajeros confirmados</h2>
<p><strong>Rol:</strong> Conductor<br>
<strong>Descripción:</strong> Como conductor, quiero ver qué pasajeros tienen reserva para planear el viaje.<br>
<strong>Prioridad:</strong> Media</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Muestra nombre, punto de encuentro y estado de cada reserva.</li>
<li>Indica total de cupos ocupados y disponibles.</li>
<li>Permite contactar al pasajero desde la lista.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Viaje con reservas activas.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>El conductor abre “Mis viajes”.</li>
<li>Selecciona un viaje.</li>
<li>Visualiza lista de pasajeros y detalles.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Sin reservas → muestra “Aún no hay reservas”.</li>
</ul>
<hr>

<h2>HU-04 — Compartir ubicación en tiempo real</h2>
<p><strong>Rol:</strong> Conductor<br>
<strong>Descripción:</strong> Como conductor, quiero compartir mi ubicación en tiempo real para que los pasajeros sepan cuándo llegaré.<br>
<strong>Prioridad:</strong> Media</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Actualización cada pocos segundos.</li>
<li>Opción para pausar/reanudar.</li>
<li>Se desactiva al finalizar el viaje.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>GPS activado y permisos concedidos.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>El conductor inicia el viaje.</li>
<li>Activa “Compartir ubicación”.</li>
<li>La app envía coordenadas.</li>
<li>El sistema muestra la ubicación a los pasajeros.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>GPS desactivado → aviso y enlace a ajustes.</li>
<li>Pérdida de conexión → conserva última posición.</li>
</ul>
<hr>

<h2>HU-05 — Buscar rutas disponibles</h2>
<p><strong>Rol:</strong> Pasajero<br>
<strong>Descripción:</strong> Como pasajero, quiero buscar rutas hacia la universidad para encontrar opciones compatibles con mi horario.<br>
<strong>Prioridad:</strong> Alta</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Filtros por hora, origen y destino.</li>
<li>Orden por proximidad u hora de salida.</li>
<li>Cupos visibles en los resultados.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Rutas publicadas existentes.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>El pasajero abre “Buscar viaje”.</li>
<li>Aplica filtros.</li>
<li>Revisa resultados y detalles.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Sin resultados → sugiere ampliar filtros.</li>
</ul>
<hr>

<h2>HU-06 — Reservar un cupo</h2>
<p><strong>Rol:</strong> Pasajero<br>
<strong>Descripción:</strong> Como pasajero, quiero reservar un cupo en una ruta disponible para asegurar mi traslado.<br>
<strong>Prioridad:</strong> Alta</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Reserva con un toque desde el detalle del viaje.</li>
<li>Disminuye cupo automáticamente.</li>
<li>Notifica a pasajero y conductor.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Usuario autenticado; viaje con cupos.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>El pasajero abre un viaje.</li>
<li>Presiona “Reservar”.</li>
<li>El sistema valida cupos.</li>
<li>Registra y notifica.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Sin cupos → “Viaje lleno”.</li>
<li>Reserva duplicada → bloqueo.</li>
</ul>
<hr>

<h2>HU-07 — Cancelar una reserva</h2>
<p><strong>Rol:</strong> Pasajero<br>
<strong>Descripción:</strong> Como pasajero, quiero cancelar mi reserva si ya no puedo asistir.<br>
<strong>Prioridad:</strong> Media</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Se libera el cupo.</li>
<li>Notifica al conductor.</li>
<li>Respeta políticas de tiempo límite.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Reserva activa.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>El pasajero abre “Mis reservas”.</li>
<li>Selecciona la reserva.</li>
<li>Presiona “Cancelar”.</li>
<li>El sistema libera el cupo y notifica.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Supera tiempo límite → cancelación denegada.</li>
</ul>
<hr>

<h2>HU-08 — Chat entre conductor y pasajeros</h2>
<p><strong>Rol:</strong> Pasajero / Conductor<br>
<strong>Descripción:</strong> Como usuario, quiero chatear con los integrantes del viaje para coordinar el punto de encuentro.<br>
<strong>Prioridad:</strong> Media</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Mensajería en tiempo real.</li>
<li>Chat se cierra al terminar el viaje.</li>
<li>Opción de reportar usuario.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Existe una reserva activa entre las partes.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>Usuario abre la reserva.</li>
<li>Accede a “Chat del viaje”.</li>
<li>Envía y recibe mensajes.</li>
<li>Chat se cierra al finalizar.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Sin conexión → aviso.</li>
<li>Usuario reportado → bloqueo de mensajes.</li>
</ul>
<hr>

<h2>HU-09 — Calificar el viaje</h2>
<p><strong>Rol:</strong> Pasajero / Conductor<br>
<strong>Descripción:</strong> Como usuario, quiero calificar el viaje al finalizarlo para mejorar la confianza.<br>
<strong>Prioridad:</strong> Baja</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Estrellas (1–5) y comentario opcional.</li>
<li>Promedio mostrado en perfil.</li>
<li>Solo una calificación por viaje.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Viaje finalizado.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>Al finalizar, el sistema solicita calificación.</li>
<li>El usuario envía estrellas y comentario.</li>
<li>El sistema guarda y actualiza promedios.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Usuario omite → “No calificado”.</li>
</ul>
<hr>

<h2>HU-10 — Validar usuarios con correo institucional</h2>
<p><strong>Rol:</strong> Sistema / Administrador<br>
<strong>Descripción:</strong> Como sistema, debo validar que el registro se haga con correo institucional para asegurar pertenencia.<br>
<strong>Prioridad:</strong> Alta</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Solo dominios permitidos (@universidad.edu.co).</li>
<li>Verificación por enlace o código.</li>
<li>Sin verificación → acceso limitado.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Registro iniciado.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>Usuario registra correo institucional.</li>
<li>El sistema envía enlace/código.</li>
<li>Usuario valida.</li>
<li>El sistema habilita todas las funciones.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Correo no válido → rechazo.</li>
<li>Enlace expirado → opción reenvío.</li>
</ul>
<hr>

<h2>HU-11 — Recibir notificaciones del viaje</h2>
<p><strong>Rol:</strong> Pasajero / Conductor<br>
<strong>Descripción:</strong> Como usuario, quiero recibir notificaciones sobre el estado del viaje y recordatorios.<br>
<strong>Prioridad:</strong> Media</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Notificaciones push por confirmaciones o cambios.</li>
<li>Aviso “Tu UniRide llega en 5 minutos”.</li>
<li>Configuración de preferencias.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Permisos de notificación activos.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>Se produce un evento del viaje.</li>
<li>El backend envía la notificación.</li>
<li>El usuario la recibe y abre el detalle.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Notificaciones desactivadas → no enviar.</li>
</ul>
<hr>

<h2>HU-12 — Consultar historial de viajes</h2>
<p><strong>Rol:</strong> Pasajero / Conductor<br>
<strong>Descripción:</strong> Como usuario, quiero consultar mi historial de viajes para revisar fechas, trayectos y calificaciones.<br>
<strong>Prioridad:</strong> Baja</p>
<h3>Criterios de aceptación</h3>
<ul>
<li>Lista paginada con filtros.</li>
<li>Detalle de viaje y calificación.</li>
<li>Opción exportar historial.</li>
</ul>
<h3>Precondiciones</h3>
<ul>
<li>Haber realizado al menos un viaje.</li>
</ul>
<h3>Flujo principal</h3>
<ol>
<li>Usuario abre “Historial”.</li>
<li>Aplica filtros.</li>
<li>Revisa lista y abre detalles.</li>
</ol>
<h3>Flujo alternativo</h3>
<ul>
<li>Sin viajes → muestra “No hay registros aún”.</li>
</ul>
<hr>

<h2>Resumen de Historias</h2>
<table>
<thead>
<tr>
<th>Código</th>
<th>Rol</th>
<th>Descripción breve</th>
<th>Prioridad</th>
</tr>
</thead>
<tbody>
<tr><td>HU-01</td><td>Conductor</td><td>Publicar una ruta de viaje</td><td>Alta</td></tr>
<tr><td>HU-02</td><td>Conductor</td><td>Editar o cancelar una ruta publicada</td><td>Alta</td></tr>
<tr><td>HU-03</td><td>Conductor</td><td>Ver lista de pasajeros confirmados</td><td>Media</td></tr>
<tr><td>HU-04</td><td>Conductor</td><td>Compartir ubicación en tiempo real</td><td>Media</td></tr>
<tr><td>HU-05</td><td>Pasajero</td><td>Buscar rutas disponibles</td><td>Alta</td></tr>
<tr><td>HU-06</td><td>Pasajero</td><td>Reservar un cupo</td><td>Alta</td></tr>
<tr><td>HU-07</td><td>Pasajero</td><td>Cancelar una reserva</td><td>Media</td></tr>
<tr><td>HU-08</td><td>Conductor/Pasajero</td><td>Chat interno del viaje</td><td>Media</td></tr>
<tr><td>HU-09</td><td>Conductor/Pasajero</td><td>Calificar el viaje</td><td>Baja</td></tr>
<tr><td>HU-10</td><td>Sistema</td><td>Validar registro institucional</td><td>Alta</td></tr>
<tr><td>HU-11</td><td>Conductor/Pasajero</td><td>Recibir notificaciones del viaje</td><td>Media</td></tr>
<tr><td>HU-12</td><td>Conductor/Pasajero</td><td>Consultar historial de viajes</td><td>Baja</td></tr>
</tbody>
</table>
<!--EndFragment-->
</body>
</html>

<hr>

<h2>Figma</h2>

https://www.figma.com/design/PNjmxGoIyB5nv3CinaROA4/Sin-t%C3%ADtulo?node-id=0-1&t=HnwwuWHdCVqNxKJS-1