# GIFStudio 🎬✨
**Suite Profesional de Animación por Fotogramas y Editor de GIF en el Navegador**

![GIFStudio Preview](https://img.shields.io/badge/Versión-1.0%20PRO-blue.svg?style=for-the-badge) ![Licencia](https://img.shields.io/badge/Licencia-Libre%20%2F%20No%20Comercial-2ea44f.svg?style=for-the-badge) ![Tecnología](https://img.shields.io/badge/Tecnología-HTML5%20%2F%20Vanilla%20JS%20%2F%20Canvas-f39f37.svg?style=for-the-badge)

---

## 🌟 ¿Qué es GIFStudio?

**GIFStudio** es un potente editor y codificador de archivos GIF animados que funciona completamente de manera local en tu navegador web. Diseñado desde cero para combinar el rendimiento y la precisión de herramientas profesionales de escritorio con la accesibilidad de una aplicación web, **GIFStudio** permite crear, ordenar, transformar y exportar animaciones de alta calidad sin necesidad de instalar programas adicionales ni subir tus archivos personales a servidores externos.

---

## 🚀 Características Principales

### 🎞️ 1. Línea de Tiempo (Timeline) Avanzada e Interactiva
* **Drag & Drop Intuitivo:** Arrastra imágenes directamente desde tu biblioteca o desde las carpetas de tu ordenador hacia la línea de tiempo para posicionar tus fotogramas al segundo exacto.
* **Reorganización Magnética:** Cambia el orden de los fotogramas arrastrándolos y soltándolos de manera interactiva con indicadores visuales de inserción.
* **Control de Zoom:** Ajusta el nivel de zoom en la cabecera de la línea de tiempo para ver con extrema precisión animaciones largas o hacer ediciones minuciosas fotograma a fotograma.
* **Ajuste Rápido de Duración:** Modifica la duración individual de cada fotograma directamente estirando o encogiendo sus bordes en el *track* de la línea de tiempo.

---

### 🎨 2. Edición Visual y Propiedades por Fotograma
* **Panel de Propiedades en Tiempo Real:** Selecciona uno o varios fotogramas en la línea de tiempo para inspeccionar o modificar sus parámetros:
  * **Nombre y Metadatos:** Renombra fotogramas y revisa su resolución y peso individual.
  * **Duración Específica o Global:** Define milisegundos exactos (`ms`) para fotogramas individuales o aplica una duración uniforme y porcentajes de escalado (`50%`, `200%`, `250%`, `400%`) a toda la animación con un solo clic.
  * **Transformaciones Geométricas:** Modifica la escala (`%`), rotación (grados `°`), opacidad (`%`) y desplazamiento en los ejes (`Offset X / Y`) en tiempo real sobre el lienzo principal.
  * **Acciones Rápidas:** Duplica o elimina fotogramas seleccionados en un instante.

---

### 📁 3. Biblioteca Integrada y Gestión de Archivos
* **Soporte Multiformato:** Importa imágenes en formatos populares (`PNG`, `JPG`, `WEBP`) mediante el selector de archivos o soltándolas en el área de trabajo.
* **Ordenamiento Inteligente:** Filtra y organiza tu biblioteca con botones dedicados según:
  * **Orden de importación** cronológico.
  * **Nombre de archivo** alfabético (A-Z).
  * **Peso / Tamaño** exacto del archivo en *bytes*.
* **Generación de Miniaturas:** Creación instantánea y optimizada de miniaturas (*thumbnails*) para una navegación fluida sin sobrecargar la memoria.

---

### 🖥️ 4. Lienzo de Previsualización en Alta Precisión
* **Controles de Reproducción:** Botones de reproducción continua (`Play / Pause`), salto al inicio/final (`Home / End`), y paso a paso por fotograma (`← Prev / Next →`).
* **Velocidad Variable:** Cambia la velocidad de la previsualización en vivo (`0.25x`, `0.5x`, `1x`, `1.5x`, `2x`) sin alterar los tiempos reales del proyecto.
* **Ajuste de Lienzo:** Modifica el zoom visual del lienzo interactivo entre el tamaño real (`100%`) o ajuste automático (`Ajustar`) al espacio disponible.

---

### 💎 5. Motor de Codificación y Exportación GIF Profesional
El codificador integrado incluye una implementación nativa del algoritmo de cuantificación de color **NeuQuant** y difusión de error, garantizando la máxima fidelidad cromática posible en el formato GIF:
* **Nombre Personalizado:** Asigna directamente cómo se descargará tu archivo `.gif` antes de generar la exportación.
* **Control de Calidad (Muestreo NeuQuant):** Ajusta el factor de calidad de cuantificación desde **1** (precisión matemática perfecta en paletas complejas) hasta **30** (generación ultraveloz para previsualizaciones rápidas).
* **Paleta de Colores Ajustable:** Elige el límite exacto de colores de salida (`2`, `4`, `8`, `16`, `32`, `64`, `128` o `256` colores).
* **Múltiples Algoritmos de Dithering (Difusión de Error):**
  * **Floyd-Steinberg:** Suavizado clásico para degradados suaves.
  * **False Floyd-Steinberg:** Versión optimizada de alta velocidad.
  * **Stucki:** Excelente definición en bordes y texturas orgánicas.
  * **Atkinson:** Algoritmo de estilo retro/Macintosh que ofrece bordes nítidos y limpios.
  * **Ninguno:** Colores puros, sólidos y sin granulado, ideal para diseños de *Pixel Art*, logotipos o gráficos vectoriales.
* **Modos de Escalado:** *Contain* (proporción con bordes), *Cover* (recorte perfecto al lienzo), *Stretch* (estirado) o *Center* (sin reescalar).
* **Calidad de Renderizado (*Resampling*):** Elige entre **Nearest Neighbor** (punto más cercano, fundamental para mantener los píxeles nítidos en *Pixel Art*), **Bilinear** o **Bicubic** para bordes ultra suaves en fotografías o ilustraciones.
* **Soporte de Transparencia y Fondo:** Conserva la transparencia real (*Canal Alfa*) de tus imágenes o elige un color exacto de fondo para rellenar áreas vacías.
* **Bucle Infinito (*Loop*):** Configura si la animación se repetirá de manera continua o se reproducirá en un ciclo único.

---

### ⏳ 6. Sistema de Historial (Deshacer y Rehacer)
* Todo cambio realizado sobre los fotogramas, duraciones, orden o transformaciones queda registrado de manera segura en el historial local.
* Usa **Deshacer (`Ctrl+Z`)** o **Rehacer (`Ctrl+Y`)** en cualquier momento sin miedo a perder tus progresos.

---

## 🛠️ Cómo Usar GIFStudio

No necesitas compilar, configurar servidores web ni ejecutar terminales complejas. **GIFStudio** es un proyecto portátil:

1. **Abrir el Editor:**
   Simplemente haz doble clic sobre el archivo `index.html` para abrirlo con cualquier navegador web moderno (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari o Brave).

2. **Importar Archivos:**
   Haz clic sobre el botón **Abrir Imágenes** (`Abrir`) o arrastra tus archivos de imagen directamente desde tu explorador de archivos al panel de la **Biblioteca**.

3. **Montar la Línea de Tiempo:**
   Arrastra las imágenes desde la biblioteca y suéltalas sobre la **Timeline** inferior en el orden que desees.

4. **Ajustar Propiedades:**
   Selecciona fotogramas en el *timeline* para ajustar el tiempo (`ms`), rotar, aplicar escalado o cambiar la opacidad desde el panel lateral de **Propiedades**.

5. **Previsualizar:**
   Presiona la barra `Espacio` en tu teclado o haz clic en el botón de **Play** en la barra de controles inferior para verificar cómo luce tu animación.

6. **Exportar:**
   Haz clic sobre el icono **Exportar GIF** en la barra superior. Elige tu nombre de archivo, dimensiones, nivel de *Dithering*, calidad de paleta y haz clic en **Exportar**. Tu GIF se procesará al instante en tu equipo y se descargará en tu carpeta predeterminada.

---

## ⌨️ Atajos de Teclado (Shortcuts)

| Atajo / Tecla | Acción |
| :--- | :--- |
| `Espacio` | Iniciar o pausar la reproducción en el panel de previsualización. |
| `Ctrl + Z` | Deshacer la última acción realizada. |
| `Ctrl + Y` (o `Ctrl + Shift + Z`) | Rehacer la última acción deshecha. |
| `←` (Flecha Izquierda) | Saltar al fotograma anterior. |
| `→` (Flecha Derecha) | Saltar al fotograma siguiente. |
| `Home` (Inicio) | Ir al primer fotograma de la animación. |
| `End` (Fin) | Ir al último fotograma de la animación. |
| `Supr / Delete` | Eliminar el/los fotograma(s) seleccionado(s) en la línea de tiempo. |

---

## 🔒 Seguridad, Privacidad y Rendimiento Local

A diferencia de convertidores online que te obligan a subir fotos personales a servidores en la nube —exponiendo tu privacidad, limitando el tamaño del archivo y consumiendo datos de internet—, **GIFStudio** procesa el 100% del contenido dentro de tu propio navegador mediante las APIs modernas de `HTML5 Canvas`, `Blob`, y algoritmos de cuantificación en JavaScript puro.
* **Cero Cargas a Internet:** Tus archivos e imágenes jamás abandonan tu ordenador.
* **Funcionamiento Offline:** Una vez abierto o descargado, puedes desconectar el internet y seguir creando GIFs en cualquier lugar sin conexión.

---

## 📜 Licencia de Uso y Modificación

Este proyecto se distribuye como una **Herramienta Gratuita de Libre Uso (Non-Commercial Free License)**.
* **Puedes:** Usar, ejecutar, estudiar y modificar esta herramienta libremente para cualquier proyecto personal, educativo o creativo.
* **Puedes:** Realizar bifurcaciones (*forks*) y mejoras o integraciones no comerciales, siempre otorgando el **crédito explícito y visible al repositorio y autores originales**.
* **No Puedes:** Vender, revender, cobrar acceso, empaquetar comercialmente o lucrarse directamente con la venta o sublicencia de este software ni de sus versiones derivadas.

> Consulta el archivo [`LICENSE`](LICENSE) para leer los términos y condiciones legales completos del proyecto.

---
*Diseñado para animadores, creadores digitales, artistas y desarrolladores sin fines de lucro*
