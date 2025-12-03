# Prototipo UI - Sistema FitSIL

## Descripción del Flujo
Este prototipo cubre el flujo completo de un usuario en la aplicación FitSIL, desde que inicia sesión hasta que gestiona su perfil y visualiza sus estadísticas. Las 8 pantallas están conectadas entre sí permitiendo una navegación fluida.

---

## 1. Login Page
**Propósito:** Permitir que los usuarios inicien sesión en el sistema.

**Componentes principales:**
- Formulario con campos de email y contraseña
- Botón "Iniciar Sesión"
- Enlace "¿Olvidaste tu contraseña?"
- Opción para cambiar a registro

**Captura:**
![Login](./img/login.png)

---

## 2. User Dashboard
**Propósito:** Mostrar un resumen de la actividad del usuario y accesos rápidos.

**Componentes principales:**
- 4 tarjetas con métricas (calorías, minutos, estrés, sesiones)
- Gráfico de progreso semanal
- Botones de acceso rápido a otras secciones
- Navegación principal en el header

**Captura:**
![Dashboard](./img/dashboard.png)

---

## 3. Exercises Page
**Propósito:** Mostrar la biblioteca completa de ejercicios disponibles.

**Componentes principales:**
- Barra de búsqueda
- Filtros por grupo muscular
- Tarjetas de ejercicios con imagen y nombre
- Grid responsivo

**Captura:**
![Exercises](./img/exercises.png)

---

## 4. Workout of the Day Page
**Propósito:** Mostrar y completar el entrenamiento diario asignado.

**Componentes principales:**
- Lista de ejercicios con series y repeticiones
- Checkboxes para marcar ejercicios completados
- Barra de progreso
- Botón "Completar Entrenamiento"

**Captura:**
![Workout](./img/workout.png)

---

## 5. Statistics Page
**Propósito:** Visualizar el progreso y estadísticas personales.

**Componentes principales:**
- Tarjetas de métricas resumen
- Gráficos de líneas, barras y área
- Tabla de histórico de entrenamientos
- Selector de rango de fechas

**Captura:**
![Statistics](./img/statistics.png)

---

## 6. Healthy Recipes Page
**Propósito:** Explorar recetas saludables filtradas por valores nutricionales.

**Componentes principales:**
- Filtros por calorías, proteínas y carbohidratos
- Grid de tarjetas de recetas con imágenes
- Información nutricional en cada receta
- Tiempo de preparación

**Captura:**
![Recipes](./img/recipes.png)

---

## 7. Admin Dashboard
**Propósito:** Gestionar usuarios y contenido del sistema (solo administradores).

**Componentes principales:**
- Tabla de usuarios registrados
- Botones para cambiar roles y eliminar usuarios
- Estadísticas globales
- Gestión de ejercicios (CRUD)

**Captura:**
![Admin](./img/admin.png)

---

## 8. User Profile Page
**Propósito:** Ver y editar la información personal del usuario.

**Componentes principales:**
- Foto de perfil
- Formulario con datos personales (nombre, email, teléfono)
- Métricas físicas (peso, altura, IMC)
- Objetivos fitness
- Botones "Editar Perfil" y "Cerrar Sesión"

**Captura:**
![Profile](./img/profile.png)

---

## Características Implementadas
- Diseño responsivo (móvil, tablet, desktop)
- Estructura semántica HTML5
- Accesibilidad básica
- Paleta de colores consistente (azul oscuro)
- Navegación clara entre pantallas