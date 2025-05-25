#  Accesibilidad y Usabilidad

# Diagramas de Arquitectura

Nota: Hay elementos como el detalle de los albums y Coleccionista que no están implementados por el alcance de esta entrega pero se contemplaron parte del proyecto cuando se hizo una planeación con más desarrolladores.

| Componentes | Contexto  | Paquetes | Dominio |
|----------|---------|----------|---------
![Modelo_Componentes_Vinilos drawio](https://github.com/user-attachments/assets/4aa36a4e-3633-402f-8682-0756881d4939)| ![Modelo_Contexto_Vinilos drawio](https://github.com/user-attachments/assets/2d32ac33-cf54-4d20-bfc6-aed7586fa71c)|  ![Modelo_Paquetes_Vinilos drawio](https://github.com/user-attachments/assets/7cb12831-c59f-4504-a3f8-96da0aed2200)| ![Modelo_Clases_Vinilos drawio](https://github.com/user-attachments/assets/73c23c0b-2693-4dc4-9f71-c913a10ac104)| 

# Estrategia de Pruebas

[PruebasVinilos.app-Sprint3-Final.pdf](https://github.com/user-attachments/files/20428645/PruebasVinilos.app-Sprint3-Final.pdf)

# Accesibilidad e Internacionalización

Para este Sprint se plantearon los siguientes objetivos:

**Validar accesibilidad:** Usar Accessibility Scanner en pantallas clave para detectar violaciones WCAG (contraste, etiquetas, foco).  
**Verificar internacionalización:** Cambiar locale en emulador/dispositivo y comprobar que todas las cadenas, formatos de fecha/moneda y layouts se adaptan correctamente.

## Accesibility Scanner

Se usó la aplicación de accesibility en un dispositivo físico donde se hizo la inspección de los componentes visuales y se detectaron los siguientes aspectos en los layouts: 

| Home page | 
|----------|
|![Homepage](https://github.com/user-attachments/assets/24bcab04-9e01-46ad-9f7e-764184f9e66f) |

#### Album Page

| Elemento | Componente                             | Issue detectado                                                      | Recomendación                                                            | Imagen |
|----------|----------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------------------|--------|
| 1        | Toolbar (`com.app.vinilos_misw4203:id/my_toolbar`) | Altura fija que impide escalado de texto (“Text Scaling”).             | Ajustar `layout_height` a `wrap_content` o permitir `minHeight` dinámico para que el texto escale. |    
![albumns-elemento1](https://github.com/user-attachments/assets/92d073e1-210f-4936-bcef-6ddf10a7abd2)
    |
| 2        | Títulos “Álbums”                       | Múltiples vistas con la misma descripción “Álbums” — duplicación de Item descriptions. | Eliminar duplicados o usar `android:importantForAccessibility="no"` en elementos puramente decorativos, dejando sólo uno con descripción. |    
![albums-elemento2](https://github.com/user-attachments/assets/840e9523-6ead-45fc-8757-1c5710f8d1e1)
    |
| 3        | RecyclerView (`com.app.vinilos_misw4203:id/albumsRv`) | No tiene `contentDescription` — el scanner indica “Item label” faltante. | Añadir `android:contentDescription="Lista de álbumes"` al RecyclerView.   |    
![albums-elemento3](https://github.com/user-attachments/assets/81ed78bf-76a7-4878-9cfd-88f41fd5f47c)
    |

#### Artist Page

| Elemento | Componente                                | Issue detectado                                                       | Recomendación                                                              | Imagen |
|----------|-------------------------------------------|-----------------------------------------------------------------------|-----------------------------------------------------------------------------|--------|
| 1        | Toolbar (`com.app.vinilos_misw4203:id/my_toolbar`)  | Altura fija que impide escalado de texto (“Text Scaling”).             | Ajustar `layout_height` a `wrap_content` o permitir `minHeight` dinámico para que el texto escale. |    
![artista-elemento1](https://github.com/user-attachments/assets/c5f8e6fa-7491-456f-ba5c-df0752ab5ea3)
    |
| 2        | Títulos “Artistas”                        | Múltiples vistas con la misma descripción “Artistas” — duplicación de Item descriptions. | Eliminar duplicados o usar `android:importantForAccessibility="no"` en elementos puramente decorativos, dejando sólo uno con descripción. |    
![artista-elemento2](https://github.com/user-attachments/assets/ab67040c-f436-4fbc-ac48-887f0285838f)
    |
| 3        | RecyclerView (`com.app.vinilos_misw4203:id/performers_rv`) | No tiene `contentDescription` — el scanner indica “Item label” faltante. | Añadir `android:contentDescription="Lista de artistas"` al RecyclerView.     |    
![artista-elemento3](https://github.com/user-attachments/assets/f136437f-238f-40c4-a5b0-0dc497681a7a)
    |



