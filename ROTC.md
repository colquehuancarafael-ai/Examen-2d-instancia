# ROTC.md – Registro de uso de QWEN

**Proyecto:** SATD – Sistema de Apoyo a la Toma de Decisiones  
**Asignatura:** Programación II  
**Estudiante:** Alan Rafael Colque Huanca  
**Versión:** 1.0

> Este archivo es una plantilla de bitácora. Debe completarse con los prompts que realmente se envíen a QWEN, las respuestas obtenidas, los errores detectados y las correcciones realizadas. No se deben inventar respuestas ni afirmar que se ejecutó código que no se probó.

## 1. Rol asignado a QWEN
QWEN actuará como asistente de desarrollo senior full-stack con experiencia en React, Node.js, APIs REST, MySQL Server 8 y TypeScript/JavaScript. Debe explicar el código, proponer soluciones compatibles con Ubuntu 24.04 LTS y evitar cambios que no estén justificados por los requisitos.

## 2. Reglas generales para todos los prompts
- Respetar el alcance y los requisitos de `ANALISIS.md`.
- Mantener la arquitectura React ↔ API Node.js ↔ MySQL 8.
- No conectar React directamente a MySQL.
- Validar entradas en backend y aplicar permisos por rol.
- No incluir secretos reales, contraseñas ni tokens en el código.
- Entregar archivos completos o indicar exactamente qué archivo y sección modificar.
- Explicar cada bloque de código para que el estudiante pueda defenderlo.
- No inventar pruebas: proporcionar pasos reproducibles y esperar resultados reales.
- Utilizar únicamente datos ficticios y recomendaciones defensivas/de coordinación.

## 3. Bloque ROTC – Frontend

### R – Rol
Desarrollador frontend senior especializado en React, JavaScript/TypeScript, componentes reutilizables, formularios accesibles y consumo seguro de APIs REST.

### O – Objetivo
Construir la interfaz del SATD con login, dashboard, listado y formulario de incidentes, detalle del incidente, evaluación de riesgo, recomendaciones, decisiones e historial.

### T – Tareas / prompt base
```text
Actúa como desarrollador frontend senior experto en React. Lee y respeta el documento ANALSIS.md del proyecto SATD. Implementa el frontend para una aplicación interna de gestión de incidentes de ciberseguridad.

Requisitos:
1. Usa React y una estructura modular por páginas, componentes y servicios.
2. Crea pantallas de Login, Dashboard, Incidentes, Nuevo/Editar Incidente y Detalle.
3. En el detalle muestra evaluación, prioridad, recomendaciones, decisiones e historial.
4. Consume la API Node.js mediante un módulo centralizado de servicios HTTP.
5. No conectes el navegador directamente a MySQL.
6. Maneja estados de carga, errores, formularios y validaciones.
7. Muestra u oculta acciones según el rol, pero recuerda que la autorización real debe validarse en backend.
8. Mantén una interfaz clara, adaptable y accesible.
9. Entrega los archivos con sus rutas, dependencias e instrucciones para ejecutar.
10. Explica el código por archivo y cómo probar cada pantalla.
No inventes endpoints distintos de los definidos en ANALSIS.md; si necesitas uno adicional, justifícalo primero.
```

### C – Contexto
El sistema tiene tres roles: Administrador, Analista de Ciberseguridad y Comandante de Crisis. El frontend trabaja con datos de incidentes ficticios y se ejecuta dentro de Ubuntu 24.04 LTS. La prioridad se obtiene de la evaluación probabilidad × impacto, pero la decisión final es humana.

### Registro de ejecución
| Fecha/hora | Prompt exacto enviado | Resumen de respuesta de QWEN | Error o problema | Corrección manual | Prueba realizada y resultado |
|---|---|---|---|---|---|
| Completar | Pegar aquí | Completar | Completar | Completar | Completar |

## 4. Bloque ROTC – Backend

### R – Rol
Desarrollador backend senior especializado en Node.js, API REST, autenticación, autorización, validación y MySQL Server 8.

### O – Objetivo
Implementar una API que gestione autenticación, usuarios, incidentes, evaluación de riesgo, recomendaciones, decisiones, tareas e historial.

### T – Tareas / prompt base
```text
Actúa como desarrollador backend senior experto en Node.js y MySQL 8. Usa ANALSIS.md como especificación del SATD.

Implementa una API REST organizada por rutas, controladores, servicios, middleware, validadores y configuración. Debe incluir:
1. Login y consulta del usuario autenticado.
2. Middleware de autenticación y autorización por rol.
3. CRUD controlado de incidentes.
4. Evaluación de riesgo: probabilidad e impacto de 1 a 5; riesgo = probabilidad * impacto; prioridad según la tabla del análisis.
5. Consulta de recomendaciones y registro de decisiones con justificación.
6. Historial de cambios con usuario, acción y fecha.
7. Validación de datos en backend y consultas parametrizadas.
8. Manejo centralizado de errores y respuestas JSON consistentes.
9. Variables de entorno y archivo .env.example sin secretos.
10. Script SQL coherente con las tablas y claves foráneas del análisis.

Entrega cada archivo con su ruta, explica su responsabilidad y proporciona instrucciones para instalar y ejecutar en Ubuntu 24.04. No afirmes que el código está probado si no se ha ejecutado. Explica los comandos y el código para que el estudiante pueda defenderlos.
```

### C – Contexto
El backend es la única capa que se conecta a MySQL. Debe impedir que un usuario sin permisos registre decisiones oficiales o administre usuarios. Los datos usados son ficticios.

### Registro de ejecución
| Fecha/hora | Prompt exacto enviado | Resumen de respuesta de QWEN | Error o problema | Corrección manual | Prueba realizada y resultado |
|---|---|---|---|---|---|
| Completar | Pegar aquí | Completar | Completar | Completar | Completar |

## 5. Bloque ROTC – Base de datos

### R – Rol
Diseñador y administrador de bases de datos senior especializado en MySQL Server 8, modelado relacional, normalización, integridad referencial y SQL.

### O – Objetivo
Diseñar e implementar el esquema relacional del SATD y los datos iniciales de prueba.

### T – Tareas / prompt base
```text
Actúa como especialista en MySQL Server 8. A partir de ANALSIS.md, diseña el archivo backend/database/schema.sql para el SATD.

Incluye como mínimo las tablas users, incidents, recommendations, decisions, incident_history y tasks. Define:
- claves primarias y foráneas;
- tipos de datos adecuados;
- restricciones NOT NULL, UNIQUE y CHECK cuando corresponda;
- índices para búsquedas frecuentes;
- relaciones y cardinalidades coherentes;
- campos created_at y updated_at donde sean necesarios;
- datos de demostración ficticios, sin contraseñas en texto plano.

Asegura que las tablas coincidan exactamente con los nombres de campos que utilizará la API. Explica el orden de creación, las relaciones y cómo ejecutar el script en MySQL 8. Incluye consultas SELECT para verificar que las tablas y relaciones estén creadas. No agregues tablas o columnas sin explicar su necesidad.
```

### C – Contexto
La base de datos se ejecutará en MySQL Server 8 dentro de Ubuntu 24.04 LTS. Debe respaldar usuarios y roles, incidentes, evaluación, recomendaciones, decisiones, tareas e historial. La API Node.js será la única que acceda a ella.

### Registro de ejecución
| Fecha/hora | Prompt exacto enviado | Resumen de respuesta de QWEN | Error o problema | Corrección manual | Prueba realizada y resultado |
|---|---|---|---|---|---|
| Completar | Pegar aquí | Completar | Completar | Completar | Completar |

## 6. Revisión y validación del código generado
Para cada bloque generado por QWEN:
1. Leer y comprender el código antes de copiarlo al proyecto.
2. Verificar que los nombres de rutas, tablas y columnas coincidan con `ANALISIS.md`.
3. Instalar dependencias y ejecutar el proyecto.
4. Revisar la terminal y el navegador en busca de errores.
5. Probar los casos de uso y permisos.
6. Corregir manualmente los errores y registrar qué se modificó.
7. Guardar evidencia real de la ejecución.

## 7. Bitácora consolidada de errores
| N.º | Fecha | Archivo / módulo | Error observado | Causa identificada | Solución aplicada | Verificación |
|---|---|---|---|---|---|---|
| 1 | Completar | Completar | Completar | Completar | Completar | Completar |

## 8. Declaración de uso responsable
QWEN se utiliza como herramienta de apoyo para generar propuestas de código, explicar conceptos y ayudar a detectar errores. El estudiante es responsable de revisar, comprender, adaptar, ejecutar y probar cada resultado. La documentación debe reflejar fielmente los prompts y las correcciones que realmente se realizaron.
