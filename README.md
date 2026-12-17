# AXIALIS — Web comercial

Landing estática HTML/CSS/JS, sin dependencias, preparada para Netlify. No usa Supabase, Resend ni CRM externo. No incluye catálogo de equipos.

## Despliegue
1. En Netlify: Add new project > Import an existing project > GitHub.
2. Seleccionar AXIALIS_WEB, rama main, directorio de publicación public, sin comando de build.
3. Activar Forms / Form detection y volver a desplegar si es necesario.
4. Comprobar que cotizaciones-axialis aparece en Forms. Enviar una prueba y verificarla en el panel.
5. En Forms > Submission notifications añadir contratos.axialis@gmail.com.
6. Revisar los límites del plan, permisos y aviso de privacidad antes de recibir datos reales.

## Imágenes
Los archivos originales deben colocarse en public/assets/ con los nombres logo.webp, logo-original.webp, alquiler.webp, mantenimiento.webp, bombas.webp, engranajes.webp, asesoria.webp y diagnostico.webp. Hasta su carga, la web presenta fondos y textos alternativos. Las imágenes proporcionadas son referenciales.

## Gestión
Netlify Forms almacena solicitudes en su panel privado y permite exportar CSV. La referencia es aleatoria, no correlativa. No incluye CRM Kanban ni estados comerciales propios. El email se configura en el panel de Netlify. No se requiere una base de datos externa ni credenciales en el código.

## Edición
- public/index.html: contenido, servicios y redes.
- public/styles.css: diseño.
- public/app.js: formulario y menú.
- public/privacidad.html: aviso preliminar, completar antes de captar datos.
- netlify.toml: configuración de publicación y seguridad.
- Facebook: agregar su URL cuando esté disponible.

Vista local: python -m http.server 8000 --directory public. El envío solo está habilitado en el sitio publicado.

Documentación: https://docs.netlify.com/manage/forms/setup/
