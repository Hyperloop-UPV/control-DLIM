# Modelado del DLIM H8 (pod Kénos)

Este documento explica, desde cero, cómo se ha construido y validado el modelo matemático del motor lineal del pod **Kénos** de Hyperloop UPV (subsistema de control). Está pensado para quien entra nuevo al subsistema: se supone que sabes qué es un motor eléctrico, pero no que conoces los motores lineales, el modelo de Duncan ni las transformadas dq.

**Orden de lectura:** contexto → modelo → datos → identificación → validación → limitaciones → pendientes.

### Cómo leer las marcas

| Marca | Significado |
|---|---|
| **[SUPUESTO]** | Hipótesis tomada a propósito porque los datos no permiten determinar el valor. |
| **[SIN CONFIRMAR]** | Dato que se usa pero cuyo origen o valor no se ha verificado. |
| **[CALCULADO FUERA DEL REPO]** | Resultado que no se puede reproducir todavía con ningún script del repositorio. |

---

## Índice

1. [Contexto del proyecto](#1-contexto-del-proyecto)
2. [El modelo: Duncan en ejes dq](#2-el-modelo-duncan-en-ejes-dq)
3. [Los datos de partida](#3-los-datos-de-partida-datosdlim_h8xlsx)
4. [Paso 1 — Identificación con el rotor bloqueado](#4-paso-1--identificación-con-el-rotor-bloqueado-s--1)
5. [Paso 2 — Efecto de borde: ajuste de D_ef](#5-paso-2--efecto-de-borde-ajuste-de-d_ef)
6. [Paso 3 — Implementación en Simulink](#6-paso-3--implementación-en-simulink)
7. [Paso 4 — Prueba A: rotor bloqueado](#7-paso-4--prueba-a-rotor-bloqueado-en-simulink)
8. [Paso 5 — Prueba A2: velocidad constante](#8-paso-5--prueba-a2-velocidad-constante-en-lazo-abierto)
9. [Paso 6 — Comportamiento a f_sl alta](#9-paso-6--comportamiento-a-f_sl-alta)
10. [Mapa de figuras](#10-mapa-de-figuras)
11. [Estimaciones adicionales](#11-estimaciones-adicionales-calculado-fuera-del-repo)
12. [Pendientes y preguntas abiertas](#12-pendientes-y-preguntas-abiertas)
13. [Cómo reproducir los resultados](#13-cómo-reproducir-los-resultados)
14. [Bibliografía](#14-bibliografía)
15. [Glosario](#15-glosario)

---

## 1. Contexto del proyecto

### 1.1 Qué es un DLIM

El motor del pod es un **DLIM** (*Double-sided Linear Induction Motor*, motor de inducción lineal de doble cara).

- Un **motor de inducción rotativo** tiene un estátor con bobinas que crea un campo magnético giratorio, y un rotor en el que ese campo induce corrientes. La interacción entre campo y corrientes inducidas produce par.
- Un **motor lineal** es lo mismo, pero "desenrollado": en lugar de girar, el campo **avanza en línea recta**, y en lugar de par se obtiene **fuerza de empuje**.
- En el DLIM hay **dos primarios** (las partes con bobinas, equivalentes al estátor), uno a cada lado de un **raíl de aluminio**. El raíl hace de **secundario** (el equivalente al rotor): en él se inducen las corrientes.

### 1.2 Qué motor se modela

- Motor actual: el **viejo, H8**, el del TFG de Sitges (*"Diseño y validación del sistema de control de un motor doble lineal de inducción..."*).
- Hay un motor nuevo en diseño (H11), pero **todo lo de este documento es del H8**.

### 1.3 Objetivos del trabajo

1. Tener un **modelo matemático** del motor en Simulink que se parezca al motor real.
2. Sacar sus **parámetros** a partir de los datos de simulación por elementos finitos (JMAG).
3. Diseñar un **control IFOC** (control vectorial indirecto, ver [glosario](#15-glosario)) que priorice la **aceleración** sobre la velocidad punta.
4. Estimar la **velocidad máxima** alcanzable en la pista.
5. Dejar el procedimiento **automatizado** para repetirlo con el motor nuevo.

**Motivo:** según el equipo, el control del sistema real anterior no funcionaba correctamente. El TFG usaba tablas (*look-up tables*) sacadas de JMAG en lugar de un modelo físico.

### 1.4 Pista actual (información del equipo de frenos)

- 48 m en total: **0–40 m para acelerar**, **40–48 m para frenar**.
- El equipo de frenos supone una velocidad máxima de **60 km/h** en sus cálculos.
- Los datos de la pista "Atlas" del TFG (30 m, 18 m útiles) están **desactualizados**.

### 1.5 Datos del hardware usados

| Dato | Valor | Origen |
|---|---|---|
| Paso polar τ | 0,114 m | TFG |
| Número de polos | 4 | TFG |
| Longitud física del primario D = 4τ | 0,456 m | Calculada — **[SIN CONFIRMAR]** con el modelo JMAG |
| Masa del pod | 250 kg | Equipo |
| Corriente máxima del inversor | 100 A (pico) | TFG |
| Tensión de bus | 200 V → 115 V de fase (pico) | TFG — también aparece 220 V → 127 V; **[SIN CONFIRMAR]** |
| Rs (resistencia del primario por fase) | 0,387 Ω | TFG — no se sabe cómo se midió; **[SIN CONFIRMAR]** |

> **Paso polar (τ):** distancia que ocupa un polo magnético a lo largo del motor. Es el equivalente lineal del "ángulo de un polo" en un motor rotativo.

---

## 2. El modelo: Duncan en ejes dq

### 2.1 Por qué este modelo

- Como el motor lineal es un rotativo "desenrollado", se puede modelar con las mismas **ecuaciones dq** (ver 2.4) que un motor de inducción rotativo, con un añadido: el **efecto de borde** (*end effect*).
- **Efecto de borde:** un motor rotativo no tiene principio ni fin, pero el primario lineal sí. Cuando un trozo de raíl "nuevo" entra bajo el motor, se inducen en él corrientes que se oponen a la formación del campo, y ese trozo tarda un tiempo en "magnetizarse". Cuanto más rápido va el vehículo, menos tiempo pasa cada trozo de raíl bajo el motor y más se nota el efecto.
- **Modelo de Duncan:** forma sencilla de incluir el efecto de borde en las ecuaciones dq, modificando la inductancia magnetizante y añadiendo una resistencia en función de la velocidad. Se sigue el planteamiento de:
  - Hamedani, P. y Shoulaie, A. (2013), *"Indirect field oriented control of linear induction motors considering the end effects supplied from a cascaded H-bridge inverter with multiband hysteresis modulation"*, PEDSTC 2013 (**ecuaciones 7–14 y 18**).
  - Origen del modelo: Duncan, J. (1983), *"Linear induction motor — equivalent-circuit model"*, IEE Proceedings B, 130(1).
- El modelo de Duncan es para un LIM **de una cara**. Para el DLIM se usa igual, con un parámetro de ajuste (D_ef, [sección 5](#5-paso-2--efecto-de-borde-ajuste-de-d_ef)).

### 2.2 Relaciones básicas

- **Velocidad síncrona** (velocidad a la que avanza el campo):

  ```
  v_s = 2·τ·f
  ```

  En un periodo eléctrico el campo avanza un par de polos (2τ). Referencias: Boldea y Nasar, *Linear Electric Actuators and Generators*; tesis de Alwash (Imperial College, 1972).

- **Deslizamiento** (*slip*): cuánto más lento que el campo va el vehículo, en tanto por uno.

  ```
  s = (v_s − v) / v_s
  ```

  s = 1 → vehículo parado. s = 0 → vehículo a la velocidad del campo (no hay fuerza).

- **Frecuencia de deslizamiento** (la que "ve" el raíl):

  ```
  f_sl = s·f = (v_s − v)/(2τ)
  ```

  Equivalente en pulsaciones: `ω_sl = ω_e − ω_r`, con `ω_r = π·v/τ`.

- **f frente a f_sl — importante:**
  - **f** es la frecuencia del inversor (de las corrientes del primario).
  - **f_sl** es la frecuencia de las corrientes inducidas en el raíl.
  - **Solo coinciden con el vehículo parado.** El comportamiento del raíl depende de **f_sl**, no de f.

### 2.3 Efecto de borde de Duncan

```
Q    = D·Rr / (Lr·v)        (Lr = Lm0 + Llr)
f(Q) = (1 − e^(−Q)) / Q
Lme  = Lm0·(1 − f(Q))       inductancia magnetizante efectiva
Rme  = Rr·f(Q)              resistencia extra del efecto de borde (en el diagrama de Simulink se llama Rf)
```

- **Interpretación de Q:** `Q = (D/v)/Tr`, es decir, el tiempo que un trozo de raíl pasa bajo el motor (D/v) dividido entre lo que tardan en desaparecer las corrientes inducidas en el raíl (la constante de tiempo del secundario, `Tr = Lr/Rr`).
  - Q grande (vehículo lento): el raíl tiene tiempo de sobra, el efecto de borde es pequeño.
  - Q pequeño (vehículo rápido): el efecto de borde es grande.
- A **v = 0**: Q → ∞, Lme = Lm0 y Rme = 0 (no hay efecto de borde).

### 2.4 Ecuaciones dq (convención de Krause, ejes síncronos)

**¿Qué son los ejes dq?** Las corrientes y tensiones de un motor trifásico son senoidales. Si se miran desde unos ejes que **giran con el campo** (ejes síncronos), en régimen permanente se ven como **valores constantes**, lo que simplifica mucho el modelo y el control. Los dos ejes perpendiculares de ese sistema se llaman **d** (directo) y **q** (cuadratura). El paso de las tres fases (abc) a dq se hace en dos transformadas:

- **Clarke:** abc → αβ (dos ejes fijos).
- **Park:** αβ → dq (dos ejes que giran un ángulo θ).

Aquí se usa la **convención de Krause, invariante en amplitud** (q = α, d = −β; el ángulo θ de Park se refiere al eje q). Las transformadas están en [`models/Clarke_Park_conventions.slx`](../models/Clarke_Park_conventions.slx).

**Ecuaciones del modelo:**

- Estado: flujos `λ = [λqs; λqr; λds; λdr]` (s = primario, r = secundario/raíl).
- El secundario (raíl) está **siempre en cortocircuito**: `V = [Vqs; 0; Vds; 0]`.
- Ecuación de tensiones (forma del diagrama de Simulink):

```
dλ/dt = V + R·i + W·λ

R1 = [−(Rs+Rf), −Rf; −Rf, −(Rr+Rf)];   R = blkdiag(R1, R1)
w1 = [−ωe, 0; 0, −(ωe−ωr)];   w2 = [ωe, 0; 0, (ωe−ωr)]
W  = [zeros(2), w1; w2, zeros(2)]

i  = L⁻¹·λ,   L1 = [Lls+Lme, Lme; Lme, Llr+Lme],   L = blkdiag(L1, L1)
```

- **Fuerza** (ec. 18 del paper de Hamedani):

```
F = (3/2)·(π/τ)·Lme·(iqs·idr − ids·iqr)
```

  El factor π/τ convierte lo que en un motor rotativo sería par en fuerza lineal.

---

## 3. Los datos de partida: `datosDLIM_H8.xlsx`

**Archivo:** [`models/datosDLIM_H8.xlsx`](../models/datosDLIM_H8.xlsx)

- Es el **único Excel seguro del H8.** Contiene resultados de JMAG (software de elementos finitos) del motor viejo. El equipo confirmó que son de JMAG y están bien.
- ⚠️ **No usar** [`Datos/20230208_Barrido_DLIM_Resultados.xlsx`](../Datos/20230208_Barrido_DLIM_Resultados.xlsx) ni [`Datos/20240206_Barrido_DLIM_Resultados.csv`](../Datos/20240206_Barrido_DLIM_Resultados.csv) hasta saber de qué motor son: a s = 1 y 100 A dan una fuerza máxima distinta (≈ 901 N frente a 1054 N).

### Formato

- Una hoja por corriente (de 10 a 100 A). La usada es `S_0,1_F_3,69_Amp_100`.
- Fila 1: frecuencias de 3 a 69 Hz, de 3 en 3.
- Columna A: slip de 0 a 1, de 0,1 en 0,1.
- Celdas: fuerza de empuje [N], con **corriente impuesta** (JMAG fuerza la corriente; la tensión es la que haga falta).

### Dudas y limitaciones

- **[SIN CONFIRMAR]:** si los 100 A son de **pico** o **eficaces**. Todo el trabajo supone **pico**. Si fueran eficaces, Tr no cambia, pero Lm0 y Rr serían la mitad y D_ef habría que reajustarla (basta poner `I = 100*sqrt(2)` en los scripts).
- **Limitación:** el Excel solo tiene **fuerza** (no tensión ni corriente por fase). Por eso **no se puede validar la tensión necesaria** ni separar algunos parámetros (secciones [4.4](#44-lo-que-no-se-puede-identificar-con-la-fuerza) y [9](#9-paso-6--comportamiento-a-f_sl-alta)).

---

## 4. Paso 1 — Identificación con el rotor bloqueado (s = 1)

**Archivo:** [`models/Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) (primera parte)

### 4.1 Idea

Con el vehículo parado (s = 1, v = 0) no hay efecto de borde y el motor se comporta como un rotativo con el rotor bloqueado. Con corriente impuesta de amplitud I, la fuerza depende de la pulsación ω así:

```
F = K·ω / (1 + (ω·Tr)²),     K = (3/2)·(π/τ)·(Lm0²/Lr)·I²·Tr
```

Esta curva no es lineal, pero se puede **linealizar**:

```
ω/F = a + b·ω²,     con a = 1/K  y  b = Tr²/K
```

Así que, ajustando una recta de ω/F frente a ω², se obtiene `Tr = √(b/a)` y `K = 1/a`.

### 4.2 Hasta qué frecuencia vale la recta

- La recta supone **parámetros constantes**. Se prueba con distintas frecuencias máximas de ajuste y se mira el error.
- Resultado: error ≤ 3 % hasta **24 Hz**; 4,8 % a 27 Hz, 11 % a 30 Hz, y se dispara desde 42 Hz. Desde ~45–51 Hz la ordenada `a` sale negativa y **no existe Tr**.
- Por eso se fija **fFit = 24 Hz**.
- Si se fuerza la recta con más frecuencias (hasta 30 Hz): Tr = 25,1 ms y Fmax = 1181 N (error 11,5 %), peor justo en la zona de trabajo.

![Validez de la recta: linealización a s = 1 y error según la frecuencia máxima](img/modelado_dlim/rb_fig1.png)

*Figura 1 — "Validez de la recta" ([`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx), inicio). Izquierda: puntos ω/F frente a ω², coloreados por frecuencia; por encima de ~24 Hz dejan de estar en línea recta. Derecha: error de la recta según la frecuencia máxima usada (límite del 3 %).*

![Error de la recta según hasta dónde se ajusta](img/modelado_dlim/altas_fig1.png)

*Figura 2 — "Validez de la recta" ([`Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) §2). La misma curva de error que la figura 1, a mayor tamaño: ≤ 3 % hasta 24 Hz y se dispara a partir de 42 Hz. Más allá de 45 Hz no aparecen puntos porque la ordenada `a` sale negativa y no existe Tr.*

### 4.3 Resultados (100 A, 3–24 Hz)

| Magnitud | Valor |
|---|---|
| a | 2,3326·10⁻² |
| b | 9,7015·10⁻⁶ |
| Tr | 20,39 ms |
| K | 42,87 |
| f_sl óptima = 1/(2πTr) | 7,80 Hz |
| Fmax = K/(2Tr) | 1051 N (Excel: 1054 N) |
| Lm0²/Lr | 5,085 mH |
| Lm0 (con Llr = 0) | 5,085 mH |
| Rr = Lr/Tr | 0,2494 Ω |
| Error del ajuste | 2,2 % |

Salida de MATLAB ([`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx)):

```text
a = 2.3326e-02, b = 9.7015e-06
Tr = 20.39 ms, K = 42.87
f_sl óptima = 7.80 Hz, Fmax = 1051 N
Lm0^2/Lr = 5.085 mH
Lm0 = 5.085 mH, Rr = 0.2494 ohm
```

![Linealización a s = 1 entre 3 y 24 Hz con la recta ajustada](img/modelado_dlim/rb_fig3.png)

*Figura 3 — "Linealización (s = 1, 3-24 Hz)" ([`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx)). Los puntos del Excel hasta 24 Hz caen sobre la recta ajustada.*

![Fuerza JMAG a 100 A y s = 1 frente al modelo](img/modelado_dlim/rb_fig2.png)

*Figura 4 — "Fuerza JMAG a 100 A" ([`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx)). Fuerza del Excel a s = 1 (continua) y modelo con Tr y K (discontinua). Coinciden hasta el límite del ajuste (24 Hz, línea punteada); por encima, el modelo da más fuerza que el JMAG (ver [sección 9](#9-paso-6--comportamiento-a-f_sl-alta)).*

**Saturación:** las hojas de 50 a 100 A dan el mismo F/I² (cocientes entre 0,97 y 1,01). **No hay saturación hasta 100 A**, así que los parámetros valen para todo ese rango de corriente.

### 4.4 Lo que NO se puede identificar con la fuerza

- Solo se obtienen **Tr** y **Lm0²/Lr**. El reparto de la inductancia de dispersión entre primario (Lls) y secundario (Llr) **no es identificable** desde los bornes a s = 1.
- **[SUPUESTO] Llr = 0** → de ahí salen Lm0 y Rr.
- **[SUPUESTO] Lls = 0,1·Lm0** (≈ 0,5 mH). Solo afecta a la tensión, no a la fuerza.
- Para resolverlo haría falta un ensayo **sin raíl** (da Ls = Lls + Lm0).

---

## 5. Paso 2 — Efecto de borde: ajuste de D_ef

**Archivo:** [`models/Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) (segunda parte)

### 5.1 Método

1. Se fijan Tr, Lm0, Rr (paso 1) y Llr = 0.
2. Se usan los **puntos con el motor en movimiento** del Excel: 0,1 ≤ s ≤ 0,9 y F > 200 N → **202 puntos**.
3. Para cada punto: `v = (1 − s)·2τ·f`, `ω_sl = 2π·s·f`.
4. Para cada valor de D (de 0,2 a 10 m, paso 5 mm) se calcula la fuerza del modelo en régimen permanente con corriente impuesta (iqs = I, ids = 0):

   ```
   F = (3/2)(π/τ)·Lme·I²·ω_sl·((Rr+Rme)·Lme − Rme·Lr) / ((Rr+Rme)² + (ω_sl·Lr)²)
   ```

   Comprobación de coherencia: con v = 0 se reduce a la fórmula del rotor bloqueado.
5. Se calcula el error rms relativo frente al Excel y se elige la D de menor error.

### 5.2 Resultados

| D usada | Error rms frente al Excel |
|---|---|
| Sin efecto de borde | 15,6 % |
| D física 4τ = 0,456 m | 27,8 % |
| **D_ef = 1,765 m** | **7,1 %** |

Salida de MATLAB ([`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx)):

```text
Puntos usados: 202
D_ef = 1.765 m, error = 7.1 %
Con la D física (4*tau = 0.456 m): error = 27.8 %
```

![Error del modelo frente a D, con el mínimo en D_ef y la marca de la D física](img/modelado_dlim/rb_fig4.png)

*Figura 5 — "Error del modelo frente a D" ([`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx)). El error tiene un mínimo claro en D_ef ≈ 1,76 m (rojo). Con la D física (negro, 0,456 m) el error es mucho mayor.*

![Fuerza del Excel frente al modelo con D_ef para s = 0,2, 0,4, 0,6 y 0,8](img/modelado_dlim/rb_fig5.png)

*Figura 6 — "Excel (o) frente a modelo con D_ef (-)" ([`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx)). Fuerza frente a f para cuatro valores de slip: círculos = JMAG, líneas = modelo con D_ef.*

### 5.3 Por qué D_ef no es la longitud física

- D_ef es un **parámetro de ajuste**, no una medida. Sale ≈ 3,9 veces la longitud física: el motor real (JMAG) sufre **menos** efecto de borde del que predice Duncan con la longitud real.
- **El paso polar no es la causa:** con τ = 0,09, 0,114 o 0,14 m, D_ef/(4τ) sale siempre 3,87 y el error siempre 7,14 %. El modelo solo "ve" el cociente D/τ ≈ 15,5.
- Causas probables (**no demostradas**):
  - Duncan es un modelo de una cara y muy simplificado.
  - Las corrientes de entrada en un DLIM pueden amortiguarse más rápido que con Tr.
  - El campo se extiende más allá del hierro.
- Pendiente: confirmar con quien lleva el JMAG la longitud del núcleo y el número de polos.

---

## 6. Paso 3 — Implementación en Simulink

**Archivos:**

- [`models/DLIM_dq_model.slx`](../models/DLIM_dq_model.slx) — planta "oficial".
- [`models/test_locked_rotor.slx`](../models/test_locked_rotor.slx) — prueba A ([sección 7](#7-paso-4--prueba-a-rotor-bloqueado-en-simulink)).
- [`models/test_velocidad_cte.slx`](../models/test_velocidad_cte.slx) — prueba A2 ([sección 8](#8-paso-5--prueba-a2-velocidad-constante-en-lazo-abierto)).

**Estructura (subsistemas):** *Modelo de Duncan*, con *Cálculo wr*, *Cálculo wsl*, *Factor de end effects* y *Segunda Ley de Newton*.

**Vector de parámetros:**

```matlab
p_planta = [Rs L_ls Lm0 L_lr Rr tau_p D_ef];
```

### Errores encontrados y corregidos durante el montaje

Útil para quien revise el modelo o monte uno nuevo:

| Problema | Corrección |
|---|---|
| Matriz W construida con `eye(2)` en vez de `zeros(2)` | Usar `zeros(2)` |
| Flujos que salían 4×4 por expansión implícita | Condición inicial del integrador `zeros(4,1)` y tamaños [4 1] |
| Índice `P_lambda(1,2)` fuera de rango | `P_lambda(2)` |
| El orden de corrientes es `[iqs; iqr; ids; idr]`, pero el Demux mandaba iqr como ids | Corregir el Demux |
| División por λdr = 0 en el cálculo de ωsl al arrancar | En la prueba A se desconectó ωsl |
| ωe = 0 cuando ωsl y v eran 0 | ωe = ωsl + ωr, con ωsl = 2πf |
| Paso de integración | Paso máximo del solver: 1e-4 s |
| En el script de constantes, `D` se usaba a la vez para Duncan y para la fricción viscosa | Renombrar la fricción (`coef_vric` / `B_visc`) |
| `D_p` y `D_ef` cruzadas en algún script | `D_p` = longitud física (0,456 m); `D_ef` = la ajustada (1,76 m) |

---

## 7. Paso 4 — Prueba A: rotor bloqueado en Simulink

**Modelo:** [`models/test_locked_rotor.slx`](../models/test_locked_rotor.slx)

- Condiciones: v = 0, lazo abierto, tensión constante.
- Objetivo: comprobar ecuaciones dq, transformadas y cálculo de fuerza con el motor parado.
- Resultado: la fuerza simulada coincide con la esperada. **Planta validada a v = 0.**
- ⚠️ No hay un script con los resultados numéricos guardados; si se quiere documentar con cifras, hay que volver a lanzarla.

---

## 8. Paso 5 — Prueba A2: velocidad constante en lazo abierto

**Archivos:** [`models/Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx) (script) + [`models/test_velocidad_cte.slx`](../models/test_velocidad_cte.slx) (modelo).

### 8.1 Qué se prueba

- La planta con **v ≠ 0**: los términos con ωr y el efecto de borde (Lme, Rme).
- Velocidad fija (sin dinámica mecánica), Vds = 0 y Vqs calculada para que circulen 100 A.
- Tres casos, elegidos para que:
  - estén en la rejilla del Excel (para poder comparar con JMAG);
  - f_sl ≈ 7 Hz (cerca del óptimo, donde trabajará el control);
  - sean tres velocidades distintas;
  - la tensión quede por debajo del límite de ~115 V.

### 8.2 Resultados

| s | f [Hz] | v [m/s] | Vqs [V] | I [A] | F Simulink [N] | F teórica [N] | F JMAG [N] | Error frente a teoría | Error frente a JMAG |
|---|---|---|---|---|---|---|---|---|---|
| 0,6 | 12 | 1,094 | 62,4 | 100 | 1018,9 | 1018,9 | 1040,7 | ≈ 0 % | −2,1 % |
| 0,4 | 18 | 2,462 | 75,3 | 100 | 983,3 | 983,3 | 1013,8 | ≈ 0 % | −3,0 % |
| 0,2 | 33 | 6,019 | 108,5 | 100 | 872,4 | 872,4 | 932,5 | ≈ 0 % | −6,4 % |

| v [m/s] | Lme [mH] | Rme [Ω] |
|---|---|---|
| 1,094 | 5,021 | 0,0032 |
| 2,462 | 4,940 | 0,0071 |
| 6,019 | 4,730 | 0,0174 |

Salida de MATLAB completa ([`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx)), tabla `R`. Los errores están en %. La última columna (`a_ms2`) es la aceleración que daría esa fuerza con 250 kg:

```text
     s     f_Hz     v_ms     Vqs_V     I_sim_A    F_sim_N    F_teo_N    F_excel_N    err_sim_teo    err_sim_excel    a_ms2
    ___    ____    ______    ______    _______    _______    _______    _________    ___________    _____________    ______

    0.6     12     1.0944    62.402      100      1018.9     1018.9      1040.7       1.4398e-05       -2.0909       4.0757
    0.4     18     2.4624    75.316      100      983.33     983.33      1013.8       1.2942e-05         -3.01       3.9333
    0.2     33     6.0192    108.51      100       872.4      872.4      932.48      -4.8677e-07       -6.4422       3.4896
```

Tabla `T_borde`: Lme y Rme de Simulink frente a la fórmula de Duncan:

```text
     v_ms     Lme_sim_mH    Lme_teo_mH    Rme_sim_ohm    Rme_teo_ohm
    ______    __________    __________    ___________    ___________

    1.0944      5.0205        5.0205       0.0031619      0.0031619
    2.4624      4.9399        4.9399       0.0071144      0.0071144
    6.0192      4.7304        4.7304        0.017391       0.017391
```

#### Transitorios de los tres casos

Cada figura tiene tres paneles. Arriba: la fuerza, con las líneas de la fuerza teórica (rojo) y del Excel (negro). En medio: iqs e ids. Abajo: Lme y Rme.

| Caso 1: s = 0,6, f = 12 Hz | Caso 2: s = 0,4, f = 18 Hz | Caso 3: s = 0,2, f = 33 Hz |
|---|---|---|
| ![Caso 1](img/modelado_dlim/vcte_fig1.png) | ![Caso 2](img/modelado_dlim/vcte_fig2.png) | ![Caso 3](img/modelado_dlim/vcte_fig3.png) |

*Figuras 7–9 — "Caso 1/2/3: s = …, f = … Hz" ([`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx)). En los paneles de abajo, Lme y Rme salen planas porque la velocidad es constante (ver la nota sobre el *Sample time* en 8.3).*

![Lme y Rme frente a v: fórmula de Duncan, Simulink y valor teórico](img/modelado_dlim/vcte_fig4.png)

*Figura 10 — "Efecto de borde: Lme y Rme frente a v" ([`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx)). La curva es la fórmula de Duncan entre 0 y 15 m/s; los círculos (Simulink) y las aspas (teórico) caen sobre ella. Es la **verificación** de que el bloque de efecto de borde está bien programado.*

### 8.3 Interpretación

Conviene distinguir dos preguntas:

- **Verificación** (¿está bien programado?): Simulink = cálculo a mano (error ≈ 10⁻⁵ %). Lme y Rme coinciden con la fórmula. ✅
- **Validación** (¿se parece al motor real?): el modelo queda **2–6 % por debajo** del JMAG.

![Validación con JMAG: fuerza frente a v y error de Simulink frente a JMAG](img/modelado_dlim/vcte_fig5.png)

*Figura 11 — "Validación con JMAG" ([`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx), final). Izquierda: fuerza a 100 A y f_sl ≈ 7 Hz frente a v, del JMAG y de Simulink. Derecha: error de Simulink frente al JMAG (−2,1 %, −3,0 % y −6,4 %).*

Más detalles:

- **El error no sigue creciendo con la velocidad.** Revisando todos los puntos del Excel con f_sl ≈ 6–8 Hz, el peor tramo es ~5,5–6,6 m/s (−4,5 a −6,4 %), y a 11,7–14,2 m/s el error es de +1 a +3,5 %. Es el efecto de que D_ef sea un único valor de compromiso. De 1 a 14 m/s, el JMAG pierde un 35 % de fuerza y el modelo un 33 %.
- **Transitorio (caso 1):** la fuerza tarda ~0,15 s en estabilizarse (5–7·Tr), con sobrepico a ~1160 N; iqs llega a ~110 A antes de estabilizarse en 92 A (ids en 39 A). Ese sobrepico supera el límite del inversor; lo evitará el control de corriente.
- **Límite de tensión:** a 6 m/s ya hacen falta 108,5 V de los ~115 V disponibles. **A partir de ~6–7 m/s el inversor no puede dar 100 A.**
- **Nota práctica sobre las gráficas de Lme/Rme por caso:** con v constante, el bloque *To Workspace* guarda un único punto (tiempo de muestreo infinito). Poner *Sample time* = 1e-3 para verlas como línea.

---

## 9. Paso 6 — Comportamiento a f_sl alta

**Archivo:** [`models/Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx)

### 9.1 El problema

Con parámetros constantes, a s = 1 el modelo **sobreestima siempre la fuerza** por encima de 24 Hz:

| f_sl [Hz] | Excel [N] | Modelo [N] | Diferencia |
|---|---|---|---|
| 3–24 | — | — | entre −4 % y +4 % |
| 27 | 527 | 561 | +6,5 % |
| 30 | 458 | 512 | +11,7 % |
| 45 | 289 | 354 | +22,6 % |
| 51 | 234 | 314 | +34,7 % |
| 60 | 190 | 269 | +41,5 % |
| 69 | 124 | 235 | +88,9 % |

![Parámetros constantes: fuerza a s = 1 y error del modelo constante](img/modelado_dlim/altas_fig2.png)

*Figura 12 — "Parámetros constantes" ([`Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) §3). Izquierda: Excel a s = 1 frente al modelo con parámetros constantes. Derecha: error por frecuencia; por encima de 24 Hz es siempre positivo (el modelo da más fuerza de la real).*

Salida de MATLAB de las secciones 1–2 del script (vuelve a calcular los parámetros base):

```text
fFit elegida: 24 Hz
Tr = 20.39 ms, Lm0 = 5.085 mH, Rr = 0.2494 ohm
```

**Causa física probable:** el raíl es una placa maciza. A f_sl alta el campo penetra menos en el aluminio (**efecto pelicular**: profundidad δ ≈ 30 mm a 8 Hz, 17 mm a 24 Hz, 12 mm a 50 Hz) y la corriente se redistribuye. Un circuito con R y L fijos deja de representarlo. **[SIN CONFIRMAR]**: falta el espesor del raíl para comparar con δ.

### 9.2 Dos explicaciones probadas

Cada una reproduce la fila s = 1 exactamente (comprobado sustituyendo: error 10⁻¹² % y 10⁻¹⁴ %).

- **A: Rr variable, Lm fijo.** Sale una ecuación de 2.º grado en Rr. Rr baja de forma gradual hasta el 52 % (0,249 → 0,131 Ω a 69 Hz).
- **B: Lm variable, Rr fijo.** Sale una ecuación de 1.er grado en Lm². Lm baja más deprisa: 74 % a 27 Hz, 60 % a 30 Hz, 12 % a 69 Hz (5,09 → 0,60 mH).

Salida de MATLAB (comprobación por sustitución):

```text
Comprobación (f > fFit): error máx. hipótesis A = 1.6e-12 %, B = 2.3e-14 %
```

![Cuánto tiene que cambiar Rr (hipótesis A) o Lm (hipótesis B) frente a f_sl](img/modelado_dlim/altas_fig3.png)

*Figura 13 — "Las dos hipótesis" ([`Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) §4). Porcentaje del valor a baja frecuencia que necesita cada parámetro para reproducir la fila s = 1. Hasta 24 Hz los dos se dejan constantes (100 %).*

### 9.3 Prueba independiente con los puntos en movimiento

| Hipótesis | D_ef [m] | Error total | f_sl ≤ 24 Hz | f_sl > 24 Hz |
|---|---|---|---|---|
| Constante | 1,764 | 7,13 % | 4,20 % | 11,47 % |
| A: Rr variable | 1,794 | 4,85 % | 4,20 % | 6,15 % |
| B: Lm variable | 1,805 | 5,01 % | 4,20 % | 6,56 % |

Salida de MATLAB (tabla `res`; errores rms en %, «bajo» = f_sl ≤ 24 Hz, «alto» = f_sl > 24 Hz):

```text
       Hipotesis        D_ef_m    err_total    err_fsl_bajo    err_fsl_alto
    ________________    ______    _________    ____________    ____________

    "Constante"          1.764     7.1322         4.1959          11.467
    "A: Rr variable"    1.7936     4.8493         4.1976          6.1487
    "B: Lm variable"    1.8054     5.0085         4.2024          6.5635
```

![Error en los puntos en movimiento frente a f_sl para las tres hipótesis](img/modelado_dlim/altas_fig4.png)

*Figura 14 — "Prueba con puntos en movimiento" ([`Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) §5). |Error| de cada punto frente a f_sl. Por debajo de 24 Hz las tres hipótesis se solapan. Por encima, la constante (azul) se dispara y A y B se quedan más abajo. Los puntos con f_sl < 3 Hz tienen 8–14 % de error en las tres.*

### 9.4 Conclusiones

1. Con parámetros constantes el modelo vale hasta **f_sl ≈ 24 Hz**.
2. Una tabla dependiente de f_sl (de Rr o de Lm) reduce el error casi a la mitad por encima de 24 Hz.
3. **Con solo la fuerza no se puede saber si varía Rr o Lm.** Hace falta tensión y corriente (o flujo) a s = 1.
4. **Nota de transparencia:** en una versión previa del análisis se dijo que la hipótesis B fallaba (error del 46 %). Era un error de cálculo (se trató como de 2.º grado una ecuación de 1.er grado) y está corregido.
5. A f_sl < 3 Hz (slip pequeño, cerca del sincronismo) hay puntos con 8–14 % de error en las tres hipótesis: el efecto de borde de Duncan se aproxima peor ahí. No afecta al control.

### 9.5 Por qué no afecta a la aceleración del H8

- La frecuencia del inversor sube mucho al acelerar, pero el slip baja a la vez, así que **f_sl se mantiene baja**.
- Con el IFOC (ids* = iqs*), f_sl ≈ 7,8 Hz a baja velocidad; al final de la recta, por el límite de tensión, sube hasta ~25 Hz.
- Error del modelo por tramos de f_sl (todos los puntos en movimiento, F > 200 N):

  | Tramo de f_sl | ≤ 12 Hz | 12–18 Hz | 18–24 Hz | 24–30 Hz | 30–40 Hz | > 40 Hz |
  |---|---|---|---|---|---|---|
  | Error | 4,2 % | 3,8 % | 4,2 % | 5,0 % | 5,4 % | 21,3 % |

- **Para acelerar con el H8 bastan los parámetros constantes.** La tabla solo haría falta para el frenado a contracorriente o para otro motor.

---

## 10. Mapa de figuras

Todas las figuras se generan al ejecutar los *live scripts* de [`models/`](../models/). Las imágenes de este documento son las que hay guardadas dentro de cada `.mlx`; se han extraído sin modificar a [`docs/img/modelado_dlim/`](img/modelado_dlim/). Las de `Resultados_v_cte.mlx` son pequeñas porque el script las guarda así. Si cambian los resultados, hay que volver a ejecutar el script y volver a extraer las imágenes.

| Nº | Figura (título) | Archivo y sección | Imagen | Dónde aparece | Qué muestra |
|---|---|---|---|---|---|
| 1 | *Validez de la recta*: "Linealización (s = 1)" + "Error de la recta" | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) (inicio) | [rb_fig1.png](img/modelado_dlim/rb_fig1.png) | [4.2](#42-hasta-qué-frecuencia-vale-la-recta) | Puntos ω/F frente a ω² coloreados por frecuencia; error de la recta según la frecuencia máxima (límite 3 %) |
| 2 | "Validez de la recta" | [`Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) §2 | [altas_fig1.png](img/modelado_dlim/altas_fig1.png) | [4.2](#42-hasta-qué-frecuencia-vale-la-recta) | Error de la recta según la frecuencia máxima |
| 3 | "Linealización (s = 1, 3-24 Hz)" | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | [rb_fig3.png](img/modelado_dlim/rb_fig3.png) | [4.3](#43-resultados-100-a-324-hz) | Recta ajustada sobre los puntos hasta 24 Hz |
| 4 | "Fuerza JMAG a 100 A" (Excel s = 1 + modelo + línea de 24 Hz) | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | [rb_fig2.png](img/modelado_dlim/rb_fig2.png) | [4.3](#43-resultados-100-a-324-hz) | Curva de fuerza a s = 1 y modelo con Tr, K; se separa por encima de 24 Hz |
| 5 | "Error del modelo frente a D" | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | [rb_fig4.png](img/modelado_dlim/rb_fig4.png) | [5.2](#52-resultados) | Curva de error con mínimo en D_ef; marca de la D física |
| 6 | "Excel (o) frente a modelo con D_ef (-)" | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | [rb_fig5.png](img/modelado_dlim/rb_fig5.png) | [5.2](#52-resultados) | Fuerza frente a f para s = 0,2/0,4/0,6/0,8: puntos JMAG y líneas del modelo |
| 7–9 | "Caso 1/2/3: s = …, f = … Hz" | [`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx) | [vcte_fig1](img/modelado_dlim/vcte_fig1.png), [vcte_fig2](img/modelado_dlim/vcte_fig2.png), [vcte_fig3](img/modelado_dlim/vcte_fig3.png) | [8.2](#82-resultados) | Transitorio de F (con líneas teórica y Excel), iqs/ids, Lme/Rme |
| 10 | "Efecto de borde: Lme y Rme frente a v" | [`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx) | [vcte_fig4.png](img/modelado_dlim/vcte_fig4.png) | [8.2](#82-resultados) | Fórmula de Duncan 0–15 m/s + puntos de Simulink y teóricos (verificación) |
| 11 | "Validación con JMAG" | [`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx) (final) | [vcte_fig5.png](img/modelado_dlim/vcte_fig5.png) | [8.3](#83-interpretación) | F frente a v (JMAG y Simulink) y error frente a v (validación) |
| 12 | "Parámetros constantes" | [`Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) §3 | [altas_fig2.png](img/modelado_dlim/altas_fig2.png) | [9.1](#91-el-problema) | Excel frente al modelo constante a s = 1 y error por frecuencia |
| 13 | "Las dos hipótesis" | [`Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) §4 | [altas_fig3.png](img/modelado_dlim/altas_fig3.png) | [9.2](#92-dos-explicaciones-probadas) | % de cambio de Rr y de Lm necesarios frente a f_sl |
| 14 | "Prueba con puntos en movimiento" | [`Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) §5 | [altas_fig4.png](img/modelado_dlim/altas_fig4.png) | [9.3](#93-prueba-independiente-con-los-puntos-en-movimiento) | Error de cada punto frente a f_sl para las tres hipótesis |

La prueba A ([`test_locked_rotor.slx`](../models/test_locked_rotor.slx)) no tiene figuras guardadas en el repositorio.

---

## 11. Estimaciones adicionales [CALCULADO FUERA DEL REPO]

> **[CALCULADO FUERA DEL REPO]** — Todo lo de esta sección se calculó con el mismo modelo en régimen permanente (control ideal de máxima fuerza, sin arrastre del HEMS, 250 kg salvo que se indique), pero **no hay todavía ningún script en el repositorio que lo reproduzca**. Trátalo como orientativo.

### 11.1 Velocidad a los 40 m (H8)

| I máx | V fase (pico) | Masa | v a 40 m |
|---|---|---|---|
| 100 A | 115 V | 250 kg | ≈ 52 km/h |
| 100 A | 127 V | 250 kg | ≈ 55 km/h |
| 100 A | 115 V | 200 kg | ≈ 56 km/h |
| 100 A | 200 V | 250 kg | ≈ 61 km/h |
| 130 A | 150 V | 250 kg | ≈ 62 km/h |

- El límite del H8 es la **tensión**, no la corriente.
- Por encima de 100 A el modelo **extrapola** (no hay datos de saturación).
- Comparación: el equipo de frenos supone 60 km/h ([sección 1.4](#14-pista-actual-información-del-equipo-de-frenos)); con 100 A y 115 V el modelo da ≈ 52 km/h.

### 11.2 Pérdida de fuerza máxima por efecto de borde (100 A, sin límite de tensión)

| v | 2 m/s | 4 m/s | 6 m/s | 8 m/s | 10 m/s | 14 m/s |
|---|---|---|---|---|---|---|
| F máx | 1003 N | 958 N | 914 N | 873 N | 833 N | 758 N |
| Pérdida | −4,5 % | −8,9 % | −13 % | −17 % | −21 % | −28 % |

### 11.3 Sensibilidad a las resistencias

- **Rs:** no cambia la fuerza con corriente impuesta; cambia la tensión necesaria. Rs = 0,25 / 0,387 / 0,5 Ω → v a 40 m ≈ 54,4 / 51,7 / 49,4 km/h.
- **Rr:** apenas cambia la fuerza máxima (solo desplaza la f_sl óptima): 0,8·Rr / Rr / 1,2·Rr → 52,6 / 51,7 / 50,7 km/h.
  - Pero en el **IFOC es crítico**: el controlador calcula ωsl con Rr, y un error en Rr desorienta el flujo.
  - Además, la Rr del aluminio sube ~0,4 %/°C.

---

## 12. Pendientes y preguntas abiertas

### Datos a confirmar

- [ ] 100 A del Excel: ¿pico o eficaces?
- [ ] Rs: medir con óhmetro de 4 hilos (Rs = R entre fases / 2 si está en estrella).
- [ ] Tensión de bus: ¿200 o 220 V?
- [ ] Longitud del núcleo y número de polos del modelo JMAG.
- [ ] Espesor del raíl.
- [ ] De qué motor son [`Datos/20230208_Barrido_DLIM_Resultados.xlsx`](../Datos/20230208_Barrido_DLIM_Resultados.xlsx) y [`Datos/20240206_Barrido_DLIM_Resultados.csv`](../Datos/20240206_Barrido_DLIM_Resultados.csv).

### Ensayos a pedir al JMAG

- [ ] Ensayo sin raíl (Ls = Lls + Lm0).
- [ ] Tensión, corriente, P y Q por fase a s = 1 y en movimiento (para separar Rr/Lm y validar la tensión).
- [ ] Para el motor nuevo: el mismo barrido de fuerza que el Excel del H8, hasta 70–100 Hz.

### Siguientes pasos de simulación

1. **Prueba B — IFOC** con velocidad fija: ids* = iqs* = 70,7 A (λdr* ≈ 0,36 Wb, f_sl ≈ 7,8 Hz), PI de corriente con antiwindup y límite de tensión, premagnetización ≈ 3·Tr ≈ 60 ms. Simular un error de ±20 % en el Rr del controlador.
2. **Prueba C — dinámica mecánica:** perfil de aceleración hasta 40 m; añadir el arrastre del HEMS ([`Carga Datos Drag/Datos/Fuerza HEMS.xlsx`](../Carga%20Datos%20Drag/Datos/Fuerza%20HEMS.xlsx), [`Datos/Drag.xlsx`](../Datos/Drag.xlsx)).
3. **Prueba D — frenado regenerativo** (iqs* < 0) y lógica de parada a baja velocidad.
4. **Prueba E — sensores reales, estimador de flujo y discretización.**
5. Script que reproduzca las estimaciones de la [sección 11](#11-estimaciones-adicionales-calculado-fuera-del-repo).

### Repositorio

- No subir `slprj/`, `*.slxc` ni `*.asv`. ⚠️ **Ojo:** el texto de la plantilla ([`models/README.md`](../models/README.md)) dice que ya están en el `.gitignore`, pero **en esta copia del repositorio no hay `.gitignore` en la raíz**, y ahora mismo hay varios `*.slxc` y un `test_locked_rotor.slx.autosave` dentro de `models/`. Hay que crearlo/revisarlo y comprobar con `git status`.
- Los `.slx` van por **Git LFS** (tampoco hay `.gitattributes` en la raíz de esta copia; revisar la configuración LFS).

---

## 13. Cómo reproducir los resultados

Requisitos: MATLAB con Simulink (los scripts son *live scripts* `.mlx`).

| Paso | Qué ejecutar | Resultado |
|---|---|---|
| 1–2. Identificación (Tr, Lm0, Rr) y ajuste de D_ef | [`models/Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | Tablas de las secciones [4.3](#43-resultados-100-a-324-hz) y [5.2](#52-resultados) |
| 4. Prueba A (v = 0) | [`models/test_locked_rotor.slx`](../models/test_locked_rotor.slx) | Comprobación visual de la fuerza (sin script de resultados) |
| 5. Prueba A2 (v constante) | [`models/Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx) + [`test_velocidad_cte.slx`](../models/test_velocidad_cte.slx) | Tablas de la [sección 8.2](#82-resultados) |
| 6. f_sl alta | [`models/Altas_frecuencias.mlx`](../models/Altas_frecuencias.mlx) | Tablas de la [sección 9](#9-paso-6--comportamiento-a-f_sl-alta) |

Los datos de entrada están en [`models/datosDLIM_H8.xlsx`](../models/datosDLIM_H8.xlsx), hoja `S_0,1_F_3,69_Amp_100`.

**Para el motor nuevo:** el procedimiento es el mismo; sustituir el Excel por el barrido de fuerza del nuevo motor y revisar τ, número de polos y la corriente (`I`) en los scripts.

---

## 14. Bibliografía

- Hamedani, P.; Shoulaie, A. (2013). *Indirect field oriented control of linear induction motors considering the end effects supplied from a cascaded H-bridge inverter with multiband hysteresis modulation.* PEDSTC 2013.
- Duncan, J. (1983). *Linear induction motor — equivalent-circuit model.* IEE Proceedings B, 130(1).
- Krause, P. C.; Wasynczuk, O.; Sudhoff, S. D. *Analysis of Electric Machinery and Drive Systems.* IEEE Press / Wiley (convención de transformadas).
- Boldea, I.; Nasar, S. A. (1997). *Linear Electric Actuators and Generators.* Cambridge University Press.
- Alwash, J. H. H. (1972). Tesis doctoral sobre motores de inducción lineales, Imperial College London.
- Krishnan, R.; Doran, F. C. (1987). *Study of parameter sensitivity in high-performance inverter-fed induction motor drive systems.* IEEE Trans. Industry Applications, IA-23(4), 623–635.
- Krishnan, R.; Bharadwaj, A. S. (1991). *A review of parameter sensitivity and adaptation in indirect vector controlled induction motor drive systems.* IEEE Trans. Power Electronics. DOI 10.1109/63.97770.
- Lian, K.-Y.; Hung, C.-Y.; Chiu, C.-S.; Fu, L.-C. (2008). *Robust adaptive control of linear induction motors with unknown end-effect and secondary resistance.* IEEE Trans. Energy Conversion, 23(2).
- Hamedani, P. (2025). *Flux-weakening control of linear induction motor drives considering the primary resistance and end effect.* Scientia Iranica, 32(1).
- JMAG, nota de aplicación JAC154: *Calculation of Equivalent Circuit Parameters in a Three-Phase Induction Motor.*

---

## 15. Glosario

| Símbolo / término | Significado |
|---|---|
| DLIM | *Double-sided Linear Induction Motor*: motor de inducción lineal de doble cara |
| Primario / secundario | Parte con bobinas (como el estátor) / raíl de aluminio donde se inducen corrientes (como el rotor) |
| τ | Paso polar [m] |
| f | Frecuencia del inversor [Hz] |
| s | Deslizamiento (*slip*) |
| f_sl, ω_sl | Frecuencia / pulsación de deslizamiento (la del raíl) |
| v, v_s | Velocidad del vehículo / velocidad síncrona del campo |
| ωe, ωr | Pulsación eléctrica / pulsación equivalente a la velocidad (π·v/τ) |
| Rs, Lls | Resistencia e inductancia de dispersión del primario |
| Rr, Llr | Resistencia e inductancia de dispersión del secundario (raíl) |
| Lm0 | Inductancia magnetizante a v = 0 |
| Lme, Rme (Rf) | Inductancia magnetizante efectiva y resistencia del efecto de borde (Duncan) |
| Tr = Lr/Rr | Constante de tiempo del secundario |
| D, D_ef | Longitud del primario en Duncan; valor efectivo ajustado |
| Efecto de borde | Pérdida de fuerza porque el primario tiene principio y fin (ver [2.1](#21-por-qué-este-modelo)) |
| Ejes dq | Ejes que giran con el campo; en ellos las magnitudes senoidales se ven constantes |
| IFOC | Control vectorial indirecto (*Indirect Field Oriented Control*), orientado al flujo del secundario: controla por separado la corriente que crea flujo (ids) y la que crea fuerza (iqs) |
| HEMS | Subsistema del pod cuyo arrastre aún no se incluye en el modelo (datos en `Carga Datos Drag/Datos/Fuerza HEMS.xlsx`) |
| JMAG | Software de elementos finitos con el que se simuló el motor |
