# Ficha del Problema: Predicción de Desplazamiento Axial u(L) en Barra Elástica 1D

## 1. Pregunta de Ingeniería y Salida Estructural
* **Pregunta:** ¿Es posible entrenar un modelo de aprendizaje automático (regresión supervisada) capaz de predecir con precisión el desplazamiento axial máximo $u(L)$ de una barra elástica sometida a cargas axiales, a partir de sus parámetros geométricos, materiales y de carga obtenidos mediante simulaciones numéricas por elementos finitos?
* **Salida estructural ($y$):** Desplazamiento axial en el extremo libre $u(L)$ (en metros, $\text{m}$), extraído de los resultados de la Unidad 3 (`presentacion_U3L2.pdf`).
* **Sentido físico de la salida:** Representa la **elongación o acortamiento total** del extremo de la barra respecto a su posición indeformada a lo largo de su eje longitudinal. Físicamente integra la deformación axial acumulada ($\varepsilon$) a lo largo de la longitud $L$, reflejando el balance entre las fuerzas aplicadas (puntual o distribuida $q$) y la rigidez axial del elemento ($EA/L$). Además, depende críticamente de las condiciones de borde: una restricción mal impuesta modifica el camino de cargas y hace que el modelo numérico converja hacia una solución físicamente errónea.

## 2. Hipótesis
Un modelo de regresión supervisada (como una red neuronal perceptrón multicapa, MLP) entrenado sobre simulaciones verificadas en el régimen elástico lineal puede aproximar la respuesta discreta $u(L)$ con un error comparable o inferior al error de discretización de una malla refinada ($n = 8$), logrando tiempos de inferencia significativamente menores que la resolución directa por elementos finitos, siempre que se respete la separación por configuración estructural para evitar fuga de información (*data leakage*).

## 3. Dominio del Problema (Entradas, Rangos y Condiciones Fijas)

### Variables de Entrada ($X$) y Rangos de Diseño
| Variable | Descripción | Unidad | Rango de Diseño (Ejemplo Referencial) | Control / Restricción |
| :--- | :--- | :---: | :---: | :--- |
| $L$ | Longitud total de la barra | $\text{m}$ | $[0.5, 5.0]$ | Valores estrictamente positivos ($L > 0$) |
| $A$ | Área de la sección transversal | $\text{m}^2$ | $[1.0 \times 10^{-4}, 5.0 \times 10^{-2}]$ | Valores estrictamente positivos ($A > 0$) |
| $E$ | Módulo de elasticidad (Young) | $\text{Pa}$ | $[70 \times 10^9, 210 \times 10^9]$ | Rango plausible para metales estructurales (aluminio a acero) |
| $P$ | Carga axial puntual en el extremo $x=L$ | $\text{N}$ | $[-50\,000, 50\,000]$ | Convención de signos declarada ($+$ tracción, $-$ compresión) |
| $q$ | Carga axial distribuida uniforme | $\text{N/m}$ | $[-10\,000, 10\,000]$ | Unidades consistentes ($	ext{N/m}$); signo declarado |

### Condiciones que se Mantienen Fijas
* **Condiciones de borde (apoyos):** Extremo izquierdo empotrado ($u(0) = 0$) y extremo derecho libre ($x = L$), sin restricciones intermedias ni apoyos adicionales.
* **Comportamiento constitutivo:** Material homogéneo, isótropo y elástico lineal en régimen de pequeñas deformaciones.
* **Discretización y solver:** Malla verificada de elementos finitos 1D lineales con número de elementos $n = 8$ (donde se comprobó convergencia numérica en U3L2) y tolerancia estándar del solver.
* **Convención de signos y punto de consulta:** Eje $x$ coincidente con el eje longitudinal de la barra; lectura de salida siempre en el nodo extremo $x = L$.

## 4. Baseline y Verificaciones de Credibilidad

### Modelo de Referencia (*Baseline* Físico)
Se adopta como *baseline* la solución analítica exacta de la teoría clásica de barras sometidas a carga axial (elasticidad 1D):

$$\hat{u}_0(L) = \frac{P L}{E A} + \frac{q L^2}{2 E A}$$

*(En el caso particular de carga únicamente puntual en el extremo, se reduce a $\hat{u}_0(L) = \frac{P L}{E A}$).* El modelo de aprendizaje automático deberá compararse contra esta regla física base utilizando métricas con unidades físicas ($\text{MAE}$ y $\text{RMSE}$ en $\text{m}$).

### Verificaciones de Credibilidad del Dato de Origen
1. **Verificación de equilibrio estático global:** En cada simulación extraída del solver, la suma de las reacciones en el apoyo empotrado debe equilibrar exactamente la carga externa total aplicada ($R_0 + P + qL = 0$, dentro de la tolerancia numérica del solver), descartando casos con errores de signo o condiciones de borde mal aplicadas.
2. **Coherencia dimensional y de signo:** Comprobar que $\dim[PL/(EA)] = \text{m}$ y que el signo de $u(L)$ coincida con el sentido de la carga resultante (tracción neta $\implies u(L) > 0$; compresión neta $\implies u(L) < 0$), además de verificar que las desviaciones respecto al *baseline* analítico estén acotadas dentro del orden de error de discretización esperado para $n=8$ ($e_{\text{rel}}$ despreciable).

## 5. Unidad de Grupo y Uso Profesional

### Unidad de Grupo para Particiones (`train` / `val` / `test`)
* **Unidad de independencia:** Identificador único de configuración estructural (`bar_id` o `element_id`), definido por la combinación de parámetros geométricos y materiales $(L, A, E)$.
* **Justificación:** Si una misma barra (mismos $L, A, E$) se simula bajo múltiples estados de carga $(P, q)$, todas sus filas deben asignarse íntegras a una única partición (entrenamiento, validación o prueba) antes del escalamiento de variables. Esto evita la fuga de información (*data leakage*) por configuración compartida y garantiza evaluar la capacidad de generalización hacia barras nuevas.

### Uso Profesional Plausible
* **Modelo sustituto (*surrogate model*) para predimensionamiento rápido:** Integración en herramientas de diseño iterativo u optimización topológica/paramétrica de sistemas reticulados y tensores estructurales, permitiendo estimar instantáneamente deformaciones axiales ante miles de combinaciones de diseño sin ejecutar un solver de elementos finitos en cada iteración.

## 6. Limitaciones del Modelo
* **Validez restringida al régimen elástico lineal:** No captura plastificación, pandeo global/local (inestabilidad por compresión) ni efectos no lineales geométricos.
* **Condiciones de borde fijas:** El modelo aprendido solo es válido para barras empotradas-libres; no generaliza a barras hiperestáticas (doblemente empotradas) ni con apoyos elásticos intermedios sin reentrenar e incorporar variables de contorno.
* **Dependencia de la fidelidad del solver:** Dado que los datos provienen de simulaciones numéricas y no de ensayos experimentales, el modelo reproduce el comportamiento de la idealización matemática (incluyendo posibles errores de modelación si las entradas del CSV no fueron auditadas).
