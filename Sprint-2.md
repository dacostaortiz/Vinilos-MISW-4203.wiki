# Diagramas de Arquitectura

Nota: Hay elementos como el detalle de los albums y Coleccionista que no están implementados por el alcance de esta entrega pero se contemplaron parte del proyecto cuando se hizo una planeación con más desarrolladores.

| Componentes | Contexto  | Paquetes | Dominio |
|----------|---------|----------|---------
![Modelo_Componentes_Vinilos drawio](https://github.com/user-attachments/assets/4aa36a4e-3633-402f-8682-0756881d4939)| ![Modelo_Contexto_Vinilos drawio](https://github.com/user-attachments/assets/2d32ac33-cf54-4d20-bfc6-aed7586fa71c)|  ![Modelo_Paquetes_Vinilos drawio](https://github.com/user-attachments/assets/7cb12831-c59f-4504-a3f8-96da0aed2200)| ![Modelo_Clases_Vinilos drawio](https://github.com/user-attachments/assets/73c23c0b-2693-4dc4-9f71-c913a10ac104)| 

# Estrategia de Pruebas

[Pruebas Vinilos app - Sprint2.pdf](https://github.com/user-attachments/files/20379368/Pruebas.Vinilos.app.-.Sprint2.pdf)

# Resultados de Pruebas E2E Espresso

Para este Sprint se planteó agregar las historias HU003 y HU004:

![performerFragmentTest](https://github.com/user-attachments/assets/ade4581a-6c0a-46f9-aebc-ce0a1f339ab9)

![performerDetailFragmentTest](https://github.com/user-attachments/assets/a9a3a940-7475-47b3-9c43-2695a04f120a)


# Code Inspection

Resultados de la inspección del código utilizando lint a través de Android Studio.

![inspeccionLint-Inicial](https://github.com/user-attachments/assets/bde16a5b-6e7f-4192-b219-dc79b3efcad9)


# Micro Optimizaciones 

Se identificaron varios aspectos por mejorar en el apartado de Performance:

- Se removió código inutilizado
![unusedCodeRemoved1](https://github.com/user-attachments/assets/6cb27a32-3be3-49ca-9c85-b30854518caf)
![unusedCodeRemoved2](https://github.com/user-attachments/assets/2ff900b4-ba7f-4777-acb4-f10ae25e02d0)
![unusedCodeRemoved3](https://github.com/user-attachments/assets/51d0e5ab-7b3c-4c4c-8f06-a37119fe8d7c)
![unusedCodeRemoved4](https://github.com/user-attachments/assets/bb5bf064-b5ca-4fee-b113-98c9f8a618af)
![unusedCodeRemoved5](https://github.com/user-attachments/assets/41c18d48-5fae-4549-805d-4c31697249f5)

- Se actualizaron versiones de dependencias y librerías, además se eliminaron redundancias en el gradle: 

![dependencias](https://github.com/user-attachments/assets/e452bab5-d411-4ea0-9b70-c58690c40b60)

- Se eliminó el overdraw que existía en el layout principal que dibujaba un fondo blanco innecesario. 

![overdraw](https://github.com/user-attachments/assets/a912e3f0-cc5c-4823-b6f3-3f4580482934)

- Se implementó el uso de caché a través de la creación de una base de datos local aprovechando Room y se crearon las respectivas entidades y los DAOs para su uso.
![cache](https://github.com/user-attachments/assets/196db0de-aaed-475d-b94a-3fef103b4a82)

- Se mejoró el aspecto visual a través de la visualización de las imágenes de álbums y artistas y se aprovechó el caché para reducir el tráfico de la red cada vez que se recargaba la vista.
![glide](https://github.com/user-attachments/assets/86cc31fa-2554-407f-8d87-a442cae11cd9)
![imagenes](https://github.com/user-attachments/assets/09e84793-62bb-4e84-a4b0-489f61d3e047)

# Prácticas para AnRs 

- Se implementaron corrutinas.
![corrutinas-cache](https://github.com/user-attachments/assets/f6ecf3bc-e9fe-4739-a433-75d7701521dc)

- Se optimizó el RecyclerView con DiffUtil, de manera que ya no se utiliza la función notifyDataSetChanged()
![diff](https://github.com/user-attachments/assets/dbdee583-b3cb-4b92-a21c-af94a6ec6107)

## Después de Micro-optimizaciones

![inspeccionLint-Post](https://github.com/user-attachments/assets/b0919bb8-e9e0-410b-980d-6f64f30d1fcf)


# Profiler
 



# Bitácora Semana 5

Se hicieron cambios en el equipo de manera que Diego continuó trabajando en los desarrollos planeados para la aplicación de manera desarticulada.
En este proceso, se hizo un fork del repositorio original después del primer release, de igual manera, sobre este fork se continuó con la wiki y se vinculó un nuevo tablero de github project.  
Se llevó a cabo la retrospectiva y se identificaron falencias en conocimientos base ya que Diego tenía nula experiencia con el lenguaje de programación Kotlin y no tenía mucha familiaridad con el patrón de arquitectura MVVM, así que fue necesario tomarse el tiempo necesario para afianzar los conocimientos a través del estudio del material, la elaboración de los codelabs y la revisión de documentación oficial.

# Bitácora Semana 6

Durante esta semana se continuaron enfocando los esfuerzos en el proceso de aprendizaje y nivelación en las competencias necesarias para el desarrollo de las historias de usuario. Se hizo la planeación de la implementación de la HU003 y la HU004. Lamentablemente se materializó el riesgo de que se retrasara el release del segundo sprint, debido a que Diego tardó mucho en recorrer la curva de aprendizaje para posteriormente consolidar las actividades.

# Bitácora Semana 7

Durante la semana 7 se avanzó en la implementación de las dos historias de usuario HU003 y HU004, se hicieron sus respectivas pruebas unitarias, se avanzó en las micro-optimizaciones y se compensó el trabajo retrasado para lograr hacer release del segundo sprint, en pro de alcanzar la meta de entregar el tercer sprint en la fecha límite inicialmente pactada que es al cierre de la Semana 8.