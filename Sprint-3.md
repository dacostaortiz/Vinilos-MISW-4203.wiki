#  Accesibilidad y Usabilidad

# Diagramas de Arquitectura

Nota: Hay elementos como el detalle de los albums y Coleccionista que no están implementados por el alcance de esta entrega pero se contemplaron parte del proyecto cuando se hizo una planeación con más desarrolladores.

| Componentes | Contexto  | Paquetes | Dominio |
|----------|---------|----------|---------
![Modelo_Componentes_Vinilos drawio](https://github.com/user-attachments/assets/4aa36a4e-3633-402f-8682-0756881d4939)| ![Modelo_Contexto_Vinilos drawio](https://github.com/user-attachments/assets/2d32ac33-cf54-4d20-bfc6-aed7586fa71c)|  ![Modelo_Paquetes_Vinilos drawio](https://github.com/user-attachments/assets/7cb12831-c59f-4504-a3f8-96da0aed2200)| ![Modelo_Clases_Vinilos drawio](https://github.com/user-attachments/assets/73c23c0b-2693-4dc4-9f71-c913a10ac104)| 

# Estrategia de Pruebas

[PruebasVinilos.app-Sprint3-Final.pdf](https://github.com/user-attachments/files/20428645/PruebasVinilos.app-Sprint3-Final.pdf)

# Accesibilidad e Internacionalización

## Accesibilidad

Para este Sprint se plantearon los siguientes objetivos:

**Validar accesibilidad:** Usar Accessibility Scanner en pantallas clave para detectar violaciones WCAG (contraste, etiquetas, foco).  
**Verificar internacionalización:** Cambiar locale en emulador/dispositivo y comprobar que todas las cadenas, formatos de fecha/moneda y layouts se adaptan correctamente.

## Accesibility Scanner

Se usó la aplicación de accesibility en un dispositivo físico donde se hizo la inspección de los componentes visuales y se detectaron los siguientes aspectos en los layouts: 

| Home page | 
|----------|
|![Homepage](https://github.com/user-attachments/assets/24bcab04-9e01-46ad-9f7e-764184f9e66f) |

#### Album Page

| Elemento | Componente                             | Issue detectado                                                      | Recomendación                                                            |
|----------|----------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------------------|
| 1        | Toolbar (`com.app.vinilos_misw4203:id/my_toolbar`) | Altura fija que impide escalado de texto (“Text Scaling”).             | Ajustar `layout_height` a `wrap_content` o permitir `minHeight` dinámico para que el texto escale. |
| 2        | Títulos “Álbums”                       | Múltiples vistas con la misma descripción “Álbums” — duplicación de Item descriptions. | Eliminar duplicados o usar `android:importantForAccessibility="no"` en elementos puramente decorativos, dejando sólo uno con descripción. |
| 3        | RecyclerView (`com.app.vinilos_misw4203:id/albumsRv`) | No tiene `contentDescription` — el scanner indica “Item label” faltante. | Añadir `android:contentDescription="Lista de álbumes"` al RecyclerView.   |

| albumns-elemento1                                                   | albums-elemento2                                                    | albums-elemento3                                                    |
|---------------------------------------------------------------------|---------------------------------------------------------------------|---------------------------------------------------------------------|
| ![albumns-elemento1](https://github.com/user-attachments/assets/b2276559-78e1-4f6d-9373-5d67cc2c15ee) | ![albums-elemento2](https://github.com/user-attachments/assets/d0e50e46-8e50-4b25-9dd3-5a7e23283a97) | ![albums-elemento3](https://github.com/user-attachments/assets/1758f47c-6648-42fe-a8f2-d01b26338e10) |

#### Performer Page

| Elemento | Componente                                | Issue detectado                                                       | Recomendación                                                              |
|----------|-------------------------------------------|-----------------------------------------------------------------------|-----------------------------------------------------------------------------|
| 1        | Toolbar (`com.app.vinilos_misw4203:id/my_toolbar`)  | Altura fija que impide escalado de texto (“Text Scaling”).             | Ajustar `layout_height` a `wrap_content` o permitir `minHeight` dinámico para que el texto escale. |
| 2        | Títulos “Artistas”                        | Múltiples vistas con la misma descripción “Artistas” — duplicación de Item descriptions. | Eliminar duplicados o usar `android:importantForAccessibility="no"` en elementos puramente decorativos, dejando sólo uno con descripción. |
| 3        | RecyclerView (`com.app.vinilos_misw4203:id/performers_rv`) | No tiene `contentDescription` — el scanner indica “Item label” faltante. | Añadir `android:contentDescription="Lista de artistas"` al RecyclerView.     |

| artista-elemento1                                                 | artista-elemento2                                                 | artista-elemento3                                                 |
|------------------------------------------------------------------|-------------------------------------------------------------------|-------------------------------------------------------------------|
| ![artista-elemento1](https://github.com/user-attachments/assets/c5f8e6fa-7491-456f-ba5c-df0752ab5ea3) | ![artista-elemento2](https://github.com/user-attachments/assets/ab67040c-f436-4fbc-ac48-887f0285838f) | ![artista-elemento3](https://github.com/user-attachments/assets/f136437f-238f-40c4-a5b0-0dc497681a7a) |

Después de completar las correcciones, se evidencia que no existen nuevas sugerencias de accesibilidad.

![noSuggestions](https://github.com/user-attachments/assets/a633404d-39b8-48cf-ac1f-245d5afa7674)
![pruebaAccesibilidad](https://github.com/user-attachments/assets/45ceaf56-3c94-4557-ba6d-6c4a12b39b36)


## Internacionalización

Durante el Sprint 3 se habilitó **internacionalización (i18n)** para la aplicación Vinyls, incorporando soporte completo para **español (`values-es/`) e inglés (`values-en/`)** y asegurando que cada texto visible o leído por tecnologías de asistencia provenga de recursos localizables.

---

### Idiomas soportados
| Código | Región |
|--------|--------|
| `es`   | Español (Latam) |
| `en`   | Inglés (US)     | 


Ambos ficheros contienen 27 cadenas equivalentes que cubren **nombres de vistas, textos descriptivos, mensajes de progreso y descripciones de accesibilidad**.

*Todas* las literales que aparecían en layouts se trasladaron a `@string/*`.  
Se eliminaron los textos hard-coded y se añadieron descripciones de contenido para íconos (`album_cover_icon`, `performer_icon`, etc.).

### Ajustes en layouts y componentes

* **Toolbar y títulos** → ahora obtienen el texto mediante `@string/app_name`, `@string/albums`, `@string/title_performers`, etc.  
* **Slogans y subtítulos** → referenciados con `@string/album_slogan`, `@string/performer_slogan`, `@string/home_subtitle`.  
* **Content Description** → cada `ImageView` y tarjeta (`MaterialCardView`) incluye descripciones dinámicas (`@{``Álbum `` + album.name}`, `@string/performer_image`).  
* **Etiquetas de accesibilidad** → uso de `android:accessibilityHeading="true"` para encabezados y `android:importantForAccessibility="no"` cuando procede.  
* **Progreso y estados** → mensajes legibles (`@string/progressBar_desc`, `@string/loading_albums`) añadidos a los `ProgressBar` con `accessibilityLiveRegion="polite"`.

### Buenas prácticas aplicadas

1. **Separación de recursos**: ninguna cadena de texto permanece embebida en código Java/Kotlin ni en XML.  
2. **Formatos neutros**: fechas y números se formatean con `Locale.getDefault()`.  
3. **WCAG 2.1 AA**: contraste de color revisado tras el cambio de idioma.  


Ejemplo de layouts:

|Home (Inglés)|Home (Español)|
|----------|---------
|![homeES](https://github.com/user-attachments/assets/86589e7b-85d0-4c8f-a5b7-643ea88cd55c)|![homeEN](https://github.com/user-attachments/assets/3fb02a39-f9c1-40dc-b827-ef9c14c1e917)|


# Resultados de Pruebas E2E Espresso

Para este Sprint se planteó agregar las historias HU003 y HU004:

![performerFragmentTest](https://github.com/user-attachments/assets/ade4581a-6c0a-46f9-aebc-ce0a1f339ab9)

![performerDetailFragmentTest](https://github.com/user-attachments/assets/a9a3a940-7475-47b3-9c43-2695a04f120a)

## Pruebas de reconocimiento
Se hicieron pruebas de reconocimiento con la herramienta TestLab en Firebase de Google

![reconocimiento](https://github.com/user-attachments/assets/0b9db4ae-58d3-4036-acb1-9db8bfa198e6)

Debido a que el backend dispuesto para el desarrollo de la asignatura se ha encontrado fuera de línea, no se carga el contenido del layout de álbums ni de artistas y por tanto no se puede acceder al detalle de los artistas porque ninguno fue cargado.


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

## Post tercer sprint

![micropost](https://github.com/user-attachments/assets/b2f8ef9b-65d5-47b9-b1d7-653d9f237216)



# Profiler
 
Profiling antes de las micro-optimizaciones
![preMicroOp](https://github.com/user-attachments/assets/750499ae-f7bd-4561-a404-d3f32ba043c9)

Post micro-optimizaciones
![postMicroOp](https://github.com/user-attachments/assets/576bd71f-34b8-44d6-84a2-91f0a368be04)



# Bitácora Semana 7

Durante la semana 7 se avanzó en la implementación de las dos historias de usuario HU003 y HU004, se hicieron sus respectivas pruebas unitarias, se avanzó en las micro-optimizaciones y se compensó el trabajo retrasado para lograr hacer release del segundo sprint, en pro de alcanzar la meta de entregar el tercer sprint en la fecha límite inicialmente pactada que es al cierre de la Semana 8.

# Bitácora Semana 8

Durante la semana 8 se continuó el avance del tercer sprint, se definió el alcance de la accesibilidad y la internacionalización. Se procedió a hacer las pruebas sobre las interfaces y a hacer ajustes menores al código en base a las sugerencias de la herramienta. Se procedió a agregar las etiquetas de descripciones mejorando así la aplicación.
Se ajustaron los archivos de recursos strings.xml para español (carpeta values) e inglés (carpeta values-en) y eliminamos todas las literales incrustadas en layouts y código, de modo que las veintisiete cadenas necesarias quedaran completamente traducidas.
Una vez preparados los recursos, refactorizamos doce pantallas para que consumieran esas cadenas y añadimos descripciones de contenido, encabezados de accesibilidad y propiedades.
Concluido el ajuste visual, se actualizó la Estrategia de Pruebas, se incorporaron objetivos, técnicas y actividades específicas para i18n y accesibilidad.
Luego se incluyó en la wiki los avances y se preparó el APK para el tercer release, logrando alcanzar el objetivo trazado.

