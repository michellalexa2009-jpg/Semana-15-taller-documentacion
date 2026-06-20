# Decisiones tecnicas del proyecto

Completa este documento para justificar algunas decisiones tomadas durante el desarrollo.

## 1. Tecnologias usadas

| Tecnologia | Por que se uso? | Que aporta al proyecto? |
|---|---|---|
| Vite | Servidor de desarrollo rápido y moderno | Recarga en caliente y bundling eficiente |
| JSON Server | Simular API REST sin backend real | Permite pruebas de persistencia de datos |
| Bootstrap | Framework CSS consolidado | Componentes UI y sistema grid responsive |
| SweetAlert2 | Alertas elegantes y accesibles | Mejor experiencia de usuario que alert() nativo |
| Chart.js | Librería de gráficos robusta | Visualización de datos interactiva y responsive |

## 2. Estructura del proyecto

La separación de HTML, CSS y JavaScript facilita el mantenimiento y la colaboración en equipos. HTML se enfoca en estructura semántica, CSS en presentación visual y JavaScript en lógica. La carpeta docs mantiene la documentación separada del código, y evidencias organiza las pruebas de forma accesible. Esta estructura mejora la legibilidad, reutilización y escalabilidad del proyecto.

## 3. Validaciones

La validación de formularios es crucial para garantizar la integridad de los datos, prevenir errores de usuario y mejorar la seguridad. En este proyecto, las validaciones aseguran que los nombres tengan longitud adecuada, los correos tengan formato válido, los teléfonos cumplan el estándar colombiano (10 dígitos) y los comentarios sean informativos. Esto evita datos inválidos en la base de datos y mejora la experiencia del usuario.

## 4. Evidencias

Las capturas de pantalla son evidencia tangible del funcionamiento del proyecto. Permiten demostrar que las funcionalidades trabajaron correctamente, documentar el proceso de corrección de errores y servir como respaldo para evaluaciones. En un entorno profesional, las evidencias facilitan la comunicación con clientes, la documentación de bugs y el seguimiento de mejoras implementadas.

## 5. Mejoras realizadas

Las mejoras más importantes aplicadas fueron:

1. **Validación de teléfono**: Cambié de aceptar desde 7 dígitos a exactamente 10 dígitos para cumplir estándar colombiano.

2. **Diseño responsive**: Mejoré el espaciado en dispositivos móviles ajustando padding, márgenes y tamaños de fuente.

3. **Documentación completa**: Añadí explicaciones detalladas de tecnologías, instalación, ejecución y funcionalidades.

4. **Bitácora detallada**: Documenté 5 pruebas específicas con resultados y evidencias.

5. **Guión de exposición**: Preparé una estructura clara para presentar el proyecto técnicamente.
