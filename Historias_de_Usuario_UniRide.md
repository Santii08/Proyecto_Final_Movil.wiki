<html>
<body>
<!--StartFragment--><h1 data-start="332" data-end="364">Historias de Usuario — UniRide</h1>
<p data-start="366" data-end="636">Este documento detalla las <strong data-start="393" data-end="417">historias de usuario</strong> principales de la aplicación <strong data-start="447" data-end="458">UniRide</strong>, enfocadas en los diferentes roles del sistema (conductor, pasajero y administrador).<br data-start="544" data-end="547">
Cada historia se presenta con su descripción, criterios de aceptación y flujos asociados.</p>
<hr data-start="638" data-end="641">
<h2 data-start="643" data-end="682">HU-01 — Publicar ruta como conductor</h2>
<p data-start="684" data-end="840"><strong data-start="684" data-end="692">Rol:</strong> Conductor<br data-start="702" data-end="705">
<strong data-start="705" data-end="721">Descripción:</strong> Como conductor, quiero publicar mi ruta diaria para que los pasajeros puedan reservar un cupo.<br data-start="816" data-end="819">
<strong data-start="819" data-end="833">Prioridad:</strong> Alta</p>
<h3 data-start="842" data-end="869">Criterios de aceptación</h3>
<ul data-start="870" data-end="1151">
<li data-start="870" data-end="970">
<p data-start="872" data-end="970">El sistema debe permitir ingresar origen, destino, hora de salida y número de cupos disponibles.</p>
</li>
<li data-start="971" data-end="1078">
<p data-start="973" data-end="1078">La ruta publicada debe mostrarse inmediatamente en el listado de viajes disponibles para los pasajeros.</p>
</li>
<li data-start="1079" data-end="1151">
<p data-start="1081" data-end="1151">El sistema debe validar que el conductor tenga su cuenta verificada.</p>
</li>
</ul>
<h3 data-start="1153" data-end="1171">Precondiciones</h3>
<ul data-start="1172" data-end="1298">
<li data-start="1172" data-end="1236">
<p data-start="1174" data-end="1236">El usuario debe tener una cuenta activa y estar autenticado.</p>
</li>
<li data-start="1237" data-end="1298">
<p data-start="1239" data-end="1298">El usuario debe haber verificado su correo institucional.</p>
</li>
</ul>
<h3 data-start="1300" data-end="1319">Flujo principal</h3>
<ol data-start="1320" data-end="1591">
<li data-start="1320" data-end="1369">
<p data-start="1323" data-end="1369">El conductor inicia sesión en la aplicación.</p>
</li>
<li data-start="1370" data-end="1412">
<p data-start="1373" data-end="1412">Accede a la sección “Publicar viaje”.</p>
</li>
<li data-start="1413" data-end="1466">
<p data-start="1416" data-end="1466">Ingresa origen, destino, hora y número de cupos.</p>
</li>
<li data-start="1467" data-end="1501">
<p data-start="1470" data-end="1501">Presiona el botón “Publicar”.</p>
</li>
<li data-start="1502" data-end="1591">
<p data-start="1505" data-end="1591">El sistema almacena el viaje y lo muestra en la lista global de trayectos disponibles.</p>
</li>
</ol>
<h3 data-start="1593" data-end="1614">Flujo alternativo</h3>
<ul data-start="1615" data-end="1830">
<li data-start="1615" data-end="1749">
<p data-start="1617" data-end="1749">Si el conductor no completa todos los campos obligatorios, el sistema muestra un mensaje de error indicando qué información falta.</p>
</li>
<li data-start="1750" data-end="1830">
<p data-start="1752" data-end="1830">Si la red falla al intentar publicar, el sistema permite reintentar la acción.</p>
</li>
</ul>
<hr data-start="1832" data-end="1835">
<h2 data-start="1837" data-end="1878">HU-02 — Reservar un cupo como pasajero</h2>
<p data-start="1880" data-end="2032"><strong data-start="1880" data-end="1888">Rol:</strong> Pasajero<br data-start="1897" data-end="1900">
<strong data-start="1900" data-end="1916">Descripción:</strong> Como pasajero, quiero ver las rutas disponibles hacia mi universidad para reservar un cupo.<br data-start="2008" data-end="2011">
<strong data-start="2011" data-end="2025">Prioridad:</strong> Alta</p>
<h3 data-start="2034" data-end="2061">Criterios de aceptación</h3>
<ul data-start="2062" data-end="2382">
<li data-start="2062" data-end="2160">
<p data-start="2064" data-end="2160">El sistema debe mostrar un listado de viajes disponibles con su hora, punto de salida y cupos.</p>
</li>
<li data-start="2161" data-end="2243">
<p data-start="2163" data-end="2243">Al seleccionar un viaje, el pasajero puede reservar un cupo con un solo toque.</p>
</li>
<li data-start="2244" data-end="2321">
<p data-start="2246" data-end="2321">La reserva debe disminuir automáticamente el número de cupos disponibles.</p>
</li>
<li data-start="2322" data-end="2382">
<p data-start="2324" data-end="2382">El pasajero debe recibir una notificación de confirmación.</p>
</li>
</ul>
<h3 data-start="2384" data-end="2402">Precondiciones</h3>
<ul data-start="2403" data-end="2502">
<li data-start="2403" data-end="2447">
<p data-start="2405" data-end="2447">El usuario debe tener una cuenta activa.</p>
</li>
<li data-start="2448" data-end="2502">
<p data-start="2450" data-end="2502">Debe haber al menos un viaje publicado disponible.</p>
</li>
</ul>
<h3 data-start="2504" data-end="2523">Flujo principal</h3>
<ol data-start="2524" data-end="2814">
<li data-start="2524" data-end="2592">
<p data-start="2527" data-end="2592">El pasajero inicia sesión y entra en la sección “Buscar viaje”.</p>
</li>
<li data-start="2593" data-end="2639">
<p data-start="2596" data-end="2639">El sistema muestra las rutas disponibles.</p>
</li>
<li data-start="2640" data-end="2699">
<p data-start="2643" data-end="2699">El pasajero selecciona una ruta y presiona “Reservar”.</p>
</li>
<li data-start="2700" data-end="2762">
<p data-start="2703" data-end="2762">El sistema verifica disponibilidad y registra la reserva.</p>
</li>
<li data-start="2763" data-end="2814">
<p data-start="2766" data-end="2814">Se actualiza el cupo y se notifica al conductor.</p>
</li>
</ol>
<h3 data-start="2816" data-end="2837">Flujo alternativo</h3>
<ul data-start="2838" data-end="3006">
<li data-start="2838" data-end="2904">
<p data-start="2840" data-end="2904">Si no hay cupos disponibles, el sistema muestra “Viaje lleno”.</p>
</li>
<li data-start="2905" data-end="3006">
<p data-start="2907" data-end="3006">Si el pasajero intenta reservar un viaje duplicado, el sistema impide la acción y muestra un aviso.</p>
</li>
</ul>
<hr data-start="3008" data-end="3011">
<h2 data-start="3013" data-end="3063">HU-03 — Comunicación entre conductor y pasajero</h2>
<p data-start="3065" data-end="3230"><strong data-start="3065" data-end="3073">Rol:</strong> Pasajero / Conductor<br data-start="3094" data-end="3097">
<strong data-start="3097" data-end="3113">Descripción:</strong> Como pasajero, quiero comunicarme con el conductor para coordinar el viaje de forma segura.<br data-start="3205" data-end="3208">
<strong data-start="3208" data-end="3222">Prioridad:</strong> Media</p>
<h3 data-start="3232" data-end="3259">Criterios de aceptación</h3>
<ul data-start="3260" data-end="3485">
<li data-start="3260" data-end="3348">
<p data-start="3262" data-end="3348">El sistema debe permitir mensajes en tiempo real entre los usuarios del mismo viaje.</p>
</li>
<li data-start="3349" data-end="3421">
<p data-start="3351" data-end="3421">El chat se debe desactivar automáticamente al finalizar el trayecto.</p>
</li>
<li data-start="3422" data-end="3485">
<p data-start="3424" data-end="3485">Los mensajes deben almacenarse temporalmente por seguridad.</p>
</li>
</ul>
<h3 data-start="3487" data-end="3505">Precondiciones</h3>
<ul data-start="3506" data-end="3575">
<li data-start="3506" data-end="3575">
<p data-start="3508" data-end="3575">Debe existir una reserva activa entre el conductor y el pasajero.</p>
</li>
</ul>
<h3 data-start="3577" data-end="3596">Flujo principal</h3>
<ol data-start="3597" data-end="3862">
<li data-start="3597" data-end="3678">
<p data-start="3600" data-end="3678">El pasajero accede a su reserva y selecciona la opción “Chat con conductor”.</p>
</li>
<li data-start="3679" data-end="3715">
<p data-start="3682" data-end="3715">Se abre el chat en tiempo real.</p>
</li>
<li data-start="3716" data-end="3777">
<p data-start="3719" data-end="3777">Los usuarios envían y reciben mensajes instantáneamente.</p>
</li>
<li data-start="3778" data-end="3862">
<p data-start="3781" data-end="3862">Al finalizar el viaje, el sistema cierra el chat y elimina los mensajes antiguos.</p>
</li>
</ol>
<h3 data-start="3864" data-end="3885">Flujo alternativo</h3>
<ul data-start="3886" data-end="4041">
<li data-start="3886" data-end="3967">
<p data-start="3888" data-end="3967">Si no hay conexión a internet, el sistema muestra un aviso de “Sin conexión”.</p>
</li>
<li data-start="3968" data-end="4041">
<p data-start="3970" data-end="4041">Si el conductor cancela el viaje, el chat se desactiva automáticamente.</p>
</li>
</ul>
<hr data-start="4043" data-end="4046">
<h2 data-start="4048" data-end="4100">HU-04 — Ver ubicación del vehículo en tiempo real</h2>
<p data-start="4102" data-end="4297"><strong data-start="4102" data-end="4110">Rol:</strong> Pasajero<br data-start="4119" data-end="4122">
<strong data-start="4122" data-end="4138">Descripción:</strong> Como pasajero, quiero visualizar en un mapa la ubicación del vehículo en tiempo real para saber cuándo llegará al punto de encuentro.<br data-start="4272" data-end="4275">
<strong data-start="4275" data-end="4289">Prioridad:</strong> Media</p>
<h3 data-start="4299" data-end="4326">Criterios de aceptación</h3>
<ul data-start="4327" data-end="4603">
<li data-start="4327" data-end="4424">
<p data-start="4329" data-end="4424">El sistema debe mostrar la ubicación del vehículo en el mapa actualizada cada pocos segundos.</p>
</li>
<li data-start="4425" data-end="4528">
<p data-start="4427" data-end="4528">Se debe notificar al pasajero cuando el vehículo esté a menos de 200 metros del punto de encuentro.</p>
</li>
<li data-start="4529" data-end="4603">
<p data-start="4531" data-end="4603">La funcionalidad debe detener el seguimiento cuando el viaje finalice.</p>
</li>
</ul>
<h3 data-start="4605" data-end="4623">Precondiciones</h3>
<ul data-start="4624" data-end="4692">
<li data-start="4624" data-end="4692">
<p data-start="4626" data-end="4692">El conductor debe tener activa la opción de compartir ubicación.</p>
</li>
</ul>
<h3 data-start="4694" data-end="4713">Flujo principal</h3>
<ol data-start="4714" data-end="4948">
<li data-start="4714" data-end="4754">
<p data-start="4717" data-end="4754">El pasajero abre su reserva activa.</p>
</li>
<li data-start="4755" data-end="4817">
<p data-start="4758" data-end="4817">El sistema muestra el mapa con la ubicación del vehículo.</p>
</li>
<li data-start="4818" data-end="4877">
<p data-start="4821" data-end="4877">Se actualiza la posición del conductor en tiempo real.</p>
</li>
<li data-start="4878" data-end="4948">
<p data-start="4881" data-end="4948">Al llegar al punto de encuentro, el sistema envía una notificación.</p>
</li>
</ol>
<h3 data-start="4950" data-end="4971">Flujo alternativo</h3>
<ul data-start="4972" data-end="5133">
<li data-start="4972" data-end="5063">
<p data-start="4974" data-end="5063">Si el GPS del conductor está desactivado, el sistema muestra un mensaje de advertencia.</p>
</li>
<li data-start="5064" data-end="5133">
<p data-start="5066" data-end="5133">Si se pierde la conexión, se conserva la última ubicación conocida.</p>
</li>
</ul>
<hr data-start="5135" data-end="5138">
<h2 data-start="5140" data-end="5169">HU-05 — Calificar el viaje</h2>
<p data-start="5171" data-end="5360"><strong data-start="5171" data-end="5179">Rol:</strong> Pasajero / Conductor<br data-start="5200" data-end="5203">
<strong data-start="5203" data-end="5219">Descripción:</strong> Como usuario, quiero calificar el viaje al finalizarlo para ayudar a mejorar la confianza y la calidad del servicio.<br data-start="5336" data-end="5339">
<strong data-start="5339" data-end="5353">Prioridad:</strong> Baja</p>
<h3 data-start="5362" data-end="5389">Criterios de aceptación</h3>
<ul data-start="5390" data-end="5608">
<li data-start="5390" data-end="5464">
<p data-start="5392" data-end="5464">La calificación debe incluir estrellas (1–5) y un comentario opcional.</p>
</li>
<li data-start="5465" data-end="5541">
<p data-start="5467" data-end="5541">Los resultados deben almacenarse y promediarse en el perfil del usuario.</p>
</li>
<li data-start="5542" data-end="5608">
<p data-start="5544" data-end="5608">El sistema no debe permitir calificar un viaje más de una vez.</p>
</li>
</ul>
<h3 data-start="5610" data-end="5628">Precondiciones</h3>
<ul data-start="5629" data-end="5664">
<li data-start="5629" data-end="5664">
<p data-start="5631" data-end="5664">El viaje debe estar finalizado.</p>
</li>
</ul>
<h3 data-start="5666" data-end="5685">Flujo principal</h3>
<ol data-start="5686" data-end="5887">
<li data-start="5686" data-end="5754">
<p data-start="5689" data-end="5754">El sistema solicita al usuario calificar al finalizar el viaje.</p>
</li>
<li data-start="5755" data-end="5827">
<p data-start="5758" data-end="5827">El usuario selecciona estrellas y escribe un comentario (opcional).</p>
</li>
<li data-start="5828" data-end="5887">
<p data-start="5831" data-end="5887">El sistema guarda la evaluación y actualiza el perfil.</p>
</li>
</ol>
<h3 data-start="5889" data-end="5910">Flujo alternativo</h3>
<ul data-start="5911" data-end="6061">
<li data-start="5911" data-end="5993">
<p data-start="5913" data-end="5993">Si el usuario omite la calificación, se guarda el estado como “no calificado”.</p>
</li>
<li data-start="5994" data-end="6061">
<p data-start="5996" data-end="6061">Si la conexión falla, la calificación se reenvía al reconectarse.</p>
</li>
</ul>
<hr data-start="6063" data-end="6066">
<h2 data-start="6068" data-end="6091">Resumen de Historias</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

| Codigo | Rol | Descripcion breve | Prioridad |
| --- | --- | --- | --- |
| HU-01 | Conductor | Publicar una ruta de viaje | Alta |
| HU-02 | Pasajero | Reservar un cupo en una ruta disponible | Alta |
| HU-03 | Conductor/Pasajero | Comunicacion interna por chat | Media |
| HU-04 | Pasajero | Ver ubicacion del vehiculo en tiempo real | Media |
| HU-05 | Conductor/Pasajero | Calificar el viaje | Baja |

</div></div><!--EndFragment-->
</body>
</html>