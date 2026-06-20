# Documentacion tecnica del proyecto

> Completa este archivo con tus propias palabras. Este documento sera la documentacion tecnica de tu entrega.

## 1. Nombre del proyecto

Feria Rural Digital

## 2. Descripcion general

Sistema web para registro de visitantes interesados en participar en una feria rural digital. Permite capturar información de contacto, intereses y comentarios, almacenando los datos en una base de datos local simulada con JSON Server.

## 3. Objetivo del proyecto

Facilitar el registro y gestión de visitantes interesados en eventos rurales, permitiendo a los organizadores tener un control de asistentes potenciales y sus áreas de interés para planificar mejor las actividades de la feria.

## 4. Tecnologias utilizadas

| Tecnologia | Uso dentro del proyecto |
|---|---|
| HTML | Estructura semántica de la página web con formularios y tabla de datos |
| CSS | Estilos personalizados y diseño responsive con variables CSS |
| JavaScript | Lógica de validaciones, comunicación con API y manipulación del DOM |
| Vite | Servidor de desarrollo rápido y bundling de módulos |
| JSON Server | Simulación de API REST para almacenamiento de datos |
| Bootstrap | Framework CSS para diseño responsive y componentes UI |
| SweetAlert2 | Alertas y notificaciones elegantes para el usuario |
| Chart.js | Generación de gráficos interactivos para visualización de datos |

## 5. Instalacion

Escribe los comandos necesarios para instalar el proyecto.

```bash
npm install
```

## 6. Ejecucion

Escribe los comandos necesarios para ejecutar el proyecto.

```bash
npm run start
```

## 7. Estructura de carpetas

Explica brevemente para que sirve cada carpeta o archivo principal.

| Archivo o carpeta | Funcion |
|---|---|
| index.html | Página principal con estructura HTML del formulario y tabla |
| src/css/styles.css | Estilos personalizados y variables CSS del proyecto |
| src/js/main.js | Punto de entrada que inicializa la aplicación y maneja eventos |
| src/js/api.js | Funciones para comunicación con JSON Server (GET, POST) |
| src/js/validaciones.js | Lógica de validación de campos del formulario |
| db.json | Base de datos local con registros de visitantes |
| docs/ | Documentación del proyecto y bitácoras de pruebas |
| evidencias/ | Carpetas para almacenar capturas de pantalla |

## 8. Funcionalidades principales

Describe las funciones que tiene el proyecto.

1. Registro de visitantes con formulario validado
2. Almacenamiento de datos en JSON Server local
3. Visualización de registros en tabla dinámica
4. Gráfico de intereses con Chart.js
5. Diseño responsive con Bootstrap
6. Alertas de usuario con SweetAlert2 

## 9. Validaciones implementadas

Explica que validaciones tiene el formulario.

| Campo | Validacion aplicada |
|---|---|
| Nombre | Mínimo 3 caracteres requeridos |
| Correo | Formato de email válido con expresión regular |
| Telefono | Exactamente 10 dígitos numéricos |
| Interes | Selección obligatoria de una opción |
| Comentario | Mínimo 15 caracteres requeridos |

## 10. Pruebas realizadas

Resume las pruebas mas importantes.

| Prueba | Resultado |
|---|---|
| Validación de campos del formulario | Todos los campos validan correctamente |
| Guardado de datos en JSON Server | Datos se almacenan y persisten correctamente |
| Carga y visualización de registros | Tabla muestra datos dinámicamente |
| Responsividad en dispositivos móviles | Diseño se adapta correctamente |
| Gráfico de intereses | Chart.js genera visualización correcta |

## 11. Errores encontrados y correcciones aplicadas

Explica los errores que encontraste y como los corregiste.

| Error encontrado | Correccion aplicada | Archivo modificado |
|---|---|---|
| Validación de teléfono acepta desde 7 dígitos | Cambié a validación exacta de 10 dígitos | src/js/validaciones.js |
| Elementos muy juntos en vista móvil | Mejoré espaciado y padding en media queries | src/css/styles.css |
| Comentario TODO sin implementar en CSS | Implementé mejoras responsive completas | src/css/styles.css |

## 12. Evidencias

Indica donde estan tus capturas. Las primeras dos ya fueron organizadas en la carpeta correcta; las restantes siguen pendientes de captura.

| Evidencia | Ubicacion |
|---|---|
| Proyecto abierto | evidencias/exposicion/01-proyecto-abierto.png |
| Formulario con error de validacion | evidencias/pruebas/02-formulario-vacio-error.png |
| Consola sin errores | Pendiente de captura |
| Registro en JSON Server | Pendiente de captura |
| Vista responsive | Pendiente de captura |

## 13. Conclusiones

En esta actividad aprendí la importancia de la documentación técnica completa y el proceso de validación de software. La corrección de la validación de teléfonos me enseñó a ser más preciso con las reglas de negocio. El trabajo con JSON Server me permitió entender cómo funciona una API REST básica. 

En una siguiente versión mejoraria:
- Agregar más validaciones (como formato de nombres)
- Implementar edición y eliminación de registros
- Añadir filtros y búsqueda en la tabla
- Mejorar la accesibilidad con más etiquetas ARIA
- Implementar notificaciones en tiempo real
