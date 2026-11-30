# Guion y preparación: PINNs (tema 4)

**Curso:** BCD5105 Modelado matemático, III cuatrimestre 2026

**Grupo:** 2

**Integrantes:** Daniel Vasquez Gonzalez, Santiago Villareal Arley, Maria José Gonzalez Quesada y Sharis Duarte Alvarado

**Fecha de la presentación:** jueves 3 de diciembre de 2026 (semana 13)

**Duración:** 15 a 20 minutos (objetivo: 18) + 5 minutos de preguntas

**Archivos:** `Presentacion_PINNs_Grupo2.pptx` (las notas del orador tienen el texto de cada diapositiva) y `PINN_Grupo2.ipynb` (demo en Colab, ya ejecutado como respaldo)

---

## 1. Reparto y tiempos

| Integrante | Diapositivas | Contenido | Tiempo |
|---|---|---|---|
| Daniel | 1 a 3 | Portada, motivación (censos de Costa Rica), dos formas de modelar | 2 min 45 s |
| Santiago | 4 a 7 | Analogía, cómo funciona por dentro, fórmula clave, autodiff | 4 min 15 s |
| María José | 8 a 11 | Directo e inverso, aplicaciones, demo: experimento y red común | 4 min |
| Sharis | 12 a 15 | Demo: PINN, cómo aprende, resultados, Costa Rica | 3 min 45 s |
| Daniel | 16 y 17 | Cuidado con λ, ventajas y limitaciones | 2 min |
| Sharis | 18 y 19 | Cuándo usar cada herramienta, tres ideas de cierre | 1 min |
| Todos | 20 y 21 | Referencias y preguntas | — |

Total: unos 17 min 45 s. Cada integrante habla entre 4 y 5 minutos. Ensayar al menos una vez con cronómetro.

---

## 2. Cómo correr la demo en vivo

1. Antes de la clase: abrir el notebook en Colab y correrlo completo una vez (*Entorno de ejecución → Ejecutar todo*, menos de 2 minutos). Así queda la sesión caliente y, si algo falla, ya están las salidas.
2. Tener abiertas dos pestañas: las diapositivas y Colab.
3. En vivo, cada quien corre las celdas de su parte. Las diapositivas 10 a 16 tienen las mismas figuras, así que si Colab falla se sigue con ellas sin perder el hilo.

| Diapositiva | Quién | Sección del notebook | Tarda |
|---|---|---|---|
| 10 | María José | 0 y 1 (preparación y datos) | ~5 s |
| 11 | María José | 2 y 2.1 (red común, 3 entrenamientos) | ~15 s |
| 12 y 13 | Sharis | 3 y 3.1 (PINN, 3 entrenamientos). Mientras entrena, explicar el bucle de 5 pasos | ~30 s |
| 14 | Sharis | 4 (tabla comparativa) | ~1 s |
| 15 | Sharis | 5 (Costa Rica) | ~12 s |
| 16 | Daniel | 6 (anexo λ): solo si sobra tiempo | ~30 s |

Los números de las diapositivas vienen de una corrida en CPU con PyTorch 2.12. En Colab pueden variar en el último decimal; las conclusiones no cambian.

---

## 3. Preguntas probables y respuestas

**¿Qué se gana al meterle la ecuación al entrenamiento cuando hay pocos datos o datos con ruido?** (María José o Sharis)
Dos cosas. Donde hay datos, la ecuación impide que la red persiga el ruido (error de 6 a 15 contra 11 a 36 de la red común). Donde no hay datos, la ecuación le dice cómo seguir: los tres entrenamientos de la PINN coinciden (1037 a 1039 el día 12) y los de la red común no (913 a 1112). Además, la PINN descubre r y K.

**¿Por qué la PINN no llega exacto a r = 0.9 y K = 1000?**
Por el ruido de los datos. Con 10 mediciones ruidosas, ningún método puede recuperar los valores exactos: `curve_fit`, que usa la fórmula exacta de la solución, da casi lo mismo (r = 0.870, K = 1036). La PINN llega al mejor resultado posible con esa información.

**¿Qué es un punto de colocación?**
Un instante del tiempo donde se revisa si la red cumple la ecuación. No necesita una medición: solo se evalúa la red y su derivada. En la demo usamos 100 puntos repartidos entre el día 0 y el 12. Por eso la física "llega" a donde no hay datos.

**¿Qué papel juega la diferenciación automática?**
Es lo que permite calcular dN/dt de la red, de forma exacta y sin malla. Es la misma herramienta de la semana 11: allá `backward()` derivaba el error respecto a los pesos; aquí `torch.autograd.grad` deriva la salida respecto a la entrada (el tiempo). Luego `backward()` se usa como siempre para entrenar.

**¿Cómo se escoge λ?**
Es un hiperparámetro: se prueba con varios valores y se revisa que ambos errores bajen. Si λ es muy grande, la red puede irse a una solución trivial que cumple la ecuación pero ignora los datos (N = 0, en el anexo). Hay métodos que ajustan λ automáticamente durante el entrenamiento, pero no los usamos.

**¿Por qué con r y K desconocidos sí funciona λ = 0.1 y con r y K fijos no?**
Porque en el problema inverso r arranca pequeño (0.3) y la física empuja suave al principio: la red primero se acerca a los datos y después r sube. Con r = 0.9 fijo desde el inicio, la física domina antes de que la red vea los datos y gana el atajo N = 0. Es un ejemplo de que el entrenamiento de una PINN es delicado (Krishnapriyan et al., 2021).

**¿Cuándo conviene más un solucionador clásico como `solve_ivp`?**
Cuando se conocen la ecuación, sus parámetros y la condición inicial (problema directo). En la demo `solve_ivp` tarda unos 6 milisegundos y la PINN unos 9 segundos, mil veces más, y además `solve_ivp` es más preciso. En problemas directos grandes (fluidos, estructuras), los métodos clásicos como elementos finitos siguen ganando (Grossmann et al., 2024).

**Si `curve_fit` da lo mismo, ¿para qué la PINN?**
`curve_fit` necesita la fórmula cerrada de la solución, y el logístico es de los pocos casos en que existe. Un SEIR, un modelo con forzante estacional o una ecuación en derivadas parciales no la tienen. La PINN solo necesita escribir la ecuación. Con `solve_ivp` dentro de `least_squares` también se puede calibrar, pero hay que resolver la EDO en cada iteración.

**¿Por qué la proyección de Costa Rica para 2050 (6.2 M) no coincide con la del CCP-INEC (5.7 M)?**
No es culpa de la red: la PINN da lo mismo que `curve_fit`. El problema es el modelo logístico, que supone r y K constantes y no captura la caída de la natalidad ni la migración. Una PINN es tan buena como la ecuación que se le impone. Se podría usar un modelo con r que cambie en el tiempo y dejar que la red lo aprenda.

**¿En qué se diferencia una PINN de una Neural ODE (semana 2)?**
En una Neural ODE la red aprende el lado derecho de la ecuación (la regla de cambio) y un solucionador numérico la integra. En una PINN la ecuación es conocida y la red aprende la solución N(t), con la ecuación como castigo en el error.

**¿Por qué la red trabaja con valores reescalados?**
Porque las redes entrenan mejor con números cercanos a 1. El tiempo se divide entre 12 (o entre 186 años en Costa Rica) y la población entre 1000 (o entre 5 millones). Por eso en el residuo aparece `r * T`: al cambiar la unidad de tiempo, la tasa se multiplica por T.

**¿Por qué guardan r y K como logaritmos?**
Para que siempre sean positivos: la red aprende log r y log K, y se usa exp() para volver a r y K. Una tasa o una capacidad negativas no tienen sentido.

**¿Por qué el error de física tiene picos durante el entrenamiento?**
Son los rebotes de Adam que vimos en la semana 11: con un paso relativamente grande (0.005), de vez en cuando da un paso que empeora el error y luego se recupera. No afectan el resultado final.

**¿Por qué tanh y no ReLU?**
Porque la física necesita derivar la red. ReLU es una recta por tramos: su derivada es constante a pedazos y su segunda derivada es cero. tanh es suave y se puede derivar las veces que haga falta.

**¿Sirven las PINNs para ecuaciones en derivadas parciales?**
Sí, de hecho ese es su uso más común (calor, fluidos, ondas). La red recibe espacio y tiempo, (x, t), y la autodiferenciación calcula todas las derivadas parciales. La idea de la pérdida con dos partes es la misma.

---

## 4. Tres ideas que el público debe llevarse

1. Una PINN es una red con un castigo extra: error = datos + λ · física. La derivada la calcula la diferenciación automática.
2. Brilla con pocos datos, con ruido y en problemas inversos: completa la curva y descubre parámetros sin necesitar una fórmula cerrada.
3. No reemplaza a `solve_ivp`, y es tan buena como la ecuación que se le impone.
