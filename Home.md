<html>
<body>
<!--StartFragment--><h1 data-start="401" data-end="430">UniRide — Wiki del Proyecto</h1>
<p data-start="432" data-end="738"><strong data-start="432" data-end="443">UniRide</strong> es una aplicación móvil desarrollada en el marco del curso <strong data-start="503" data-end="523">Desarrollo Móvil</strong>, cuyo objetivo es conectar estudiantes que se desplazan hacia la universidad y desean compartir vehículo.<br data-start="629" data-end="632">
El proyecto busca optimizar la movilidad universitaria mediante tecnología, sostenibilidad y colaboración.</p>
<p data-start="740" data-end="909">Esta wiki recopila toda la información técnica y conceptual del proyecto, incluyendo objetivos, requerimientos, historias de usuario, riesgos y cronograma de desarrollo.</p>
<hr data-start="911" data-end="914">
<h2 data-start="916" data-end="938">Índice de Contenido</h2>
<ul data-start="940" data-end="1619">
<li data-start="940" data-end="995">
<p data-start="942" data-end="995"><a data-start="942" data-end="995" class="decorated-link" rel="noopener" href="#descripci%C3%B3n-del-problema">Descripción del Problema<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="996" data-end="1141">
<p data-start="998" data-end="1047"><a data-start="998" data-end="1047" class="decorated-link" rel="noopener" href="#objetivos-del-proyecto">Objetivos del Proyecto<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<ul data-start="1050" data-end="1141">
<li data-start="1050" data-end="1089">
<p data-start="1052" data-end="1089"><a data-start="1052" data-end="1089" class="decorated-link" rel="noopener" href="#objetivo-general">Objetivo General<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1092" data-end="1141">
<p data-start="1094" data-end="1141"><a data-start="1094" data-end="1141" class="decorated-link" rel="noopener" href="#objetivos-espec%C3%ADficos">Objetivos Específicos<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
</li>
<li data-start="1142" data-end="1185">
<p data-start="1144" data-end="1185"><a data-start="1144" data-end="1185" class="decorated-link" rel="noopener" href="#criterios-de-%C3%A9xito">Criterios de Éxito<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1186" data-end="1233">
<p data-start="1188" data-end="1233"><a data-start="1188" data-end="1233" class="decorated-link" rel="noopener" href="#historias-de-usuario">Historias de Usuario<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1234" data-end="1399">
<p data-start="1236" data-end="1269"><a data-start="1236" data-end="1269" class="decorated-link" rel="noopener" href="#requerimientos">Requerimientos<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<ul data-start="1272" data-end="1399">
<li data-start="1272" data-end="1331">
<p data-start="1274" data-end="1331"><a data-start="1274" data-end="1331" class="decorated-link" rel="noopener" href="#requerimientos-funcionales">Requerimientos Funcionales<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1334" data-end="1399">
<p data-start="1336" data-end="1399"><a data-start="1336" data-end="1399" class="decorated-link" rel="noopener" href="#requerimientos-no-funcionales">Requerimientos No Funcionales<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
</li>
<li data-start="1400" data-end="1459">
<p data-start="1402" data-end="1459"><a data-start="1402" data-end="1459" class="decorated-link" rel="noopener" href="#arquitectura-y-tecnolog%C3%ADas">Arquitectura y Tecnologías<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1460" data-end="1513">
<p data-start="1462" data-end="1513"><a data-start="1462" data-end="1513" class="decorated-link" rel="noopener" href="#riesgos-y-contramedidas">Riesgos y Contramedidas<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1514" data-end="1569">
<p data-start="1516" data-end="1569"><a data-start="1516" data-end="1569" class="decorated-link" rel="noopener" href="#cronograma-de-desarrollo">Cronograma de Desarrollo<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1570" data-end="1619">
<p data-start="1572" data-end="1619"><a data-start="1572" data-end="1619" class="decorated-link" rel="noopener" href="#referencias-y-enlaces">Referencias y Enlaces<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
<hr data-start="1621" data-end="1624">
<h2 data-start="1626" data-end="1653">Descripción del Problema</h2>
<p data-start="1655" data-end="1790">Actualmente, los estudiantes que comparten carro se organizan a través de grupos de <strong data-start="1739" data-end="1751">WhatsApp</strong>, lo cual genera varios inconvenientes:</p>
<ul data-start="1792" data-end="2026">
<li data-start="1792" data-end="1834">
<p data-start="1794" data-end="1834">Falta de control de cupos disponibles.</p>
</li>
<li data-start="1835" data-end="1882">
<p data-start="1837" data-end="1882">Dificultad para coordinar horarios y rutas.</p>
</li>
<li data-start="1883" data-end="1938">
<p data-start="1885" data-end="1938">Ausencia de seguimiento o ubicación en tiempo real.</p>
</li>
<li data-start="1939" data-end="1976">
<p data-start="1941" data-end="1976">Comunicación dispersa o insegura.</p>
</li>
<li data-start="1977" data-end="2026">
<p data-start="1979" data-end="2026">No existe un sistema centralizado ni confiable.</p>
</li>
</ul>
<hr data-start="2028" data-end="2031">
<h2 data-start="2033" data-end="2058">Objetivos del Proyecto</h2>
<h3 data-start="2060" data-end="2080">Objetivo General</h3>
<p data-start="2082" data-end="2360">Desarrollar una aplicación móvil llamada <strong data-start="2123" data-end="2134">UniRide</strong> que facilite el transporte compartido entre los miembros de la comunidad universitaria, optimizando la movilidad, fortaleciendo la seguridad, promoviendo la sostenibilidad ambiental y fomentando la conexión entre estudiantes.</p>
<h3 data-start="2362" data-end="2387">Objetivos Específicos</h3>
<ol data-start="2389" data-end="3046">
<li data-start="2389" data-end="2561">
<p data-start="2392" data-end="2561">Diseñar e implementar una plataforma digital que permita a conductores y pasajeros coordinar viajes hacia y desde la universidad de forma sencilla, segura y eficiente.</p>
</li>
<li data-start="2562" data-end="2680">
<p data-start="2565" data-end="2680">Incorporar herramientas de geolocalización para visualizar rutas, puntos de encuentro y ubicación en tiempo real.</p>
</li>
<li data-start="2681" data-end="2737">
<p data-start="2684" data-end="2737">Integrar un sistema de gestión de cupos y reservas.</p>
</li>
<li data-start="2738" data-end="2797">
<p data-start="2741" data-end="2797">Desarrollar mecanismos de comunicación interna (chat).</p>
</li>
<li data-start="2798" data-end="2871">
<p data-start="2801" data-end="2871">Fomentar la sostenibilidad ambiental y reducir la huella de carbono.</p>
</li>
<li data-start="2872" data-end="2922">
<p data-start="2875" data-end="2922">Crear un sistema de incentivos y recompensas.</p>
</li>
<li data-start="2923" data-end="2989">
<p data-start="2926" data-end="2989">Ofrecer estadísticas personalizadas sobre ahorro y emisiones.</p>
</li>
<li data-start="2990" data-end="3046">
<p data-start="2993" data-end="3046">Evaluar la usabilidad y satisfacción de los usuarios.</p>
</li>
</ol>
<hr data-start="3048" data-end="3051">
<h2 data-start="3053" data-end="3074">Criterios de Éxito</h2>
<p data-start="3076" data-end="3160">Los siguientes criterios permitirán validar si el proyecto cumple con sus objetivos:</p>
<ul data-start="3162" data-end="3562">
<li data-start="3162" data-end="3241">
<p data-start="3164" data-end="3241">El 80 % de los usuarios logra registrarse y usar la aplicación sin errores.</p>
</li>
<li data-start="3242" data-end="3325">
<p data-start="3244" data-end="3325">El emparejamiento promedio entre conductor y pasajero tarda menos de 3 minutos.</p>
</li>
<li data-start="3326" data-end="3413">
<p data-start="3328" data-end="3413">La interfaz recibe una calificación mayor o igual a 4/5 en encuestas de usabilidad.</p>
</li>
<li data-start="3414" data-end="3486">
<p data-start="3416" data-end="3486">El sistema de geolocalización funciona correctamente en tiempo real.</p>
</li>
<li data-start="3487" data-end="3562">
<p data-start="3489" data-end="3562">El backend maneja más de 100 solicitudes simultáneas sin fallas críticas.</p>
</li>
</ul>
<hr data-start="3564" data-end="3567">
<h2 data-start="3569" data-end="3592">Historias de Usuario</h2>
<h3 data-start="3594" data-end="3603">HU-01</h3>
<p data-start="3604" data-end="3712"><strong data-start="3604" data-end="3612">Como</strong> conductor, <strong data-start="3624" data-end="3634">quiero</strong> publicar mi ruta diaria <strong data-start="3659" data-end="3671">para que</strong> los pasajeros puedan reservar un cupo.</p>
<p data-start="3714" data-end="3742"><strong data-start="3714" data-end="3742">Criterios de aceptación:</strong></p>
<ul data-start="3743" data-end="3871">
<li data-start="3743" data-end="3800">
<p data-start="3745" data-end="3800">Se debe poder ingresar origen, destino, hora y cupos.</p>
</li>
<li data-start="3801" data-end="3871">
<p data-start="3803" data-end="3871">La publicación debe mostrarse en el listado de viajes disponibles.</p>
</li>
</ul>
<h3 data-start="3873" data-end="3882">HU-02</h3>
<p data-start="3883" data-end="3988"><strong data-start="3883" data-end="3891">Como</strong> pasajero, <strong data-start="3902" data-end="3912">quiero</strong> ver las rutas disponibles hacia mi universidad <strong data-start="3960" data-end="3968">para</strong> reservar un cupo.</p>
<p data-start="3990" data-end="4018"><strong data-start="3990" data-end="4018">Criterios de aceptación:</strong></p>
<ul data-start="4019" data-end="4152">
<li data-start="4019" data-end="4090">
<p data-start="4021" data-end="4090">El sistema muestra los viajes filtrados por hora o punto de salida.</p>
</li>
<li data-start="4091" data-end="4152">
<p data-start="4093" data-end="4152">Al reservar, se actualiza el número de cupos disponibles.</p>
</li>
</ul>
<h3 data-start="4154" data-end="4163">HU-03</h3>
<p data-start="4164" data-end="4269"><strong data-start="4164" data-end="4172">Como</strong> pasajero, <strong data-start="4183" data-end="4193">quiero</strong> comunicarme con el conductor <strong data-start="4223" data-end="4231">para</strong> coordinar el viaje de forma segura.</p>
<p data-start="4271" data-end="4299"><strong data-start="4271" data-end="4299">Criterios de aceptación:</strong></p>
<ul data-start="4300" data-end="4398">
<li data-start="4300" data-end="4344">
<p data-start="4302" data-end="4344">El chat permite mensajes en tiempo real.</p>
</li>
<li data-start="4345" data-end="4398">
<p data-start="4347" data-end="4398">Se desactiva automáticamente al finalizar el viaje.</p>
</li>
</ul>
<hr data-start="4400" data-end="4403">
<h2 data-start="4405" data-end="4422">Requerimientos</h2>
<h3 data-start="4424" data-end="4454">Requerimientos Funcionales</h3>
<ul data-start="4456" data-end="4702">
<li data-start="4456" data-end="4515">
<p data-start="4458" data-end="4515">RF1. Registro y autenticación con correo institucional.</p>
</li>
<li data-start="4516" data-end="4560">
<p data-start="4518" data-end="4560">RF2. Publicación y edición de trayectos.</p>
</li>
<li data-start="4561" data-end="4601">
<p data-start="4563" data-end="4601">RF3. Reserva y cancelación de cupos.</p>
</li>
<li data-start="4602" data-end="4652">
<p data-start="4604" data-end="4652">RF4. Chat interno entre conductor y pasajeros.</p>
</li>
<li data-start="4653" data-end="4702">
<p data-start="4655" data-end="4702">RF5. Visualización en mapa con geolocalización.</p>
</li>
</ul>
<h3 data-start="4704" data-end="4737">Requerimientos No Funcionales</h3>
<ul data-start="4739" data-end="4990">
<li data-start="4739" data-end="4803">
<p data-start="4741" data-end="4803">RNF1. La aplicación debe funcionar en Android 10 o superior.</p>
</li>
<li data-start="4804" data-end="4865">
<p data-start="4806" data-end="4865">RNF2. La respuesta de la API debe ser menor a 2 segundos.</p>
</li>
<li data-start="4866" data-end="4932">
<p data-start="4868" data-end="4932">RNF3. La interfaz debe ser intuitiva y adaptable (responsive).</p>
</li>
<li data-start="4933" data-end="4990">
<p data-start="4935" data-end="4990">RNF4. Los datos personales deben cifrarse y protegerse.</p>
</li>
</ul>
<hr data-start="4992" data-end="4995">
<h2 data-start="4997" data-end="5026">Arquitectura y Tecnologías</h2>
<p data-start="5028" data-end="5172">El proyecto se basa en una arquitectura <strong data-start="5068" data-end="5088">cliente-servidor</strong>, donde la aplicación móvil se comunica con un backend a través de una <strong data-start="5159" data-end="5171">API REST</strong>.</p>
<p data-start="5174" data-end="5206"><strong data-start="5174" data-end="5206">Stack tecnológico propuesto:</strong></p>
<ul data-start="5207" data-end="5418">
<li data-start="5207" data-end="5255">
<p data-start="5209" data-end="5255">Frontend móvil: React Native (Expo) o Kotlin</p>
</li>
<li data-start="5256" data-end="5298">
<p data-start="5258" data-end="5298">Backend: Supabase / Firebase / Node.js</p>
</li>
<li data-start="5299" data-end="5339">
<p data-start="5301" data-end="5339">Base de datos: PostgreSQL / Supabase</p>
</li>
<li data-start="5340" data-end="5385">
<p data-start="5342" data-end="5385">Geolocalización: Google Maps API o Mapbox</p>
</li>
<li data-start="5386" data-end="5418">
<p data-start="5388" data-end="5418">Control de versiones: GitHub</p>
</li>
</ul>
<p data-start="5420" data-end="5517">Se recomienda documentar el flujo de datos y agregar un diagrama de arquitectura en esta sección.</p>
<hr data-start="5519" data-end="5522">
<h2 data-start="5524" data-end="5550">Riesgos y Contramedidas</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Riesgo | Impacto | Probabilidad | Estrategia de Mitigación
-- | -- | -- | --
Fallos en la API de geolocalización | Alto | Media | Implementar caché local y fallback a coordenadas guardadas.
Pérdida de conexión a internet | Medio | Alta | Permitir modo offline con reintentos automáticos.
Descoordinación del equipo | Medio | Media | Usar GitHub Projects y reuniones semanales.
Problemas de privacidad de datos | Alto | Baja | Aplicar cifrado y control de acceso por roles.

</div></div>
<hr data-start="6528" data-end="6531">
<h2 data-start="6533" data-end="6557">Referencias y Enlaces</h2>
<ul data-start="6559" data-end="6673">
<li data-start="6559" data-end="6586">
<p data-start="6561" data-end="6586"><a data-start="6561" data-end="6584" class="decorated-link" rel="noopener" href="#">Repositorio GitHub<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="6587" data-end="6611">
<p data-start="6589" data-end="6611"><a data-start="6589" data-end="6609" class="decorated-link" rel="noopener" href="#">Prototipo Figma<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="6612" data-end="6638">
<p data-start="6614" data-end="6638"><a data-start="6614" data-end="6636" class="decorated-link" rel="noopener" href="#">Documentación API<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="6639" data-end="6673">
<p data-start="6641" data-end="6673"><a data-start="6641" data-end="6673" class="decorated-link" rel="noopener" href="#">Presentación final (slides)<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>UniRide — Wiki del Proyecto

UniRide es una aplicación móvil desarrollada en el marco del curso Desarrollo Móvil, cuyo objetivo es conectar estudiantes que se desplazan hacia la universidad y desean compartir vehículo.
El proyecto busca optimizar la movilidad universitaria mediante tecnología, sostenibilidad y colaboración.

Esta wiki recopila toda la información técnica y conceptual del proyecto, incluyendo objetivos, requerimientos, historias de usuario, riesgos y cronograma de desarrollo.

Índice de Contenido

[Descripción del Problema](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#descripci%C3%B3n-del-problema)

[Objetivos del Proyecto](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#objetivos-del-proyecto)

[Objetivo General](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#objetivo-general)

[Objetivos Específicos](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#objetivos-espec%C3%ADficos)

[Criterios de Éxito](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#criterios-de-%C3%A9xito)

[Historias de Usuario](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#historias-de-usuario)

[Requerimientos](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#requerimientos)

[Requerimientos Funcionales](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#requerimientos-funcionales)

[Requerimientos No Funcionales](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#requerimientos-no-funcionales)

[Arquitectura y Tecnologías](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#arquitectura-y-tecnolog%C3%ADas)

[Riesgos y Contramedidas](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#riesgos-y-contramedidas)

[Cronograma de Desarrollo](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#cronograma-de-desarrollo)

[Referencias y Enlaces](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#referencias-y-enlaces)

Descripción del Problema

Actualmente, los estudiantes que comparten carro se organizan a través de grupos de WhatsApp, lo cual genera varios inconvenientes:

Falta de control de cupos disponibles.

Dificultad para coordinar horarios y rutas.

Ausencia de seguimiento o ubicación en tiempo real.

Comunicación dispersa o insegura.

No existe un sistema centralizado ni confiable.

Objetivos del Proyecto
Objetivo General

Desarrollar una aplicación móvil llamada UniRide que facilite el transporte compartido entre los miembros de la comunidad universitaria, optimizando la movilidad, fortaleciendo la seguridad, promoviendo la sostenibilidad ambiental y fomentando la conexión entre estudiantes.

Objetivos Específicos

Diseñar e implementar una plataforma digital que permita a conductores y pasajeros coordinar viajes hacia y desde la universidad de forma sencilla, segura y eficiente.

Incorporar herramientas de geolocalización para visualizar rutas, puntos de encuentro y ubicación en tiempo real.

Integrar un sistema de gestión de cupos y reservas.

Desarrollar mecanismos de comunicación interna (chat).

Fomentar la sostenibilidad ambiental y reducir la huella de carbono.

Crear un sistema de incentivos y recompensas.

Ofrecer estadísticas personalizadas sobre ahorro y emisiones.

Evaluar la usabilidad y satisfacción de los usuarios.

Criterios de Éxito

Los siguientes criterios permitirán validar si el proyecto cumple con sus objetivos:

El 80 % de los usuarios logra registrarse y usar la aplicación sin errores.

El emparejamiento promedio entre conductor y pasajero tarda menos de 3 minutos.

La interfaz recibe una calificación mayor o igual a 4/5 en encuestas de usabilidad.

El sistema de geolocalización funciona correctamente en tiempo real.

El backend maneja más de 100 solicitudes simultáneas sin fallas críticas.

Historias de Usuario
HU-01

Como conductor, quiero publicar mi ruta diaria para que los pasajeros puedan reservar un cupo.

Criterios de aceptación:

Se debe poder ingresar origen, destino, hora y cupos.

La publicación debe mostrarse en el listado de viajes disponibles.

HU-02

Como pasajero, quiero ver las rutas disponibles hacia mi universidad para reservar un cupo.

Criterios de aceptación:

El sistema muestra los viajes filtrados por hora o punto de salida.

Al reservar, se actualiza el número de cupos disponibles.

HU-03

Como pasajero, quiero comunicarme con el conductor para coordinar el viaje de forma segura.

Criterios de aceptación:

El chat permite mensajes en tiempo real.

Se desactiva automáticamente al finalizar el viaje.

Requerimientos
Requerimientos Funcionales

RF1. Registro y autenticación con correo institucional.

RF2. Publicación y edición de trayectos.

RF3. Reserva y cancelación de cupos.

RF4. Chat interno entre conductor y pasajeros.

RF5. Visualización en mapa con geolocalización.

Requerimientos No Funcionales

RNF1. La aplicación debe funcionar en Android 10 o superior.

RNF2. La respuesta de la API debe ser menor a 2 segundos.

RNF3. La interfaz debe ser intuitiva y adaptable (responsive).

RNF4. Los datos personales deben cifrarse y protegerse.

Arquitectura y Tecnologías

El proyecto se basa en una arquitectura cliente-servidor, donde la aplicación móvil se comunica con un backend a través de una API REST.

Stack tecnológico propuesto:

Frontend móvil: React Native (Expo) o Kotlin

Backend: Supabase / Firebase / Node.js

Base de datos: PostgreSQL / Supabase

Geolocalización: Google Maps API o Mapbox

Control de versiones: GitHub

Se recomienda documentar el flujo de datos y agregar un diagrama de arquitectura en esta sección.

Riesgos y Contramedidas
Riesgo	Impacto	Probabilidad	Estrategia de Mitigación
Fallos en la API de geolocalización	Alto	Media	Implementar caché local y fallback a coordenadas guardadas.
Pérdida de conexión a internet	Medio	Alta	Permitir modo offline con reintentos automáticos.
Descoordinación del equipo	Medio	Media	Usar GitHub Projects y reuniones semanales.
Problemas de privacidad de datos	Alto	Baja	Aplicar cifrado y control de acceso por roles.
Cronograma de Desarrollo
Fase	Actividad	Fecha estimada
Semana 1	Definición de requerimientos e historias de usuario	21–28 oct
Semana 2	Diseño UI/UX en Figma	29 oct – 3 nov
Semana 3	Desarrollo frontend (pantallas principales)	4–10 nov
Semana 4	Integración backend y pruebas	11–17 nov
Semana 5	Testing, presentación y despliegue	18–24 nov
Referencias y Enlaces

[Repositorio GitHub](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#)

[Prototipo Figma](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#)

[Documentación API](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#)

[Presentación final (slides)](https://github.com/Santii08/Proyecto_Final_Movil/wiki/Home/_edit#)