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
