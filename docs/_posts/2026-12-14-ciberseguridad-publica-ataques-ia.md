---
layout: default
title: "La ciberseguridad pública en la era de los ataques por IA"
description: "Un día entre el parche y el ataque, brechas de datos que se triplican y una Administración en primera línea: por qué cumplir el ENS ya no basta para enterarse."
date: 2026-12-14
author: Ruth del Campo
lang: es
---


# La ciberseguridad pública en la era de los ataques por IA

<style>
.cv-dek{font-size:1.2em;line-height:1.5;color:#393939;margin:0 0 28px}
.cv-stats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1px;background:#e5e5e5;border:1px solid #e5e5e5;border-radius:8px;overflow:hidden;margin:0 0 32px}
.cv-stat{background:#fff;padding:16px 18px}
.cv-stat b{display:block;font-size:1.9em;line-height:1.1;color:#267CB9;font-weight:700;letter-spacing:-.01em}
.cv-stat span{display:block;font-size:.85em;line-height:1.4;color:#727272;margin-top:6px}
.cv-box{background:#f8f8f8;border-radius:8px;padding:18px 20px 4px;margin:0 0 28px}
.cv-box .cv-label{display:block;margin:0 0 8px;color:#267CB9;font-size:.78em;font-weight:700;text-transform:uppercase;letter-spacing:.06em}
figure.cv-fig{margin:26px 0 32px}
figure.cv-fig img{display:block;width:100%;height:auto;border:0;padding:0;box-shadow:none}
.cv-quote{font-size:1.45em;line-height:1.3;font-weight:700;color:#222;text-align:center;margin:36px 0;padding:20px 0;border-top:1px solid #e5e5e5;border-bottom:1px solid #e5e5e5}
.cv-quote::before{content:"";display:block;width:40px;height:3px;background:#267CB9;margin:0 auto 14px}
a.cv-cta{display:block;border:1px solid #267CB9;border-radius:8px;padding:14px 18px;margin:8px 0 32px;text-decoration:none;color:#267CB9;font-weight:700}
a.cv-cta:hover{background:#f0f6fb}
a.cv-cta .cv-sub{display:block;font-weight:400;font-size:.88em;color:#727272;margin-top:2px}
.cv-close{border-left:3px solid #267CB9;padding:4px 0 4px 18px;margin:32px 0;font-size:1.25em;line-height:1.4;font-weight:700;color:#222}
.cv-src{font-size:.85em;color:#999;border-top:1px solid #e5e5e5;padding-top:14px;margin-top:30px}
.cv-src em{font-style:normal}
@media(max-width:480px){.cv-stats{grid-template-columns:minmax(0,1fr)}.cv-quote{font-size:1.25em}}
</style>

<p class="cv-dek">Un día entre el parche y el ataque, brechas de datos que se triplican y una Administración en primera línea. Cumplir sigue siendo imprescindible, pero ya no basta para enterarse.</p>

<div class="cv-stats">
<div class="cv-stat"><b>×3</b><span>brechas de datos notificadas a la AEPD en 2026 frente a 2025</span></div>
<div class="cv-stat"><b>×8</b><span>más rápido se explota hoy un fallo publicado que en 2022: de 42 días a 5</span></div>
<div class="cv-stat"><b>×2</b><span>incidentes gestionados por el CCN-CERT en el sector público en 2025 frente a 2023</span></div>
<div class="cv-stat"><b>1 día</b><span>pasó entre el parche de NemesIIS y su explotación conocida</span></div>
</div>

El 8 de diciembre, Microsoft publicó una actualización de seguridad para .NET Framework. Corregía un fallo grave en ASP.NET clásico, la tecnología con la que todavía funcionan muchas aplicaciones web, también en la Administración: un atacante podía hacer que el servidor ejecutara código propio. Lo han bautizado NemesIIS.

Al día siguiente, la agencia de ciberseguridad de Estados Unidos (CISA) lo incluyó en su catálogo de vulnerabilidades que ya se están explotando. **Un día.**

Y el 11 de diciembre, Microsoft añadió algo más inquietante: los ataques no se limitan a entrar. Buscan las claves y credenciales de las aplicaciones, y con ellas el atacante puede volver aunque el servidor ya esté parcheado. **Instalar el parche no garantiza que nadie siga dentro.**

## Una herramienta para probar sistemas, usada para atacarlos

Detrás de muchos de estos ataques hay una herramienta con nombre propio: ARTEX. Se publicó en GitHub en julio de 2026 como un marco de pruebas de intrusión, en el que agentes de inteligencia artificial buscan por su cuenta la manera de entrar en una red. Se pensó para pruebas autorizadas, pero es gratuita y cualquiera puede descargarla.

El 13 de noviembre, el FBI alertó de que se estaba usando contra organizaciones financieras, sanitarias y públicas desde al menos agosto. El CERT de las instituciones europeas considera muy probable que también se haya usado contra ellas.

Lo relevante no es la herramienta en sí, sino lo que representa: **atacar ya no requiere un equipo experto ni semanas de trabajo. Basta una herramienta gratuita y unas horas.**

## Los datos confirman la magnitud del problema

Desde el verano, las brechas de datos se han disparado. La Agencia Española de Protección de Datos (AEPD) publica cada mes cuántas le notifican las organizaciones, públicas y privadas. En todo 2025 recibió 2.765. **Entre enero y octubre de 2026, 7.094: más del triple que en el mismo periodo del año anterior.** Solo en octubre fueron 1.576, frente a 289 en octubre de 2025, y en ocho de cada diez el origen fue externo. Las organizaciones públicas, que notificaban unas 40 brechas al mes en 2025, notifican de media unas 70 en 2026.

<figure class="cv-fig"><img src="{{ site.baseurl }}/assets/img/2026-12-14-ciberseguridad/grafico-1-brechas-aepd.png" alt="Notificaciones mensuales de brechas de datos personales a la AEPD, de enero de 2025 a octubre de 2026." loading="lazy"></figure>

Muchos lo hemos comprobado en primera persona: en las últimas semanas, aseguradoras de salud y grupos hospitalarios han tenido que escribir a sus clientes y pacientes para avisarles de que sus datos han quedado expuestos. Y esta misma semana, la plataforma por la que pasan los pagos con tarjeta de la banca española ha confirmado un ataque que pudo exponer los datos de medio millón de tarjetas.

## Por cada brecha que se detecta, hay otras que nadie ve

Pero esas cifras tienen un límite: solo cuentan lo que alguien ha detectado y ha notificado. La AEPD recibe lo que se le comunica, el CCN-CERT gestiona lo que ven sus sondas y la agencia europea ENISA analiza lo que se ha hecho público. **Las intrusiones que nadie ha detectado no aparecen en ninguna estadística.**

Y una intrusión puede pasar mucho tiempo sin que nadie la vea. Según el último informe M-Trends de Mandiant, basado en sus investigaciones de incidentes de 2025, los atacantes permanecieron dentro de las redes una mediana de 14 días antes de ser descubiertos, y unos cuatro meses en los casos de espionaje. En el 14 % de los casos, la organización se enteró por el propio atacante. Y según el estudio anual de IBM sobre el coste de las brechas de datos, las organizaciones tardan de media 247 días en identificarlas y contenerlas.

Y el margen para detectarlas se ha estrechado. Con los datos públicos del catálogo de CISA se puede medir cuánto tarda un fallo en ser explotado desde que se publica. En 2022, la mediana era de 42 días. Desde 2023 ronda los 5. Y en 2026, casi una de cada cuatro vulnerabilidades se explotó el mismo día de publicarse, o antes.

<figure class="cv-fig"><img src="{{ site.baseurl }}/assets/img/2026-12-14-ciberseguridad/grafico-2-dias-explotacion.png" alt="Mediana de días entre la publicación de una vulnerabilidad y su explotación conocida, de 2022 a 2026." loading="lazy"></figure>

## Cumplir el ENS es el punto de partida; vigilar y reaccionar, la verdadera prueba

El Esquema Nacional de Seguridad (ENS) fija qué medidas debe aplicar cada organismo según la importancia de sus sistemas, y el Centro Criptológico Nacional (CCN) acompaña con guías, herramientas, alertas y un equipo de respuesta. Es un modelo reconocido en Europa.

Pero conviene ser claros sobre lo que el ENS garantiza y lo que no. **Un sistema puede estar certificado en categoría alta, con todas sus medidas implantadas y auditadas, y aun así tener a alguien dentro sin saberlo.** Basta con un fallo que se publicó ayer y aún no se ha parcheado, o con unas credenciales robadas antes del parche. La certificación dice que las medidas existían cuando se auditó. No dice que nadie haya entrado desde entonces.

Hay un segundo problema, menos visible. Ante una vulnerabilidad grave sin parche, o ante la sospecha de que alguien ha entrado, a veces la única opción segura es apagar el sistema. Si no está todo bien preparado (copias de seguridad probadas, sistemas alternativos, un procedimiento para volver a levantar el servicio), el apagón puede durar dos o tres días. Ya ha pasado. Y cuando el sistema es una sede electrónica, una agenda de citas o la historia clínica, quien lo sufre es la ciudadanía.

La Administración no es un blanco más. Según ENISA, en 2025 fue el sector más afectado de Europa, con casi un tercio de todos los incidentes, y las entidades locales concentran casi tantos como las centrales. En España, el CCN-CERT gestionó 211.478 incidentes en el sector público en 2025, el doble que dos años antes.

<figure class="cv-fig"><img src="{{ site.baseurl }}/assets/img/2026-12-14-ciberseguridad/grafico-3-sectores-enisa.png" alt="Porcentaje de los incidentes de 2025 en la Unión Europea por sector: la Administración pública, con el 31,8 %, es el primero." loading="lazy"></figure>

<figure class="cv-fig"><a href="https://lakehousebox.com/a/wTnY713u"><img src="{{ site.baseurl }}/assets/img/2026-12-14-ciberseguridad/panel-lakehousebox.png" alt="Panel interactivo en LakehouseBox con las cifras clave: 3,1 veces más brechas notificadas, explotación 8 veces más rápida, el doble de incidentes en el sector público y 3,7 veces más ataques a la Administración que al segundo sector." loading="lazy"></a></figure>

<a class="cv-cta" href="https://lakehousebox.com/a/wTnY713u">Explora los datos en el dashboard interactivo →<span class="cv-sub">Brechas notificadas, incidentes del CCN-CERT, vulnerabilidades explotadas y sectores más atacados.</span></a>

<div class="cv-quote">El ENS asegura que tenemos los deberes hechos. No asegura que nos enteremos a tiempo.</div>

## Qué haría falta

Si el tiempo de reacción se mide en horas y lo peligroso es lo que no se ve, la respuesta tiene que cambiar de escala. Algunas ideas para la conversación:

1. **Buscar, no solo cumplir.** Revisar de forma continua si alguien ha entrado, no solo si las medidas están implantadas, sobre todo tras cada vulnerabilidad crítica.
2. **Capacidad compartida de respuesta.** Equipos que puedan actuar, no solo avisar, en los organismos que no tienen medios propios, empezando por las entidades locales.
3. **Plazos comunes para lo que ya se está explotando.** Cuando una vulnerabilidad entra en un catálogo de explotadas, un plazo corto y común para corregirla y para revisar credenciales.
4. **Estar preparados para apagar.** Planes de continuidad ensayados, copias de seguridad probadas y procedimientos para restablecer el servicio en horas, no en días.
5. **Personas.** Atraer y retener perfiles técnicos es también una medida de seguridad.
6. **Coordinación con capacidad de decisión.** Que el aviso, el parche y la verificación funcionen como una sola cadena.

El ENS y la coordinación que tenemos son el punto de partida. **La IA ha cambiado la velocidad del problema, y la respuesta tiene que ganar la misma velocidad.**

<div class="cv-close">¿Sabríamos hoy, en cada organismo público, si alguien entró la semana pasada?</div>


<div class="cv-src" markdown="1">
*Fuentes: Agencia Española de Protección de Datos, [informes mensuales de notificaciones de brechas de datos personales](https://www.aepd.es/documento/informe-brechas-octubre-2026.pdf) (2025-2026); CISA, [Known Exploited Vulnerabilities Catalog](https://github.com/cisagov/kev-data) y CVE Program ([cvelistV5](https://github.com/CVEProject/cvelistV5)); ENISA Threat Landscape 2026; Informe Anual de Seguridad Nacional 2025 (CCN-CERT). Sobre NemesIIS y ARTEX: guía de Microsoft del 11-12-2026 y alerta FLASH del FBI del 13-11-2026, recogidas en [Remio](https://www.remio.ai/es/post/artex-nemesiis-attacks-raise-post-patch-risks-es), [Kiwa](https://www.kiwa.com/be/fr-be/reflexion/blogs/avec-artex-la-cybersecurite-prend-des-allures-de-science-fiction/) y [Techjack Solutions](https://techjacksolutions.com/scc-intel/artex-agentic-pentesting-tool-vulnerable-to-rce-by-its-own-targets-no-fix-available-as-132-forks-remain-public). Tiempo hasta detectar una intrusión: Mandiant, [M-Trends 2026](https://cloud.google.com/security/resources/m-trends-executive-edition), e IBM, [Cost of a Data Breach Report 2026](https://www.ibm.com/reports/data-breach). Brecha en la plataforma de pagos: [MuyComputerPRO](https://www.muycomputerpro.com/2026/12/14/un-ciberataque-a-redsys-pone-en-riesgo-los-datos-de-medio-millon-de-tarjetas-espanolas). Días hasta la explotación: elaboración propia con las vulnerabilidades que entran en el catálogo en el año siguiente a publicarse. Datos y gráficos: [panel interactivo](https://lakehousebox.com/a/wTnY713u).*
</div>
