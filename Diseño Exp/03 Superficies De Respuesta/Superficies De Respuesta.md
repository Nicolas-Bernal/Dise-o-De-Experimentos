# Taller Parcial #3

> **Estudiante:** Nicolás Alexander Bernal Rubio
> 
> 
> **Institución:** Universidad del Tolima
> 
> **Asignatura:** Diseño de Experimentos
> 
> **Tema:** Metodología de Superficie de Respuesta (MSR) 
> 
> **Fecha de entrega:** Miércoles, 2 de diciembre de 2026
> 

---

## **Metodología de Superficies de Respuesta: Análisis de un proceso de filtración** *(Ejercicio extraído del libro métodos y aplicaciones* (2.ª ed.). *Oscar Melo, U.N , López y Melo)*

## 1. Introducción

La metodología de superficies de respuesta (MSR) es una herramienta estadística útil para modelar y optimizar procesos experimentales cuando varias variables influyen en una respuesta de interés. En este ejercicio se aplica a un proceso de ingeniería química, evaluando la relación entre la **temperatura** y la **presión** sobre el **tiempo de filtración**.

El propósito del análisis es ajustar un modelo estadístico que represente el comportamiento del proceso, evaluar la significancia de los factores, verificar la bondad de ajuste y validar el cumplimiento de los supuestos del modelo. A partir de estos resultados, se busca establecer una trayectoria de máximo ascenso que permita orientar la optimización de la respuesta.

Todo el procesamiento computacional y la generación de resultados se realizan en **RStudio**, empleando principalmente los paquetes **`rsm`** y **`lmtest`**.

### Ejercicio 6 — Pagina 578 — Capitulo 12

**Enunciado:**
Los siguientes datos fueron recolectados por un ingeniero químico, él quiere observar la relación que existe entre el tiempo de filtración con la temperatura y la presión.

---

| Corrida | Temperatura ($x_1$) | Presión ($x_2$) | Tiempo de filtración ($y$) |
| --- | --- | --- | --- |
| 1 | $-1$ | $-1$ | $54$ |
| 2 | $-1$ | $1$ | $45$ |
| 3 | $1$ | $-1$ | $32$ |
| 4 | $1$ | $1$ | $47$ |
| 5 | $-\sqrt{2}$ | $0$ | $50$ |
| 6 | $\sqrt{2}$ | $0$ | $53$ |
| 7 | $0$ | $-\sqrt{2}$ | $47$ |
| 8 | $0$ | $\sqrt{2}$ | $51$ |
| 9 | $0$ | $0$ | $41$ |
| 10 | $0$ | $0$ | $39$ |
| 11 | $0$ | $0$ | $44$ |
| 12 | $0$ | $0$ | $42$ |
| 13 | $0$ | $0$ | $40$ |

---

## Descripción del problema y datos

Un ingeniero químico requiere estudiar y modelar el comportamiento de un proceso de filtración con el propósito de observar cómo influyen las condiciones de operación sobre la eficiencia del mismo. Para analizar este problema se consideran dos factores en variables codificadas:
• $X_1$**:** Temperatura del proceso.
• $X_2$**:** Presión del proceso.
La variable respuesta corresponde al tiempo de filtración, representado mediante $Y$.

en este estudio el ingeniero químico reportó las observaciones directamente en **variables codificadas** ($x_1$ y $x_2$). Trabajar en esta escala adimensional es una práctica estándar en la metodología de superficies de respuesta, ya que elimina el efecto de las distintas magnitudes de cada variable y facilita la interpretación directa de su impacto sobre el tiempo de filtración.

De manera general, la relación entre cualquier variable natural ($\xi_i$) y su versión codificada ($x_i$) se establece mediante la transformación lineal:

$$
x_i = \frac{\xi_i - \xi_{i0}}{\Delta \xi_i}
$$

En esta expresión, $\xi_{i0}$ representa el valor ubicado justo en el centro de la región experimental, mientras que $\Delta \xi_i$ corresponde a la mitad de la distancia entre los niveles bajo y alto de la porción factorial. Al aplicar este esquema a un Diseño Compuesto Central (CCD) rotable para dos factores, se obtiene una estructura simétrica alrededor del origen:

Se tienen trece observaciones en total ($N = 13$), distribuidas en cuatro combinaciones factoriales: $(-1, -1)$, $(-1, 1)$, $(1, -1)$ y $(1, 1)$; cuatro puntos axiales con distancia $\alpha = \sqrt{2} \approx 1.4142$: $(-\sqrt{2}, 0)$, $(\sqrt{2}, 0)$, $(0, -\sqrt{2})$ y $(0, \sqrt{2})$; y cinco réplicas en el punto central $(0, 0)$.

En conjunto, esta disposición permite cubrir de forma equilibrada toda la región de interés del proceso.

### Codificación de los factores experimentales

En conjunto, esta disposición permite cubrir de forma equilibrada toda la región de interés del proceso. La siguiente tabla resume los niveles codificados que definen cada tipo de corrida experimental:

### Modelo de Segundo Orden

El diseño utilizado por los experimentadores es un **Diseño Compuesto Central (DCC) rotable** para $k = 2$ factores, ya que combina un factorial $2^2$ con réplicas al centro y puntos axiales situados a una distancia $\alpha = (2^k)^{1/4} = 4^{1/4} = \sqrt{2}$, lo cual garantiza que la varianza de predicción sea constante a igual distancia del origen sin importar la dirección.

Para describir la superficie de respuesta, se propone el siguiente modelo estadístico de segundo orden:

$$
Y_i = \beta_0 + \beta_1 x_{1i} + \beta_2 x_{2i} + \beta_{11} x_{1i}^2 + \beta_{22} x_{2i}^2 + \beta_{12} x_{1i} x_{2i} + \varepsilon_i, \quad i = 1, 2, \dots, 13
$$

Donde:

- $Y_i$: Tiempo de filtración en la $i$ésima corrida.
- $x_{1i},\ x_{2i}$: Niveles codificados de temperatura y presión, respectivamente.
- $\beta_0$: Intercepto (respuesta esperada en el centro del diseño).
- $\beta_1,\ \beta_2$: Efectos lineales principales.
- $\beta_{11},\ \beta_{22}$: Efectos cuadráticos puros.
- $\beta_{12}$: Efecto de interacción entre temperatura y presión.
- $\varepsilon_i \stackrel{\text{iid}}{\sim} \mathcal{N}(0, \sigma^2)$: Error aleatorio experimental.

Este segundo modelo permite determinar si el efecto de un factor depende del nivel en el que
se encuentre el otro factor.

## Encontrar el mejor modelo que describe el comportamiento. Realizar la prueba de bondad de ajuste y concluir

Con el fin de identificar el mejor modelo que representa con mayor precisión el comportamiento del proceso de filtración, se ajustan secuencialmente los tres modelos propuestos y se evalúa su desempeño mediante un análisis de varianza (ANOVA).

#### 1. Modelo de primer orden sin interacción (FO)

Con el fin de identificar la formulación matemática que representa con mayor precisión el comportamiento del proceso de filtración, se ajustan secuencialmente los tres modelos propuestos y se evalúa su desempeño mediante un análisis de varianza (ANOVA).

Inicialmente se plantea una aproximación lineal plana que considera únicamente los efectos principales individuales de cada factor:

$$
Y_i = \beta_0 + \beta_1 x_{1i} + \beta_2 x_{2i} + \varepsilon_i, \quad i = 1, 2, \dots, 13
$$

#### 2. Modelo de primer orden con interacción (FO + TWI)

Posteriormente, se incorpora el término cruzado ($x_1 x_2$) para evaluar si el efecto de la temperatura sobre el tiempo de filtración depende del nivel en el que se encuentre la presión:

$$
Y_i = \beta_0 + \beta_1 x_{1i} + \beta_2 x_{2i} + \beta_{12} x_{1i} x_{2i} + \varepsilon_i, \quad i = 1, 2, \dots, 13
$$

#### 3. Modelo de segundo orden completo (SO)

Finalmente, aprovechando la presencia de los puntos axiales y centrales del diseño CCD, se propone el modelo cuadrático completo que permite capturar una posible curvatura en la superficie de respuesta:

$$
Y_i = \beta_0 + \beta_1 x_{1i} + \beta_2 x_{2i} + \beta_{11} x_{1i}^2 + \beta_{22} x_{2i}^2 + \beta_{12} x_{1i} x_{2i} + \varepsilon_i, \quad i = 1, 2, \dots, 13
$$

```r

install.packages("rsm")
install.packages("lmtest")

library(rsm)
library(lmtest)

# Ingreso de los datos experimentales (variables codificadas)

datos = data.frame(
  temp_cod = c(-1, -1,  1,  1, -sqrt(2), sqrt(2),  0,       0,      0,  0,  0,  0,  0),
  pres_cod = c(-1,  1, -1,  1,  0,       0,      -sqrt(2), sqrt(2), 0,  0,  0,  0,  0),
  tiempo   = c(54, 45, 32, 47, 50,      53,      47,      51,     41, 39, 44, 42, 40)
)

# Definir estructura de datos codificados para el paquete rsm

msr = coded.data(
  datos,
  x1 ~ temp_cod,
  x2 ~ pres_cod
)

print(msr)
```

---

#### Modelo de primer orden sin interacción

El primer modelo considera únicamente los efectos lineales individuales de la temperatura ($x_1$) y la presión ($x_2$):

$$
Y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \varepsilon
$$

Al realizar el ajuste en RStudio mediante el paquete `rsm`, se obtienen los siguientes coeficientes estimados:

$$
\hat{\beta}_0 = 45.6923
$$

$$
\hat{\beta}_1 = -1.9697
$$

$$
\hat{\beta}_2 = 1.4571
$$

Por lo tanto, el modelo lineal estimado es:

$$
\hat{Y} = 45.6923 - 1.9697 x_1 + 1.4571 x_2
$$

El coeficiente de determinación obtenido es:

$$
R^2 = 0.1302
$$

Esto significa que el modelo de primer orden sin interacción explica apenas el **$13.02\%$** de la variabilidad total observada en el tiempo de filtración, dejando casi el $87\%$ de la variación sin explicar.

Al revisar la prueba de falta de ajuste (*Lack of Fit*) para este primer modelo, se obtienen los siguientes resultados:

$$
F = 11.4910
$$

$$
p = 0.0161
$$

Como $p = 0.0161 < 0.05$, **se rechaza la hipótesis nula** de ausencia de falta de ajuste significativa al nivel de significancia del $5\%$. Esto demuestra estadísticamente que una superficie plana sin interacción ni curvatura es insuficiente para representar el comportamiento real del proceso de filtración, por lo que se descarta este modelo y se procede a incorporar el término de interacción.

```r
# Ajuste del modelo de primer orden sin interaccion

modelo1 = rsm(tiempo ~ FO(x1, x2), data = msr)

# Resumen estadistico (incluye prueba de falta de ajuste automatica)
summary(modelo1)

coef(modelo1)
cat("R2 Modelo 1:", summary(modelo1)$r.squared, "\n")
cat("R2 ajustado Modelo 1:", summary(modelo1)$adj.r.squared, "\n")
```

---

#### Modelo de primer orden con interacción

Al estimar los parámetros de este modelo en RStudio mediante el paquete `rsm`, se obtienen los siguientes coeficientes:

$$
\hat{\beta}_0 = 45.6923
$$

$$
\hat{\beta}_1 = -1.9697
$$

$$
\hat{\beta}_2 = 1.4571
$$

$$
\hat{\beta}_{12} = 6.0000
$$

Por lo tanto, el modelo de primer orden con interacción estimado es:

$$
\hat{Y} = 45.6923 - 1.9697 x_1 + 1.4571 x_2 + 6.0000 x_1 x_2
$$

El coeficiente de determinación obtenido es:

$$
R^2 = 0.5205
$$

Y el coeficiente de determinación ajustado es:

$$
R_{\text{ajustado}}^2 = 0.3606
$$

Aunque la incorporación de la interacción incrementa notablemente la capacidad explicativa respecto al modelo anterior (pasando del $13.02\%$ al $52.05\%$ de la variabilidad explicada en el tiempo de filtración), casi la mitad de la variación total aún permanece sin explicar.

Al revisar la prueba de falta de ajuste (*Lack of Fit*) para este segundo modelo, se obtienen los siguientes resultados:

$$
F = 8.7524
$$

$$
p = 0.0281
$$

Como $p = 0.0281 < 0.05$, **se rechaza nuevamente la hipótesis nula** de ausencia de falta de ajuste significativa al nivel del $5\%$. Esto indica que, si bien la interacción entre temperatura y presión es relevante, una superficie bilineal aún no logra capturar adecuadamente la curvatura del proceso de filtración. En consecuencia, resulta necesario evaluar el modelo completo de segundo orden incorporando los términos cuadráticos puros.

```r
# Ajuste del modelo de primer orden con interaccion (TWI)
modelo2 = rsm(tiempo ~ FO(x1, x2) + TWI(x1, x2), data = msr)

# Resumen estadistico (incluye prueba de falta de ajuste automatica)
summary(modelo2)

# Coeficientes estimados y bondad de ajuste
coef(modelo2)
cat("R2 Modelo 2:", summary(modelo2)$r.squared, "\n")
cat("R2 ajustado Modelo 2:", summary(modelo2)$adj.r.squared, "\n")
```

---

#### Modelo de segundo orden completo

Finalmente, aprovechando las corridas axiales y las réplicas en el punto central del Diseño Compuesto Central (CCD), se incorporan los términos cuadráticos puros ($x_1^2$ y $x_2^2$) para modelar la curvatura de la superficie de respuesta:

$$
Y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_{11} x_1^2 + \beta_{22} x_2^2 + \beta_{12} x_1 x_2 + \varepsilon
$$

Los coeficientes estimados mediante el paquete `rsm` en RStudio son:

$$
\hat{\beta}_0 = 41.2000
$$

$$
\hat{\beta}_1 = -1.9697
$$

$$
\hat{\beta}_2 = 1.4571
$$

$$
\hat{\beta}_{11} = 4.2125
$$

$$
\hat{\beta}_{22} = 3.0875
$$

$$
\hat{\beta}_{12} = 6.0000
$$

Por lo tanto, el modelo de segundo orden estimado es:

$$
\hat{Y} = 41.2000 - 1.9697 x_1 + 1.4571 x_2 + 4.2125 x_1^2 + 3.0875 x_2^2 + 6.0000 x_1 x_2
$$

El coeficiente de determinación obtenido es:

$$
R^2 = 0.9255
$$

Y el coeficiente de determinación ajustado es:

$$
R_{\text{ajustado}}^2 = 0.8724
$$

Esto indica que el modelo completo de segundo orden logra explicar aproximadamente el **$92.55\%$** de la variabilidad total observada en el tiempo de filtración, representando un salto sustancial frente al $13.02\%$ del modelo lineal simple y al $52.05\%$ del modelo con interacción.

```r
# Ajuste del modelo de segundo orden completo (SO)
modelo3 = rsm(tiempo ~ SO(x1, x2), data = msr)

# Resumen estadistico del modelo seleccionado
summary(modelo3)

# Coeficientes estimados y bondad de ajuste
coef(modelo3)
cat("R2 Modelo 3:", summary(modelo3)$r.squared, "\n")
cat("R2 ajustado Modelo 3:", summary(modelo3)$adj.r.squared, "\n")
```

---

#### Comparación secuencial de los modelos

Para verificar estadísticamente si la inclusión de los términos cuadráticos puros mejora significativamente el ajuste respecto al modelo con interacción, se realiza una comparación mediante análisis de varianza (ANOVA) secuencial.

Las hipótesis para evaluar el aporte conjunto de los términos cuadráticos ($PQ$) son:

$$
H_0: \beta_{11} = \beta_{22} = 0
$$

$$
H_1: \text{Al menos uno de los coeficientes cuadráticos es diferente de cero}
$$

Los resultados obtenidos en RStudio al contrastar los tres modelos son:

**Cuadro 3: Comparación secuencial de modelos mediante ANOVA**

| Modelo comparado | GL Residuales | SC Residual | GL Adicionales | SC Adicional | Estadístico $F$ | Valor-$p$ |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Primer orden (`FO`) | $10$ | $320.919$ | — | — | — | — |
| 2. Con interacción (`FO + TWI`) | $9$ | $176.919$ | $1$ | $144.000$ | $36.750$ | $0.00051$ |
| 3. Segundo orden (`SO`) | $7$ | $27.429$ | $2$ | $149.490$ | $19.075$ | $0.00147$ |

Como se observa en la tabla:

- Al pasar del modelo lineal al modelo con interacción, el valor-$p$ es $0.00051 < 0.05$, confirmando que la interacción ($x_1 x_2$) es altamente significativa.
- Al incorporar los términos cuadráticos puros ($x_1^2, x_2^2$), se obtiene $F = 19.075$ con un valor-$p = 0.00147 < 0.05$. Se rechaza la hipótesis nula $H_0$, lo que demuestra que la curvatura es estadísticamente significativa.

Por consiguiente, **se selecciona el modelo completo de segundo orden** como el mejor modelo para describir el proceso de filtración. Cabe destacar que, aunque el efecto lineal de la presión ($\hat{\beta}_2 = 1.4571$, $p = 0.0759$) supera ligeramente el nivel de significancia del $5\%$, se conserva dentro de la ecuación por el **principio de jerarquía**, dado que tanto su término cuadrático ($x_2^2$, $p = 0.0045$) como su interacción con la temperatura ($x_1 x_2$, $p = 0.0005$) son altamente significativos.

---

#### Análisis de varianza del modelo seleccionado

Se realiza la prueba global de significancia del modelo de segundo orden bajo las siguientes hipótesis:

$$
H_0: \beta_1 = \beta_2 = \beta_{11} = \beta_{22} = \beta_{12} = 0
$$

$$
H_1: \text{Al menos uno de los coeficientes es diferente de cero}
$$

Los resultados globales obtenidos en RStudio son:

$$
F = 17.400
$$

$$
p = 0.00080
$$

La tabla de análisis de varianza desglosada por componentes es la siguiente:

**Cuadro 4: Análisis de varianza del modelo de segundo orden**

| Fuente de Variación | GL | SC | CM | Estadístico $F$ | Valor-$p$ |
| --- | --- | --- | --- | --- | --- |
| $FO(x_1, x_2)$ | $2$ | $48.031$ | $24.016$ | $6.129$ | $0.0289$ |
| $TWI(x_1, x_2)$ | $1$ | $144.000$ | $144.000$ | $36.750$ | $0.0005$ |
| $PQ(x_1, x_2)$ | $2$ | $149.490$ | $74.745$ | $19.075$ | $0.0015$ |
| **Residuales** | **$7$** | **$27.429$** | **$3.918$** | — | — |
| **Total** | **$12$** | **$368.950$** | — | — | — |

Como el valor-$p$ global ($0.00080$) es menor que $0.05$, se rechaza la hipótesis nula. En consecuencia, el modelo de segundo orden es estadísticamente significativo en su conjunto.

```r
anova(modelo1, modelo2, modelo3)
```

---

#### Prueba de falta de ajuste

La prueba de falta de ajuste permite comprobar si el modelo seleccionado representa adecuadamente los datos experimentales o si existe un sesgo sistemático no capturado por la ecuación.

Se plantean las siguientes hipótesis:

$$
H_0: \text{No existe falta de ajuste significativa}
$$

$$
H_1: \text{Existe falta de ajuste significativa}
$$

La suma de cuadrados residual ($SC_E$) se descompone en falta de ajuste ($SC_{FA}$) y error puro ($SC_{EP}$), estimado este último a partir de las $5$ réplicas en el punto central $(0,0)$:

$$
SC_E = SC_{FA} + SC_{EP}
$$

De acuerdo con los cálculos obtenidos:

$$
SC_E = 27.429
$$

$$
SC_{EP} = 14.800
$$

Por lo tanto:

$$
SC_{FA} = 27.429 - 14.800 = 12.629
$$

Los grados de libertad correspondientes son:

$$
gl_{EP} = 13 - 9 = 4
$$

$$
gl_{FA} = 9 - 6 = 3
$$

Los cuadrados medios se calculan como:

$$
CM_{FA} = \frac{12.629}{3} = 4.210
$$

$$
CM_{EP} = \frac{14.800}{4} = 3.700
$$

El estadístico de prueba $F$ es:

$$
F = \frac{CM_{FA}}{CM_{EP}} = \frac{4.210}{3.700} = 1.138
$$

Con un valor-$p$ obtenido en RStudio de:

$$
p = 0.4351
$$

**Cuadro 5: Prueba de falta de ajuste del modelo de segundo orden**

| Fuente | GL | SC | CM | Estadístico $F$ | Valor-$p$ |
| --- | --- | --- | --- | --- | --- |
| Falta de ajuste | $3$ | $12.629$ | $4.210$ | $1.138$ | $0.4351$ |
| Error puro | $4$ | $14.800$ | $3.700$ | — | — |

Como $p = 0.4351 > 0.05$, **no se rechaza la hipótesis nula**. Por consiguiente, no existe evidencia estadística de falta de ajuste significativa, confirmando que el modelo cuadrático de segundo orden describe de manera fiel el comportamiento del proceso sin requerir términos de orden superior.

```r
# Valores observados, predichos y residuales del modelo seleccionado
predichos = fitted(modelo3)
residuos  = residuals(modelo3)

tabla = data.frame(
  Observados = datos$tiempo,
  Predichos  = round(predichos, 4),
  Residuales = round(residuos, 4)
)
print(tabla)

# Descomposicion manual del error (Falta de ajuste vs Error puro)
grupos = split(
  datos$tiempo,
  interaction(round(datos$temp_cod, 4), round(datos$pres_cod, 4), drop = TRUE)
)

m = length(grupos)           # Numero de combinaciones distintas (9)
p = length(coef(modelo3))    # Numero de parametros del modelo (6)

SC_EP = sum(sapply(grupos, function(z) {
  sum((z - mean(z))^2)
}))

gl_EP = nrow(datos) - m      # 13 - 9 = 4

SC_E  = sum(residuos^2)
SC_FA = SC_E - SC_EP
gl_FA = m - p                # 9 - 6 = 3

CM_FA = SC_FA / gl_FA
CM_EP = SC_EP / gl_EP

F_FA = CM_FA / CM_EP
p_FA = pf(F_FA, gl_FA, gl_EP, lower.tail = FALSE)

tabla_FA = data.frame(
  Fuente = c("Falta de ajuste", "Error puro"),
  SC     = c(SC_FA, SC_EP),
  GL     = c(gl_FA, gl_EP),
  CM     = c(CM_FA, CM_EP)
)
print(tabla_FA)

cat("Estadistico F:", F_FA, "\n")
cat("Valor p:", p_FA, "\n")

if (p_FA < 0.05) {
  cat("Conclusion: Existe evidencia de falta de ajuste significativa.\n")
} else {
  cat("Conclusion: No existe evidencia de falta de ajuste significativa.\n")
}
```

---

## Conclusion

El modelo que mejor describe el comportamiento del tiempo de filtración en función de la temperatura y la presión es el modelo completo de segundo orden:

$$
\hat{Y} = 41.2000 - 1.9697 x_1 + 1.4571 x_2 + 4.2125 x_1^2 + 3.0875 x_2^2 + 6.0000 x_1 x_2
$$

Este modelo presenta un coeficiente de determinación de **$92.55\%$** ($R_{\text{ajustado}}^2 = 87.24\%$), es globalmente significativo ($p = 0.00080$) y supera satisfactoriamente la prueba de bondad de ajuste ($p = 0.4351$). Asimismo, la significancia estadística tanto de la interacción ($x_1 x_2$) como de los efectos cuadráticos puros ($x_1^2, x_2^2$) demuestra que la superficie de respuesta posee una curvatura pronunciada (en forma de valle o tazón).

---

## Curvas de nivel y superficie de respuesta del modelo ajustado

![image.png](imagenes/image%201.png)

![Superficie de respuesta](imagenes/image.png)

Este modelo presenta un coeficiente de determinación de 96.74 %, es estadísticamente significativo y no presenta evidencia de falta de ajuste significativa.

Además, la interacción entre los factores es significativa, por lo que resulta conveniente conservarla en el modelo.

## Conclusiones Curvas de nivel y Superficie

Las curvas de nivel **no son elipses concéntricas**, sino curvas abiertas con forma de hipérbola/silla. Esto indica que:

- El modelo ajustado tiene **curvatura** y, probablemente, **interacción entre temperatura y presión**.
- El punto estacionario cercano al centro **(0,0)** no es un máximo ni un mínimo, sino un **punto de silla**.
- Por tanto, **no existe un óptimo interior único** dentro de la región experimental: la respuesta aumenta en una dirección diagonal y disminuye en la otra.

## Validar los supuestos sobre el modelo propuesto

Una vez seleccionado el modelo completo de segundo orden $\hat{Y} = 41.2000 - 1.9697 x_1 + 1.4571 x_2 + 4.2125 x_1^2 + 3.0875 x_2^2 + 6.0000 x_1 x_2$, se procede a verificar los supuestos fundamentales del modelo de regresión sobre los residuales $e_i = Y_i - \hat{Y}_i$:

1. Normalidad de los errores.
2. Homogeneidad de varianzas (homocedasticidad).
3. Independencia de los errores.

### Normalidad De Los Errores

Se utiliza la prueba de **Shapiro-Wilk** para determinar si los residuales presentan una distribución aproximadamente normal.

Las hipótesis son:

$$
H_0: \text{Los errores siguen una distribución normal}
$$

$$
H_1: \text{Los errores no siguen una distribución normal}
$$

Los resultados obtenidos en RStudio son:

$$
W = 0.9036
$$

$$
p = 0.1496
$$

Como $p = 0.1496 > 0.05$, no se rechaza la hipótesis nula. Por lo tanto, no existe evidencia estadística suficiente para afirmar que los errores no siguen una distribución normal, lo cual se confirma visualmente en el gráfico **Q-Q Residuals**, donde los puntos se distribuyen alrededor de la recta teórica.

```r
normalidad = shapiro.test(residuos)
print(normalidad)
```

---

### Homogeneidad de varianzas

Para evaluar la igualdad de varianzas a lo largo de la región experimental se utiliza la prueba de **Breusch-Pagan** mediante el paquete `lmtest`.

Las hipótesis son:

$$
H_0: \text{La varianza de los errores es constante}
$$

$$
H_1: \text{La varianza de los errores no es constante}
$$

Los resultados obtenidos en RStudio son:

$$
BP = 7.7753
$$

$$
p = 0.1691
$$

Como $p = 0.1691 > 0.05$, no se rechaza la hipótesis nula. Por consiguiente, no se encuentra evidencia estadística de heterogeneidad de varianzas, verificando que la dispersión de los errores permanece constante frente a los valores ajustados.

```r
homogeneidad = bptest(modelo3)
print(homogeneidad)

residuos = residuals(modelo3)
par(mfrow = c(2, 2))
plot(modelo3)
par(mfrow = c(1, 1))
```

![image.png](imagenes/image%202.png)

---

### Independencia de los errores

La independencia implica que los errores de las diferentes observaciones no deben presentar correlación serial entre sí. Para estudiar este supuesto se utiliza la gráfica de **Residuales en orden de observación** junto con los residuales calculados del modelo seleccionado:

**Cuadro 6: Valores observados, predichos y residuales del modelo de segundo orden**

| Corrida | Observado ($Y$) | Predicho ($\hat{Y}$) | Residual ($e_i$) |
| --- | --- | --- | --- |
| 1 | 54 | 52.9874 | 1.0126 |
| 2 | 45 | 43.9016 | 1.0984 |
| 3 | 32 | 37.0480 | -5.0480 |
| 4 | 47 | 51.9622 | -4.9622 |
| 5 | 50 | 52.4106 | -2.4106 |
| 6 | 53 | 46.8394 | 6.1606 |
| 7 | 47 | 45.3144 | 1.6856 |
| 8 | 51 | 49.4356 | 1.5644 |
| 9 | 41 | 41.2000 | -0.2000 |
| 10 | 39 | 41.2000 | -2.2000 |
| 11 | 44 | 41.2000 | 2.8000 |
| 12 | 42 | 41.2000 | 0.8000 |
| 13 | 40 | 41.2000 | -1.2000 |

Al observar la gráfica de secuencia y complementar con la prueba de **Durbin-Watson**, se obtiene $DW = 1.9818$ ($p = 0.3547 > 0.05$). Los residuales alternan signos positivos y negativos alrededor de cero sin patrones sistemáticos de dependencia; no obstante, como buena práctica en diseño experimental, la independencia debe respaldarse mediante la aleatorización del orden de ejecución de las corridas.

#### Resumen de la validación

**Cuadro 7: Resultados de las pruebas de supuestos del modelo seleccionado**

| Prueba | Supuesto evaluado | Estadístico | Valor-$p$ | Decisión ($\alpha = 0.05$) |
| --- | --- | --- | --- | --- |
| Shapiro-Wilk | Normalidad | $W = 0.9036$ | $0.1496$ | No se rechaza normalidad |
| Breusch-Pagan | Homogeneidad de varianzas | $BP = 7.7753$ | $0.1691$ | No se detecta heterocedasticidad |
| Durbin-Watson | Independencia | $DW = 1.9818$ | $0.3547$ | No existe autocorrelación |

A un nivel de significancia del $5\%$, las pruebas no muestran evidencia estadística para rechazar los supuestos de normalidad, homogeneidad de varianzas ni independencia de los errores.

```r
independencia = dwtest(modelo3)
print(independencia)
```

---

### Gráficas de diagnóstico de los residuales del modelo seleccionado.

![image.png](imagenes/image%203.png)

### Conclusión

El modelo completo de segundo orden seleccionado cumple satisfactoriamente con los supuestos estadísticos de normalidad, homocedasticidad e independencia de los residuales. En general, estos resultados validan el ajuste realizado y permiten continuar con el análisis de la superficie de respuesta y la trayectoria de optimización del proceso de filtración.

---

## Cinco puntos en la dirección de máximo ascenso utilizando un paso de 0.3 en el factor de mayor influencia

La trayectoria de máximo ascenso permite identificar la dirección en la cual se espera que la respuesta (tiempo de filtración) aumente con mayor rapidez a partir del centro del diseño $(0, 0)$.

El modelo completo de segundo orden seleccionado es:

$$
\hat{Y} = 41.2000 - 1.9697 x_1 + 1.4571 x_2 + 4.2125 x_1^2 + 3.0875 x_2^2 + 6.0000 x_1 x_2
$$

Para determinar la dirección inicial de ascenso se utilizan los coeficientes lineales del modelo:

$$
b_1 = -1.9697
$$

$$
b_2 = 1.4571
$$

Se comparan sus magnitudes absolutas para identificar el factor de mayor influencia lineal:

$$
|b_1| = |-1.9697| = 1.9697
$$

$$
|b_2| = |1.4571| = 1.4571
$$

Como:

$$
1.9697 > 1.4571
$$

El factor de mayor influencia lineal es la **Temperatura ($x_1$)**. Dado que su coeficiente lineal es negativo ($b_1 = -1.9697$), para incrementar la variable respuesta en la dirección de máximo ascenso se debe disminuir el nivel de temperatura, estableciendo un paso codificado de:

$$
\Delta x_1 = -0.3
$$

La relación proporcional entre los incrementos de los factores se obtiene mediante:

$$
\frac{\Delta x_2}{\Delta x_1} = \frac{b_2}{b_1}
$$

Despejando $\Delta x_2$:

$$
\Delta x_2 = \Delta x_1 \left(\frac{b_2}{b_1}\right)
$$

Sustituyendo los valores obtenidos:

$$
\Delta x_2 = -0.3 \left(\frac{1.4571}{-1.9697}\right)
$$

Por lo tanto:

$$
\Delta x_2 = 0.2219
$$

```r
# Extraer coeficientes del modelo seleccionado (modelo3)
b = coef(modelo3)
print(b)

b1 = as.numeric(b[2])
b2 = as.numeric(b[3])

if (any(!is.finite(c(b1, b2)))) {
  stop("Error: los coeficientes del modelo no son validos.")
}

cat("Coeficiente lineal de Temperatura (b1):", b1, "\n")
cat("Coeficiente lineal de Presion (b2):", b2, "\n")

# Determinar el factor de mayor influencia lineal y calcular los pasos
if (abs(b1) >= abs(b2)) {
  paso1 = 0.3 * sign(b1)
  paso2 = 0.3 * b2 / abs(b1)
} else {
  paso2 = 0.3 * sign(b2)
  paso1 = 0.3 * b1 / abs(b2)
}

cat("Paso en Temperatura codificada (Delta x1):", paso1, "\n")
cat("Paso en Presion codificada (Delta x2):", paso2, "\n")
```

---

#### Cálculo de los cinco puntos de la trayectoria

Los puntos codificados a lo largo de la trayectoria de máximo ascenso se determinan mediante:

$$
x_{1,k} = -0.3\,k
$$

$$
x_{2,k} = 0.2219\,k
$$

Donde $k = 1, 2, 3, 4, 5$.

*(Nota: Dado que en el enunciado del Ejercicio 6 el ingeniero químico reportó las observaciones directamente en escala codificada $x_1$ y $x_2$ sin especificar las unidades físicas originales de temperatura y presión, las coordenadas se expresan en variables codificadas y se sustituyen directamente en el modelo ajustado).*

**Cinco puntos de la trayectoria de máximo ascenso y tiempos de filtración estimados**

| Punto ($k$) | Temperatura codificada ($x_1$) | Presión codificada ($x_2$) | Tiempo de filtración estimado ($\hat{Y}$) |
| --- | --- | --- | --- |
| 1 | -0.3 | 0.2219 | 42.2458 |
| 2 | -0.6 | 0.4439 | 43.7810 |
| 3 | -0.9 | 0.6658 | 45.8056 |
| 4 | -1.2 | 0.8877 | 48.3196 |
| 5 | -1.5 | 1.1096 | 51.3230 |
|  |  |  |  |

```r
# Calcular los 5 puntos en la direccion de maximo ascenso
k = 1:5
x1_nuevo = k * paso1
x2_nuevo = k * paso2

nuevos = data.frame(
  x1 = x1_nuevo,
  x2 = x2_nuevo
)
# Predecir el tiempo de filtracion con el modelo de segundo orden
tiempo_estimado = predict(modelo3, newdata = nuevos)

trayectoria = data.frame(
  Punto = k,
  x1_Temperatura = round(x1_nuevo, 4),
  x2_Presion = round(x2_nuevo, 4),
  Tiempo_estimado = round(as.numeric(tiempo_estimado), 4)
)

print(trayectoria)
```

## Trayectoria de máximo ascenso desde el punto central hacia la región óptima

![image.png](imagenes/image%204.png)

```r
contour(
  modelo3,
  ~ x1 + x2,
  image = TRUE,
  main = "Trayectoria de maximo ascenso",
  xlabs = c("Temperatura codificada (x1)", "Presion codificada (x2)"),
  xlim = range(c(datos$temp_cod, x1_nuevo)),
  ylim = range(c(datos$pres_cod, x2_nuevo))
)

# Punto central (0,0)
points(0, 0, pch = 19, col = "red", cex = 1.3)

# Linea de maximo ascenso
lines(c(0, x1_nuevo), c(0, x2_nuevo), col = "blue", lwd = 2)

# Cinco puntos de la trayectoria
points(x1_nuevo, x2_nuevo, pch = 19, col = "blue", cex = 1.2)

# Numeracion de los puntos
text(x1_nuevo, x2_nuevo, labels = 1:5, pos = 3, col = "blue")
```

---

## Interpretación de los resultados

Se observa que, a medida que disminuye la temperatura codificada ($x_1$) y aumenta la presión codificada ($x_2$) siguiendo la proporción calculada, el tiempo de filtración estimado crece progresivamente desde $41.2000$ en el centro $(0,0)$ hasta $51.3230$ en el quinto paso.

Es importante destacar dos aspectos técnicos de esta trayectoria:

- Los valores de $\hat{Y}$ reportados corresponden a predicciones del modelo ajustado y requieren verificación experimental.
- El punto $5$ ($x_1 = -1.5$) supera ligeramente el límite axial inferior de la región experimental estudiada ($-\sqrt{2} \approx -1.4142$), por lo que constituye una extrapolación que debe validarse con cautela.

---

#### Análisis del punto estacionario

Para determinar si la superficie de respuesta posee un punto estacionario $\mathbf{x}_s = (x_{1s}, x_{2s})^T$ donde el gradiente se anula ($\frac{\partial \hat{Y}}{\partial x_1} = 0$ y $\frac{\partial \hat{Y}}{\partial x_2} = 0$), se plantea la forma matricial del modelo de segundo orden ajustado:

$$
\hat{Y}(\mathbf{x}) = \hat{\beta}_0 + \mathbf{x}^T\mathbf{b} + \mathbf{x}^T\mathbf{B}\mathbf{x}
$$

Donde el vector de efectos lineales $\mathbf{b}$ y la matriz simétrica de efectos cuadráticos $\mathbf{B}$ son:

$$
\mathbf{b} = \begin{pmatrix} -1.9697 \\ 1.4571 \end{pmatrix}, \qquad \mathbf{B} = \begin{pmatrix} 4.2125 & 3.0000 \\ 3.0000 & 3.0875 \end{pmatrix}
$$

Resolviendo el sistema $\mathbf{x}_s = -\frac{1}{2}\mathbf{B}^{-1}\mathbf{b}$ en RStudio mediante la función `canonical(modelo3)`, se obtienen las coordenadas codificadas del punto estacionario:

$$
x_{1s} = 0.8753
$$

$$
x_{2s} = -1.0865
$$

Al evaluar el modelo de segundo orden en estas coordenadas, el tiempo de filtración predicho en el punto estacionario es:

$$
\hat{Y}_s = 39.5463
$$

Dado que tanto $|x_{1s}| = 0.8753 < \sqrt{2}$ como $|x_{2s}| = 1.0865 < \sqrt{2}$, **el punto estacionario se encuentra ubicado dentro de la región experimental** explorada en el Diseño Compuesto Central.

Para clasificar la naturaleza de este punto estacionario, se calculan los valores propios (eigenvalores) de la matriz $\mathbf{B}$:

$$
\lambda_1 = 6.7014
$$

$$
\lambda_2 = 0.5986
$$

Como **ambos valores propios son estrictamente positivos ($\lambda_1 > 0$ y $\lambda_2 > 0$)**, la superficie de respuesta tiene forma de paraboloide elíptico (valle o tazón) con curvas de nivel en forma de elipses concéntricas, lo que confirma que el punto estacionario $(0.8753, -1.0865)$ corresponde a un **mínimo local verdadero** donde el tiempo de filtración alcanza su valor más bajo ($\hat{Y}_s = 39.5463$).

---

### Explicar qué se hace después con los puntos encontrados

Después de determinar los cinco puntos en la dirección de máximo ascenso (y de haber localizado el punto estacionario mediante el modelo de segundo orden), se debe continuar con una fase de validación y refinamiento experimental:

1. **Realizar corridas experimentales de confirmación:**
Se deben ejecutar nuevos ensayos físicos en el proceso de filtración bajo las condiciones de temperatura ($x_1$) y presión ($x_2$) correspondientes a los puntos encontrados en la trayectoria (incorporando réplicas para estimar el error experimental puro).
2. **Medir el tiempo de filtración real:**
En cada nueva corrida experimental se registra el tiempo de filtración observado ($Y$) para contrastarlo con el comportamiento teórico.
3. **Comparar los valores observados con las predicciones del modelo:**
Se evalúa la concordancia entre los tiempos reales medidos y los tiempos estimados ($\hat{Y}$), prestando especial atención al punto $5$ ($x_1 = -1.5$), ya que al ubicarse ligeramente fuera del radio axial ($\alpha = 1.4142$) constituye una extrapolación.
4. **Identificar el comportamiento de la respuesta a lo largo de la ruta:**
Se observa hasta qué paso el tiempo de filtración continúa incrementándose de acuerdo con el objetivo del estudio (o, si el objetivo operativo del ingeniero químico es reducir el tiempo de filtración para aumentar la productividad, se verifica experimentalmente el punto mínimo hallado en $\mathbf{x}_s = (0.8753, -1.0865)$).
5. **Definir una nueva región experimental si se requiere mayor precisión:**
En caso de que la trayectoria de máximo ascenso conduzca hacia una zona promisoria fuera de la región actual donde la respuesta comience a estabilizarse o curvarse, se plantea un nuevo Diseño Compuesto Central (CCD) centrado alrededor del mejor punto encontrado para modelar localmente su curvatura.

Los puntos obtenidos en la trayectoria de máximo ascenso no representan por sí mismos condiciones óptimas definitivas garantizadas, sino una guía direccional fundamentada estadísticamente para orientar la experimentación hacia zonas de mayor respuesta. Asimismo, dado que ya se dispone de un modelo de segundo orden válido con un mínimo local interior en $(0.8753, -1.0865)$, la etapa siguiente consiste en realizar corridas de confirmación experimental tanto en los puntos de interés de la trayectoria como en el punto estacionario para validar el desempeño real del proceso de filtración.

---

## Conclusiones generales

1. El diseño experimental empleado corresponde a un Diseño Compuesto Central (CCD) rotable para $k = 2$ factores (temperatura $x_1$ y presión $x_2$) con $N = 13$ corridas: cuatro puntos factoriales, cuatro puntos axiales a distancia $\alpha = \sqrt{2}$ y cinco réplicas en el punto central $(0,0)$.
2. Mediante comparación secuencial por análisis de varianza (ANOVA), se demostró que el **modelo completo de segundo orden** es el más adecuado para describir el tiempo de filtración, cuya ecuación ajustada es:
    
    $$
    \hat{Y} = 41.2000 - 1.9697 x_1 + 1.4571 x_2 + 4.2125 x_1^2 + 3.0875 x_2^2 + 6.0000 x_1 x_2
    $$
    
3. El modelo seleccionado explica el $92.55\%$ de la variabilidad total del proceso ($R_{\text{ajustado}}^2 = 87.24\%$), es globalmente significativo ($F = 17.400$, $p = 0.00080$) y no presenta falta de ajuste significativa ($F = 1.138$, $p = 0.4351 > 0.05$).
4. La validación diagnóstica confirmó el cumplimiento de los supuestos del modelo de regresión al nivel de significancia del $5\%$: normalidad de los errores mediante Shapiro-Wilk ($p = 0.1496$), homogeneidad de varianzas mediante Breusch-Pagan ($p = 0.1691$) e independencia mediante Durbin-Watson ($p = 0.3547$).
5. El análisis canónico reveló que la superficie de respuesta tiene forma de paraboloide elíptico ($\lambda_1 = 6.7014 > 0$, $\lambda_2 = 0.5986 > 0$) con un punto estacionario correspondiente a un **mínimo local** dentro de la región experimental en $(x_{1s}, x_{2s}) = (0.8753, -1.0865)$, donde se estima un tiempo mínimo de filtración de $\hat{Y}_s = 39.5463$.
6. La temperatura ($x_1$) presentó el mayor efecto lineal absoluto ($|b_1| = 1.9697$), permitiendo trazar cinco puntos en la dirección de máximo ascenso con paso $\Delta x_1 = -0.3$ y $\Delta x_2 = 0.2219$, los cuales incrementan el tiempo estimado desde $41.2000$ hasta $51.3230$ y sirven de base para la etapa de confirmación experimental.

---

# **Metodología de Superficies de Respuesta: Análisis de un proceso de anodizado de aluminio**

## Introducción

El propósito del análisis es estudiar cómo las condiciones de operación influyen en el espesor de la capa anodizada, ajustar un modelo estadístico que represente el comportamiento del proceso y evaluar la relación existente entre los factores experimentales y la variable respuesta.

Asimismo, se busca analizar la significancia de los factores, verificar la bondad de ajuste del modelo y validar el cumplimiento de los supuestos estadísticos correspondientes. A partir de estos resultados, se pretende comprender el comportamiento del proceso y establecer las condiciones que permitan mejorar las características del recubrimiento obtenido.

Todo el procesamiento computacional y la generación de resultados se realizan en **RStudio**, empleando herramientas estadísticas para el ajuste y análisis de modelos de superficies de respuesta.

### Ejercicio 4 —Pagina 578 — Capitulo 12  Proceso de anodizado de artículos de aluminio

**Enunciado:**

En una empresa dedicada a anodizar artículos de aluminio, como baterías de cocina, el proceso de anodizado se lleva a cabo mediante una solución a base de ácidos sulfúrico, cítrico y bórico, además de dicromato de aluminio.

Durante el proceso se controlan diferentes variables operativas, entre ellas el pH de la solución, la temperatura, la corriente y el tiempo de permanencia. Debido al poco grosor de la capa anodizada, se han presentado quejas relacionadas con la baja resistencia y durabilidad del producto.

Con el propósito de estudiar esta problemática, se decide realizar un experimento para analizar la relación entre el **pH de la solución** y la **temperatura del proceso** con respecto al **espesor del anodizado**. Los datos experimentales obtenidos se presentan en la siguiente tabla:

| **Corrida** | **pH (x1)** | **Temperatura (x2)** | **Espesor del anodizado (y)** |
| --- | --- | --- | --- |
| 1 | 1.2 | −8 | 9 |
| 2 | 1.8 | −8 | 14 |
| 3 | 1.2 | 8 | 10 |
| 4 | 1.8 | 8 | 19 |
| 5 | 1.2 | −8 | 8 |
| 6 | 1.8 | −8 | 12 |
| 7 | 1.2 | 8 | 11 |
| 8 | 1.8 | 8 | 20 |
| 9 | 1.5 | 0 | 14 |
| 10 | 1.5 | 0 | 13 |

---

## Descripción del problema y datos

Una empresa dedicada al tratamiento superficial de artículos de aluminio requiere estudiar el comportamiento de su proceso de anodizado, debido a que se han identificado problemas relacionados con el reducido espesor de la capa protectora, lo cual afecta directamente la resistencia y durabilidad de los productos terminados.

Para analizar esta situación se consideran dos factores experimentales:

- X1: pH de la solución utilizada durante el proceso de anodizado.
- X2: Temperatura del proceso de anodizado.

La variable respuesta corresponde al espesor de la capa anodizada, representado mediante Y.

En este estudio se dispone de un total de **diez observaciones experimentales (N=10)**, en las cuales se evalúan diferentes combinaciones de los niveles de pH y temperatura. Los valores experimentales del pH corresponden a 1.2, 1.5 y 1.8, mientras que las temperaturas evaluadas son −8, 0 y 8.

La distribución de los experimentos contempla cuatro combinaciones de los niveles extremos de los factores: (1.2,−8), (1.8,−8), (1.2,8) y (1.8,8), cada una con dos observaciones experimentales. Adicionalmente, se presentan dos observaciones en la condición central, correspondiente a la combinación (1.5,0).

Esta distribución permite estudiar el comportamiento del espesor del anodizado frente a los cambios en las condiciones de operación, considerando tanto las combinaciones de los niveles experimentales como las observaciones realizadas en el punto central.

El análisis mediante la metodología de superficies de respuesta permitirá representar estadísticamente la relación entre los factores estudiados y el espesor del recubrimiento, con el propósito de comprender su comportamiento y aportar información que contribuya al mejoramiento de la calidad del proceso de anodizado.

Se observa que los niveles factoriales son:

- pH bajo = 1.2
- pH alto = 1.8
- Temperatura baja = −8
- Temperatura alta = 8

Además, se tienen dos observaciones en el punto central:

- pH = 1.5
- Temperatura = 0

Esto permite evaluar no solamente los efectos de los factores, sino también si existe evidencia de curvatura o falta de ajuste.

```jsx
install.packages(c("rsm", "lmtest"))
library(rsm)
library(lmtest)

# Ingreso de datos experimentales
datos = data.frame(
  pH = c(1.2, 1.8, 1.2, 1.8, 1.2, 1.8, 1.2, 1.8, 1.5, 1.5),
  temperatura = c(-8, -8, 8, 8, -8, -8, 8, 8, 0, 0),
  espesor = c(9, 14, 10, 19, 8, 12, 11, 20, 14, 13)
)

# Codificación de los factores
datos$x1 = (datos$pH - 1.5) / 0.3
datos$x2 = datos$temperatura / 8

print(datos)
```

## Codificación de los factores

Antes de ajustar cualquier modelo estadístico, es necesario transformar los factores desde sus unidades físicas naturales ($\xi_i$) hacia variables codificadas adimensionales ($x_i$). Esta estandarización elimina el efecto de las distintas escalas de medición y permite comparar directamente la magnitud del impacto de cada variable dentro de una región común donde el nivel bajo corresponde a $-1$, el centro a $0$ y el nivel alto a $+1$.De manera general, la relación entre cualquier variable natural y su versión codificada se establece mediante la transformación lineal:$x_i = \frac{\xi_i - \xi_{i0}}{\Delta \xi_i}$Donde $\xi_{i0}$ representa el valor ubicado justo en el centro de la región experimental y $\Delta \xi_i$ corresponde a la mitad de la distancia (semirrango) entre los niveles bajo y alto de la porción factorial.

Esto facilita la construcción e interpretación del modelo.

Para el pH:
• Punto central: pH₀ = (1.2 + 1.8) / 2 = 1.5
• Distancia del centro a los extremos: ΔpH = (1.8 − 1.2) / 2 = 0.3
• Variable codificada: x₁ = (pH − 1.5) / 0.3

Para la temperatura:
• Punto central: T₀ = (−8 + 8) / 2 = 0
• Distancia del centro a los extremos: ΔT = (8 − (−8)) / 2 = 8
• Variable codificada: x₂ = T / 8

Con esta transformación:
• x₁ = −1 corresponde a pH = 1.2
• x₁ = 0 corresponde a pH = 1.5
• x₁ = 1 corresponde a pH = 1.8

- x₂ = −1 corresponde a T = −8
• x₂ = 0 corresponde a T = 0
• x₂ = 1 corresponde a T = 8

Ahora se agregan las variables codificadas al conjunto de datos.

```r
# Codificación del pH

datos$x1 = (datos$pH - 1.5) / 0.3

# Codificación de la temperatura

datos$x2 = datos$temperatura / 8

# Mostrar los datos

datos
```

La tabla resultante contiene ahora las variables originales y las variables codificadas:

| pH | Temperatura | Espesor | x₁ | x₂ |
| --- | --- | --- | --- | --- |
| 1.2 | -8 | 9 | -1 | -1 |
| 1.8 | -8 | 14 | 1 | -1 |
| 1.2 | 8 | 10 | -1 | 1 |
| 1.8 | 8 | 19 | 1 | 1 |
| 1.2 | -8 | 8 | -1 | -1 |
| 1.8 | -8 | 12 | 1 | -1 |
| 1.2 | 8 | 11 | -1 | 1 |
| 1.8 | 8 | 20 | 1 | 1 |
| 1.5 | 0 | 14 | 0 | 0 |
| 1.5 | 0 | 13 | 0 | 0 |

## Modelo De Primer Orden

Para comenzar el análisis se considera un modelo que contiene los efectos principales y la interacción entre los factores.

La forma general del modelo es:

Ecuación del modelo de regresión:
ŷ = β₀ + β₁x₁ + β₂x₂ + β₁₂x₁x₂

Donde:
• ŷ: espesor estimado
• β₀: intercepto (respuesta promedio en el punto central)
• β₁: efecto principal del pH
• β₂: efecto principal de la temperatura
• β₁₂: efecto de la interacción entre ambos factores
• x₁: pH codificado
• x₂: temperatura codificada

Importancia de la interacción:
El término x₁x₂ es clave porque permite evaluar si el impacto del pH sobre el espesor depende del nivel de temperatura (o viceversa).

Ajuste y comparación de los modelos:

1. Modelo de efectos principales:
ŷ = β₀ + β₁x₁ + β₂x₂
2. Modelo completo (con interacción):
ŷ = β₀ + β₁x₁ + β₂x₂ + β₁₂x₁x₂

Al contrastar ambos ajustes se puede comprobar si el término de interacción aporta información estadísticamente significativa para explicar el comportamiento del espesor.

```r
# Modelo con efectos principales

modelo_1 <- lm(
  espesor ~ x1 + x2,
  data = datos
)

# Modelo con interacción

modelo_2 <- lm(
  espesor ~ x1 * x2,
  data = datos
)

# Resumen de los modelos

summary(modelo_1)

summary(modelo_2)
```

## **Prueba de significancia de la interacción**

Para determinar si la interacción debe permanecer en el modelo se comparan los dos modelos.

Las hipótesis son:

H₀: β₁₂ = 0

H₁: β₁₂ ≠ 0

Si el valor p es menor que 0.05, existe evidencia para afirmar que la interacción es significativa.

```jsx
anova(modelo_1, modelo_2)
```

El resultado de la comparación es:

- F = 13.135
- p = 0.01104

Como:

p = 0.01104 < 0.05

se rechaza H₀.

### Conclusion

La interacción entre el pH y la temperatura es estadísticamente significativa.

Por lo tanto, el modelo debe conservar el término x₁x₂.

## **Modelo seleccionado**

El modelo ajustado que incluye la interacción es:

ŷ = 13 + 3.375x₁ + 2.125x₂ + 1.125x₁x₂

Este será el modelo utilizado para el resto del análisis.

```jsx
# Coeficientes del modelo

coef(modelo_2)

summary(modelo_2)
```

# Interpretación de los coeficientes

## Intercepto

Interpretación del intercepto:
β₀ = 13

Este valor representa el espesor promedio estimado cuando ambos factores se encuentran en el punto central del diseño experimental:
• Variables codificadas: x₁ = 0 y x₂ = 0
• Valores naturales: pH = 1.5 y Temperatura = 0

---

## Efecto del pH

Interpretación del coeficiente del pH:
β₁ = 3.375

Este resultado indica que el pH ejerce un efecto positivo y directo sobre el espesor dentro de la región experimental evaluada; es decir, a medida que aumenta el pH, el espesor tiende a incrementarse.

---

## Efecto de la temperatura

El coeficiente de la temperatura es:

β₂ = 2.125

También es positivo, por lo que el aumento de la temperatura contribuye a incrementar el espesor dentro de la región experimental.

---

## Interacción

Interpretación del coeficiente de interacción:
β₁₂ = 1.125

Este valor demuestra que el impacto de un factor sobre el espesor está condicionado por el nivel en el que se encuentre el otro. En consecuencia, ambos factores actúan de forma conjunta y no es suficiente evaluar el pH y la temperatura por separado.

## Evaluación del ajuste del modelo

Para medir la capacidad del modelo para representar los datos experimentales, se analiza el coeficiente de determinación (R²):

- Coeficiente de determinación: R² = 0.9674
Indica que el modelo logra explicar aproximadamente el 96.74 % de la variabilidad total observada en el espesor.
- Coeficiente de determinación ajustado: R² ajustado = 0.9511
Al mantenerse en un nivel elevado, confirma que el modelo conserva un sólido poder explicativo incluso tras penalizar por la cantidad de parámetros incorporados.

```r
# Resumen del modelo

resumen = summary(modelo_2)

# R cuadrado

R2 = resumen$r.squared

# R cuadrado ajustado

R2_aj = resumen$adj.r.squared

cat("R2 =", R2, "\n")

cat("R2 ajustado =", R2_aj, "\n")
```

## **Significancia global del modelo**

Significancia global del modelo (Prueba F)

Para verificar la validez estadística del modelo en su conjunto, se plantean las siguientes hipótesis:
• Hipótesis nula (H₀): β₁ = β₂ = β₁₂ = 0 (ningún efecto es significativo)
• Hipótesis alternativa (H₁): al menos uno de los coeficientes es distinto de cero

Resultados del análisis de varianza (ANOVA):
• Estadístico de prueba: F = 59.4054
• Valor p: p = 7.465 × 10⁻⁵

Criterio de decisión:
Dado que p < 0.05, se rechaza la hipótesis nula (H₀).

## Conclusión:

El modelo completo es estadísticamente significativo. Existe evidencia suficiente para confirmar que el pH, la temperatura y la interacción entre ambos explican de manera relevante la variación del espesor.

```jsx
anova(modelo_2)
```

## **Prueba de falta de ajuste**

Prueba de falta de ajuste (Lack of Fit)

Una vez seleccionado el modelo, es indispensable verificar si la estructura matemática elegida describe fielmente el comportamiento de los datos. Para ello, la prueba de falta de ajuste descompone el error residual en dos fuentes:
• Error puro (variabilidad inherente a las réplicas)
• Falta de ajuste (desviación debida a la forma del modelo)

Planteamiento de hipótesis:
• Hipótesis nula (H₀): el modelo ajusta adecuadamente (no existe falta de ajuste)
• Hipótesis alternativa (H₁): el modelo no ajusta adecuadamente (existe falta de ajuste)

Resultados obtenidos:
• Estadístico de prueba: F = 0.78125
• Valor p: p = 0.4172

Criterio de decisión:
Dado que p = 0.4172 > 0.05, no se rechaza la hipótesis nula (H₀).

Conclusión:
No existe evidencia estadística suficiente para indicar que el modelo presente falta de ajuste. En consecuencia, la ecuación seleccionada es adecuada para representar y predecir los datos dentro de la región experimental evaluada.

## **Cálculo de la falta de ajuste en R**

Para realizar la prueba se utiliza la información de las réplicas existentes en cada combinación de factores.

```r
# Residuos del modelo

residuos = residuals(modelo_2)

# Agrupar las observaciones según cada combinación
# de pH y temperatura

grupos = split(
  datos$espesor,
  interaction(datos$pH, datos$temperatura)
)

# Número de tratamientos

m = length(grupos)

# Número de parámetros estimados

p = length(coef(modelo_2))

# Suma de cuadrados del error puro

SC_error_puro = sum(
  sapply(grupos, function(z) {
    sum((z - mean(z))^2)
  })
)

# Grados de libertad del error puro

gl_error_puro = nrow(datos) - m

# Suma de cuadrados residual

SC_residual = sum(residuos^2)

# Suma de cuadrados de falta de ajuste

SC_falta_ajuste =
  SC_residual - SC_error_puro

# Grados de libertad de la falta de ajuste

gl_falta_ajuste = m - p

# Cuadrado medio de falta de ajuste

CM_falta_ajuste =
  SC_falta_ajuste / gl_falta_ajuste

# Cuadrado medio del error puro

CM_error_puro =
  SC_error_puro / gl_error_puro

# Estadístico F

F_falta_ajuste =
  CM_falta_ajuste / CM_error_puro

# Valor p

p_falta_ajuste = pf(
  F_falta_ajuste,
  gl_falta_ajuste,
  gl_error_puro,
  lower.tail = FALSE
)

cat("F =", F_falta_ajuste, "\n")

cat("Valor p =", p_falta_ajuste, "\n")
```

## **Superficie de respuesta**

Una superficie de respuesta permite representar gráficamente la relación entre los factores experimentales y la variable de respuesta.

En este caso se quiere visualizar cómo cambia el espesor cuando se modifican simultáneamente:

- pH.
- Temperatura.

El modelo utilizado es:

ŷ = 13 + 3.375x₁ + 2.125x₂ + 1.125x₁x₂

Como los coeficientes principales son positivos, se espera que la respuesta aumente al desplazarse hacia valores mayores de ambos factores.

Sin embargo, debido a la interacción, el efecto de un factor depende del nivel del otro.

![image.png](imagenes/image%205.png)

![image.png](imagenes/image%206.png)

```r
modelo_rsm <- rsm(
  espesor ~ FO(x1, x2) + TWI(x1, x2),
  data = datos
)

summary(modelo_rsm)

contour(
  modelo_rsm,
  ~ x1 + x2,
  image = TRUE,
  main = "Curvas de nivel del espesor",
  xlabs = c(
    "pH codificado",
    "Temperatura codificada"
  )
)

persp(
  modelo_rsm,
  ~ x1 + x2,
  main = "Superficie de respuesta",
  xlabs = c(
    "pH codificado",
    "Temperatura codificada"
  ),
  zlab = "Espesor",
  theta = 35,
  phi = 25
)
```

## **Interpretación**

Interpretación de la superficie de respuesta

La representación tridimensional permite analizar de manera simultánea el comportamiento de ambos factores y su impacto sobre la variable respuesta:
• La zona de mayor elevación en la superficie corresponde a los valores más altos de espesor.
• La curvatura del gráfico confirma visualmente que la respuesta no depende únicamente de cada factor de forma aislada, sino del efecto combinado entre el pH y la temperatura.

## Validación de los supuestos del modelo

El ajuste de un modelo estadístico no concluye con la estimación de sus parámetros; es indispensable verificar que los residuos satisfagan los supuestos teóricos fundamentales:

1. Normalidad de los residuos
2. Homocedasticidad (varianza constante)
3. Independencia de las observaciones

## Prueba de normalidad de los residuos (Shapiro-Wilk)

Para evaluar si los errores se distribuyen normalmente, se aplica el test de Shapiro-Wilk bajo las siguientes hipótesis:
• Hipótesis nula (H₀): los residuos siguen una distribución normal
• Hipótesis alternativa (H₁): los residuos no siguen una distribución normal

Resultados obtenidos:
• Estadístico de prueba: W = 0.92179
• Valor p: p = 0.3721

Criterio de decisión:
Dado que p = 0.3721 > 0.05, no se rechaza la hipótesis nula (H₀).

### Conclusión:

No existe evidencia estadística suficiente para indicar que los residuos se desvíen de una distribución normal, por lo que el supuesto de normalidad se cumple satisfactoriamente.

```r
# Obtener los residuos

residuos = residuals(modelo_2)

# Prueba de Shapiro-Wilk

shapiro.test(residuos)
```

### **Comprobación de la varianza constante**

Prueba de homocedasticidad (Breusch-Pagan)

Otro requisito fundamental del modelo es que la varianza de los errores permanezca constante a lo largo de todas las observaciones. Para comprobar este supuesto, se aplica la prueba de Breusch-Pagan bajo el siguiente planteamiento:

- Hipótesis nula (H₀): la varianza de los errores es constante (homocedasticidad)
• Hipótesis alternativa (H₁): la varianza de los errores no es constante (heterocedasticidad)

Resultados obtenidos:
• Estadístico de prueba: BP = 5.3879
• Valor p: p = 0.1455

Criterio de decisión:
Dado que p = 0.1455 > 0.05, no se rechaza la hipótesis nula (H₀).

### Conclusion:

No existe evidencia estadística suficiente para indicar que la varianza de los errores cambie entre observaciones, confirmando así el cumplimiento del supuesto de varianza constante.

```r
# Instalar si es necesario

install.packages("lmtest")

# Cargar paquete

library(lmtest)

# Prueba de Breusch-Pagan

bptest(modelo_2)
```

## **Gráficos de diagnóstico**

Además de las pruebas estadísticas, es importante revisar gráficamente el comportamiento de los residuos.

Los gráficos permiten detectar posibles problemas como:

- patrones en los residuos;
- cambios en la variabilidad;
- desviaciones de la normalidad;
- observaciones potencialmente influyentes.

![image.png](imagenes/image%207.png)

```r
par(mfrow = c(2, 2))

plot(modelo_2)

par(mfrow = c(1, 1))
```

## **Residuos en orden experimental**

También se puede representar el residuo correspondiente a cada observación según el orden en el que fue realizado el experimento.

La finalidad es identificar posibles patrones.

![image.png](imagenes/image%208.png)

```r
residuos = residuals(modelo_2)

plot(
  residuos,
  type = "b",
  pch = 19,
  main = "Residuos en orden experimental",
  xlab = "Orden de observación",
  ylab = "Residuo"
)

abline(
  h = 0,
  lty = 2
)
```

Independencia de los residuos

Se espera que los residuos se distribuyan de manera aleatoria alrededor de cero, sin mostrar tendencias ni patrones sistemáticos evidentes. Asimismo, el cumplimiento de este supuesto está directamente respaldado por la correcta ejecución y aleatorización de las corridas durante el experimento.

## Dirección de máximo ascenso (Steepest Ascent)

Una vez validado el modelo, el siguiente paso consiste en identificar la trayectoria experimental más eficiente para maximizar el espesor. El método de máximo ascenso utiliza la magnitud de los coeficientes lineales para determinar en qué proporción deben ajustarse ambos factores simultáneamente.

Ecuación del modelo ajustado:
ŷ = 13 + 3.375x₁ + 2.125x₂ + 1.125x₁x₂

Identificación del factor base:
• Coeficiente lineal del pH: b₁ = 3.375
• Coeficiente lineal de la temperatura: b₂ = 2.125

Dado que b₁ > b₂ (3.375 > 2.125), el pH ejerce el mayor efecto lineal sobre la respuesta y se selecciona como factor de referencia.

Determinación de los incrementos (pasos)

Se define un tamaño de paso base para el pH codificado:
• Incremento en pH: Δx₁ = 0.3

El incremento proporcional correspondiente para la temperatura codificada (Δx₂) se calcula manteniendo la relación entre los coeficientes lineales:
• Relación de cambio: Δx₂ / Δx₁ = b₂ / b₁
• Despeje: Δx₂ = Δx₁ × (b₂ / b₁)
• Sustitución: Δx₂ = 0.3 × (2.125 / 3.375)
• Resultado: Δx₂ = 0.18889

Vector de dirección de máximo ascenso:
• Δx₁ = 0.30000
• Δx₂ = 0.18889

```r
# Obtener los coeficientes

coeficientes = coef(modelo_2)

b1 = coeficientes["x1"]

b2 = coeficientes["x2"]

# Paso seleccionado para x1

paso_x1 = 0.3

# Paso correspondiente para x2

paso_x2 = paso_x1 * b2 / b1

cat("Paso para x1 =", paso_x1, "\n")

cat("Paso para x2 =", paso_x2, "\n")
```

## Construcción de los cinco puntos

Partiendo del origen o punto central del diseño experimental (x₁ = 0, x₂ = 0), se ejecutan cinco desplazamientos consecutivos siguiendo la dirección de máximo ascenso (Δx₁ = 0.30000, Δx₂ = 0.18889):

- Punto de partida (Paso 0): x₁ = 0.00000, x₂ = 0.00000
• Paso 1: x₁ = 0.30000, x₂ = 0.18889
• Paso 2: x₁ = 0.60000, x₂ = 0.37778
• Paso 3: x₁ = 0.90000, x₂ = 0.56667
• Paso 4: x₁ = 1.20000, x₂ = 0.75556
• Paso 5: x₁ = 1.50000, x₂ = 0.94444

| Punto | x₁ | x₂ |
| --- | --- | --- |
| 1 | 0.3000 | 0.1889 |
| 2 | 0.6000 | 0.3778 |
| 3 | 0.9000 | 0.5667 |
| 4 | 1.2000 | 0.7556 |
| 5 | 1.5000 | 0.9444 |

```r
# Número de pasos

k = 1:5

# Factores codificados

x1_nuevos = k * paso_x1

x2_nuevos = k * paso_x2

# Crear tabla

puntos_codificados = data.frame(
  Punto = k,
  x1 = x1_nuevos,
  x2 = x2_nuevos
)

puntos_codificados
```

## **Conversión de los puntos a unidades originales**

Los puntos obtenidos anteriormente están expresados en variables codificadas. Para convertirlos nuevamente a sus unidades originales, se aplican las ecuaciones inversas:

- Para el pH: pH = 1.5 + 0.3x₁
• Para la temperatura: T = 8x₂

```r
# Conversión del pH

pH_nuevo = 1.5 + 0.3 * x1_nuevos

# Conversión de la temperatura

temperatura_nueva = 8 * x2_nuevos

# Crear tabla

trayectoria = data.frame(
  Punto = k,
  x1 = x1_nuevos,
  x2 = x2_nuevos,
  pH = pH_nuevo,
  Temperatura = temperatura_nueva
)

trayectoria
```

## Cinco puntos de la trayectoria

Los cinco puntos obtenidos son:

| Punto | x₁ | x₂ | pH | Temperatura |
| --- | --- | --- | --- | --- |
| 1 | 0.3000 | 0.1889 | 1.5900 | 1.5111 |
| 2 | 0.6000 | 0.3778 | 1.6800 | 3.0222 |
| 3 | 0.9000 | 0.5667 | 1.7700 | 4.5333 |
| 4 | 1.2000 | 0.7556 | 1.8600 | 6.0444 |
| 5 | 1.5000 | 0.9444 | 1.9500 | 7.5556 |
|  |  |  |  |  |

## **Predicción del espesor**

Una vez encontrados los cinco puntos, se emplea el modelo ajustado para estimar el espesor esperado en cada uno:

ŷ = 13 + 3.375x₁ + 2.125x₂ + 1.125x₁x₂

Cabe destacar que estas predicciones corresponden a valores estimados por el modelo y no reemplazan las mediciones experimentales.

```r
# Crear los nuevos puntos

nuevos_puntos = data.frame(
  x1 = x1_nuevos,
  x2 = x2_nuevos
)

# Obtener las predicciones

espesor_estimado <- predict(
  modelo_2,
  newdata = nuevos_puntos
)

# Agregar las predicciones

trayectoria$Espesor_estimado =
  as.numeric(espesor_estimado)

trayectoria
```

---

## Espesor estimado en cada punto

| Punto | pH | Temperatura | Espesor estimado |
| --- | --- | --- | --- |
| 1 | 1.5900 | 1.5111 | 14.4776 |
| 2 | 1.6800 | 3.0222 | 16.0828 |
| 3 | 1.7700 | 4.5333 | 17.8154 |
| 4 | 1.8600 | 6.0444 | 19.6756 |
| 5 | 1.9500 | 7.5556 | 21.6632 |

Se observa una tendencia creciente en la respuesta estimada:

14.4776 → 16.0828 → 17.8154 → 19.6756 → 21.6632

Por lo tanto, dentro de la trayectoria propuesta, el modelo predice un incremento progresivo del espesor.

## **Representación de la trayectoria**

![image.png](imagenes/image%209.png)

```r
# Curvas de nivel

contour(
  modelo_rsm,
  ~ x1 + x2,
  image = TRUE,
  main = "Dirección de máximo ascenso",
  xlabs = c(
    "pH codificado",
    "Temperatura codificada"
  )
)

# Punto central
# x1 = 0 y x2 = 0

points(
  0,
  0,
  pch = 19,
  cex = 1.3
)

# Trayectoria de máximo ascenso

lines(
  c(0, x1_nuevos),
  c(0, x2_nuevos),
  lwd = 2
)

# Puntos de la trayectoria

points(
  x1_nuevos,
  x2_nuevos,
  pch = 19,
  cex = 1.1
)

# Numeración de los puntos

text(
  x1_nuevos,
  x2_nuevos,
  labels = 1:5,
  pos = 3
)
```

---

## Interpretación de la dirección de máximo ascenso

La trayectoria comienza en el punto central (pH = 1.5, T = 0), a partir del cual se incrementan simultáneamente el pH y la temperatura. De acuerdo con el modelo, esta dirección genera valores cada vez mayores de espesor:

- Punto 1: espesor estimado de ŷ₁ = 14.48
• Punto 5: espesor estimado de ŷ₅ = 21.66

Por lo tanto, el modelo indica que la respuesta continúa aumentando a lo largo de esta trayectoria.

Consideración sobre el rango experimental:
El diseño original utilizó los límites:
• 1.2 ≤ pH ≤ 1.8
• −8 ≤ T ≤ 8

Dado que los últimos puntos de la trayectoria alcanzan un pH = 1.95, algunos de los puntos propuestos salen de la región experimental original. Esto significa que dichas predicciones constituyen una extrapolación y deben comprobarse experimentalmente antes de adoptarse como condiciones óptimas.

## **¿Qué se hace después de encontrar los cinco puntos?**

Los puntos de máximo ascenso no representan directamente el óptimo final del proceso; su función es desplazar el experimento hacia una región donde la respuesta sea mayor.

El procedimiento posterior es el siguiente:

1. Realizar los nuevos experimentos
Ejecutar experimentalmente las condiciones correspondientes a los puntos de la trayectoria.
2. Medir el espesor real
Registrar el espesor obtenido experimentalmente para cada combinación de pH y temperatura.
3. Comparar los valores
Contrastar los espesores observados con los valores predichos por el modelo.
4. Identificar el comportamiento de la respuesta
• Si el espesor continúa aumentando: se sigue avanzando en la dirección de máximo ascenso.
• Si el espesor comienza a disminuir: indica que el proceso se aproxima a la región donde se ubica el máximo.
5. Establecer una nueva región experimental
Una vez localizada una zona con respuesta elevada, se plantea un nuevo diseño alrededor de esa región.
6. Ajustar un modelo de segundo orden
En esta nueva región conviene incorporar términos cuadráticos mediante la siguiente estructura:
ŷ = β₀ + β₁x₁ + β₂x₂ + β₁₂x₁x₂ + β₁₁x₁² + β₂₂x₂²
    
    Este modelo permite capturar la curvatura de la superficie para determinar con mayor precisión si existe un máximo y localizar las condiciones óptimas del proceso.
    

## **Conclusiones**

Conclusiones generales del estudio

A partir del experimento realizado, se evaluó el efecto del pH y la temperatura sobre el espesor del anodizado mediante la metodología de superficies de respuesta (RSM), obteniéndose los siguientes hallazgos principales:

1. Selección e importancia de la interacción
Al contrastar el modelo de efectos principales frente al modelo con interacción, se obtuvo:
• Estadístico F = 13.135 | p = 0.01104 (p < 0.05)
Se concluye que la interacción entre el pH y la temperatura es estadísticamente significativa y debe conservarse en el modelo.
2. Modelo ajustado y calidad de ajuste
La ecuación seleccionada para representar el proceso es:
ŷ = 13 + 3.375x₁ + 2.125x₂ + 1.125x₁x₂
• Capacidad explicativa: R² = 0.9674 (el modelo explica aproximadamente el 96.74 % de la variabilidad observada en el espesor).
• Prueba de falta de ajuste: p = 0.4172 (> 0.05), lo que confirma que la forma matemática del modelo representa adecuadamente los datos.
3. Validación de supuestos estadísticos
El análisis de residuos no evidenció violaciones a los supuestos del modelo:
• Normalidad (Shapiro-Wilk): p = 0.3721 (> 0.05)
• Homocedasticidad (Breusch-Pagan): p = 0.1455 (> 0.05)
4. Trayectoria de máximo ascenso y proyección
Tomando el pH como factor de referencia por presentar el mayor efecto lineal (3.375 > 2.125), se determinó la dirección de máximo ascenso:
• Incrementos codificados: Δx₁ = 0.3000 y Δx₂ = 0.1889
• A lo largo de los cinco puntos proyectados en esta ruta, el espesor estimado aumenta progresivamente desde aproximadamente 14.48 hasta 21.66, confirmando una trayectoria favorable hacia mayores espesores.
5. Recomendaciones y siguientes pasos
• Validación experimental: Dado que los últimos puntos de la trayectoria superan los límites del diseño original (extrapolación), es indispensable verificar estas predicciones mediante nuevas corridas experimentales.
• Optimización de segundo orden: Una vez confirmada experimentalmente la región de mayor respuesta, se recomienda plantear un nuevo diseño alrededor de dicha zona y ajustar un modelo de segundo orden (con términos cuadráticos) para capturar la curvatura de la superficie y determinar las condiciones óptimas del proceso.

### 📚 Referencia Bibliográfica

- **Edición 2020 (2.ª ed.):** Melo Martínez, Ó. O., López Pérez, L. A., & Melo Martínez, S. E. (2020). *Diseño de experimentos: métodos y aplicaciones* (2.ª ed.). Editorial Universidad Nacional de Colombia.