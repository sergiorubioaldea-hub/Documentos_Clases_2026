# GUÍA DE ESTUDIO Y PREPARACIÓN: CÁLCULO DIFERENCIAL
### Unidad: La Derivada y sus Aplicaciones

**Nombre:** __________________________________________________ **Fecha:** ____ / ____ / ________  
**Curso:** ____________________________________________________  

---

### Recordatorio Teórico Breve

* **Definición por límite:** $f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$
* **Regla de potencias:** $\frac{d}{dx}[x^n] = n x^{n-1} \quad$ (Reescribir $\frac{1}{x^n} = x^{-n}$ y $\sqrt[n]{x^m} = x^{m/n}$)
* **Regla del producto:** $\frac{d}{dx}[u \cdot v] = u'v + uv'$
* **Regla del cuociente:** $\frac{d}{dx}\left[\frac{u}{v}\right] = \frac{u'v - uv'}{v^2}$
* **Trascendentales y trigonométricas:**  
  $\frac{d}{dx}[\operatorname{sen}(x)] = \cos(x) \qquad \frac{d}{dx}[\cos(x)] = -\operatorname{sen}(x)$  
  $\frac{d}{dx}[e^x] = e^x \qquad\qquad\quad\; \frac{d}{dx}[\ln(x)] = \frac{1}{x}$

---

## ÍTEM 1: Derivada por Definición Formal de Límite ($\lim_{h \to 0}$)

Calcule la función derivada $f'(x)$ aplicando rigurosamente la definición de límite.

1. $f(x) = 3x^2$
2. $f(x) = x^2 + 5x$
3. $f(x) = 2x^2 - 3x + 4$
4. $f(x) = -4x^2 + 7$
5. $f(x) = x^2 - 6x$

---

## ÍTEM 2: Reglas Básicas de Derivación

Determine la primera derivada aplicando las reglas directas (reescriba exponentes negativos y radicales antes de derivar).

### A. Polinomios Estándar
1. $f(x) = 3x^4 - 5x^3 + 8x^2 - 4x + 6$
2. $f(x) = 6x^5 + 2x^4 - 9x^2 + 11$
3. $f(x) = -x^6 + 4x^3 - 7x + 15$
4. $f(x) = \frac{1}{2}x^4 - \frac{2}{3}x^3 + 5x - 1$
5. $f(x) = 10x^3 - x^2 + 14x - 20$

### B. Exponentes Negativos (Fracciones algebraicas)
1. $f(x) = \frac{3}{x^2} - \frac{5}{x^3}$
2. $f(x) = \frac{1}{x^4} + \frac{6}{x}$
3. $f(x) = -\frac{4}{x^3} + \frac{2}{x^5}$
4. $f(x) = \frac{7}{2x^2} - \frac{3}{x^6}$
5. $f(x) = \frac{8}{x} - \frac{9}{x^2} + \frac{1}{x^4}$

### C. Raíces con Coeficiente Numérico
1. $f(x) = 4\sqrt{x}$
2. $f(x) = 8\sqrt{x} - 5x$
3. $f(x) = -2\sqrt{x} + 3x^2$
4. $f(x) = \frac{10}{\sqrt{x}}$  *(Ayuda: reescribir como exponente fraccionario negativo)*
5. $f(x) = 12\sqrt{x} + \frac{4}{x^2}$

---

## ÍTEM 3: Reglas del Producto y del Cuociente

Calcule la derivada aplicando la fórmula correspondiente y exprese el resultado en su forma simplificada.

### A. Regla del Producto
1. $f(x) = x^2 \cdot \ln(x)$
2. $f(x) = x^4 \cdot \ln(x)$
3. $f(x) = (2x + 1)\ln(x)$
4. $f(x) = \sqrt{x} \cdot \ln(x)$
5. $f(x) = (x^3 - 2x)\ln(x)$

### B. Regla del Cuociente
1. $f(x) = \frac{3\operatorname{sen}(x)}{2x^3}$
2. $f(x) = \frac{5\operatorname{sen}(x)}{x^2}$
3. $f(x) = \frac{4\cos(x)}{x^5}$
4. $f(x) = \frac{\operatorname{sen}(x)}{2x^4 + 1}$
5. $f(x) = \frac{6\operatorname{sen}(x)}{5x^6}$

---

## ÍTEM 4: Funciones Trascendentales y Trigonométricas Simples

Determine la derivada inmediata de cada combinación lineal:

### A. Combinaciones Lineales Trigonométricas
1. $f(x) = 5\operatorname{sen}(x) + 2\cos(x)$
2. $f(x) = -4\operatorname{sen}(x) - 7\cos(x)$
3. $f(x) = 6\cos(x) - 9\operatorname{sen}(x)$
4. $f(x) = \frac{1}{2}\operatorname{sen}(x) - \frac{3}{4}\cos(x)$
5. $f(x) = 8\operatorname{sen}(x) - 3\cos(x) + 4x^2$

### B. Combinaciones Exponenciales y Logarítmicas
1. $f(x) = 4e^x + 3\ln(x)$
2. $f(x) = -e^x + 7\ln(x)$
3. $f(x) = 6e^x - 2\ln(x) + 5x$
4. $f(x) = \frac{1}{3}e^x + 9\ln(x)$
5. $f(x) = 5e^x - \frac{4}{x}$ *(Cuidado: el segundo término ya es racional)*

---
---

# SOLUCIONARIO DE LA GUÍA DE ESTUDIO

### Soluciones Ítem 1 (Límites)
1. **$f'(x) = 6x$**  
   $\lim_{h \to 0} \frac{3(x+h)^2 - 3x^2}{h} = \lim_{h \to 0} \frac{3(x^2 + 2xh + h^2) - 3x^2}{h} = \lim_{h \to 0} \frac{6xh + 3h^2}{h} = 6x$
2. **$f'(x) = 2x + 5$**  
   $\lim_{h \to 0} \frac{[(x+h)^2 + 5(x+h)] - [x^2 + 5x]}{h} = \lim_{h \to 0} \frac{2xh + h^2 + 5h}{h} = 2x + 5$
3. **$f'(x) = 4x - 3$**  
   $\lim_{h \to 0} \frac{[2(x+h)^2 - 3(x+h) + 4] - [2x^2 - 3x + 4]}{h} = \lim_{h \to 0} \frac{4xh + 2h^2 - 3h}{h} = 4x - 3$
4. **$f'(x) = -8x$**  
   $\lim_{h \to 0} \frac{[-4(x+h)^2 + 7] - [-4x^2 + 7]}{h} = \lim_{h \to 0} \frac{-8xh - 4h^2}{h} = -8x$
5. **$f'(x) = 2x - 6$**  
   $\lim_{h \to 0} \frac{[(x+h)^2 - 6(x+h)] - [x^2 - 6x]}{h} = \lim_{h \to 0} \frac{2xh + h^2 - 6h}{h} = 2x - 6$

---

### Soluciones Ítem 2 (Reglas Básicas)

**A. Polinomios:**
1. $f'(x) = 12x^3 - 15x^2 + 16x - 4$
2. $f'(x) = 30x^4 + 8x^3 - 18x$
3. $f'(x) = -6x^5 + 12x^2 - 7$
4. $f'(x) = 2x^3 - 2x^2 + 5$
5. $f'(x) = 30x^2 - 2x + 14$

**B. Exponentes Negativos:**
1. $f(x) = 3x^{-2} - 5x^{-3} \implies f'(x) = -6x^{-3} + 15x^{-4} = \mathbf{-\frac{6}{x^3} + \frac{15}{x^4}}$
2. $f(x) = x^{-4} + 6x^{-1} \implies f'(x) = -4x^{-5} - 6x^{-2} = \mathbf{-\frac{4}{x^5} - \frac{6}{x^2}}$
3. $f(x) = -4x^{-3} + 2x^{-5} \implies f'(x) = 12x^{-4} - 10x^{-6} = \mathbf{\frac{12}{x^4} - \frac{10}{x^6}}$
4. $f(x) = \frac{7}{2}x^{-2} - 3x^{-6} \implies f'(x) = -7x^{-3} + 18x^{-7} = \mathbf{-\frac{7}{x^3} + \frac{18}{x^7}}$
5. $f(x) = 8x^{-1} - 9x^{-2} + x^{-4} \implies f'(x) = -8x^{-2} + 18x^{-3} - 4x^{-5} = \mathbf{-\frac{8}{x^2} + \frac{18}{x^3} - \frac{4}{x^5}}$

**C. Raíces:**
1. $f(x) = 4x^{1/2} \implies f'(x) = 4\left(\frac{1}{2}\right)x^{-1/2} = \mathbf{\frac{2}{\sqrt{x}}}$
2. $f'(x) = 8\left(\frac{1}{2}\right)x^{-1/2} - 5 = \mathbf{\frac{4}{\sqrt{x}} - 5}$
3. $f'(x) = -2\left(\frac{1}{2}\right)x^{-1/2} + 6x = \mathbf{-\frac{1}{\sqrt{x}} + 6x}$
4. $f(x) = 10x^{-1/2} \implies f'(x) = 10\left(-\frac{1}{2}\right)x^{-3/2} = \mathbf{-\frac{5}{\sqrt{x^3}}}$ o $\mathbf{-\frac{5}{x\sqrt{x}}}$
5. $f'(x) = 12\left(\frac{1}{2}\right)x^{-1/2} - 8x^{-3} = \mathbf{\frac{6}{\sqrt{x}} - \frac{8}{x^3}}$

---

### Soluciones Ítem 3 (Producto y Cuociente)

**A. Regla del Producto ($u'v + uv'$):**
1. $f'(x) = 2x\ln(x) + x^2\left(\frac{1}{x}\right) = \mathbf{x(2\ln(x) + 1)}$
2. $f'(x) = 4x^3\ln(x) + x^4\left(\frac{1}{x}\right) = \mathbf{x^3(4\ln(x) + 1)}$
3. $f'(x) = 2\ln(x) + (2x + 1)\left(\frac{1}{x}\right) = \mathbf{2\ln(x) + 2 + \frac{1}{x}}$
4. $f'(x) = \frac{1}{2\sqrt{x}}\ln(x) + \sqrt{x}\left(\frac{1}{x}\right) = \mathbf{\frac{\ln(x) + 2}{2\sqrt{x}}}$
5. $f'(x) = (3x^2 - 2)\ln(x) + (x^3 - 2x)\left(\frac{1}{x}\right) = \mathbf{(3x^2 - 2)\ln(x) + x^2 - 2}$

**B. Regla del Cuociente ($\frac{u'v - uv'}{v^2}$):**
1. $f'(x) = \frac{3\cos(x)(2x^3) - 3\operatorname{sen}(x)(6x^2)}{(2x^3)^2} = \frac{6x^2[x\cos(x) - 3\operatorname{sen}(x)]}{4x^6} = \mathbf{\frac{3[x\cos(x) - 3\operatorname{sen}(x)]}{2x^4}}$
2. $f'(x) = \frac{5\cos(x)(x^2) - 5\operatorname{sen}(x)(2x)}{x^4} = \mathbf{\frac{5[x\cos(x) - 2\operatorname{sen}(x)]}{x^3}}$
3. $f'(x) = \frac{-4\operatorname{sen}(x)(x^5) - 4\cos(x)(5x^4)}{x^{10}} = \mathbf{\frac{-4[x\operatorname{sen}(x) + 5\cos(x)]}{x^6}}$
4. $f'(x) = \mathbf{\frac{\cos(x)(2x^4 + 1) - 8x^3\operatorname{sen}(x)}{(2x^4 + 1)^2}}$
5. $f'(x) = \frac{6\cos(x)(5x^6) - 6\operatorname{sen}(x)(30x^5)}{(5x^6)^2} = \frac{30x^5[x\cos(x) - 6\operatorname{sen}(x)]}{25x^{12}} = \mathbf{\frac{6[x\cos(x) - 6\operatorname{sen}(x)]}{5x^7}}$

---

### Soluciones Ítem 4 (Trascendentales y Trigonométricas)

**A. Combinaciones Lineales Trigonométricas:**
1. $f'(x) = \mathbf{5\cos(x) - 2\operatorname{sen}(x)}$
2. $f'(x) = \mathbf{-4\cos(x) + 7\operatorname{sen}(x)}$
3. $f'(x) = -6\operatorname{sen}(x) - 9\cos(x)$
4. $f'(x) = \mathbf{\frac{1}{2}\cos(x) + \frac{3}{4}\operatorname{sen}(x)}$
5. $f'(x) = \mathbf{8\cos(x) + 3\operatorname{sen}(x) + 8x}$

**B. Combinaciones Exponenciales y Logarítmicas:**
1. $f'(x) = \mathbf{4e^x + \frac{3}{x}}$
2. $f'(x) = \mathbf{-e^x + \frac{7}{x}}$
3. $f'(x) = \mathbf{6e^x - \frac{2}{x} + 5}$
4. $f'(x) = \mathbf{\frac{1}{3}e^x + \frac{9}{x}}$
5. $f'(x) = \mathbf{5e^x + \frac{4}{x^2}}$ *(Puesto que la derivada de $-4x^{-1}$ es $+4x^{-2}$)*