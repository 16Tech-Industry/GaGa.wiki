# 🪴 [Documento IEEE830](https://docs.google.com/document/d/1rRqNkNpXYsbmNrNWr_PnewrQiKqvNXx0/edit?usp=sharing&ouid=117368072453478349062&rtpof=true&sd=true)
# 🌳 [Historias de Usuario](https://docs.google.com/spreadsheets/d/1XfpmyuNK6GNeJSUk7jZ9SxSdhIc_L5TP/edit?usp=sharing&ouid=117368072453478349062&rtpof=true&sd=true)

# ⚕️ Sistema de branching
```
main
│
├──release
│
└───dev
    ├───/Franco
    ├───/Guillermo_Dev
    ├───/LCanasDevAngular2.0
    ├───/Vale_Dev
    ├───/bauti_dev
    └───/heyme-corapse

```
* Main: línea de desarrollo principal y más estable de un proyecto.
* Release: línea intermedia usada para preparar una nueva versión estable antes de pasar a main.
* Dev: línea de desarrollo activa del proyecto.
* Nombres: línea de desarrollo de cada integrante del proyecto.

27/5/25 
Creación de bauti_dev_v2. Creada en base a la ultima versión hasta la fecha de la rama Main, con la finalidad de realizar fix y modificaciones de index.html. Evitando usar bauti_dev para la conservación del index.html pre boostrap.

# 🧩[Diagrama de modularización](https://docs.google.com/document/d/1P6UEV-HzCYmUs8Lfuhj0A1gv63mTmjE3KpAWdcIOQzY/edit?usp=sharing)<br>
[gaga_diagrama_modularizacion.pdf](https://github.com/user-attachments/files/21959392/gaga_diagrama_modularizacion.pdf)

# 📚Diagrama de Base de Datos.
<img width="748" height="558" alt="diagrama base de datos GaGa" src="https://github.com/user-attachments/assets/462b3c0e-e9d2-4b79-9fc1-d532bed887a8" />

# 📚DER.
[DIAGRAMA ENTIDAD RELACION](https://drive.google.com/file/d/1mzvIKEbllHe430mfhQ4-HqgoNb9qweRk/view?usp=sharing)


***


<html>
<body>
<!--StartFragment--><h3 data-start="3461" data-end="3492">⚙️ Metodología de trabajo</h3>
<p data-start="3493" data-end="3771">El equipo adoptó un enfoque <strong data-start="3521" data-end="3529">ágil</strong>, dividiendo el proyecto en sprints con entregas incrementales.<br data-start="3592" data-end="3595">
Cada integrante asumió tareas según su especialización, manteniendo un flujo de trabajo coordinado mediante <strong data-start="3703" data-end="3731">GitHub Projects (Kanban)</strong>, <strong data-start="3733" data-end="3743">Issues</strong>, <strong data-start="3745" data-end="3759">Milestones</strong> y <strong data-start="3762" data-end="3770">Wiki</strong>.</p>
<hr data-start="3773" data-end="3776">
<h3 data-start="3778" data-end="3808">👥 Roles y Participación</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

CORASPE BUENO, HEYME: planificación de sprints, control de hitos, desarrollo del registro, módulo CRUD de centrales en dash administrador y soporte en la integración Angular–HTML. <br>

AVILA, FRANCO: desarrollo del login y sobre nosotros, revisión de flujo de usuarios, participación en diseño visual e implementación de estilos.<br>

JUAREZ, VALENTIN: gestión del tablero Kanban, migración de vistas al framework Angular y desarrollo del backend Django junto con la base de datos.<br>

BUSTOS, BAUTISTA: SCRUM MASTER, colaboración en el diseño y desarrollo del backend, conexión con PostgreSQL y apoyo en la estructura de datos, desarrollo de dashboard de administrador y módulo CRUD de usuarios<br>

GIRAUDO, GUILLERMO: revisión y validación de datos, facilitación de retrospectivas y control de calidad del flujo de inicio de sesión. Desarrollo de dashboard de usuario. Creación de tags de releases.<br>

CAÑAS, LUCIANO: participación activa en los sprints iniciales, especialmente en la implementación del inicio de sesión y documentación técnica (sin participación en el sprint final).<br>


</div></div>
<hr data-start="4775" data-end="4778">
<h3 data-start="4780" data-end="4816">🔄 Flujo de Trabajo del Equipo</h3>
<ol data-start="4818" data-end="5613">
<li data-start="4818" data-end="4995">
<p data-start="4821" data-end="4840"><strong data-start="4821" data-end="4838">Planificación</strong></p>
<ul data-start="4844" data-end="4995">
<li data-start="4844" data-end="4920">
<p data-start="4846" data-end="4920">Definición de objetivos de sprint y asignación de tareas por integrante.</p>
</li>
<li data-start="4924" data-end="4995">
<p data-start="4926" data-end="4995">Actualización de <em data-start="4943" data-end="4951">issues</em>, <em data-start="4953" data-end="4965">milestones</em> y <em data-start="4968" data-end="4982">board Kanban</em> en GitHub.</p>
</li>
</ul>
</li>
<li data-start="4997" data-end="5219">
<p data-start="5000" data-end="5029"><strong data-start="5000" data-end="5027">Desarrollo colaborativo</strong></p>
<ul data-start="5033" data-end="5219">
<li data-start="5033" data-end="5103">
<p data-start="5035" data-end="5103">Uso del <strong data-start="5043" data-end="5067">sistema de branching</strong> en GitHub para evitar conflictos.</p>
</li>
<li data-start="5107" data-end="5163">
<p data-start="5109" data-end="5163">Revisión de código por pares antes de hacer <em data-start="5153" data-end="5160">merge</em>.</p>
</li>
<li data-start="5167" data-end="5219">
<p data-start="5169" data-end="5219">Comunicación constante en las reuniones <em data-start="5209" data-end="5216">scrum</em>.</p>
</li>
</ul>
</li>
<li data-start="5221" data-end="5444">
<p data-start="5224" data-end="5249"><strong data-start="5224" data-end="5247">Integración técnica</strong></p>
<ul data-start="5253" data-end="5444">
<li data-start="5253" data-end="5309">
<p data-start="5255" data-end="5309">Conexión del frontend Angular con el backend Django.</p>
</li>
<li data-start="5313" data-end="5382">
<p data-start="5315" data-end="5382">Configuración de base de datos PostgreSQL y despliegue en Render.</p>
</li>
<li data-start="5386" data-end="5444">
<p data-start="5388" data-end="5444">Pruebas funcionales y validación de datos entre capas.</p>
</li>
</ul>
</li>
<li data-start="5446" data-end="5613">
<p data-start="5449" data-end="5479"><strong data-start="5449" data-end="5477">Documentación y revisión</strong></p>
<ul data-start="5483" data-end="5613">
<li data-start="5483" data-end="5542">
<p data-start="5485" data-end="5542">Actualización continua de la Wiki y reportes de avance.</p>
</li>
<li data-start="5546" data-end="5613">
<p data-start="5548" data-end="5613">Retrospectivas para evaluar aprendizajes y mejoras del proceso.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="5615" data-end="5618">
<h3 data-start="5620" data-end="5639">🧭 En resumen</h3>
<p data-start="5640" data-end="5699">El flujo de trabajo del proyecto <em data-start="5673" data-end="5679">GaGa</em> se caracterizó por:</p>
<ul data-start="5700" data-end="5971">
<li data-start="5700" data-end="5745">
<p data-start="5702" data-end="5745">Comunicación constante entre integrantes.</p>
</li>
<li data-start="5746" data-end="5806">
<p data-start="5748" data-end="5806">Distribución equilibrada de tareas según roles técnicos.</p>
</li>
<li data-start="5807" data-end="5879">
<p data-start="5809" data-end="5879">Entregas incrementales con control de calidad y validación continua.</p>
</li>
<li data-start="5880" data-end="5971">
<p data-start="5882" data-end="5971">Integración exitosa de todas las capas del sistema (frontend, backend y base de datos).</p>
</li>
</ul>
<p data-start="5973" data-end="6123">El resultado final fue una <strong data-start="6000" data-end="6028">aplicación SPA funcional</strong> y <strong data-start="6031" data-end="6045">desplegada</strong>, fruto del esfuerzo conjunto de un equipo coordinado y orientado a objetivos.</p><!--EndFragment-->
</body>
</html>

***
***


# 📚Modelado y arquitectura de software].
[Modelado y arquitectura de software](https://docs.google.com/document/d/1Q19IGdFJU689Z_5yKYx8v1cTtSAk5nnZ/edit?usp=sharing&ouid=106193012272859265074&rtpof=true&sd=true)

***
