# Estructura de los apuntes

Fuentes: fotos de papel en `papel/AAAA-MM-DD/` (los escaneos de WhatsApp están en `v2/`), `material/AF_1_series_fourier_comp.pdf` (diapositivas, 56 en total), `AF_2_1_transformada_fourier_comp.pdf` (Tema 2; está en la raíz del repo, no en `material/`; 21 diapositivas, hasta la Prop. 2.25) y `papel/teorema_1_33.pdf`.

## Por día → sección del LaTeX (`teoria/SeriesFourier.tex` y, desde el 29/10, `teoria/TransformadaFourier.tex`)

| Día | Fotos | Sección | Contenido |
|---|---|---|---|
| 10/09 | 2 PXL | 1.1–1.3 | Previos, historia, periódicas, coeficientes $a_n,b_n$ |
| 18/09 | 2 v2 (págs. 3–4) | 1.4–1.6 | Forma compleja ($n\le-1$), toro, $C(\mathbb T)$, polinomios trigonométricos, Stone–Weierstraß, Prop. 1.1 |
| 22/09 | 3 PXL | 1.6–1.7 | $L_p$, Hölder, Prop. 1.2, $\hat f(n)$, ejemplo signo |
| 24/09 | 3 PXL | 1.7–1.8 | Ejemplo $t^2$, Prop. 1.4, Prop. 1.5 |
| 30/09 | 4 PXL | 1.9–1.10 | Convolución en $L_1$, Prop. 1.7, Dirichlet (Prop. 1.8) |
| 01/10 | 3 PXL | 1.10 | $\|D_N\|_1\sim\log N$, Teorema 1.9 (Banach–Steinhaus) |
| 06/10 | 4 PXL + 3 v2 (págs. 18–20) | 1.11 | Weierstraß M, Lema 1.11, Teoremas 1.12 y 1.13 (Dini), Corolario 1.14 |
| 08/10 | 3 v2 | 1.11.1, 1.12 | Ejemplos de Dini, Cesàro, Prop. 1.17 |
| 15/10 | 4 PXL (hojas 0–6) | 1.12–1.14 | Repaso de Cesàro, $f_\delta$, $\sigma_N=f*F_N$, Fejér (1.18, 1.19), núcleos de sumabilidad, enunciado 1.20 |
| 20/10 | 3 v2 | 1.14–1.15 | Demostración 1.20, Teoremas 1.21–1.24, Teorema 1.30 (incompleto) |
| ¿22/10? | `teorema_1_33.pdf` | 1.16 | Notación del s.o.n., Teorema 1.33 con demostración |
| 29/10 | 5 (fotos 01–04) | 1.16 | Recordatorio de $L_2$, $S_N$ como mejor aproximación, Teorema 1.36 (Bessel), Corolario 1.37, Lema 1.39, Teorema 1.38 (Riesz–Fischer), Teorema 1.40, Parseval y ejemplo con $t$ |

### Transformada de Fourier (`teoria/TransformadaFourier.tex`)

| Día | Fotos | Sección | Contenido |
|---|---|---|---|
| 29/10 | foto 05 | Motivación | De la serie a la integral de Fourier (motivación de la transformada) |
| 03/11 | 5 | Definición y primeros ejemplos; Propiedades elementales | Definición de $\hat f$ en $L_1(\mathbb R)$, ejemplos ($\chi_{[-a,a]}$, $e^{-|x|}$, gaussiana por contorno), tabla, Prop. 2.1, principio de la Prop. 2.2 |
| 05/11 | 6 | Propiedades elementales; Transformada y derivadas | Prop. 2.2 (Riemann–Lebesgue), $C_0(\mathbb R)$, Teorema 2.3, Prop. 2.4, Teorema 2.5 ($\widehat{f'}$ y $(\hat f)'$), gaussiana vía EDO |
| 12/11 | 3 (págs. 0–3) | Transformada y derivadas; Espacios $L_p$ | EDO lineal de orden $n$ con coeficientes constantes vía $\mathcal F$; ecuación del calor ($\hat u(\xi,t)=Ke^{-\alpha\xi^2t}$, «¿volver hacia atrás?»); espacios $L_p(\Omega)$: definición, norma, $L_\infty$, observaciones; Teorema 2.9 (Hölder) y principio de su demostración (convexidad de $e^u$) |
| 17/11 | 6 (fotos 00–05) | Espacios $L_p$; grupos; Convolución en $\mathbb R$ | Prop. 2.12 (inclusiones $L_p$), ejemplos, grupos, medida de Haar, dual, transformada en un grupo, convolución en $L_1(\mathbb R)$, Props. 2.13 y 2.14 (álgebra de Banach) |
| 19/11 | 4 (págs. 0–5) | Convolución en $\mathbb R$; Soporte…; Convolución con acotadas y $C_0$ | Convolución en $L_1(\mathbb R)$, $\widehat{f*g}=\hat f\,\hat g$, $*$ no tiene unidad; soporte, $C_0$, $C_{00}$, densidad de $C_{00}$ en $L_p$, traslaciones y su continuidad en $L_p$; $f\in L_1$, $g$ acotada $\Rightarrow f*g$ unif. continua; $f,g\in C_{00}\Rightarrow f*g\in C_{00}$; $f\in L_1$, $g\in C_0\Rightarrow f*g\in C_0$ |
| 26/11 | 4 (págs. 0–5) | Convolución con acotadas y $C_0$; Aproximaciones de la unidad | $f*g$ con $f\in L_p$, $g\in L_q$ (Young), Teorema 2.23 (derivada de $f*g$), aproximaciones de la unidad (def. y ejemplos: $\lambda f(\lambda x)$, funciones $C^\infty$ de soporte compacto, Poisson, Gauss–Weierstraß), Teorema 2.24 con demostración (el autor anota «creo que me falta un trozo») |
| 01/12 | 3 v2 (otra letra, solo en local) | Aproximaciones de la unidad; Fórmula de inversión | Final del apartado (2) del Teorema 2.24 y apartado (3) ($L_p$), con margen «01/12/26»; inversión: Teorema 2.26 ($\lim_\lambda\|f-\int\hat f(\xi)K(\xi/\lambda)e^{i\xi x}d\xi\|_1=0$), Teorema 2.27, Corolario 2.29, ecuación del calor (fórmula de inversión de la gaussiana) |
| 03/12 | 5 v2 (otra letra, solo en local), fotos 1–3 | Fórmula de inversión (final) | Ejemplos: ecuación del calor (fin), $\hat f=1/(1+\xi^2)^2$, una ecuación integral y una EDO resueltas con la transformada; Prop. 2.30 ($f\in C^2$, $f,f',f''\in L_1\Rightarrow\hat f\in L_1$); antitransformada $\bar{\mathcal F}$, ¿espacio donde $\mathcal F$ es biyectiva?, distribuciones $S'(\mathbb R)$, $\delta_0$ |

### Espacios de Hardy (`teoria/EspaciosHardy.tex`)

| Día | Fotos | Sección | Contenido |
|---|---|---|---|
| 03/12 | fotos 4–5 de `2026-12-03/v2/` | Planteamiento | Tema 3: planteamiento ($\mathbb T\leftrightarrow\mathbb D$, extender $f:\mathbb T\to\mathbb C$ a $\mathbb D$), notación $z=re^{it}$, coeficientes de Fourier y convolución en $\mathbb T$, $\sum\hat f(n)r^{|n|}e^{int}$, núcleo de Poisson $P_r$ |
| 10/12 | 4 PXL (`papel/2026-12-10/`) | El núcleo de Poisson y propiedades de $P[f]$ | Prop. 3.1 (propiedades (1)–(5) de $P_r$), $(P_r)$ núcleo de sumabilidad, Teorema 3.2 (convergencia en $C(\mathbb T)$ y $L_p(\mathbb T)$), Prop. 3.3 (Young $\|f*g\|_p \le \|f\|_1\|g\|_p$), cotas para $P[f](r\cdot)$ |

Las fechas en negrita (`\textbf{dd/mm/aa}`) marcan en el LaTeX dónde empieza cada clase.

## Sacado de apuntes de otra persona

El 01/12 y el 03/12 se han pasado de apuntes de otra persona (fotos solo en local, en `v2/`): final del Teorema 2.24, Teoremas 2.26 y 2.27, Corolario 2.29, ejemplos del 03/12, Prop. 2.30, antitransformada, distribuciones e inicio de Espacios de Hardy.

## Sacado solo de AF_1 (sin apuntes de clase)

Cada uno lleva una `nota` en el LaTeX que lo indica.

- 1.6: nota sobre Stone–Weierstraß (que $K$ sea compacto y el caso de $C([a,b])$).
- 1.14: Teorema 1.25, Corolarios 1.26 y 1.27, Teoremas 1.28 y 1.29.
- 1.15: Corolario 1.31 y teorema de convergencia en casi todo punto.
- 1.16: producto escalar en $L_2$, Prop. 1.32, pre-Hilbert/Hilbert, s.o.n.
- Tema 2 (AF_2): Prop. 2.6 (caso general; en clase solo $k=2$), Prop. 2.8, Teoremas 2.10 y 2.11, Prop. 2.25, solo con enunciado. El Teorema 2.7 es el apartado (2) del antiguo Teorema 2.5, que ahora solo contiene (1).
- Añadido el 14/11, tras revisar AF_1 completo (56 diapositivas): Prop. 1.6 (álgebra de Banach $(L_1,*)$), Teorema 1.10, Corolarios 1.15 y 1.16, condición de Hölder, variación acotada y funciones crecientes (diap. 30, sin número), Corolarios 1.34, 1.35 y 1.41. El corolario de Parseval pasa a llamarse Corolario 1.42. Además, la Prop. 1.1, la Prop. 1.2, la Prop. 1.7, la Prop. 1.8 y el Teorema 1.13 ya estaban en el LaTeX, pero sin número en el título: ahora lo llevan. El Lema 1.3 (ortogonalidad de $e^{int}$) está como ejemplo, sin número.

## Lo que no cuadra

1. **Falta la clase del 17/09.** Confirmado: el 15/09 no hubo clase y el 17/09 sí. Su contenido (principio de la forma compleja, Euler, $n\ge1$) está en el LaTeX pero no hay fotos: faltan las págs. 1–2 del cuaderno. Pendiente de subir `papel/2026-09-17/`.
2. **Hueco tras el 20/10.** La prueba del Teorema 1.30 queda en "continuará". `teorema_1_33.pdf` no tiene fecha. Falta el 22/10.
3. **13/10: no hubo clase** (confirmado). El 15/10 repite Cesàro del 8/10.
4. **En AF_1 y nunca en clase:** Teorema 1.10 (no convergencia en $L_1$), Corolarios 1.15 y 1.16, condición de Hölder y variación acotada. Desde el 14/11 están en el LaTeX con una `nota` (solo enunciados).
5. **Línea ilegible del 20/10:** "$\varepsilon_n\in\{1,-1\}\Rightarrow\sum\varepsilon_n/n^3\dots$ HR escrita". Está copiada literal.
6. **Cambios respecto al papel:**
   - $f_\delta=\frac1{2\delta}$ (en la foto pone "$-\frac12\delta$").
   - Cota $\eta/(2(1+M))$ en el Teorema 1.24 (en el papel, $\eta/2$ con interrogación).
   - Índice $k=1$ en $\sigma_N$ real (en el papel, $k=-N$).
7. **Erratas del LaTeX antiguo, sin corregir:**
   - "Hobson-Tonelli" (debería ser Tonelli).
   - Du Bois-Reymond 1873 (AF_1: 1876).
   - Notas al margen "Creo, no lo he copiado" y "valdría con N?".
8. **Teorema 2.24, entre el 26/11 y el 01/12.** En las hojas del 26/11 la prueba de (2) acaba con «creo que me falta un trozo». La primera foto del 01/12 (apuntes de otra persona) tiene ese final y el apartado (3) completo: hay que combinar las dos fuentes.
9. **01/12: faltan resultados.** Se salta del Teorema 2.27 al Corolario 2.29: no aparece el 2.28 (puede que sea el teorema de Lebesgue citado al pie de la foto 2, «si $g_n\to g$ en $\|\cdot\|_1$ hay una subsucesión que converge c.t.p.»). El 2.25 (densidad de $\mathcal D(\mathbb R)$ en $L_p$) no sale en clase: está solo en AF_2 (diap. 21/21) y se ha añadido solo con enunciado. Sigue sin confirmarse que el teorema de Lebesgue sea el 2.28: AF_2 acaba en el 2.25.
10. **12/11 incompleto.** La pág. 3 termina a mitad de la demostración de Hölder (Teorema 2.9), y el 17/11 empieza en la Prop. 2.12: falta el final de la prueba (completado en el LaTeX con una `nota`). Los resultados 2.6–2.8 y 2.10–2.11 no están en las fotos: se han añadido con los enunciados de AF_2 (2.6 y 2.8: diap. 5/21 y 6/21; 2.7 es el apartado (2) del antiguo Teorema 2.5; 2.10 Minkowski: diap. 8/21; 2.11 $L_p$ Banach: diap. 10/21), sin demostración salvo la inducción de 2.6. El 10/11 no hubo clase (confirmado), así que 2.6–2.8 no estaban en un día perdido: en clase solo se vio $k=2$ (05/11).
11. **27/10: no hubo clase** (confirmado). El 22/10 acaba en el Teorema 1.33 y el 29/10 empieza en el 1.36 (Bessel): 1.34 y 1.35 no se dieron en un día perdido: están en el LaTeX solo con el enunciado de AF_1 (diap. 50) y una `nota`, o se vieron el 22/10 o no se vieron.
12. **Orden distinto de AF_1:** la Prop. 1.4 va tras el ejemplo $t^2$; en AF_1, tras las definiciones.
13. **03/12, erratas del papel corregidas en el LaTeX:**
   - Ejemplo 1: en $x<0$ pone $(1-x)e^{-x}$ (es $e^{x}$) y el final sin el $\frac14$ ni $|x|$ en el exponente.
   - Ejemplo 2: pone $y=\frac{2}{\pi^{1/4}}e^{-2x^2}$; el factor correcto es $\sqrt2$.
   - Hardy: el resultado final pone $(f*P_r)(w)$ en vez de $(f*P_r)(u)$.
14. **03/12, cosas sin definir:** el enunciado de la Prop. 2.30 sale de la demostración; $S(\mathbb R)$ (Schwartz) se usa sin definir. El núcleo de Poisson $P_r$ ya se define al principio de su observación (copiado del último paso del papel).
