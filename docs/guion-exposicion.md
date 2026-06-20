# Guion de exposicion tecnica

Usa este guion para preparar una exposicion breve de 3 a 5 minutos. No tienes que leerlo palabra por palabra, pero si debe ayudarte a organizar tus ideas.

## 1. Saludo e introduccion

Buenos días, mi nombre es [Tu nombre] y voy a presentar el proyecto "Feria Rural Digital", un sistema web para registro de visitantes interesados en eventos rurales.

## 2. Objetivo del proyecto

Este proyecto fue creado para facilitar el registro y gestión de visitantes interesados en eventos rurales. Permite a los organizadores tener un control de asistentes potenciales y sus áreas de interés, lo que ayuda a planificar mejor las actividades de la feria y conocer las necesidades de la comunidad.

## 3. Tecnologias utilizadas

Menciona las tecnologias principales y su funcion.

- HTML: Estructura semántica de la página con formularios y tabla de datos
- CSS: Estilos personalizados y diseño responsive con variables CSS
- JavaScript: Lógica de validaciones, comunicación con API y manipulación del DOM
- Vite: Servidor de desarrollo rápido y bundling de módulos
- JSON Server: Simulación de API REST para almacenamiento de datos
- Bootstrap: Framework CSS para diseño responsive y componentes UI
- SweetAlert2: Alertas y notificaciones elegantes para el usuario
- Chart.js: Generación de gráficos interactivos para visualización de datos

## 4. Demostracion funcional

Indica que vas a mostrar en vivo.

1. Abrir el proyecto en el navegador.
2. Mostrar el formulario.
3. Hacer una prueba de validacion.
4. Guardar un registro correcto.
5. Mostrar el dato en la tabla.
6. Mostrar el dato en JSON Server.
7. Mostrar el grafico actualizado.

## 5. Pruebas realizadas

Las tres pruebas más importantes fueron:
1. **Validación del teléfono**: Probé diferentes cantidades de dígitos y verifiqué que solo acepta exactamente 10.
2. **Diseño responsive**: Testé en diferentes dispositivos para asegurar que los elementos no se vean muy juntos.
3. **Integración con JSON Server**: Verifiqué que los datos se guarden correctamente y se muestren en tiempo real.

## 6. Errores encontrados y correcciones

Los errores más relevantes fueron:
1. **Validación de teléfono incorrecta**: Permitía desde 7 dígitos cuando debía ser exactamente 10. Lo corregí cambiando la condición en validaciones.js.
2. **Diseño no responsive**: Los elementos estaban muy juntos en móviles. Mejoré el CSS agregando más espaciado y padding en la media query.

## 7. Evidencias

Todas las capturas están organizadas en la carpeta `evidencias/` con subcarpetas para consola, pruebas, responsive, antes-después y exposición. Cada imagen tiene nombres descriptivos para facilitar su revisión.

## 8. Aprendizaje final

Esta actividad me enseñó que un proyecto no solo debe funcionar, sino estar bien documentado, probado y preparado para ser presentado. Aprendí la importancia de registrar el proceso de desarrollo, mantener evidencias y poder explicar las decisiones técnicas tomadas.

## 9. Mejora futura

En una siguiente versión implementaría la funcionalidad de editar y eliminar registros existentes, además de agregar filtros de búsqueda en la tabla para facilitar la gestión de grandes cantidades de visitantes.
