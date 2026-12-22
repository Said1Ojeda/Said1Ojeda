<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0078D4&height=180&section=header&text=Said%20Ojeda%20Fabian&fontSize=60&animation=fadeIn&fontAlignY=38" alt="Said Ojeda Fabian" />
</div>

## Hola, soy Said

Estudio **Ingeniería en Sistemas** (voy en 7mo semestre) y al mismo tiempo trabajo como desarrollador. De día hago sistemas para que una institución funcione mejor, y de noche saco tareas, proyectos y cualquier idea que se me meta en la cabeza.

Lo que más me gusta es agarrar un proceso que la gente hace a mano, en Excel o en papel, y convertirlo en algo que se haga solo.

---

### En el trabajo

Casi todo lo del trabajo es privado, así que aquí cuento qué hace cada cosa y qué fue lo difícil.

**Reportes PDF en un ColdFusion de 2008**
En producción corre ColdFusion 8 con Java 1.6 y no tenemos acceso al Administrator. El `cfdocument` de esa versión ignora el texto justificado, y los informes oficiales tienen que salir justificados sí o sí. Así que terminé armando los PDF directo con Java desde ColdFusion.
- Los textos largos llegaban vacíos por el DSN, entonces los pido en pedazos de 4000 y los vuelvo a unir.
- Esos textos traen HTML con negritas y viñetas, y los convierto en párrafos justificados que se ven igual que en pantalla.
- Ahora estoy armando una librería común para que mis compañeros saquen un reporte con pocas líneas, idéntico a los que antes se hacían en PHP.

**Resumen de convocatorias y plazas**
Era un Excel que la jefa armaba a mano cada vez, con sus tablas dinámicas y gráficas. Ahora hay una pantalla donde lo genera con un clic y ya sale con todo armado.
- Las convocatorias y plazas nuevas aparecen solas, sin tocar código.
- Se filtra por grupo de prioridad y trae gráficas de participantes, estado de cada convocatoria y avance por grupo.
- Lo siguiente es un tablero para medir cuánto tarda cada convocatoria.

**Cierre anual del bono escolar y el bono guardería**
Cada año alguien tenía que mover a mano la data al histórico y renombrar las carpetas de los certificados que suben los colaboradores. Como hay dinero de por medio, eso no se puede hacer a la ligera.
- Ahora es un botón que solo aparece cuando el módulo está bloqueado, y todo va dentro de una transacción.
- Mueve los registros, renombra la carpeta con el año y crea la nueva vacía.
- Cada movimiento queda en la bitácora, y si se corre dos veces el mismo año avisa antes.

**Sistema de correspondencia**
Controla los documentos que entran al departamento, los asigna a una persona o a todo el equipo, avisa por correo con Power Automate y lleva los correlativos de oficios y memos. Tiene un dashboard que mide la carga real de cada quien según la fase y los atrasos, no solo cuántas filas tiene. Después lo pasé completo a una versión en Excel con macros.

**Power Apps para toda la institución**
- **Quinielas**: para que todos participaran sin hojas de Excel dando vueltas por correo.
- **Códigos QR**: una app que los genera y otra que los escanea para registrar y validar al instante. Se usa de forma masiva en los eventos.

---

### Proyectos que puedes abrir

**Para aprender**

- **[SQL a la Bala](https://said1ojeda.github.io/SQL-a-la-Bala/)**. Aprendes SQL Server a puro reto, como en las apps de idiomas, con los datos de la tienda de don Chepe. Tiene 18 lecciones y 111 ejercicios. Lo chido es que te dibuja el JOIN con líneas entre las filas, corre tu consulta en el orden real en que la ejecuta SQL Server y, si mandas un `DELETE` sin `WHERE`, te avisa cuántas filas vas a borrar antes de hacerlo.
- **[arbol](https://said1ojeda.github.io/arbol/)**. Árboles binarios y AVL que se arman frente a ti. Insertas un número y lo ves bajar comparando nodo por nodo, y las rotaciones se ven como movimiento, no como un brinco. Trae retos con vidas y racha, y a la quinta seguida hay confeti.
- **[Allez!](https://said1ojeda.github.io/Aprender-Frances/)**. Francés desde el español con lecciones de cinco minutos, sin cuenta y sin anuncios. Usa el micrófono para practicar la pronunciación, tiene repaso espaciado como Anki y funciona sin internet. También te avisa que *embarrassée* no es embarazada.
- **[Métodos Numéricos](https://said1ojeda.github.io/MetodosNumericosPremiumApp/)**. Newton-Raphson multivariable contra Gauss-Jordan y LU, con gráficas animadas. Empezó como app de MATLAB para el curso y la pasé a web para que cualquiera la use sin instalar nada.
- **[Química Orgánica](https://said1ojeda.github.io/QuimicaOrganicaPractica/)**. Once temas, de alcanos a ácidos carboxílicos, con ejercicios explicados, flashcards y un simulacro de examen con cronómetro. Las moléculas se dibujan solas.

**Sistemas**

- **[ConvertDocs](https://said1ojeda.github.io/ConvertDocs/)**. Une, comprime, edita y pasa PDFs a Word, incluidos los escaneados. Lo hice porque en la oficina siempre había que subir documentos a páginas de internet, y no todos deberían salir de la compu. Todo corre en el navegador, OCR incluido, y lo usa la gerencia donde trabajo.
- **[Restaurante Delicias](https://github.com/Said1Ojeda/RestauranteDelicias)**. Sistema completo de restaurante en C# con SQL Server. Tiene mesas que cambian de color según su estado, una pantalla oscura para cocina que se pone en rojo si un pedido pasa de 15 minutos, login con PIN, cobro dividido y corte de caja. Varias cajas y meseros trabajan al mismo tiempo.
- **[Red Vial Guatemala](https://github.com/Said1Ojeda/SistemaRedVialGuatemala)**. Distancias entre los 22 departamentos y los 340 municipios, rutas directas entre cabeceras y los recorridos del árbol para buscar un departamento. Hecho para Bases de Datos.
- **[TelcoIngeUmg](https://github.com/Said1Ojeda/TelcoIngeUmg)**. Sistema en C# con arquitectura por capas: datos, lógica, presentación y seguridad.

**Por gusto**

- **[JuGeometry](https://said1ojeda.github.io/JuGeometry/)**. Juego de ritmo y salto con cinco modos que cambian con portales: cubo, nave, bola, onda y OVNI. Un error y empiezas de nuevo.
- **[Culebrita](https://said1ojeda.github.io/Juego.Culebrita/)**. La de toda la vida, pero con neón, turbo, reloj para ir más lento y piedras en modo picante. Todo en un solo archivo.
- **[coldfusion-recetas](https://github.com/Said1Ojeda/coldfusion8-recetas)**. Las soluciones que fui juntando para ColdFusion 8, por si a alguien más le toca el motor viejo.
- Y páginas para negocios de gente cercana.

---

### Con qué trabajo

En el día a día: ColdFusion, SQL Server y JavaScript. Lo demás lo uso según el proyecto.

<p>
  <img src="https://img.shields.io/badge/ColdFusion-0B5394?style=flat-square&logo=adobe&logoColor=white" alt="ColdFusion" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/HTML%2FCSS-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML y CSS" />
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=dotnet&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Power_Apps-742774?style=flat-square&logo=powerapps&logoColor=white" alt="Power Apps" />
  <img src="https://img.shields.io/badge/Power_Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white" alt="Power Automate" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</p>

---

### Ahora mismo

- Sacando adelante el 7mo semestre.
- Armando la librería de reportes PDF para el equipo.
- Metiéndole más retos a SQL a la Bala y puliendo Restaurante Delicias por fases.

---

### Actividad

<div align="center">
  <img width="70%" src="https://streak-stats.demolab.com/?user=Said1Ojeda&theme=tokyonight&hide_border=true&locale=es" alt="Racha de contribuciones" />
</div>

---

### Hablemos

<a href="https://www.linkedin.com/in/said-ojeda-fabian"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://said1ojeda.github.io/POrtafolioDigiSaid/"><img src="https://img.shields.io/badge/Portafolio-0d2847?style=flat-square&logo=githubpages&logoColor=white" alt="Portafolio" /></a>

Si también te tocó pelear con código viejo o automatizar algo que nadie quería tocar, escríbeme. Seguro tenemos historias.
