clear
clear
clean

Dale, acá tenés el ejercicio resuelto. Podés copiarlo tal cual a tu repo/blog y después sacar las capturas para el Google Docs.

Título: Cuando un despliegue "silencioso" casi nos cuesta un cliente

Contexto

Durante el desarrollo de un sitio full-stack para un cliente (formulario de contacto con envío de mails vía backend Node.js/Express), pasamos de un entorno de desarrollo local a producción en Netlify. El equipo era chico (dos personas) y trabajábamos de forma remota y asincrónica, coordinando cambios por Pull Requests.

Problema

Después del deploy, el formulario de contacto dejó de enviar correos, pero no arrojaba ningún error visible en el frontend: el usuario veía "mensaje enviado" aunque el mail nunca llegaba. El problema pasó desapercibido casi tres días porque no había logging ni alertas configuradas del lado del servidor, y el equipo asumió que "si no rompe la build, funciona".

La causa raíz: las variables de entorno con las credenciales SMTP no se habían configurado en el panel de Netlify (sólo existían en el .env local, que está en .gitignore), y el código no fallaba explícitamente ante su ausencia, sino que fallaba en silencio.

Acciones





Reprodujimos el error comparando entorno local vs. producción, confirmando que las variables de entorno eran el diferencial.



Agregamos validación explícita al arrancar el servidor: si faltan variables críticas, la app loguea un error claro y no permite el deploy silencioso.



Instrumentamos logging básico de errores en el endpoint de envío de mails.



Hicimos un post-mortem constructivo con el equipo, documentando línea de tiempo, causa raíz e impacto, sin buscar responsables individuales.



Subimos los cambios en una rama (fix/env-validation-contact-form), abrimos un PR con contexto detallado del incidente y referencias al post-mortem, y lo revisamos entre ambos antes de mergear a main.

Aprendizajes





Un fallo silencioso es peor que un fallo ruidoso: preferimos que la app truene en el arranque a que falle sin avisar en producción.



Las variables de entorno son parte de la infraestructura, no un detalle menor del deploy: ahora las documentamos en un checklist de pre-lanzamiento.



El logging no es opcional ni siquiera en proyectos chicos de un cliente; el costo de no tenerlo es tiempo de detección.

Reflexión sobre feedback radicalmente sincero

Durante el post-mortem, la parte más incómoda fue reconocer en voz alta que ninguno de los dos había verificado el checklist de variables de entorno antes de avisarle al cliente que el sitio estaba "listo". Aplicar feedback sincero acá significó decírselo directamente al otro sin suavizarlo ni buscar excusas técnicas ("la culpa fue de Netlify"), separando la crítica al proceso de la crítica a la persona. Eso permitió que el checklist de deploy que armamos después fuera realmente útil, en vez de una formalidad para quedar bien.

Checklist de entrega





[ ] Entrada de blog publicada y accesible públicamente (URL: completar cuando publiques)



[ ] Documentación clara y estructurada según plantilla (Contexto/Problema/Acciones/Aprendizajes) ✅ arriba



[ ] Evidencia de control de versiones — enlace al PR/rama fix/env-validation-contact-form (completar con tu URL real de GitHub/GitLab)



[ ] Reflexión sobre feedback radicalmente sincero incluida ✅ arriba

Lo único que te queda es: crear el repo/página real, pegar este contenido, hacer un commit o PR de verdad (aunque sea mínimo) para tener el link real, y sacar las capturas de pantalla para el Google Docs.

