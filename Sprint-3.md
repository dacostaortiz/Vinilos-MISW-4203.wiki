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

<table>
  <colgroup>
    <col style="width:16.6%">
    <col style="width:16.6%">
    <col style="width:16.6%">
    <col style="width:50%">
  </colgroup>
  <thead>
    <tr>
      <th>Elemento</th>
      <th>Componente</th>
      <th>Issue detectado</th>
      <th>Recomendación</th>
      <th>Imagen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Toolbar (<code>com.app.vinilos_misw4203:id/my_toolbar</code>)</td>
      <td>Altura fija que impide escalado de texto (“Text Scaling”).</td>
      <td>Ajustar <code>layout_height</code> a <code>wrap_content</code> o permitir <code>minHeight</code> dinámico para que el texto escale.</td>
      <td><img src="https://github.com/user-attachments/assets/c5f8e6fa-7491-456f-ba5c-df0752ab5ea3" alt="artista-elemento1" style="max-width:100%;"></td>
    </tr>
    <tr>
      <td>2</td>
      <td>Títulos “Artistas”</td>
      <td>Múltiples vistas con la misma descripción “Artistas” — duplicación de Item descriptions.</td>
      <td>Eliminar duplicados o usar <code>android:importantForAccessibility="no"</code> en elementos puramente decorativos.</td>
      <td><img src="https://github.com/user-attachments/assets/ab67040c-f436-4fbc-ac48-887f0285838f" alt="artista-elemento2" style="max-width:100%;"></td>
    </tr>
    <tr>
      <td>3</td>
      <td>RecyclerView (<code>com.app.vinilos_misw4203:id/performers_rv</code>)</td>
      <td>No tiene <code>contentDescription</code> — “Item label” faltante.</td>
      <td>Añadir <code>android:contentDescription="Lista de artistas"</code> al RecyclerView.</td>
      <td><img src="https://github.com/user-attachments/assets/f136437f-238f-40c4-a5b0-0dc497681a7a" alt="artista-elemento3" style="max-width:100%;"></td>
    </tr>
  </tbody>
</table>




