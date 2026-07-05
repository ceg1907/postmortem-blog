# [Post-Mortem] Error 404 en enlace de Términos y Condiciones

**Contexto:**
Durante el último sprint del proyecto, integramos un nuevo pie de página (footer) dinámico en el frontend de la aplicación web que incluía accesos rápidos a las políticas legales y documentación.

**Problema:**
Tras el despliegue, varios usuarios alertaron que al hacer clic en el enlace de "Términos y Condiciones", la plataforma arrojaba un Error 404 (Página no encontrada). El enrutador del frontend no estaba interceptando la ruta correctamente, lo que causaba una interrupción en la navegación del sitio.

**Acciones:**

1. **Identificación:** Se procedió a inspeccionar las rutas configuradas en el frontend. Se detectó un error tipográfico en la propiedad `href` del componente del footer (estaba apuntando a `/terminos-y-condiciones` en lugar de la ruta real configurada `/legal/terminos`).
2. **Resolución:** Se creó una rama específica para solucionar el bug (`fix/footer-legal-link`). Se corrigió el typo directamente en el componente para que coincida con la ruta oficial.
3. **Despliegue:** Se generó un Pull Request vinculándolo al Issue de reporte y, tras ser revisado, se fusionó (merge) a la rama principal (main).

**Aprendizajes:**
Este incidente resalta la importancia de verificar que los enlaces estáticos y componentes compartidos apunten a las rutas exactas declaradas en el router del proyecto. Como acción preventiva, se propuso incorporar tests automáticos que validen las respuestas de los enlaces principales antes de integrar código nuevo a producción.

## Reflexión sobre Feedback Radicalmente Sincero

Durante la investigación de este Error 404, noté rápidamente en el historial de commits quién había introducido el error tipográfico en el componente. Sin embargo, decidí no mencionar el nombre del programador en el Issue ni en el canal de comunicación del equipo. En un entorno de desarrollo, equivocarse en una ruta es un error completamente normal que le puede pasar a cualquiera, especialmente trabajando bajo los tiempos ajustados de un sprint.

Al enfocar el post-mortem estrictamente en el "qué pasó" y no en "quién tuvo la culpa", mantenemos un ambiente de seguridad psicológica. Si empezamos a señalar con el dedo, el equipo se pondrá a la defensiva y tendrá miedo de proponer cambios o reportar errores. Al contrario, mi enfoque estuvo en mejorar nuestro proceso: el verdadero culpable no fue la persona, sino la falta de un test automatizado (code review / tests) que validara los enlaces estáticos antes del despliegue. Al enfocar la conversación en agregar esas validaciones, convertimos un error en una mejora permanente para todo el equipo.
