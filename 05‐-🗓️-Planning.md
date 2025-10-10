#  Sprint #2‐ Proyecto GaGa

**Duración:** 26/05/2025 - 06/06/2025

## 🎯 Objetivo del Sprint
-Documentar proceso.<br>
-Desarrollar maqueta.<br>

## ✅ Tareas específicas
-Primer scrum: Tareas iniciales distribuidas para sentar las bases de la aplicación. Sistema de branch.<br>
-Franco : Redacción de contenido ("Sobre nosotros", descripción de empresa) y colaboración en CSS para iniciar sesión/registro.<br>
-Heyme : Funcionalidad de registro. Organización de carpetas.<br>
-Guille : Creación de la página "Sobre nosotros" (con apoyo de Franco).<br>
-Valentín : Construcción del tablero (con colaboración de Bautista para gráficos).<br>
-Lucho : Desarrollo del inicio de sesión.<br>
-Bautista : Creación de la página index y apoyo en gráficos para el tablero. Sistema de branch.<br>

## 🔗 Dependencias / Bloqueos
-Unificación de estilos para formularios.<br>

## 📌 Criterios de Éxito
-Navegación por las distintas páginas. <br>
-Sprint backlog implementado.<br>
-Sistema de branch.<br>
-Estilos unificados
<br>

#  Sprint #3‐ Proyecto GaGa
**Duración:** 14/08/2025 – 18/08/2025

## 🎯 Objetivo del Sprint
-Implementar la SPA (Single Page Application) en Angular con routing y páginas definidas.<br>
-Desarrollar y conectar las páginas: HOME (Landing Page), Registro e Inicio de Sesión, Dashboard por rol y Gestión de Contenido (CRUD - Alta).<br>
-Formularios reactivos con validaciones.


## ✅ Tareas específicas
-Primer scrum: Definición de estructura base en Angular, configuración de routing y módulos.<br>

Fran y Valen:<br>
  -Migrar diseño de Landing Page y Quiénes Somos a Angular.<br>
  -Asegurar estilos y adaptabilidad.<br>

Lucho y Heyme:<br>
  -Desarrollo de páginas de Registro e Inicio de Sesión.<br>
  -Implementar formularios reactivos con validaciones.<br>

Guille y Bauti:<br>
  -Construcción de Dashboard Admin (incluye CRUD – Alta de registros).<br>
  -Construcción de Dashboard Cliente (vista simplificada).<br>

Todos:<br>
  -Revisión de estilos globales.<br>
  -Pruebas de navegación y rutas.<br>


## 🔗 Dependencias / Bloqueos<br>
 -Estructura base en Angular y routing listos antes de integrar las páginas.<br>
 -Unificación de estilos para asegurar consistencia visual.<br>
 -Validaciones de formularios definidas antes de codificar.<br>


## 📌 Criterios de Éxito<br>
 -SPA navegable con rutas funcionales para todas las páginas.<br>
 -Formularios de registro e inicio de sesión con validaciones funcionando.<br>
 -CRUD (Alta) operativo en dashboard de admin.<br>
 -Estilos unificados en todas las páginas.<br>
<br>
#  Sprint #4 ‐ Proyecto GaGa

**Duración:** 25/08/2025 – 14/09/2025

## 🎯 Objetivo del Sprint

-Implementar la SPA (Single Page Application) en Angular, con páginas: HOME, Registro e Inicio de Sesión, Dashboard, Gestión de Contenido (CRUD), Quiénes Somos.<br>
-Incorporar servicios que consuman APIs de prueba (GET) en lugar de hardcode.<br>
-Diseñar la Base de Datos en sus tres niveles (Conceptual, Lógico y Físico) y entregar el script de creación.<br>
-Mantener actualizado: Wiki, GitHub Issues, Milestone (Sprint 4), Project (Kanban), Release v0.2.0-alpha.<br>

## ✅ Tareas Específicas

Fran y Bauti:<br>
-Diseño de diagramas (DB: Conceptual, Lógico, Físico).<br>
-Generación del script de creación de la base de datos.<br>

Lucho:<br>
-Elaboración y actualización del documento IEEE 830.<br>
-Asegurar que criterios de aceptación e historias de usuario estén completos.<br>

Heyme:<br>
-Planning del sprint.<br>
-Control de hitos y entregables semanales.<br>

Guille:<br>
-Facilitación de la Retrospectiva (retro ya terminada).<br>
-Revisión de procesos y aprendizajes.<br>

Valen:<br>
-Gestión del Kanban (Project).<br>
Actualización de issues en GitHub con milestones.<br>

Todos:<br>
-Implementación de páginas Angular con servicios API GET.<br>
-Actualización de Wiki (novedades de equipo, ceremonias).<br>
-Integración y pruebas de navegación.<br>

## 🔗 Dependencias / Bloqueos

Front Angular:<br>
-Routing y servicios configurados antes de integrar las páginas.<br>
-Branching definido para evitar conflictos en merge.<br>

Base de Datos:<br>
-Diagramas completados antes del script de creación.<br>
-Validación del modelo físico antes de usarlo en el frontend.<br>

Documentación:<br>
-IEEE 830 y criterios de aceptación definidos antes de codificar.<br>
-Wiki actualizada antes de la entrega final.<br>

## 📌 Criterios de Éxito<br>

-La SPA es navegable, con rutas funcionales y servicios GET consumiendo APIs de prueba.<br>
-Las páginas (Home, Registro, Inicio de Sesión, Dashboard, CRUD, Quiénes Somos) están implementadas y sin datos hardcodeados.<br>
-Base de Datos: entregados los modelos conceptual, lógico y físico + script de creación.<br>
-Release v0.2.0-alpha creado en GitHub, con issues y milestone Sprint 4 actualizados.<br>
-Kanban actualizado y Wiki documentada con ceremonias, historias de usuario y criterios de aceptación.<br>

#  Sprint #5 ‐ Proyecto GaGa

**Duración:** 29/03/2025 – 12/10/2025

## 🎯 Objetivo del Sprint<br>
-Implementar la versión Fullstack de la App SPA, integrando el frontend Angular con la API REST Django bajo arquitectura limpia.<br>
-Se desarrollarán la lógica de registro, inicio de sesión.<br>
-CRUD funcional desde el Dashboard.<br>
-Se utilizará PostgreSQL como motor de base de datos y se desplegará el backend en Render.<br>

-Páginas involucradas:<br>
HOME (Landing Page)<br>
REGISTRO e INICIO DE SESIÓN<br>
DASHBOARD, GESTIÓN DE CONTENIDO (CRUD)<br>
QUIÉNES SOMOS<br>

## ✅ Tareas Específicas<br>
-Fran: login con form reactivo, flujo de trabajo con registro.<br>
-Heyme: crud de centrales. En conjunto con Fran, revisar que el login vaya al tablero usuario/centrales/admin depende del usuario.<br> 
-Valen y Bauti: conexión con BD e implementación de Django.<br>
-Guille: Validación de datos y consulta a bd del inicio de sesión.<br>

## 🔗 Dependencias / Bloqueos<br>
-API Django con endpoints REST funcionales.<br>
-Migraciones aplicadas en PostgreSQL.<br>
-Configuración correcta de Render (entorno y conexión a DB).<br>
-Variables de entorno definidas tanto en Angular como en Render.<br>
-Acceso estable a internet para despliegue y pruebas.<br>

## 📌 Criterios de Éxito<br>
-El registro y el inicio de sesión básico funcionan correctamente.<br>
-CRUD operativo (alta, baja, modificación, listado) desde el Dashboard.<br>
-Los datos se almacenan correctamente en PostgreSQL.<br>
-El backend está desplegado y accesible en Render.<br>
-El frontend consume los endpoints del backend en línea.<br>
-Las páginas se renderizan sin errores en producción.<br>
-Interfaz coherente y navegación fluida entre secciones.<br>