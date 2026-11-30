# Semana 12: Optimización sin gradiente: cuando no hay brújula

**Curso:** BCD5105 Modelado matemático, Lead University (III cuatrimestre 2026, virtual)

**Docente:** Jordy Alfaro Brenes

**Fecha:** jueves 26 de noviembre de 2026

**PDF fuente:** `Clases/PDFs/12 - Optimizacion sin gradiente.pdf`

**Cobertura del PDF:** completo (diapositivas 1 a 23). La transcripción está completa (con despedida), pero las diapositivas se presentaron desordenadas y no se mencionan las diapositivas 2, 4, 12 y 13. La diapositiva 12 («Prediga antes de correr») se resume solo desde el PDF; sus respuestas coinciden con lo explicado en las diapositivas 16, 17 y 18. La clase terminó antes del receso, así que la práctica en salas no se trabajó (quedó como tarea moral) y se resume desde su enunciado (`Practica clase 12 - Modelado matematico.pdf`) en la sección final.

**Contexto:** cuarta y última semana de optimización. En las semanas 9 a 11 siempre hubo una **pendiente** (gradiente) que decía hacia dónde bajar. Hoy se estudia qué hacer cuando no la hay: el terreno tiene muchos valles, saltos o ruido, o el problema consiste en escoger entre opciones (rutas, horarios). Además, es el puente hacia las semanas 13 y 14 (grafos).

**Objetivos:** explicar por qué el descenso de gradiente se atasca en un terreno con muchos valles, describir con una analogía el recocido simulado y los algoritmos genéticos, usar `scipy` para optimizar sin gradiente en dos líneas, reconocer la explosión de posibilidades en un problema de rutas y elegir un método según el tipo de problema.

| Bloque | Tema | Diapositivas |
|---|---|---|
| 1 | Cuando la brújula falla | 3 a 5 |
| 2 | Recocido simulado | 6 y 7 |
| 3 | Algoritmos genéticos | 8 |
| — | Cabeza fría, qué método uso y nombres técnicos | 9 a 11 |
| — | Prediga antes de correr | 12 |
| 4 | Python: `scipy` y la carrera | 13 a 16 |
| 5 | Rutas del GAM: el puente a grafos | 17 y 18 |
| — | Frontera, proyecto, próxima semana y cierre | 19 a 22 |
| 6 | Práctica en salas (tarea moral) | 23 |

---

## 1. ¿Qué cambia respecto de la semana 11? (diapositiva 3)

| | Semana 11 | Hoy |
|---|---|---|
| La guía | La pendiente: una brújula que dice hacia dónde bajar | No hay brújula: el terreno tiene gradas, ruido o saltos |
| Cómo se busca | Pasos cuesta abajo, siempre | A veces se acepta un paso peor para salir de un hoyo |
| Cuántas soluciones | Una que se mueve | Una (recocido) o una población entera (genético) |
| Herramienta | PyTorch (`torch.optim`) | `scipy.optimize` y OR-Tools |

> **Regla de la sesión:** si hay pendiente y es barata y confiable, se usa lo de la semana 11. Si no la hay, o el problema es de escoger entre opciones (rutas, horarios), se usa lo de hoy.

---

## 2. Parte 1: las ideas (diapositivas 4 a 12)

Un herrero que enfría el metal y una población que evoluciona. Sin cuentas a mano: la máquina calcula, el analista interpreta.

### Cuando la brújula falla (diapositiva 5)

Un terreno con **muchos valles** (función con cosenos, varios «montañitas»). El fondo de verdad está en un solo punto, pero hay muchos huecos más.

- Mismo método, mismo tamaño de paso y **cuatro puntos de partida distintos**: cada uno terminó en un valle distinto (error 24,9; 4,0; 1,0 y 15,9) y ninguno llegó al fondo de verdad (0).
- El hueco que se encuentra depende de dónde se empieza: el descenso se queda en el valle **más cercano**.
- El método no está mal escrito: la pendiente solo ve lo que tiene al lado.

> Como bajar de noche con linterna: se ve el hueco de al lado, no el valle grande que está detrás de la loma.

### Recocido simulado: el herrero (diapositiva 6)

A veces hay que **aceptar un paso peor** para no quedar atrapado.

- **Analogía del herrero:** el metal caliente se deja moldear mucho; al enfriarse solo acepta ajustes finos.
- **Al inicio (caliente):** acepta muchos pasos peores; está explorando.
- **Al final (frío):** casi no acepta pasos peores; está afinando.
- **Un paso que mejora se acepta siempre.**

$$P(\text{aceptar un paso peor}) = e^{-\Delta/T}$$

donde $\Delta$ es cuánto empeora el paso y $T$ es la **temperatura**. Cuanto más empeora el paso, menos probable es aceptarlo, y cuanto más baja es $T$, menos probable también.

| Paso que empeora 5 | Probabilidad de aceptarlo |
|---|---|
| Caliente ($T=10$) | 61 % |
| Frío ($T=2$) | 8 % |

> **Nota:** en los modelos de lenguaje (LLM) también existe una «temperatura», pero ahí controla qué tan aleatoria es la elección de la siguiente palabra. Es una idea análoga, no el mismo parámetro.

### El recocido en acción (diapositiva 7)

Desde un punto lejano del fondo, en un terreno con dos variables y muchos valles:

- La línea del error «donde está ahora» **sube y baja**: son los pasos peores que aceptó.
- La línea de «lo mejor que ha visto» **solo mejora**.
- Un paso aparentemente malo (un salto largo) puede evitar caer en un valle falso, aunque el paso «óptimo» local sea seguir caminando hacia él.

> Gracias a aceptar pasos peores sale de los valles pequeños y puede caer en el real.

### Algoritmos genéticos: la evolución (diapositiva 8)

No hay una solución sino una **población** que mejora generación tras generación. Se llaman genéticos porque se parecen a la teoría de la evolución.

| Ingrediente | Qué es |
|---|---|
| Población | Muchas soluciones a la vez |
| Selección | Las mejores tienen más probabilidad de pasar a la siguiente generación |
| Cruce | Mezclar dos «padres» |
| Mutación | Un cambio al azar |

En el ejemplo, la generación 0 está dispersa por todo el mapa, la generación 5 ya se agrupa cerca del óptimo y la generación 20 está muy concentrada alrededor de él.

### Pensar con cabeza fría (diapositiva 9)

- **Cuidado con las metáforas:** hay cientos de métodos con nombres de animales (colonia de hormigas, lobos, luciérnagas, cucos). Muchos son ideas viejas con otro nombre y a veces son peores que el método que ya existía. La pregunta es qué hace distinto y contra qué se comparó.
- **No hay almuerzo gratis:** promediando sobre todos los problemas posibles, ningún método le gana a los demás. Eso no significa «da igual cuál use»: los problemas reales tienen forma y el método se elige según esa forma.
- **Qué vale:** probar varios métodos, varias veces, con el mismo presupuesto, y quedarse con el que funcione mejor. Un nombre innovador o ser el más reciente no garantiza nada.

### ¿Qué método uso? (diapositiva 10)

| Si el problema… | Use… | Ejemplo |
|---|---|---|
| Tiene pendiente y es barato evaluarlo | Gradiente, Adam (semana 11) | Entrenar una red |
| Tiene muchos valles y pocas variables | Recocido simulado o evolución diferencial | Calibrar un SEIR difícil |
| Es carísimo de evaluar (pocas pruebas) | Optimización bayesiana (Optuna) | Afinar hiperparámetros |
| Es de escoger un orden o una ruta | Un solver especializado (OR-Tools) | Rutas de entrega en el GAM |

Las heurísticas **no garantizan el mejor resultado**, pero suelen dar uno muy bueno en poco tiempo; por eso se usan tanto (la ventaja principal es la velocidad).

### Los nombres técnicos (diapositiva 11)

| Si leen… | Quiere decir… |
|---|---|
| Heurística, metaheurística | Método que busca a ciegas pero con estrategia; no garantiza el óptimo |
| Derivative-free, caja negra | Optimizar sin usar la pendiente: solo se evalúa la función |
| Óptimo local / global | El fondo de un valle cualquiera / el fondo más profundo de todos |
| Simulated annealing | Recocido simulado: aceptar a veces pasos peores, cada vez menos |
| Temperatura, enfriamiento | Qué tan dispuesto está el método a aceptar pasos peores, y cómo baja eso |
| Algoritmo genético, fitness | Población que evoluciona; fitness es qué tan buena es cada solución |
| Differential evolution | Versión poblacional más robusta que el genético básico |
| TSP | Problema del viajero (*traveling salesman problem*): la vuelta más corta que pasa por todos los lugares una sola vez y vuelve al punto de partida |

### Prediga antes de correr (diapositiva 12, solo del PDF)

Tres preguntas para votar antes de verificar en Python:

1. Con el mismo número de intentos, ¿quién termina más cerca del fondo? **Recocido y genético empatan** (el descenso se atasca).
2. Revisar todas las rutas para 20 lugares tardaría… **miles de años**.
3. Con 10 lugares del GAM, el recocido encuentra… **la misma ruta que revisar todas**.

---

## 3. Parte 2: optimizar sin gradiente en Python (diapositivas 13 a 20)

### Las herramientas en 2026 (diapositiva 14)

| Herramienta | Versión | Para qué |
|---|---|---|
| `scipy.optimize` | 1.18 | Recocido (`dual_annealing`) y evolución diferencial (ya viene en Colab) |
| OR-Tools (Google) | 9.15 | Rutas, horarios y asignaciones: problemas de escoger |
| Optuna | 5.1 | Afinar hiperparámetros con pocas pruebas |
| `cma` / Nevergrad | 4.6 / 1.0 | CMA-ES y muchos métodos sin gradiente para comparar |

Nadie programa el recocido a mano en el trabajo: se llama a `scipy` en dos líneas. Se hizo por dentro para entender qué pasa (la misma lógica que con Adam en la semana 11: entender el mecanismo y luego usar la herramienta con criterio).

### `scipy`: optimizar sin gradiente en dos líneas (diapositiva 15)

El terreno es la función de **Rastrigin**, con fondo de verdad $f(0,0)=0$:

$$f(x,y) = 20 + x^2 - 10\cos(2\pi x) + y^2 - 10\cos(2\pi y)$$

```python
from scipy.optimize import dual_annealing, differential_evolution
limites = [(-5.12, 5.12), (-5.12, 5.12)]
r1 = dual_annealing(terreno, limites, seed=2026, maxiter=200)
r2 = differential_evolution(terreno, limites, seed=2026, maxiter=200)
# r1.fun = 5.7e-14 (882 evaluaciones); r2.fun = 0.0 (1983 evaluaciones)
```

- Los dos llegan al fondo (error prácticamente 0).
- `dual_annealing` es el recocido con mejoras de producción; `differential_evolution` es una población más robusta que el genético básico.
- `nfev` es cuántas veces se evaluó el terreno. Varios métodos pueden llegar a la misma solución: lo que cambia es cuál lo hace en menos evaluaciones.

### La carrera: mismo presupuesto, 20 intentos (diapositiva 16)

Se comparan tres métodos con **400 evaluaciones** del terreno cada uno, repetido 20 veces:

| Método | Error final típico |
|---|---|
| Descenso de gradiente | 17,9 (se atasca **siempre**) |
| Recocido simulado | 1,0 |
| Algoritmo genético | 1,2 |

- **Lección honesta:** entre recocido y genético es casi un empate (el recocido gana 11 de 20 veces, o sea 55 %).
- Con un solo intento cualquiera «gana» por suerte; por eso se compara con **muchos intentos**.

### El puente a grafos: un problema sin pendiente (diapositiva 17)

El **problema del viajero (TSP)**: ¿en qué orden visito los lugares para recorrer lo menos posible? Es típico de vendedores con varios puntos de venta, y es un problema **combinatorio**.

Número de rutas distintas con $n$ lugares:

$$\frac{(n-1)!}{2}$$

| Lugares | Rutas posibles | Tiempo de revisarlas todas |
|---|---|---|
| 5 | 12 | menos de 1 segundo |
| 10 | 181 440 | menos de 1 segundo |
| 15 | 43 589 145 600 | unas 34 horas |
| 20 | 60 822 550 204 416 000 | unos 5 477 años |

**Por qué no hay brújula:**

- Una ruta vecina se obtiene **cambiando el orden de dos lugares**, no moviéndose «un poquito»; la pendiente no tiene sentido.
- Cada lugar extra multiplica las rutas posibles.

> No es un problema más grande: es un problema de otra naturaleza.

### Las rutas del GAM: tres formas de resolverlo (diapositiva 18)

Diez lugares del GAM (Museo Nacional, Mercado Central, Hospital San Juan de Dios, Parque La Sabana, Hospital México, Multiplaza Escazú, Alajuela centro, Heredia centro, UCR en San Pedro y Cartago centro), con distancias **en línea recta** entre coordenadas aproximadas. No se siguen calles reales, y la ruta vuelve al punto de partida.

| Método | Ruta | Tiempo |
|---|---|---|
| Revisar todas | 76,3 km | 0,5 s |
| Recocido | 76,3 km | 0,3 s |
| OR-Tools | 76,3 km | 0,01 s |

Los tres encuentran la **misma ruta óptima**. Con 20 lugares solo quedarían recocido y OR-Tools. Las presas le cuestan al país hasta un 3,8 % del PIB (Estado de la Nación, 2018), así que ordenar rutas no es un ejercicio de clase.

El código del recocido para rutas usa como vecino la **inversión de un tramo** de la ruta:

```python
cand = ruta[:i] + ruta[i:j+1][::-1] + ruta[j+1:]   # invierte un tramo
```

### La frontera: la IA que inventa heurísticas (diapositiva 19)

Es la misma idea de hoy con un modelo de lenguaje haciendo de «mutación»: población, selección, mutación y muchas generaciones.

- **FunSearch** (Google DeepMind, 2023, publicado en *Nature*): un LLM propone programas, un evaluador los califica y los mejores sobreviven; encontró soluciones nuevas a problemas abiertos de combinatoria.
- **AlphaEvolve** (Google DeepMind, mayo de 2025): lleva la idea a programas completos; mejoró algoritmos de multiplicación de matrices y la planificación de sus centros de datos.

### Para el proyecto integrador (diapositiva 20)

| Tema | Aplicación |
|---|---|
| Rutas y logística | Rutas de buses o de entregas en el GAM: es el problema del viajero |
| Afinar un modelo | Escoger hiperparámetros de un ARIMA o de un modelo de crédito: optimizar sin pendiente |
| Calibrar con restricciones | Calibrar un SEIR o un inventario con reglas raras: `dual_annealing` es una salida directa |

El SEIR (semana 2) es un modelo compartimental con ecuaciones diferenciales: la población se divide en susceptibles (S), expuestos (E), infectados (I) y recuperados (R). **Calibrar** es encontrar los parámetros (tasas de contagio, etc.) que hacen que el modelo se ajuste lo mejor posible.

Frase modelo para el informe: *«usamos `dual_annealing` porque la función no es suave y el descenso de gradiente se atascaba en valles locales»*.

---

## 4. Cierre (diapositivas 21 y 22)

- **Sin brújula, con estrategia:** si no hay pendiente o hay muchos valles, se busca a ciegas pero con un plan, no al azar.
- **Aceptar un paso peor:** el recocido sale de los huecos que no eran el fondo aceptando a veces empeorar, cada vez menos.
- **Medir, no adivinar:** recocido y genético casi empatan; las rutas explotan con cada lugar extra (con 20 ya es insostenible).

### Conceptos clave

1. El descenso de gradiente solo ve lo que tiene al lado: se queda en el **óptimo local** más cercano.
2. **Heurística / metaheurística:** busca con estrategia, sin garantizar el óptimo; **derivative-free** (caja negra): solo evalúa la función.
3. **Recocido simulado:** acepta un paso peor con probabilidad $e^{-\Delta/T}$; caliente explora, frío afina; un paso que mejora siempre se acepta.
4. **Algoritmo genético:** población, selección, cruce y mutación; `differential_evolution` es su versión más robusta.
5. Herramientas: `scipy.optimize` (`dual_annealing`, `differential_evolution`), OR-Tools (rutas), Optuna (pocas evaluaciones), `cma`/Nevergrad.
6. Guía de elección: pendiente barata → Adam; muchos valles y pocas variables → recocido o evolución diferencial; evaluación carísima → bayesiana; escoger orden o ruta → OR-Tools.
7. **TSP:** $(n-1)!/2$ rutas; con 20 lugares revisar todas tarda ~5 500 años. Es otra naturaleza de problema, no solo uno más grande.
8. No hay almuerzo gratis ni conviene dejarse llevar por nombres bonitos: comparar métodos con varios intentos y el mismo presupuesto.

---

## Fuera del PDF — logística, tareas y metodología

### Práctica en salas (actividad complementaria, diapositiva 23)

- **Tarea moral:** no se entrega ni se califica. No hubo tiempo de trabajarla en clase; se hace durante la semana. Es grupal (grupos del proyecto), en un notebook de Colab sin instalar nada (`numpy` y `scipy` ya vienen), guardado en Drive o GitHub con un nombre como `Clase12_Heuristicas_Grupo.ipynb`.
- Primero se escribe la **predicción** en una celda de texto, luego se corre el código y se compara. Se permite IA si se entiende cada línea copiada (rige el Protocolo sobre el uso de IA de Lead University).

| Parte | Qué se hace | Resultado de referencia |
|---|---|---|
| 1. La temperatura (10 min) | Calcular $e^{-\Delta/T}$ para $\Delta\in\{1,5,10\}$ y $T\in\{10,2\}$ | Con $\Delta=5$: 0,607 (caliente) frente a 0,082 (frío) |
| 2. Recocido (20 min) | Rastrigin desde $(3,5;\,-3,2)$ con 400 pasos: descenso, recocido propio (10 semillas) y `dual_annealing` | Descenso: 17,91; recocido: de 0,08 a 1,95 (mediana 1,02); `dual_annealing`: 0,0 con 882 evaluaciones |
| 3. Rutas (20 min) | Fuerza bruta con $n=6$ a 10 lugares y recocido sobre los 10 lugares del GAM | Fuerza bruta con $n=10$: 181 440 rutas, 76,33 km, 0,89 s; recocido: 76,33 km |
| 4. Decisión (10 min) | Tres respuestas cortas en una celda de texto | Ver abajo |

- **Parte 1, para discutir:** ¿qué pasaría si la temperatura nunca bajara? (Seguiría aceptando pasos peores y nunca afinaría.)
- **Parte 2:** el descenso se queda en el primer valle siempre; el recocido varía entre intentos pero termina mucho más cerca del fondo; `dual_annealing` llega a 0 por usar más evaluaciones y trucos de producción. Se propone cambiar `alfa` a 0,9 (enfriar más rápido) y ver si cambia mucho.
- **Parte 3:** de 9 a 10 lugares el tiempo fue unas 10 veces mayor. Los tiempos dependen de cada computadora. La fuerza bruta del código revisa cada ruta en los dos sentidos, por eso hace el doble de trabajo que el número de rutas distintas.
- **Preguntas de la parte 4:** (a) explicar sin fórmulas por qué el recocido acepta a veces un paso peor; (b) elegir entre gradiente, recocido o solver de rutas para: entrenar una red neuronal (gradiente), calibrar un modelo con muchos valles en el error (recocido) y ordenar 30 entregas en el GAM (solver de rutas), según la guía de la diapositiva 10; (c) identificar si el proyecto tiene un problema de escoger o de afinar donde sirva lo de hoy.

### Evaluación y calendario

- **Evaluación del curso:** quien no haya completado la evaluación final del curso debe hacerlo durante la semana.
- **Prueba 2:** se trabaja igual que la anterior, en grupos y para la casa.
- Las exposiciones pueden grabarse si alguien no puede conectarse ese día; es un acuerdo entre los integrantes del grupo y no resta puntos.

| Clase | Fecha | Tema |
|---|---|---|
| Semana 13 | 3 de diciembre | Presentaciones de tema complementario (los tres grupos; el orden se sortea al inicio) y teoría de grafos: caminos más cortos y redes |
| Semana 14 | 10 de diciembre | Grafos: el problema de rutas visto como grafo |
| Semana 15 | 17 de diciembre | Exposición final del proyecto integrador |

- **Pendientes para la semana 13:** preparar la presentación de tema complementario (15 a 20 minutos más 5 de preguntas), tener la demostración con código ya ejecutada como respaldo y terminar las partes de la práctica que quedaron abiertas.
