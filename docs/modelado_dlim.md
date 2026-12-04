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

### 4.1 Idea y deducción

Con el vehículo parado (s = 1, v = 0) no hay efecto de borde y el motor se comporta como un rotativo con el rotor bloqueado. En ese caso se puede deducir a mano una fórmula cerrada de la fuerza, y de ella sacar los parámetros con una recta. Los pasos son estos.

#### Paso 1 — Ecuaciones del secundario (raíl) en ejes dq

Son las dos filas del secundario de la ecuación de tensiones de la [sección 2.4](#24-ecuaciones-dq-convención-de-krause-ejes-síncronos), escritas término a término:

```
v_qr = Rr·iqr + dλqr/dt + (ωe − ωr)·λdr + Rr·f(Q)·(iqs + iqr)
v_dr = Rr·idr + dλdr/dt − (ωe − ωr)·λqr + Rr·f(Q)·(ids + idr)
```

| Término | Significado |
|---|---|
| `Rr·iqr`, `Rr·idr` | Caída de tensión en la resistencia del raíl |
| `dλqr/dt`, `dλdr/dt` | Variación del flujo |
| `±(ωe − ωr)·λ` | Términos de desacoplo: aparecen porque los ejes dq giran respecto al raíl (a la pulsación de deslizamiento ωe − ωr) |
| `Rr·f(Q)·(…)` | Pérdidas por el efecto de borde (`Rme = Rr·f(Q)`, ver [2.3](#23-efecto-de-borde-de-duncan)) |

Flujos del secundario:

```
λqr = Llr·iqr + Lm0·(1 − f(Q))·(iqs + iqr)
λdr = Llr·idr + Lm0·(1 − f(Q))·(ids + idr)
```

#### Paso 2 — Simplificaciones con el vehículo parado

- **El raíl no está alimentado** (está en cortocircuito): `v_qr = v_dr = 0`.
- **Vehículo parado:** `v = 0`, así que `ωr = 0` y `ωsl = ωe − ωr = ωe = 2π·f` (f = frecuencia de alimentación).
- **Sin efecto de borde:** con v = 0, `Q → ∞` y `f(Q) = 0`.
- **Régimen permanente:** en ejes síncronos las magnitudes son constantes, así que `dλ/dt = 0`.
- **Corriente impuesta:** el Excel da la amplitud (el módulo) de la corriente, I. Como el origen del ángulo de los ejes dq es libre, se colocan de forma que toda la corriente del primario caiga en el eje q: `iqs = I`, `ids = 0`.

Con esto, las ecuaciones del secundario quedan:

```
Rr·iqr + ωe·λdr = 0        (1)
Rr·idr − ωe·λqr = 0        (2)

λqr = Lr·iqr + Lm0·I       (con Lr = Llr + Lm0)
λdr = Lr·idr
```

#### Paso 3 — Corrientes del secundario

Sustituyendo λdr en (1):

```
Rr·iqr + ωe·Lr·idr = 0    →    iqr = −(Lr/Rr)·ωe·idr = −ωe·Tr·idr      (Tr = Lr/Rr)
```

Sustituyendo λqr en (2) y, después, iqr:

```
Rr·idr = ωe·(Lr·iqr + Lm0·I)
Rr·idr = ωe·(−ωe·Tr·Lr·idr + Lm0·I)
idr·Rr·(1 + (ωe·Tr)²) = ωe·Lm0·I

idr = (Lm0·I / Rr) · ωe / (1 + (ωe·Tr)²)
```

#### Paso 4 — Fuerza

Se parte de la fuerza de la [sección 2.4](#24-ecuaciones-dq-convención-de-krause-ejes-síncronos), con `Lme = Lm0·(1 − f(Q)) = Lm0` (porque f(Q) = 0), `iqs = I` e `ids = 0`:

```
F = (3/2)·(π/τ)·Lm0·(iqs·idr − ids·iqr) = (3/2)·(π/τ)·Lm0·I·idr
```

Sustituyendo idr:

```
F = (3/2)·(π/τ)·(Lm0²/Rr)·I² · ωe / (1 + (ωe·Tr)²)  =  K · ωe / (1 + (ωe·Tr)²)

K = (3/2)·(π/τ)·(Lm0²/Rr)·I²  =  (3/2)·(π/τ)·(Lm0²/Lr)·I²·Tr
```

Las dos formas de K son iguales, porque `Tr/Lr = 1/Rr`.

#### Paso 5 — Linealización para ajustar los datos del Excel

La curva F(ωe) no es lineal, pero se puede convertir en una recta. Se invierte y se multiplica por ωe:

```
1/F   = (1 + ωe²·Tr²) / (K·ωe)
ωe/F  = (1 + ωe²·Tr²) / K

ωe/F  = 1/K + (Tr²/K)·ωe²        con ωe = ω = 2π·f
```

Es una recta `y = a + b·x`, con `x = ω²`, `y = ω/F`, `a = 1/K` y `b = Tr²/K`. Ajustándola a los puntos del Excel a s = 1:

```
Tr = √(b/a)          K = 1/a
```

#### Paso 6 — De Tr y K a los parámetros del circuito

De K se despeja la única combinación de inductancias que aparece en la fuerza:

```
Lm0²/Lr = K / ((3/2)·(π/τ)·I²·Tr)
```

Para separar Lm0 y Rr hace falta una hipótesis sobre la dispersión del raíl ([sección 4.4](#44-lo-que-no-se-puede-identificar-con-la-fuerza)). Con **[SUPUESTO] Llr = 0**, se tiene Lr = Lm0, y por tanto:

```
Lm0 = Lm0²/Lr = K / ((3/2)·(π/τ)·I²·Tr)          Rr = Lr/Tr = Lm0/Tr
```

Es exactamente lo que calcula [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx).

### 4.2 Hasta qué frecuencia vale la recta

- La recta supone **parámetros constantes**. Se prueba con distintas frecuencias máximas de ajuste y se mira el error.
- Resultado: error ≤ 3 % hasta **24 Hz**; 4,8 % a 27 Hz, 11 % a 30 Hz, y se dispara desde 42 Hz. Desde ~45–51 Hz la ordenada `a` sale negativa y **no existe Tr**.
- Por eso se fija **fFit = 24 Hz**.
- Si se fuerza la recta con más frecuencias (hasta 30 Hz): Tr = 25,1 ms y Fmax = 1181 N (error 11,5 %), peor justo en la zona de trabajo.

![Validez de la recta: linealización a s = 1 y error según la frecuencia máxima](img/modelado_dlim/rb_fig1.png)

*Figura 1 — "Validez de la recta" ([`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx), inicio). Izquierda: puntos ω/F frente a ω², coloreados por frecuencia; por encima de ~24 Hz dejan de estar en línea recta. Derecha: error de la recta según la frecuencia máxima usada (límite del 3 %).*

![Error de la recta según hasta dónde se ajusta](img/modelado_dlim/altas_fig1.png)

*Figura 2 — "Validez de la recta" ([`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) §2). La misma curva de error que la figura 1, a mayor tamaño: ≤ 3 % hasta 24 Hz y se dispara a partir de 42 Hz. Más allá de 45 Hz no aparecen puntos porque la ordenada `a` sale negativa y no existe Tr.*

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

**Saturación:** se compara F/I² de las hojas de 50 a 90 A con el de la hoja de 100 A, en la zona s ≥ 0,5 y f ≤ 30 Hz (cálculo en [`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx), sección 4):

| I [A] | Cociente a f = 3–9 Hz | Cociente a f = 12–30 Hz | Mediana (3–30 Hz) |
|---|---|---|---|
| 50 | 1,044 – 1,134 | 0,913 – 1,086 | 1,010 |
| 60 | 1,010 – 1,139 | 0,984 – 1,023 | 0,998 |
| 70 | 1,011 – 1,129 | 0,992 – 1,035 | 1,002 |
| 80 | 1,011 – 1,108 | 0,996 – 1,039 | 1,005 |
| 90 | 1,009 – 1,062 | 0,998 – 1,028 | 1,004 |

- **A f = 3–9 Hz hay una saturación leve a 100 A:** el cociente es siempre mayor que 1, así que con menos corriente se obtiene más fuerza por amperio al cuadrado (hasta un 6 % más a 90 A y un 13 % más a 50 A).
- **A f = 12–30 Hz no se aprecia saturación:** de 60 a 90 A el cociente queda entre 0,98 y 1,04. La hoja de 50 A tiene más ruido.
- **Consecuencia:** los parámetros se identifican con la hoja de 100 A, así que a f_sl muy baja (3–9 Hz) pueden quedar ligeramente por debajo de los de corrientes menores. No afecta a la desviación a f_sl alta, que va en la zona contraria (ver [sección 9](#9-paso-6--comportamiento-a-f_sl-alta)).
- Una versión anterior de este documento decía que no había saturación hasta 100 A, con cocientes entre 0,97 y 1,01. Al repetir el cálculo por tramos de frecuencia, eso solo se cumple fuera de la zona de 3–9 Hz.

### 4.4 Lo que NO se puede identificar con la fuerza

- Solo se obtienen **Tr** y **Lm0²/Lr**. El reparto de la inductancia de dispersión entre primario (Lls) y secundario (Llr) **no es identificable** desde los bornes a s = 1.
- **[SUPUESTO] Llr = 0** → de ahí salen Lm0 y Rr.
- **[SUPUESTO] Lls = 0,1·Lm0** (≈ 0,5 mH). Solo afecta a la tensión, no a la fuerza.
- Para resolverlo haría falta un ensayo **sin raíl** (da Ls = Lls + Lm0).
- El supuesto Llr = 0 **no es** la causa de que el ajuste falle por encima de 24 Hz: con cualquier Llr constante, la curva a s = 1 sale idéntica. Ver la [sección 9.7](#97-puede-deberse-a-llr-y-rr).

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

**Archivo:** [`models/Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx)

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

*Figura 12 — "Parámetros constantes" ([`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) §3). Izquierda: Excel a s = 1 frente al modelo con parámetros constantes. Derecha: error por frecuencia; por encima de 24 Hz es siempre positivo (el modelo da más fuerza de la real).*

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

*Figura 13 — "Las dos hipótesis" ([`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) §4). Porcentaje del valor a baja frecuencia que necesita cada parámetro para reproducir la fila s = 1. Hasta 24 Hz los dos se dejan constantes (100 %).*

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

*Figura 14 — "Prueba con puntos en movimiento" ([`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) §5). |Error| de cada punto frente a f_sl. Por debajo de 24 Hz las tres hipótesis se solapan. Por encima, la constante (azul) se dispara y A y B se quedan más abajo. Los puntos con f_sl < 3 Hz tienen 8–14 % de error en las tres.*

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

### 9.6 Por qué falla: descartes y localización del problema

**Archivo:** [`models/Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx). Usa solo `datosDLIM_H8.xlsx`.

Las secciones anteriores muestran **que** el modelo constante falla por encima de f_sl ≈ 24 Hz. Este script intenta averiguar **por qué**: descarta las causas que se pueden descartar con los datos y comprueba si el problema está en el raíl o en el primario.

#### Resumen

| Pregunta | Respuesta | Figura |
|---|---|---|
| ¿Hay problema? | Sí: por encima de 24 Hz el modelo da hasta un 89 % más de fuerza que el JMAG. | 15 |
| ¿Es el efecto de borde? | No: el error aparece a s = 1, donde v = 0 y el efecto de borde no existe. | 15 |
| ¿Es saturación? | No: el error a f alta es igual a 50, 70 y 100 A. | 16 |
| ¿Es el paso polar? | No: τ solo escala los parámetros (sin figura). | — |
| ¿Raíl o primario? | Raíl: el error se ordena por f_sl, no por f. | 17 |
| ¿Qué mecanismo físico? | Probablemente el efecto pelicular en el raíl. Falta el espesor del raíl para comprobarlo. | 18 |

#### El problema (sección 2 del script) y descarte del efecto de borde (sección 3)

![Fuerza a s = 1 del JMAG frente al modelo constante, y error del modelo frente a f](img/modelado_dlim/causa_fig1.png)

*Figura 15 — "Problema a s = 1" ([`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) §2).*

- **Qué se compara:** con el vehículo parado (s = 1), f y f_sl son la misma frecuencia. El modelo usa los parámetros constantes sacados de la recta de 3–24 Hz.
- **Izquierda:** el JMAG (círculos) y el modelo (línea) suben hasta ~1050 N cerca de 8 Hz y luego bajan. Coinciden hasta la línea de 24 Hz; por encima, el modelo queda **siempre por encima** del JMAG, y cada vez más.
- **Derecha:** el error oscila entre −4 % y +4 % hasta 24 Hz. Por encima sube: ~+12 % a 30 Hz, una meseta en torno al +30 % entre 48 y 57 Hz, y +89 % a 69 Hz.
- **Descarte del efecto de borde:** a s = 1, v = 0, Q → ∞, Lme = Lm0 y Rme = 0. En esta fila el efecto de borde no existe, y aun así aparece la desviación. Por tanto no es el efecto de borde.

#### Descarte de la saturación (sección 4 del script)

![Error del modelo constante a s = 1 con las hojas de 50, 70 y 100 A](img/modelado_dlim/causa_fig2.png)

*Figura 16 — "Saturación: error frente a f" ([`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) §4).*

- **Qué se compara:** la misma curva de error que en la figura 15, con las hojas de 50, 70 y 100 A. Cada hoja tiene su propia recta hasta 24 Hz (Tr = 20,50 / 21,05 / 20,39 ms).
- **70 y 100 A** están prácticamente superpuestas en todo el rango.
- **50 A** sigue la misma forma, con más ruido:
  - por debajo de 10 Hz queda unos 10 puntos más abajo (~−10 %);
  - a 60–69 Hz se aplana en ~57 %.
- **Razonamiento:** si la causa fuera la saturación, la curva de 100 A estaría claramente por encima de la de 50 A a f alta, y no lo está. La diferencia entre corrientes aparece a f **baja** (3–9 Hz): es la saturación leve descrita en la [sección 4.3](#43-resultados-100-a-324-hz), en la zona donde el modelo acierta.

#### Descarte del paso polar (sección 5 del script)

Se recalculan Lm0, Rr y D_ef con τ = 0,09 / 0,114 / 0,14 m. Tr y K no dependen de τ.

| τ [m] | Lm0 [mH] | Rr [Ω] | D_ef [m] | D_ef/(4τ) | Error rms |
|---|---|---|---|---|---|
| 0,090 | 4,015 | 0,1969 | 1,393 | 3,87 | 7,13 % |
| 0,114 | 5,085 | 0,2494 | 1,765 | 3,87 | 7,13 % |
| 0,140 | 6,245 | 0,3062 | 2,168 | 3,87 | 7,13 % |

τ solo escala los parámetros: el error no cambia.

#### Prueba clave: ¿raíl (f_sl) o primario (f)? (sección 6 del script)

![Error del modelo frente a f_sl y frente a f, coloreado por slip](img/modelado_dlim/causa_fig3.png)

*Figura 17 — "Error frente a f_sl y frente a f" ([`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) §6).*

- **La idea:** con el vehículo parado, f y f_sl coinciden y no se pueden separar. Con el motor en movimiento, f_sl = s·f, así que se separan.
  - Si la causa estuviera en el **primario** (por ejemplo, pérdidas en el hierro), el error dependería de f.
  - Si está en el **raíl** (efecto pelicular, reparto de la corriente), dependería de f_sl.
- **Qué se dibuja:** las dos subgráficas tienen los mismos 221 puntos (0,1 ≤ s ≤ 1, F > 200 N) con el mismo error del modelo constante con D_ef. Solo cambia el eje horizontal. El color es el slip.
- **Izquierda (frente a f_sl):** los puntos forman una "V" bastante ordenada.
  - El error está alrededor de 0 entre ~5 y ~24 Hz.
  - Por encima de ~30 Hz sube de forma clara, hasta +30 %.
  - El grupo de +5 a +14 % con f_sl < 5 Hz son los puntos cerca de la velocidad síncrona, donde Duncan aproxima peor el efecto de borde ([sección 9.4](#94-conclusiones)).
- **Derecha (frente a f):** los mismos puntos están mucho más revueltos. A 50–69 Hz hay errores entre −7 % y +30 % mezclados.

| Medida | Frente a f_sl | Frente a f | Frente a v |
|---|---|---|---|
| Correlación con el error | 0,64 | 0,22 | −0,35 |
| Dispersión media dentro de tramos de 6 Hz | 4,2 % | 6,7 % | — |

Ejemplo con la misma frecuencia del inversor, f = 60 Hz:

| s | f_sl [Hz] | Error |
|---|---|---|
| 0,1 | 6 | +2,7 % |
| 0,3 | 18 | −4,4 % |
| 0,5 | 30 | +2,8 % |
| 0,7 | 42 | +4,7 % |
| 0,9 | 54 | +24,7 % |

Con la misma f, el error solo se dispara cuando f_sl es alta.

**Matiz:** por encima de 30 Hz, en la gráfica izquierda la "V" se abre en dos ramas.
- Los puntos de slip alto (s ≈ 0,9–1, vehículo lento, en amarillo) llegan a +20–30 %.
- Los de slip medio (s ≈ 0,5–0,7) se quedan entre 0 y +8 %.

Para la misma f_sl, cuanto más rápido va el vehículo, menor es el error. Probablemente se mezcla con el efecto de borde: el término de Duncan reduce la fuerza del modelo con la velocidad y compensa en parte la sobreestimación (de ahí la correlación de −0,35 con v). **No está demostrado.** No invalida la conclusión, porque f_sl ordena el error mucho mejor que f, pero indica que f_sl no lo explica todo por sí sola.

**Conclusión:** el error se ordena por la frecuencia que ve el raíl, no por la del inversor. El problema está en cómo se modela el **raíl**, no el primario.

#### Indicio físico: profundidad de penetración (sección 7 del script)

![Profundidad de penetración en aluminio frente a f_sl](img/modelado_dlim/causa_fig4.png)

*Figura 18 — "Profundidad de penetración en el raíl" ([`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) §7).*

- **Qué se dibuja:** δ = √(2ρ/(ω·μ0)) con ρ = 2,82·10⁻⁸ Ω·m (aluminio puro a 20 °C). Es la profundidad a la que penetran las corrientes inducidas en el aluminio. Una aleación tiene mayor resistividad, y con ella toda la curva sube.
- **Valores:** δ ≈ 30 mm a 8 Hz, 17 mm a 24 Hz y 12 mm a 50 Hz.
- **Lo que falta:** el espesor del raíl está sin rellenar (`e_rail = NaN`, **[SIN CONFIRMAR]**). Por eso todavía no aparece en la figura la línea del espesor ni el punto de cruce con δ.
- **Cómo se usará:** si el cruce cae cerca de 24 Hz, encajará con la explicación del efecto pelicular.
  - Por debajo de esa frecuencia, la corriente usa todo el espesor del raíl y Rr y Lm fijos valen.
  - Por encima, la corriente se concentra cerca de la superficie y el circuito equivalente cambia.
  - Es un **indicio**, no una prueba.

#### Conclusiones

**Demostrado con datos (`datosDLIM_H8.xlsx`):**
- El modelo con parámetros constantes **sobreestima la fuerza** cuando f_sl pasa de ~24 Hz.
- **No es el efecto de borde:** el error aparece con v = 0.
- **No es saturación:** el error a f alta es igual a 50, 70 y 100 A. La saturación leve que hay está a f baja (3–9 Hz).
- **No es el paso polar:** τ solo escala los parámetros.
- **El problema está en el raíl:** el error depende de f_sl, no de f.

**Probable, sin demostrar:**
- **Efecto pelicular y redistribución de la corriente** en el raíl macizo, que hacen que la impedancia equivalente del secundario dependa de f_sl.
- No se puede saber si lo que cambia es la Rr equivalente o la Lm equivalente. Las dos opciones corrigen el error casi igual de bien ([sección 9.3](#93-prueba-independiente-con-los-puntos-en-movimiento)), y con solo la fuerza no se distinguen.

**Para confirmarlo, pedir al JMAG:**
- Espesor del raíl (para rellenar `e_rail`).
- Tensión, corriente, P y Q por fase a s = 1 a varias frecuencias. Separa la parte resistiva de la inductiva y decide entre Rr y Lm.
- Mapas de densidad de corriente en el raíl a 10, 30 y 60 Hz. Sería la prueba visual directa del efecto pelicular.
- Si el modelo de JMAG incluye pérdidas en el hierro.

**Consecuencia práctica:** al acelerar con el H8, f_sl se queda entre ~8 y ~25 Hz, donde el modelo constante funciona bien. No hace falta corregir nada para la aceleración ([sección 9.5](#95-por-qué-no-afecta-a-la-aceleración-del-h8)).

### 9.7 ¿Puede deberse a Llr y Rr?

> **[CALCULADO FUERA DEL REPO]** — Los números de esta sección se han calculado con `datosDLIM_H8.xlsx` y las mismas fórmulas y el mismo procedimiento que [`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx): recta hasta 24 Hz; D_ef ajustada con los 202 puntos en movimiento; error rms separado en f_sl ≤ 24 Hz y f_sl > 24 Hz. El script todavía no está en el repositorio.

La deducción de la [sección 4.1](#41-idea-y-deducción) supone que **Llr y Rr son constantes** y que **Llr = 0**. Esta sección comprueba cuál de esas dos suposiciones puede explicar el fallo por encima de 24 Hz.

#### 1) Una Llr constante NO lo arregla

La fuerza a s = 1 solo depende de dos combinaciones de parámetros, **Tr = Lr/Rr** y **Lm0²/Lr**, y las dos salen fijadas por la recta. Si se supone otra Llr constante y se vuelven a identificar Lm0 y Rr, la curva F(f) a s = 1 sale **exactamente igual**, y también su error:

| Llr supuesta | Lm0 [mH] | Rr [Ω] | Error a s = 1 (24 / 30 / 69 Hz) | D_ef [m] | Error en movimiento, f_sl ≤ 24 Hz | Error en movimiento, f_sl > 24 Hz |
|---|---|---|---|---|---|---|
| 0 | 5,085 | 0,2494 | +1,0 / +11,7 / +88,8 % | 1,764 | 4,20 % | 11,47 % |
| 0,1·Lm0 | 5,594 | 0,3017 | +1,0 / +11,7 / +88,8 % | 1,901 | 4,71 % | 11,00 % |
| 0,3·Lm0 | 6,611 | 0,4214 | +1,0 / +11,7 / +88,8 % | 2,186 | 5,52 % | 10,58 % |
| 0,5·Lm0 | 7,628 | 0,5611 | +1,0 / +11,7 / +88,8 % | 2,466 | 6,09 % | 10,43 % |
| 1,0·Lm0 | 10,171 | 0,9974 | +1,0 / +11,7 / +88,8 % | 3,127 | 6,96 % | 10,36 % |

- A s = 1 no cambia nada: el supuesto **Llr = 0 no es la causa** del fallo.
- En movimiento, una Llr mayor mejora un poco la zona alta (de 11,5 % a 10,4 %), pero empeora la zona de trabajo (de 4,2 % a 7,0 %). En conjunto, no compensa.
- De paso se ve que **D_ef también depende de Llr** (de 1,76 m a 3,13 m): es otro motivo para tratarla como parámetro de ajuste y no como una longitud física.

**Conclusión:** con parámetros **constantes**, ningún reparto de Llr y Rr puede reproducir la curva por encima de 24 Hz. El problema es que el raíl no se comporta como **una sola** R y **una sola** L: sus valores equivalentes cambian con f_sl.

#### 2) Qué tendría que cambiar con f_sl, y en qué sentido

A frecuencia alta (ωe·Tr ≫ 1), la fórmula del Paso 4 se aproxima a:

```
F ≈ (3/2)·(π/τ)·I² · Lm0²·Rr / (ωe·Lr²)        →    F·f ≈ constante
```

Es decir, con parámetros constantes el modelo predice que **F·f tiende a un valor constante**. En el JMAG, en cambio, F·f **baja**:

| f [Hz] (s = 1) | 24 | 30 | 45 | 60 | 69 |
|---|---|---|---|---|---|
| F·f, Excel [N·Hz] | 14 683 | 13 755 | 12 991 | 11 408 | 8 578 |
| F·f, modelo constante [N·Hz] | 14 836 | 15 365 | 15 926 | 16 132 | 16 198 |

Para que el modelo siga al JMAG, la combinación **Lm²·Rr/Lr²** tiene que **bajar** al subir f_sl. Hay tres formas de conseguirlo:

| Hipótesis | Qué cambia | Cuánto, para reproducir s = 1 |
|---|---|---|
| A | **Rr baja** (Lm y Llr fijas) | Hasta el 52 % a 69 Hz (0,249 → 0,131 Ω) |
| B | **Lm baja** (Rr y Llr fijas) | Hasta el 12 % a 69 Hz (5,09 → 0,60 mH) |
| C | **Llr sube** (Rr y Lm0 fijas) | 0,17 mH (3 % de Lm0) a 27 Hz, 0,31 mH (6 %) a 30 Hz, 0,56 mH (11 %) a 45 Hz, 0,98 mH (19 %) a 60 Hz, 1,92 mH (38 %) a 69 Hz |

Las tres reproducen la fila s = 1 exactamente; la hipótesis C, con un error de 3,5·10⁻¹⁴ %. Probadas con los puntos en movimiento (que no se usan para construirlas):

| Hipótesis | D_ef [m] | Error total | f_sl ≤ 24 Hz | f_sl > 24 Hz |
|---|---|---|---|---|
| Constante | 1,764 | 7,13 % | 4,20 % | 11,47 % |
| A: Rr variable | 1,794 | 4,85 % | 4,20 % | 6,15 % |
| B: Lm variable | 1,805 | 5,01 % | 4,20 % | 6,56 % |
| C: Llr variable | 1,817 | 5,19 % | 4,21 % | 7,03 % |

Las tres reducen el error por encima de 24 Hz a algo más de la mitad, con resultados parecidos entre sí. **Con solo la fuerza no se puede saber cuál es la buena.**

#### 3) Qué dice la física (contraste, no demostración)

- **El efecto pelicular "clásico" empujaría en el sentido contrario.** En un conductor macizo, al subir la frecuencia, la corriente se concentra en la superficie: la **resistencia en alterna sube** y la inductancia interna baja. Es lo que pasa en las barras profundas de los motores rotativos. Con el modelo a 60 Hz y s = 1:
  - Rr × 1,2 → la fuerza **sube** un 19,1 %;
  - Rr × 0,8 → la fuerza **baja** un 19,5 %;
  - Llr = 0,2·Lm0 (con Rr y Lm0 fijas) → la fuerza **baja** un 30,2 %.

  Si el efecto pelicular solo subiera Rr y bajara Llr, el modelo daría **todavía más** fuerza de la real y el error **aumentaría**. Los datos piden lo contrario.
- **La hipótesis A (Rr baja) es poco plausible físicamente:** la resistencia en alterna de un conductor no disminuye con la frecuencia. Ajusta bien los números, pero como parámetro de ajuste, no como descripción física.
- **Las hipótesis B (Lm baja) y C (Llr sube) sí son coherentes** con una explicación física. Al subir f_sl, el campo penetra menos en el raíl (δ ≈ 17 mm a 24 Hz, ver la figura 18) y las corrientes inducidas lo "apantallan": una parte menor del flujo del primario acopla con el raíl. En el circuito equivalente eso aparece como **menos inductancia magnetizante** o como **más dispersión del secundario**. Las dos formas son casi equivalentes en la fuerza, y por eso B y C dan errores tan parecidos.
- Que esta sea la explicación correcta **no está demostrado**: es la interpretación compatible con los datos y con la física de los conductores macizos.

#### 4) Resumen y cómo distinguirlo

| Afirmación | Estado |
|---|---|
| Con Llr y Rr **constantes** no se puede reproducir la curva por encima de 24 Hz, valga lo que valga Llr | ✅ Demostrado (tabla del punto 1) |
| El supuesto Llr = 0 no es la causa del fallo | ✅ Demostrado |
| Los parámetros equivalentes del raíl tienen que depender de f_sl, de forma que Lm²·Rr/Lr² baje | ✅ Demostrado (tendencia de F·f) |
| Una Rr que baje, una Lm que baje o una Llr que suba corrigen el error casi igual | ✅ Comprobado con los puntos en movimiento |
| Lo físicamente más coherente es que baje Lm o suba Llr (apantallamiento del campo), no que baje Rr | ⚠️ Interpretación, sin demostrar |
| Cuál de los tres parámetros cambia de verdad | ❌ No se puede saber con la fuerza |

**Para distinguirlo** hacen falta tensión, corriente, P y Q por fase a s = 1 a varias frecuencias:
- **P** (potencia activa) depende sobre todo de la parte resistiva: separa Rr.
- **Q** (potencia reactiva) depende de la parte inductiva: separa Lm de Llr.
- Si además se hace el ensayo sin raíl (Ls = Lls + Lm0), se puede saber si lo que cambia es la magnetizante o la dispersión.
- Ver los pendientes de la [sección 12](#12-pendientes-y-preguntas-abiertas).

---

## 10. Mapa de figuras

Todas las figuras se generan al ejecutar los *live scripts* de [`models/`](../models/). Las imágenes de este documento son las que hay guardadas dentro de cada `.mlx`; se han extraído sin modificar a [`docs/img/modelado_dlim/`](img/modelado_dlim/). Las de `Resultados_v_cte.mlx` son pequeñas porque el script las guarda así. Si cambian los resultados, hay que volver a ejecutar el script y volver a extraer las imágenes.

| Nº | Figura (título) | Archivo y sección | Imagen | Dónde aparece | Qué muestra |
|---|---|---|---|---|---|
| 1 | *Validez de la recta*: "Linealización (s = 1)" + "Error de la recta" | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) (inicio) | [rb_fig1.png](img/modelado_dlim/rb_fig1.png) | [4.2](#42-hasta-qué-frecuencia-vale-la-recta) | Puntos ω/F frente a ω² coloreados por frecuencia; error de la recta según la frecuencia máxima (límite 3 %) |
| 2 | "Validez de la recta" | [`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) §2 | [altas_fig1.png](img/modelado_dlim/altas_fig1.png) | [4.2](#42-hasta-qué-frecuencia-vale-la-recta) | Error de la recta según la frecuencia máxima |
| 3 | "Linealización (s = 1, 3-24 Hz)" | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | [rb_fig3.png](img/modelado_dlim/rb_fig3.png) | [4.3](#43-resultados-100-a-324-hz) | Recta ajustada sobre los puntos hasta 24 Hz |
| 4 | "Fuerza JMAG a 100 A" (Excel s = 1 + modelo + línea de 24 Hz) | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | [rb_fig2.png](img/modelado_dlim/rb_fig2.png) | [4.3](#43-resultados-100-a-324-hz) | Curva de fuerza a s = 1 y modelo con Tr, K; se separa por encima de 24 Hz |
| 5 | "Error del modelo frente a D" | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | [rb_fig4.png](img/modelado_dlim/rb_fig4.png) | [5.2](#52-resultados) | Curva de error con mínimo en D_ef; marca de la D física |
| 6 | "Excel (o) frente a modelo con D_ef (-)" | [`Resultados_rotor_bloqueado.mlx`](../models/Resultados_rotor_bloqueado.mlx) | [rb_fig5.png](img/modelado_dlim/rb_fig5.png) | [5.2](#52-resultados) | Fuerza frente a f para s = 0,2/0,4/0,6/0,8: puntos JMAG y líneas del modelo |
| 7–9 | "Caso 1/2/3: s = …, f = … Hz" | [`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx) | [vcte_fig1](img/modelado_dlim/vcte_fig1.png), [vcte_fig2](img/modelado_dlim/vcte_fig2.png), [vcte_fig3](img/modelado_dlim/vcte_fig3.png) | [8.2](#82-resultados) | Transitorio de F (con líneas teórica y Excel), iqs/ids, Lme/Rme |
| 10 | "Efecto de borde: Lme y Rme frente a v" | [`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx) | [vcte_fig4.png](img/modelado_dlim/vcte_fig4.png) | [8.2](#82-resultados) | Fórmula de Duncan 0–15 m/s + puntos de Simulink y teóricos (verificación) |
| 11 | "Validación con JMAG" | [`Resultados_v_cte.mlx`](../models/Resultados_v_cte.mlx) (final) | [vcte_fig5.png](img/modelado_dlim/vcte_fig5.png) | [8.3](#83-interpretación) | F frente a v (JMAG y Simulink) y error frente a v (validación) |
| 12 | "Parámetros constantes" | [`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) §3 | [altas_fig2.png](img/modelado_dlim/altas_fig2.png) | [9.1](#91-el-problema) | Excel frente al modelo constante a s = 1 y error por frecuencia |
| 13 | "Las dos hipótesis" | [`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) §4 | [altas_fig3.png](img/modelado_dlim/altas_fig3.png) | [9.2](#92-dos-explicaciones-probadas) | % de cambio de Rr y de Lm necesarios frente a f_sl |
| 14 | "Prueba con puntos en movimiento" | [`Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) §5 | [altas_fig4.png](img/modelado_dlim/altas_fig4.png) | [9.3](#93-prueba-independiente-con-los-puntos-en-movimiento) | Error de cada punto frente a f_sl para las tres hipótesis |
| 15 | "Problema a s = 1" | [`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) §2 | [causa_fig1.png](img/modelado_dlim/causa_fig1.png) | [9.6](#96-por-qué-falla-descartes-y-localización-del-problema) | Fuerza a s = 1 (JMAG y modelo constante) y error frente a f |
| 16 | "Saturación: error frente a f" | [`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) §4 | [causa_fig2.png](img/modelado_dlim/causa_fig2.png) | [9.6](#96-por-qué-falla-descartes-y-localización-del-problema) | Error del modelo constante a s = 1 con las hojas de 50, 70 y 100 A |
| 17 | "Error frente a f_sl y frente a f" | [`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) §6 | [causa_fig3.png](img/modelado_dlim/causa_fig3.png) | [9.6](#96-por-qué-falla-descartes-y-localización-del-problema) | Mismo error dibujado frente a f_sl y frente a f, coloreado por slip |
| 18 | "Profundidad de penetración en el raíl" | [`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) §7 | [causa_fig4.png](img/modelado_dlim/causa_fig4.png) | [9.6](#96-por-qué-falla-descartes-y-localización-del-problema) | δ del aluminio frente a f_sl; falta la línea del espesor del raíl |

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
- [ ] Espesor del raíl (rellenar `e_rail` en la sección 7 de [`Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx)).
- [ ] Mapas de densidad de corriente en el raíl a 10, 30 y 60 Hz (JMAG), y si el modelo JMAG incluye pérdidas en el hierro.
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
| 6. f_sl alta | [`models/Comparacion_frecuencias.mlx`](../models/Comparacion_frecuencias.mlx) | Tablas de la [sección 9](#9-paso-6--comportamiento-a-f_sl-alta) |
| 6b. Causa del error a f_sl alta (descartes y f_sl frente a f) | [`models/Causa_fallo_altas_frecuencias.mlx`](../models/Causa_fallo_altas_frecuencias.mlx) | [Sección 9.6](#96-por-qué-falla-descartes-y-localización-del-problema) y cocientes de saturación de la [sección 4.3](#43-resultados-100-a-324-hz) |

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
