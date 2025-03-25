# 🏗️ Arquitectura de la Aplicación

## 🎨 Frontend
- **Tecnologías**: HTML, CSS, JavaScript
- **Bibliotecas**: Chart.js para visualizaciones gráficas, Font Awesome para iconos
- **Componentes principales**:
  - Formularios de registro e inicio de sesión
  - Formulario de evaluación con sliders
  - Visualización de resultados personales
  - Dashboard de administración con gráficos interactivos

## 🔧 Backend
- **Framework**: Flask (Python)
- **Componentes principales**:
  - Sistema de autenticación y autorización
  - API REST para guardar y recuperar datos
  - Generación de gráficos con Matplotlib
  - Procesamiento de datos con Pandas
  - Exportación de datos a Excel

## 🗄️ Base de Datos
- **Sistema**: SQLite
- **Tablas principales**:
  1. **usuarios**: Almacena información de usuarios  
     - Campos: `id`, `username`, `password`, `email`, `phone`, `role`
  2. **respuestas**: Almacena las respuestas de los usuarios  
     - Campos: `id`, `usuario_id`, `nombre`, `edad`, `sexo`, `estado_civil`, `categoria`, `pregunta`, `calificacion`, `fecha`
- **Relaciones**:
  - `respuestas.usuario_id` → Clave foránea a `usuarios.id`
