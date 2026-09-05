
**Autores:** Rodrigo Cáceres, Jaime Donoso, Dan González, Sergio Rojas, José Andrés Yañez  
**Fecha / Semestre:** 2025-2
#### Documentación realizada por Jaime Donoso.
---

## 1. Encontrando un Cliente

El proyecto comienza con la problemática de ayudar a alguna comunidad de diabetes. Nuestro plan original era desarrollar una aplicación enfocada en determinar qué alimentos podían consumir las personas con Diabetes, pero primero debíamos conseguir a un cliente con quién realizar el proyecto.

Para ello, contactamos a tres comunidades y/o fundaciones enfocadas en el tema de la Diabetes, de las cuales dos nos respondieron, pero solo una nos ofreció una reunión en una fecha pertinente para los plazos del proyecto, la cual fue la Fundación de Diabetes Juvenil o FDJ.

---

## 2. Conociéndonos y Formando Alianzas

A partir de la primera reunión, nos preparamos como grupo para llegar a un acuerdo. Conocimos a Javiera Sánchez, quien es una enfermera educadora de la Fundación de Diabetes Juvenil, y en la misma reunión nos presentó también a Sebastián Valdés, quien trabaja en la parte informática de la Fundación.

Tras una conversación en la cual nosotros nos presentamos como estudiantes de la asignatura de Ingeniería Informática y Sociedad de la UTFSM, logramos establecer una alianza, logrando mantener una comunicación constante con ellos a lo largo del semestre.

---

## 3. Problemáticas

Después de la exitosa primera reunión, programamos la segunda reunión donde analizamos, junto a los clientes, los problemas que podía presentar la fundación y ver donde nosotros podríamos ayudar desde el apartado informático y aplicar la metodología del Aprendizaje y servicio.

En ese momento se nos presentaron dos lados, tanto Javiera quien nos podía dar unos problemas más humanitarios, que tienen que ver con lo que ella se desempeña en FDJ, mientras que Sebastián nos presentó problemáticas más relacionadas a la informática, generando dudas en si estábamos en la dirección correcta del trabajo. En consecuencia, nosotros lo conversamos tanto con el profesor como con ambos clientes, donde al final se nos presentó una tercera opción, la cual es modificar aspectos de la página para combatir la poca atención y retención de información que tienen los jóvenes/niños que visitan la página.

Finalmente nosotros decidimos como grupo tomar ese trabajo y avanzamos al siguiente paso. Definimos el problema principal: tiempos de carga muy largos e información muy poco llamativa, generando desinterés y poca retención, tomando como referencia lo conversado en esta reunión; *"los niños llegan, descargan lo que quieren y se van, o si lo descargan, lo miran por pocos segundos y se van"*. El enfoque va principalmente a como se muestra la información a los niños, en el apartado visual.

---

## 4. Planificación / Estrategia

En esta etapa nos concentramos en planificar las reuniones posteriores, buscando cumplir con los tiempos de la planificación, logrando establecer varias reuniones y acomodarlas al tiempo de desarrollo.

Para poder acomodarnos al trabajo que había que hacer el grupo se dividió en dos partes:

* **Grupo Back-end:** Rodrigo Cáceres, Sergio Rojas y José Andrés Yañez.
* **Grupo Front-end:** Jaime Donoso y Dan González.

Por último decidimos dar roles de Relaciones Públicas a Jaime Donoso y a Sergio Rojas. Tanto Jaime como Sergio se encargarían de preparar y presentar los avances a los clientes. Además, el representante del grupo fue Jaime.

---

## 5. Front-end

* **Integrantes:** Jaime Donoso y Dan González.

### Inicio
El problema a arreglar y desarrollar: tanto Jaime como Dan tenían que lograr la forma de llamar la atención de los jóvenes modificando el material educativo. Tras investigar en distintas páginas sobre diabetes y consultar con una profesora de Diseño de interfaces Usuarias, se logró crear un prototipo en Lovable, el cual fue aceptado por ambos clientes.

![Lovable/ Tarjetas-Material Educativo](https://github.com/Koffy04/Portafolio/blob/main/FDJ/Lovable1.png)

Con esto, avanzamos al siguiente paso, el cual fue aplicar el prototipo.

### Problemas en desarrollo
Para avanzar con la aplicación del prototipo necesitamos del entorno de producción, el cual fue en WordPress, y para poder editar los cambios en el código fue en CPanel.
Tuvimos muchos problemas con WordPress, los cuales fueron comunicados, de los cuales el principal fue que el entorno se caía constantemente, generando nulo avance, al menos en la aplicación del prototipo durante 2 semanas de desarrollo. Además sufría problemas de DNS para acceder al entorno.

![WordPress](https://github.com/Koffy04/Portafolio/blob/main/FDJ/Wordpress.png)

![CPanel](https://github.com/Koffy04/Portafolio/blob/main/FDJ/Cpanel.png)

Finalmente, cuando logramos solucionar los problemas y dar un avance significativo, ya se habían cumplido las semanas acordes a la planificación, siendo esto otro problema.

Primeramente notificamos tanto al cliente como al profesor el avance que no pudimos tener debido a las caídas constantes y solicitamos un plazo de 1 semana más. Para nuestra fortuna, tanto el cliente como el profesor accedieron, dándonos el apoyo.

El otro problema que encontramos al lograr este avance fue que el plugin necesario para la edición de la página no estaba implementado. Teníamos una extensión, pero no el plugin original, además que el plugin original necesitaba comprarse (US $69) lo que generó un conflicto de ideas entre editar a la fuerza el código internamente con CPanel o notificar que no podíamos seguir trabajando. Tomamos la decisión de notificar esto, por lo cual nos dieron un plugin distinto. En este caso, el nuevo plugin fue Elementor Pro, el cual sí nos permitió trabajar apropiadamente con el Front-End.

Adicionalmente, la situación de que se cayera el entorno de producción fue porque no se nos habían asignado los recursos suficientes.

Para solucionar esto solicitamos mayor cantidad de recursos asignados a nuestro entorno de desarrollo y tuvimos que apuntar localmente la dirección IP y el dominio del entorno para evitar que se nos cayera la página y que tuviera problemas de DNS, respectivamente.

![Elementor, Editor Visual](https://github.com/Koffy04/Portafolio/blob/main/FDJ/Elementor.png)

### Desarrollo Final
Una vez resueltos la mayoría de los problemas iniciales, nos encontramos en la fase de aplicar las ideas de los prototipos con las herramientas que teníamos. Particularmente fue Elementor Pro, un editor visual, por lo que no fue mayor problema en aplicar los detalles.

La siguiente imagen es el prototipo o la idea de tarjetas en la copia de producción:

![Entorno de Desarrollo/Material Educativo](https://github.com/Koffy04/Portafolio/blob/main/FDJ/FDJ.png)

Otra propuesta que dimos fue mostrar los libros de otras formas:

![Lovable/Libros](https://github.com/Koffy04/Portafolio/blob/main/FDJ/Libros.png)

Terminando así su aplicación final:

![Entorno de Desarrollo/Libros](https://github.com/Koffy04/Portafolio/blob/main/FDJ/LibrosFDJ.png)

Otras cosas que nosotros desarrollamos e implementamos con las herramientas entregadas fue rehacer el Header o cabecera de la página, ya que tenía problemas de un salto en la página molesto que puede afectar la experiencia del usuario. Todos estos cambios fueron aplicados exitosamente, tanto para material audiovisual, como para material en inglés y material educativo.


### Entorno y sus problemas
Encontramos que la versión de la copia de producción que nos entregaron posee malas gestiones y otros problemas, como el renombramiento de secciones que ya tienen un estándar por sí mismas, dificultando mucho más el proceso de búsqueda y encuentro de secciones.

Nos encontramos con varias páginas clonadas que cumplen exactamente la misma función, consumiendo recursos adicionales en general.

Todo esto fue notificado a los clientes para que sean conscientes en los casos que estos errores estén en el producto final.

---

## 6. Back-end

* **Integrantes:** Rodrigo Cáceres, Sergio Rojas y José Andrés Yañez.

El equipo de Back-End se enfocó en minimizar el problema de los tiempos de carga prolongados y, en pos de ese objetivo, se escogieron distintos problemas, que tenían solución en el plazo que poseíamos, que afectaban al rendimiento del sitio, los elegidos fueron:

1. Problemas de caché
2. Problema de poca optimización de documentos

### Problemas del caché
Uno de los primeros problemas que notamos en la página fue el mal uso de la caché. La sobrecarga de caché puede hacer que la página no cargue correctamente. Además, una sobrecarga de memoria disminuye el rendimiento general del dispositivo, lo que genera tiempos de carga aún más prolongados.

Para solucionar esto, se instaló un plugin llamado *WP Fastest Cache*, el cual crea y almacena copias estáticas de las páginas para reducir el tiempo de carga. Esto se puede evidenciar en la disminución de consultas a la base de datos. Esto redujo el tiempo de respuesta del servidor de **1900 ms** a **67 ms**.

### Poca optimización de documentos
El otro problema que encontramos que podríamos solucionar en el tiempo disponible fue la poca optimización de los documentos de la página, siendo específicos, el del material educativo. La solución que implementamos consta de comprimir las imágenes y, sobre todo, los archivos PDF adjuntos, esto para que pudieran cargar más rápido.

Durante este proceso de compresión, los archivos PDF lograron disminuir su tamaño en un **15,6%** en promedio, un número que puede parecer pequeño, pero que resultó en una mejora considerable en la carga de archivos.

Además, se decidió cambiar el plugin que utiliza la página para mostrar los archivos PDF por uno que tiene un tiempo de carga menor, aunque esto requirió un sacrificio menor en el apartado estético.

---

## 7. Aprendizaje y servicio

Finalmente ya con todo aplicado y los problemas y soluciones comentadas logramos realizar el trabajo de aplicar el diseño y las implementaciones de Back-End y Front-End en la copia de producción de forma exitosa.

### ¿Qué fue lo que aprendimos?

No tan solo aprendimos y utilizamos herramientas profesionales del día a día de un informático, que también son muy importantes para nosotros, sino que también logramos comprender y empatizar con la diabetes juvenil o tipo 1. Mientras investigábamos cómo funcionan las cosas, nos daba curiosidad a cada uno leer alguno de los libros propuestos o leer los consejos que se comentaban en alguno de ellos.

Las recetas e historias que hay en cada uno de ellos definitivamente aportan información útil y de manera entretenida tanto para los niños como para los adultos.

La Fundación de Diabetes Juvenil cumple muy bien la función de informar respecto a la diabetes a los niños. Fue un agrado trabajar en este proyecto junto a Javiera Sánchez y Sebastián Valdés, quienes nos apoyaron en todo momento.

Con esto concluye nuestro proyecto, muchas gracias.