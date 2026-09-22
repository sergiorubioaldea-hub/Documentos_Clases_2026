# Guía de Proyecto: Construcción y Análisis de la Máquina de Galton

**Asignatura:** Estadística (3° Medio)  
**Parámetros Oficiales del Proyecto:** 10 filas de obstáculos y 400 bolitas.

¡Bienvenidos al proyecto de la Máquina de Galton! En este trabajo en equipo explorarán cómo el azar puro, al acumularse, genera un orden matemático predecible. Para ello, abordarán el problema desde tres frentes: el cálculo matemático a mano, una simulación digital y la construcción física en madera.

A continuación, se detalla paso a paso lo que deben hacer, cómo deben presentar su informe final y las rúbricas con las que serán evaluados.

---

## Parte I: Las Fases del Proyecto

### 1. Fase de Modelado Matemático (En su cuaderno)
Dado que nuestra máquina tendrá **10 filas** y usaremos **400 bolitas**, el modelo matemático se calcula usando la **Distribución Binomial**.

Cada bolita tiene una probabilidad de caer a la izquierda ($q=0.5$) o a la derecha ($p=0.5$). La probabilidad teórica de que una bolita caiga en el contenedor $k$ (numerados del $0$ al $10$) está dada por:

$$P(X=k) = \binom{10}{k} (0.5)^k (0.5)^{10-k} = \binom{10}{k} (0.5)^{10}$$

*   **Instrucción:** En sus cuadernos, calculen paso a paso esta fórmula para los 11 contenedores. Luego, multipliquen cada probabilidad por 400 para obtener la **Cantidad de Bolitas Esperada** en cada casillero. Deberán fotografiar o escanear estos cálculos para incluirlos en el informe.

### 2. Fase de Simulación Digital (Hoja de Cálculo)
Antes de construir, simularán la máquina en Excel o Google Sheets.

*   **Instrucción:** 
    1. Usen **10 columnas** (A hasta J) para representar las filas de clavos. En la celda `A2`, escriban `=ALEATORIO.ENTRE(0;1)`. Copien esto hasta la celda `J2`.
    2. En la columna K (celda `K2`), sumen la fila con `=SUMA(A2:J2)`. Esto indica el contenedor final (entre $0$ y $10$).
    3. Arrastren estas fórmulas hacia abajo hasta la fila 401 para simular **400 lanzamientos**.
    4. Cuenten los resultados (cuántos $0$, cuántos $1$, etc.) usando `=CONTAR.SI` y generen un gráfico de barras (histograma).

### 3. Fase de Construcción Física (En Madera)
Para que podamos comparar los resultados de todos los equipos, deben regirse por estas dimensiones exactas:

*   **Tablero Base:** Madera MDF o contrachapado de **30 cm x 45 cm** (grosor de 9 mm a 12 mm para fijar bien los clavos).
*   **Obstáculos (Clavos):** Exactamente **10 filas** dispuestas en forma de triángulos equiláteros. La distancia exacta entre un clavo y otro (horizontal y diagonal) debe ser de **2 centímetros**. La fila 1 tiene 1 clavo; la fila 10 tiene 10 clavos.
*   **Contenedores:** En la base, construyan separadores que formen exactamente **11 casilleros** (numerados del $0$ al $10$).
*   **El Frente:** Cubran el tablero con una lámina de acrílico, vidrio o plástico transparente para que las bolitas no salten.
*   **Las Bolitas:** Utilizarán **400 bolitas** idénticas. Se recomienda rodamientos de acero (6 mm - 8 mm) o mostacillas de vidrio uniformes. No usen plástico ni madera, ya que rebotan demasiado.
*   **Experimentación:** Pongan la máquina perfectamente vertical, lancen las 400 bolitas desde el centro superior (sin lanzarlas todas de golpe) y registren cuántas caen en cada contenedor.

---

## Parte II: Estructura del Informe Final

Todo el trabajo realizado deberá ser documentado en un informe formal. Deben respetar estrictamente la siguiente estructura y límites de extensión:

**1. Portada (1 página)**
*   Título del proyecto, nombre de los integrantes, curso (3° Medio), asignatura y fecha.

**2. Introducción (Máximo 2 páginas)**
*   Reseña teórica que explique qué es el **modelo de distribución binomial** y cómo este concepto matemático se conecta directamente con la Máquina de Galton.
*   Objetivo del proyecto y qué esperan demostrar al comparar la teoría con la realidad.

**3. Desarrollo**
*   **A. Modelado Matemático (Máximo 3 páginas):** Fotografías o escaneos legibles de los cálculos a mano en cuadernos. Debe verse el cálculo combinatorio para los 11 contenedores y la tabla final con cantidades esperadas (para 400 lanzamientos).
*   **B. Simulación Digital (Máximo 2 páginas):** Capturas de pantalla claras de la hoja de cálculo mostrando fórmulas (`ALEATORIO.ENTRE`, `SUMA`), tabla de conteo final y el gráfico (histograma).
*   **C. Construcción y Experimentación Física (Máximo 3 páginas):** Registro fotográfico del proceso de construcción, foto de la máquina terminada funcionando, tabla de datos empíricos obtenidos de los 400 lanzamientos reales y su respectivo gráfico.

**4. Conclusión (1 a 2 páginas)**
*   **Análisis Comparativo:** Comparación de los tres resultados (cuaderno, Excel, madera). ¿Se formó la Campana de Gauss en los tres casos?
*   **Análisis de Errores:** Identificación de variables físicas si la máquina real difirió de la teoría (clavos torcidos, fricción, inclinación de la mesa, peso de bolitas, etc.).
*   Reflexión sobre cómo la estadística predice el comportamiento en masa del azar.

---

## Parte III: Rúbricas de Evaluación

### Entregable 1: Máquina de Galton Física

| Criterio | Logrado | Medianamente Logrado | Por Mejorar |
| :--- | :--- | :--- | :--- |
| **Dimensiones y Estructura** | Cumple estrictamente con las medidas (30x45cm), las 10 filas de clavos con 2cm de separación y los 11 contenedores. | Presenta variaciones menores en las medidas o la separación de los clavos es irregular en algunas filas. | No respeta las medidas indicadas, falta cantidad de filas o la distribución es completamente asimétrica. |
| **Materialidad y Terminaciones** | Utiliza base de madera adecuada, frente transparente bien fijado y bolitas idénticas de peso adecuado (acero/vidrio). | Faltan terminaciones (ej. el frente transparente está suelto) o se usan bolitas que rebotan demasiado (plástico/madera). | Construcción endeble, materiales inapropiados que impiden el flujo normal del experimento. |
| **Funcionalidad y Sesgo** | Las 400 bolitas fluyen correctamente sin atascarse. El diseño minimiza el sesgo físico evidente hacia un costado. | Algunas bolitas se atascan esporádicamente. Existe un sesgo notorio debido a errores de nivelación en la construcción. | Las bolitas se atascan constantemente o saltan fuera de la máquina. Es imposible realizar las 400 iteraciones correctamente. |

### Entregable 2: Simulación en Hoja de Cálculo

| Criterio | Logrado | Medianamente Logrado | Por Mejorar |
| :--- | :--- | :--- | :--- |
| **Lógica Computacional** | Uso correcto de `=ALEATORIO.ENTRE` (0 y 1) en las 10 columnas y `=SUMA` para determinar el contenedor final. | Errores menores en el rango de suma o en la asignación de probabilidades (ej. rango incorrecto en el número aleatorio). | Fórmulas incorrectas que no representan un modelo binomial con 50% de probabilidad. |
| **Iteraciones** | Ejecuta exactamente las 400 iteraciones requeridas (400 bolitas virtuales). | Número de iteraciones incorrecto o cercano, pero no exacto (ej. simula 100 en lugar de 400). | No utiliza arrastre de fórmulas para simular masivamente el fenómeno. |
| **Visualización de Datos** | Tabla de frecuencias (`=CONTAR.SI`) estructurada correctamente y gráfico de barras (histograma) claro y etiquetado. | Faltan etiquetas en el gráfico o la tabla de frecuencias tiene errores de conteo. | No presenta gráfico o la tabla de frecuencias no consolida los datos de los 400 lanzamientos. |

### Entregable 3: Informe Escrito

| Criterio | Logrado | Medianamente Logrado | Por Mejorar |
| :--- | :--- | :--- | :--- |
| **Estructura y Formato** | Cumple estrictamente con Portada, Introducción, Desarrollo (A, B, C) y Conclusión, respetando los límites de páginas. | Falta alguna sección menor o no respeta los límites máximos de páginas por sección. | Estructura desordenada, faltan secciones completas o ignora los límites de formato. |
| **Marco Teórico y Modelado (Matemático)** | Introducción sólida sobre la binomial. Cálculos a mano claros, paso a paso, abarcando las 10 filas, 11 contenedores y 400 bolitas. | Conexión teórica débil. Cálculos a mano con errores aritméticos o fotos poco legibles. | No explica la distribución binomial. Faltan los cálculos manuales de la probabilidad teórica. |
| **Registro de Proceso (Simulación y Físico)** | Evidencia fotográfica clara de la construcción y capturas de pantalla nítidas del simulador con los datos solicitados. | Fotos o capturas de pantalla borrosas o insuficientes para comprobar el trabajo del equipo. | No hay registro del proceso de construcción ni de la hoja de cálculo. |
| **Análisis de Resultados y Errores** | Conclusión profunda que cruza los 3 modelos (cuaderno, Excel, madera), identificando y justificando físicamente cualquier desviación. | Compara superficialmente los resultados empíricos con los teóricos. Análisis de errores muy básico o genérico. | Solo presenta los resultados finales sin analizarlos, compararlos ni justificar las posibles diferencias (sesgos). |