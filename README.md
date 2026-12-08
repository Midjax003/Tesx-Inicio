# Tesx-Inicio · Página inicial de Tesex

Este repositorio es el punto de partida para la **página inicial de Tesex**. La única definición que había al iniciar esta revisión era «Página inicial de Tesex»; no hay código de la web ni documentación que fije todavía el objetivo, el público, un dominio o una identidad visual. «Tesx-Inicio» es el nombre del repositorio y «Tesex» es el nombre que figura en la descripción original; conviene decidir si esa distinción se quiere mantener.

## Estado de desarrollo

**Fase: idea registrada, implementación pendiente.** A fecha 8 de diciembre de 2026, la rama `main` contiene este README como único archivo. No hay un `index.html`, fuentes CSS/JS, manifiesto de dependencias, recursos, pruebas ni configuración de publicación en el árbol revisado. GitHub conserva el planteamiento, no una copia de una página ejecutable. No se verificó un despliegue vinculado a este repositorio.

| Área | Estado real | Criterio para cerrarla |
| --- | --- | --- |
| Nombre y propósito | El README histórico menciona una página inicial de Tesex. | Explicar en una frase qué es Tesex y qué debe poder hacer el visitante desde su portada. |
| Público y contenido | Sin definición comprobada. | Aprobar destinatarios, descripción, acción principal, textos e imágenes de origen conocido. |
| Diseño | No hay un prototipo identificado en el repositorio. | Aprobar una propuesta de portada que funcione en móvil y escritorio. |
| Implementación | No hay archivos ejecutables. | Incorporar una primera versión con rutas y recursos reproducibles. |
| Pruebas y publicación | Ninguna prueba de ejecución es posible con el repositorio actual. | Probar el recorrido principal y documentar una vista previa real o una publicación confirmada. |

## Alcance sugerido para el primer prototipo

Esta sección es una propuesta de trabajo, **no una lista de funciones ya desarrolladas**:

1. Una portada accesible con nombre, descripción breve y una sola acción principal. La acción debe tener destino real o quedarse sin publicar hasta definirlo.
2. Una presentación del proyecto con el mínimo contexto que necesite el público; no usar textos de ejemplo como si fueran funciones de Tesex.
3. Enlaces de navegación solo si hay secciones o páginas detrás. Si se decide añadir contacto, acordar cómo se reciben mensajes y quién es responsable antes de montar un formulario.
4. Diseñar y comprobar el recorrido en pantallas estrechas, con teclado y con enlaces claramente etiquetados. No añadir cuentas, bases de datos, seguimiento ni anuncios antes de justificar su necesidad.
5. Conservar licencias y procedencia de logos, fotografías y textos. Añadir privacidad o aviso legal según la funcionalidad y el destino reales, no por copiar otra web.

### Opción técnica inicial

Si la portada es solamente informativa, se puede plantear HTML/CSS con JavaScript solo para interacciones necesarias. Si Tesex ya tiene código, un diseño existente o necesita compartir componentes con otra aplicación, la prioridad es identificar ese material y conservar su arquitectura antes de elegir tecnología. No hay framework seleccionado en esta rama.

Una primera estructura posible sería `index.html`, `assets/css/`, `assets/img/` y, si hace falta, `assets/js/`. Los nombres son orientativos: no son archivos que existan hoy. No hay un comando de instalación ni de arranque que se pueda ejecutar aquí. Documentar los comandos con el primer commit que incorpore una versión real.

## Siguiente hito

- **P0.** Confirmar el nombre, una frase de propósito y la acción principal.
- **P0.** Localizar los archivos originales, si existen en otro sitio, y comprobar que son la versión que se quiere conservar. No reemplazarlos por un proyecto inventado.
- **P1.** Subir la primera portada real, sus recursos autorizados y una instrucción reproducible de arranque.
- **P1.** Probar carga, navegación, contraste y acceso en móvil. Cambiar el estado de «idea» a «prototipo» solo cuando haya una pantalla ejecutable.
- **P2.** Decidir si se publica y dónde; añadir al README la URL pública únicamente cuando se haya verificado.
