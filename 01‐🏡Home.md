Welcome to the GaGa wiki!

# 🌱 Welcome to the GaGa wiki
###  🌿 Descripcion
Gestión Avanzada
Hace referencia al enfoque inteligente y sistemático del proyecto para recopilar, organizar y analizar datos ambientales de forma continua y automatizada.

Green Analytics
Representa el núcleo del sistema: el análisis de datos ambientales y energéticos con una finalidad ecológica. Involucra el monitoreo del consumo energético, el cálculo del ahorro, la evaluación de variaciones de temperatura y la generación de insights para tomar decisiones sostenibles.
# 🌾 Registro y Novedades 
La planilla ieee 830 fue elaborada de manera colaborativa por todos los integrantes del grupo. Cada miembro desarrolló distintos apartados, y posteriormente, mediante una reunión de revisión, se integraron y vincularon los contenidos para conformar un documento uniforme y consistente.

El Product Backlog fue confeccionado por Guillermo Giraudo, Franco Avila y Valentín Juarez. Para su desarrollo se tomó como base la información documentada en la planilla IEEE 830, a partir de la cual se definieron los criterios de aceptación y se estableció el nivel de prioridad para cada historia de usuario.

El documento FullStack estuvo a cargo de Bautista Bustos, Luciano Cañas y Heyme Coraspe, quienes se enfocaron en describir la estructura general del proyecto, respetando los lineamientos establecidos para la elaboración del proyecto ABP.

23/5/25
Reestructuración de la Wiki-Page división en secciones 

26/5/25 
Se añadió el sistema de Branching en el apartado Documentación.

26/5/25 
Se añadió la carpeta portfolio dentro de la carpeta Maqueta

4/6/25
Se modifico la plantilla de product backlog en la Historia #3

7/6/25 
Se cargaron los portfolios, se añadio el diagrama de clases a la wiki.

12/8/25
Se retomaron las actividades. Se modifica backlog, se inicia nuevo sprint, nueva milestone.

18/8/25
Se inicio la "traducción" de la maqueta en HTML y CSS a Angular

25/05/25 
Creación de la primera Release y continuidad de la ceremonia SCRUM. Creación del apartado Review.

Semana del 8/9/25
 - Se agrego reactividad a las paginas Registro, Dashboard usuario y administrador(en la vista de usuarios) utilizando el serivicio de json server.
 - Se añadió en documentación el diagrama de la base de datos.

***
## Flujo de trabajo.<br><br>
### ¿Cómo registrar usuario y acceder al dashboard de usuario?<br><br>
● Registro del usuario<br><br>
Dirígete a la página de registro (registrarse) y completa el formulario con los datos del
usuario.<br>
De allí será dirigido al inicio de sesión e ingresa con mail y contraseña registrados.<br>
Una vez iniciada la sesión serás dirigido al dashboard de usuarios, donde puedes ver las
métricas de consumo y el historial de humedad, temperatura, consumo energético y consumo
energético ahorro.<br><br>
usuario: jmartinez@gmail.com<br>
contraseña: JMartin12!<br><br>
### ¿Cómo ingresar con usuario administrador y acceder al dashboard de administrador?<br><br>
● Inicio de sesión como administrador<br>
Ve a la página de login (/login)), ingresa las credenciales del usuario administrador y
accede.<br><br>
usuario: admin@admin.com<br>
contraseña: admin<br><br>
● Acceso al dashboard de administrador<br><br>
Una vez autenticado como administrador, serás redirigido al dashboard de administrador
(/dash-admin). Desde allí podrás gestionar usuarios y centrales, creación, edición y
borrado de perfiles.<br>
● Reemplaza contraseña Django settings:<br>
Modificar contraseña de base de datos en archivo gaga/settings.py