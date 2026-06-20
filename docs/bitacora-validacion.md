# Bitacora de validacion y correccion

| Fecha | Prueba realizada | Resultado esperado | Resultado obtenido | Error encontrado | Correccion aplicada | Archivo modificado | Evidencia |
|---|---|---|---|---|---|---|---|
| 2024-01-15 | Validación teléfono con 7 dígitos | Rechazo del campo | Campo aceptado | Validación acepta desde 7 dígitos | Cambié validación a exactamente 10 dígitos | src/js/validaciones.js | Pendiente por capturar |
| 2024-01-15 | Diseño responsive en móvil | Elementos bien espaciados | Elementos muy juntos | Espaciado insuficiente | Mejoré padding y márgenes en media query | src/css/styles.css | Pendiente por capturar |
| 2024-01-15 | Envío formulario válido | Guardado en JSON Server | Datos guardados correctamente | Ninguno | Ninguna | N/A | Pendiente por capturar |
| 2024-01-15 | Carga de registros existentes | Mostrar datos en tabla | Datos cargados correctamente | Ninguno | Ninguna | N/A | Pendiente por capturar |
| 2024-01-15 | Gráfico de intereses | Chart.js muestra datos | Gráfico generado correctamente | Ninguno | Ninguna | N/A | Pendiente por capturar |

## Preguntas de reflexion

1. Cual fue el error mas importante que encontraste?

El error más importante fue la validación del teléfono que permitía números desde 7 dígitos cuando debería ser exactamente 10 dígitos para teléfonos colombianos.

2. Como comprobaste que la correccion funciono?

Probé ingresando teléfonos con diferentes cantidades de dígitos (7, 8, 9, 10, 11) y verifiqué que solo acepta exactamente 10 dígitos.

3. Que prueba te parecio mas dificil y por que?

La prueba del diseño responsive porque requirió ajustar múltiples propiedades CSS y probar en diferentes tamaños de pantalla.

4. Que aprendiste sobre la importancia de registrar evidencias?

Que las evidencias permiten documentar el proceso de desarrollo y sirven como respaldo para demostrar que las correcciones fueron aplicadas correctamente.
