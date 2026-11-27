# RK4 vectorial para un circuito RLC

Actividad del tema 6.3 de Métodos Numéricos, Instituto Tecnológico Superior de Xalapa. Calculamos cómo cambian la carga y la corriente de un circuito RLC en su respuesta libre mediante Runge-Kutta de cuarto orden en Java.

## Reporte en PDF

**[Abrir el reporte completo en PDF](Reporte-RK4-Circuito-RLC.pdf)**

El reporte de diez páginas incluye el marco teórico, la deducción del sistema de primer orden, un paso resuelto a mano, las tres tablas completas, la gráfica comparativa y las conclusiones. En las páginas 8 a 10 están las capturas reales de las ejecuciones en Visual Studio Code con los tres tamaños de paso.

**Entrega del 29 de noviembre de 2026.** Docente Víctor Hugo Vásquez Herrera.

## Integrantes

- Mauricio Ahued Cortés
- Fátima Itzel Martínez Salamanca
- Aretzy Esmeralda Morales Merino

## Archivos de la práctica

```text
rk4-circuito-rlc/
├── README.md
├── RK4CircuitoRLC.java
└── Reporte-RK4-Circuito-RLC.pdf
```

- [Código fuente Java](RK4CircuitoRLC.java), con el cálculo del sistema, las cuatro pendientes y la actualización de carga y corriente.
- [Reporte en PDF](Reporte-RK4-Circuito-RLC.pdf), con el desarrollo, los resultados y las evidencias.

## Problema que resolvemos

El circuito tiene inductancia de 1 H, resistencia de 0.4 Ω y capacitancia de 1 F. Su carga cumple la ecuación `q'' + 0.4q' + q = 0`, con `q(0) = 1 C` y corriente inicial `q'(0) = 0 A`.

Al definir `y1 = q` y `y2 = q'`, obtenemos el sistema:

```text
y1' = y2
y2' = -0.4y2 - y1
Y(0) = (1, 0)
```

Comparamos la carga calculada en Java con la solución exacta:

```text
omega = sqrt(0.96)
q_exact(t) = exp(-0.2t) * [cos(omega*t) + (0.2/omega) * sin(omega*t)]
error_abs = abs(q_exact(t) - y1(t))
```

## Clonar y compilar

Necesitas Git y un JDK con los comandos `java` y `javac` disponibles en la terminal. La compilación y las corridas se comprobaron con OpenJDK 21. El programa usa las clases estándar de Java.

```sh
git clone https://github.com/mahued73/metodos-numericos.git
cd metodos-numericos/rk4-circuito-rlc
javac -encoding UTF-8 RK4CircuitoRLC.java
```

## Ejecutar las tres corridas

Desde la misma carpeta, ejecuta:

```sh
java RK4CircuitoRLC 0.20
java RK4CircuitoRLC 0.10
java RK4CircuitoRLC 0.05
```

Si ejecutas `java RK4CircuitoRLC` sin argumento, el programa usa `h = 0.20 s`. Para elegir otro paso, escribe un número positivo con punto decimal.

En cada corrida se calculan 25 pasos además del punto inicial. Esto produce 26 filas de datos. Al mantener fijo el número de pasos, el tiempo final cambia con `h`.

| Paso h (s) | Pasos | Filas de datos | Tiempo final (s) | Carga numérica final (C) |
| ---: | ---: | ---: | ---: | ---: |
| 0.20 | 25 | 26 | 5.00 | -0.00556193916178 |
| 0.10 | 25 | 26 | 2.50 | -0.38796273676239 |
| 0.05 | 25 | 26 | 1.25 | 0.41370643696296 |

## Ejecutar en Visual Studio Code

1. Abre la carpeta `rk4-circuito-rlc` en Visual Studio Code.
2. Abre una terminal integrada desde el menú **Terminal → Nueva terminal**.
3. Comprueba que `java -version` y `javac -version` respondan.
4. Ejecuta el comando de compilación y los tres comandos de ejecución indicados arriba.

La salida aparece en esa terminal. Las capturas del reporte muestran las corridas con `h = 0.20`, `0.10` y `0.05 s`.

## Cómo leer la salida

El programa imprime los resultados en CSV. La fila `n = 0` contiene la condición inicial y la fila `n = 25` corresponde al último paso.

| Columna | Significado |
| --- | --- |
| `n` | Número de iteración |
| `t` | Tiempo en segundos |
| `y1` | Carga calculada por RK4, en coulombs |
| `y2` | Corriente calculada por RK4, en amperes |
| `q_exact` | Carga obtenida con la solución analítica, en coulombs |
| `error_abs` | Diferencia absoluta entre la carga exacta y la numérica, en coulombs |

## Comparación al mismo tiempo

Para comparar los tres pasos usamos `t = 1 s`, que pertenece a las tres mallas. La carga exacta en ese instante es `0.59496623263789 C`.

| Paso h (s) | Iteración | Carga RK4 (C) | Error absoluto (C) |
| ---: | ---: | ---: | ---: |
| 0.20 | 5 | 0.59497773271304 | 1.1500075e-05 |
| 0.10 | 10 | 0.59496693439301 | 7.0175512e-07 |
| 0.05 | 20 | 0.59496627586303 | 4.3225145e-08 |

Al reducir el paso a la mitad, el error en ese instante disminuye aproximadamente 16 veces, en concordancia con el cuarto orden de RK4. Las tablas y la gráfica completas están en el [reporte en PDF](Reporte-RK4-Circuito-RLC.pdf).

## Salida completa con h igual a 0.20 s

```csv
n,t,y1,y2,q_exact,error_abs
0,0.00000000,1.00000000000000,0.00000000000000,1.00000000000000,0.00000000000000e+00
1,0.20000000,0.98058933333333,-0.19092906666667,0.98058732460133,2.00873200262297e-06
2,0.40000000,0.92510153214891,-0.35986444899396,0.92509706961467,4.46253423258547e-06
3,0.60000000,0.83843611130261,-0.50202457888528,0.83842905768548,7.05361713493335e-06
4,0.80000000,0.72631042313453,-0.61402133760058,0.72630093577324,9.48736129124939e-06
5,1.00000000,0.59497773271304,-0.69388273692894,0.59496623263789,1.15000751512717e-05
6,1.20000000,0.45094643493130,-0.74101960027583,0.45093356139015,1.28735411465408e-05
7,1.40000000,0.30071108333596,-0.75614182549456,0.30069763750665,1.34458293038486e-05
8,1.60000000,0.15050462772505,-0.74113131384109,0.15049150963493,1.31180901181693e-05
9,1.80000000,0.00607972253536,-0.69887976504080,0.00606786526877,1.18572665898375e-05
10,2.00000000,-0.12747475018365,-0.63310025413020,-0.12748444506208,9.69487842930605e-06
11,2.20000000,-0.24587762092693,-0.54812182480356,-0.24588434314737,6.72222044226234e-06
12,2.40000000,-0.34575736081570,-0.44867627472003,-0.34576044329058,3.08247488300939e-06
13,2.60000000,-0.42471132230513,-0.33968590196941,-0.42471028266405,1.03964108305599e-06
14,2.80000000,-0.48132330462115,-0.22606027089530,-0.48131787463141,5.42998974578657e-06
15,3.00000000,-0.51514197492871,-0.11250909040116,-0.51513211678419,9.85814451226474e-06
16,3.20000000,-0.52662398138917,-0.00337713522773,-0.52660989059692,1.40907922483446e-05
17,3.40000000,-0.51704665210479,0.09749415978020,-0.51702874741049,1.79046942944128e-05
18,3.60000000,-0.48839596295738,0.18687518027934,-0.48837486439626,2.10985611218129e-05
19,3.80000000,-0.44323596796517,0.26222483231632,-0.44321246467568,2.35032894921883e-05
20,4.00000000,-0.38456611984534,0.32173496618480,-0.38454112971990,2.49901254421037e-05
21,4.20000000,-0.31567287827403,0.36434330361179,-0.31564740182940,2.54764446299682e-05
22,4.40000000,-0.23998173035330,0.38971679445205,-0.23995680137678,2.49289765167360e-05
23,4.60000000,-0.16091526115027,0.39820831392233,-0.16089189671653,2.33644337323535e-05
24,4.80000000,-0.08176224693840,0.39079040901429,-0.08174139930199,2.08476364104981e-05
25,5.00000000,-0.00556193916178,0.36897039692275,-0.00554445182409,1.74873376900513e-05
```
