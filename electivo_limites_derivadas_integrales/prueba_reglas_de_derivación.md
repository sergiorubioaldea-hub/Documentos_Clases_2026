# EVALUACIÓN DE MATEMÁTICA: CÁLCULO DIFERENCIAL
### Unidad: La Derivada y sus Aplicaciones

| | |
| :--- | :--- |
| **Estudiante:** __________________________________________________ | **Fecha:** ____ / ____ / ________ |
| **Curso / Nivel:** ______________________________________________ | **Puntaje Total:** 36 puntos |
| **Docente:** ____________________________________________________ | **Puntaje Obtenido:** _____ / **Nota:** _____ |

---

### Objetivos de Aprendizaje (OA)
1. Comprender y aplicar el concepto de derivada a partir de la definición formal de límite del cociente de incrementos cuando $h \to 0$.
2. Aplicar con precisión las reglas básicas de derivación algebraica (constante, potencia, exponentes enteros negativos y fraccionarios).
3. Calcular derivadas de funciones algebraicas y trascendentales aplicando las reglas del producto y del cuociente.
4. Determinar la derivada de funciones trigonométricas directas y trascendentales simples (exponencial natural y logaritmo natural).

---

### Instrucciones Generales
* Lea detenidamente cada enunciado antes de comenzar a responder.
* Todo ejercicio debe incluir su desarrollo algebraico y justificación paso a paso; respuestas sin desarrollo no recibirán puntaje completo.
* Mantenga el orden y la claridad en la escritura.
* Exprese cada respuesta en su forma algebraica más simplificada.
* Tiempo estimado: 80 minutos.

---

## PARTE I: Derivada por Definición Formal de Límite (6 puntos)

Utilice la definición de límite cuando $h \to 0$:
$$f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$$

**Pregunta 1 (6 pts):**  
Dada la función cuadrática:
$$f(x) = x^2$$

Determine la función derivada $f'(x)$ aplicando rigurosamente la definición de límite.

<br><br><br><br><br><br><br><br><br><br>

---

## PARTE II: Reglas Básicas de Derivación (9 puntos)

Determine la primera derivada de cada función aplicando las reglas algebraicas inmediatas:

**Pregunta 2.1 (3 pts) — Polinomio estándar:**  
$$f(x) = 4x^5 - 7x^3 + 2x - 9$$

<br><br><br><br><br><br><br>

**Pregunta 2.2 (3 pts) — Exponentes negativos:**  
$$f(x) = \frac{5}{x^2} - \frac{2}{x^4}$$

<br><br><br><br><br><br><br>

**Pregunta 2.3 (3 pts) — Raíz con coeficiente numérico:**  
$$f(x) = 6\sqrt{x}$$

<br><br><br><br><br><br><br>

---

## PARTE III: Reglas del Producto y del Cuociente (12 puntos)

Aplique las reglas correspondientes, identificando claramente cada derivada intermedia y simplificando el resultado final:

**Pregunta 3.1 (6 pts) — Derivada del Producto:**  
$$f(x) = x^3 \cdot \ln(x)$$

<br><br><br><br><br><br><br><br><br><br>

**Pregunta 3.2 (6 pts) — Derivada del Cuociente:**  
$$f(x) = \frac{2\operatorname{sen}(x)}{3x^4}$$

<br><br><br><br><br><br><br><br><br><br>

---

## PARTE IV: Funciones Trascendentales y Trigonométricas Simples (9 puntos)

Calcule la derivada de las siguientes funciones utilizando las derivadas inmediatas correspondientes:

**Pregunta 4.1 (4.5 pts) — Combinación lineal trigonométrica:**  
$$f(x) = 3\operatorname{sen}(x) - 4\cos(x)$$

<br><br><br><br><br><br><br>

**Pregunta 4.2 (4.5 pts) — Combinación exponencial y logarítmica:**  
$$f(x) = 2e^x + 5\ln(x)$$

<br><br><br><br><br><br><br>

---
---

# PAUTA DE CORRECCIÓN Y SOLUCIONARIO DETALLADO

### Parte I: Definición por Límite (6 puntos)
* **Función:** $f(x) = x^2$
  1. **Planteamiento formal:**  
     $$f'(x) = \lim_{h \to 0} \frac{(x+h)^2 - x^2}{h} \quad \text{(2 pts)}$$
  2. **Desarrollo del binomio y simplificación de términos:**  
     $$= \lim_{h \to 0} \frac{x^2 + 2xh + h^2 - x^2}{h} = \lim_{h \to 0} \frac{2xh + h^2}{h} \quad \text{(2 pts)}$$
  3. **Factorización, cancelación de $h$ y evaluación:**  
     $$= \lim_{h \to 0} \frac{h(2x + h)}{h} = \lim_{h \to 0} (2x + h) = 2x + 0 = \mathbf{2x} \quad \text{(2 pts)}$$

---

### Parte II: Reglas Básicas de Derivación (9 puntos)
* **2.1 Polinomio estándar (3 pts):**
  $$f'(x) = 4(5x^4) - 7(3x^2) + 2(1) - 0 = \mathbf{20x^4 - 21x^2 + 2}$$
* **2.2 Exponentes negativos (3 pts):**
  * Reescritura: $f(x) = 5x^{-2} - 2x^{-4}$ *(1 pt)*
  * Derivada: $f'(x) = 5(-2x^{-3}) - 2(-4x^{-5}) = -10x^{-3} + 8x^{-5}$ *(1 pt)*
  * Forma final: $f'(x) = \mathbf{-\frac{10}{x^3} + \frac{8}{x^5}}$ *(1 pt)*
* **2.3 Raíz con coeficiente numérico (3 pts):**
  * Reescritura: $f(x) = 6x^{1/2}$ *(1 pt)*
  * Derivada: $f'(x) = 6 \cdot \frac{1}{2}x^{-1/2} = 3x^{-1/2}$ *(1 pt)*
  * Forma final: $f'(x) = \mathbf{\frac{3}{\sqrt{x}}}$ *(1 pt)*

---

### Parte III: Derivada del Producto y Cuociente (12 puntos)
* **3.1 Producto: $f(x) = x^3 \cdot \ln(x)$ (6 pts):**
  * Identificación: $u = x^3 \implies u' = 3x^2$; $\quad v = \ln(x) \implies v' = \frac{1}{x}$ *(2 pts)*
  * Aplicación de la regla $(u'v + uv')$:
    $$f'(x) = (3x^2)\ln(x) + (x^3)\left(\frac{1}{x}\right) \quad \text{(2 pts)}$$
  * Simplificación / Factorización:
    $$f'(x) = 3x^2\ln(x) + x^2 = \mathbf{x^2\big(3\ln(x) + 1\big)} \quad \text{(2 pts)}$$

* **3.2 Cuociente: $f(x) = \frac{2\operatorname{sen}(x)}{3x^4}$ (6 pts):**
  * Identificación: $u = 2\operatorname{sen}(x) \implies u' = 2\cos(x)$; $\quad v = 3x^4 \implies v' = 12x^3$ *(2 pts)*
  * Aplicación de la regla $\frac{u'v - uv'}{v^2}$:
    $$f'(x) = \frac{[2\cos(x)](3x^4) - [2\operatorname{sen}(x)](12x^3)}{(3x^4)^2} \quad \text{(2 pts)}$$
  * Simplificación algebraica (dividiendo numerador y denominador por $3x^3$):
    $$f'(x) = \frac{6x^4\cos(x) - 24x^3\operatorname{sen}(x)}{9x^8} = \frac{6x^3\big(x\cos(x) - 4\operatorname{sen}(x)\big)}{9x^8} = \mathbf{\frac{2\big(x\cos(x) - 4\operatorname{sen}(x)\big)}{3x^5}} \quad \text{(2 pts)}$$

---

### Parte IV: Trascendentales y Trigonométricas Simples (9 puntos)
* **4.1 Combinación lineal trigonométrica (4.5 pts):**
  * Derivada inmediata de $\operatorname{sen}(x)$ es $\cos(x)$ y de $\cos(x)$ es $-\operatorname{sen}(x)$:
    $$f'(x) = 3\cos(x) - 4\big(-\operatorname{sen}(x)\big) = \mathbf{3\cos(x) + 4\operatorname{sen}(x)}$$
* **4.2 Combinación exponencial y logaritmo (4.5 pts):**
  * Derivada inmediata de $e^x$ es $e^x$ y de $\ln(x)$ es $\frac{1}{x}$:
    $$f'(x) = 2(e^x) + 5\left(\frac{1}{x}\right) = \mathbf{2e^x + \frac{5}{x}}$$