# Semana 11: Optimización moderna: cómo aprende una máquina, paso a paso

**Curso:** BCD5105 Modelado matemático, Lead University (III cuatrimestre 2026, virtual)

**Docente:** Jordy Alfaro Brenes

**Fecha:** jueves 19 de noviembre de 2026

**PDF fuente:** `Clases/PDFs/11 - Optimizacion moderna 2.pdf`

**Cobertura del PDF:** completo (diapositivas 1 a 24). La transcripción cubre la parte teórica, el caso de demanda eléctrica, el proyecto y la próxima semana sin cortes. La práctica en salas no se trabajó en clase (quedó como tarea moral), así que se resume desde su enunciado (`Practica clase 11 - Modelado matematico.pdf`) en la sección final.

**Contexto:** última de tres semanas de optimización. La semana 9 resolvía problemas con pocos números por ajustar (2, 4, 6) y la semana 10 añadió restricciones; hoy el modelo tiene miles o millones de números (redes neuronales, modelos de lenguaje) y no se resuelve de una vez, sino **aprendiendo a pasos**. La sesión es conceptual e intuitiva, con analogías antes que fórmulas.

**Objetivos:** explicar con una imagen cómo un modelo aprende a pasos, reconocer qué pasa con un paso muy pequeño o muy grande, describir en palabras momentum, Adam y AdamW, entrenar un modelo en PyTorch con datos reales de Costa Rica y elegir un optimizador justificándolo.

| Bloque | Tema | Diapositivas |
|---|---|---|
| 1 | Bajar la montaña a ciegas | 4 a 6 |
| 2 | Cuántos datos mirar e inercia (momentum) | 7 y 8 |
| 3 | Adam y AdamW, en palabras | 9 a 12 |
| — | Prediga antes de correr | 13 |
| 4 | PyTorch: la máquina saca la pendiente | 14 a 16 |
| 5 | Caso real: demanda eléctrica de Costa Rica | 17 a 20 |
| — | Proyecto, próxima semana y cierre | 21 a 23 |
| 6 | Práctica en salas (tarea moral) | 24 |

---

## 1. ¿Qué cambia respecto de la semana 9? (diapositiva 3)

| | Semana 9 | Hoy |
|---|---|---|
| Tamaño del modelo | Pocos números por ajustar | Miles o millones de números |
| Cómo se resuelve | La computadora lo resuelve de una vez (`cvxpy`, `minimize`) | Se aprende a pasos, miles de veces |
| Pregunta clave | ¿Dónde está el mínimo? | ¿Cómo llego al mínimo rápido y sin perderme? |
| Herramienta | `scipy` y `cvxpy` | PyTorch (y JAX) |

> Todo lo de hoy es una sola idea: mirar hacia dónde baja el error y dar un paso. Momentum, Adam y AdamW son trucos para dar mejores pasos.

---

## 2. Parte 1: las ideas (diapositivas 4 a 13)

Una montaña, una bola que rueda y un impuesto parejo. Sin fórmulas que derivar: la máquina calcula, el analista interpreta.

### Bajar la montaña con niebla (diapositiva 5)

El error es la montaña y se quiere llegar al fondo, donde el error se minimiza. Como con los ojos vendados, se tantea con el pie hacia dónde baja el terreno.

1. Sentir hacia dónde baja el terreno (la **pendiente**).
2. Dar un paso en esa dirección.
3. Repetir hasta que ya no baje.

Esto es el **descenso de gradiente**, base del deep learning y del machine learning:

$$x_{\text{nuevo}} = x_{\text{actual}} - \eta \cdot \text{pendiente}$$

con $\eta$ el tamaño del paso. La pendiente indica hacia dónde **sube** el error; se avanza en la dirección opuesta, que es donde más baja.

### El tamaño del paso lo es todo (diapositiva 6)

| Paso | Qué pasa | Costo |
|---|---|---|
| Muy pequeño | Llega, pero tarda una eternidad | Con millones de parámetros, cada iteración extra pesa mucho |
| Justo | Llega rápido y se queda en el fondo | El ideal |
| Muy grande | Se pasa del fondo, **rebota** (zigzag) y puede salir disparado | Se aleja del mínimo en vez de acercarse |

Pasos grandes por avaricia ("mejor doy un paso grande y ya") terminan alejando del mínimo.

### ¿Cuántos datos miro antes de cada paso? (diapositiva 7)

Como una encuesta: preguntarle a todo el país, a una persona o a un grupo pequeño.

| Datos por paso | Resultado |
|---|---|
| Todos | Dirección exacta, pero cada paso es lento y caro |
| Un grupo pequeño (mini-lote, p. ej. 16) | Casi igual de buena que la anterior y mucho más barata: **es lo que se usa** |
| Uno a la vez | Rapidísimo, pero la dirección tiembla (zigzag) |

### Momentum: una bola que rueda (diapositiva 8)

Un **valle largo y angosto** es aquel cuyas curvas de nivel son ovaladas en vez de circulares; ahí el zigzag es muy frecuente y genera muchísimos pasos.

- **Sin inercia (SGD):** cada paso solo mira la pendiente de ese momento, así que rebota de pared a pared. Llega al mínimo en **271 pasos**.
- **Con inercia (momentum):** recuerda hacia dónde venía, los rebotes se cancelan y avanza por el valle. Llega en **99 pasos**.

> Como una bola que baja rodando: no frena en cada bache.

### Adam: inercia más un paso a la medida (diapositiva 9)

Adam hace lo mismo que momentum (inercia) y además **ajusta el tamaño del paso al terreno**:

- **Terreno empinado:** paso fijo se pasa al otro lado; Adam da un paso corto.
- **Terreno plano:** paso fijo casi no se mueve; Adam da un paso más largo y se acerca al óptimo.

Tres formas de caminar:

| Método | Analogía |
|---|---|
| SGD | Mismo paso siempre, como con los ojos vendados |
| Momentum | Recuerda hacia dónde venía, como una bola |
| Adam | Inercia más zapatos que se acomodan al terreno (tacos en cancha natural, suela lisa en futsal) |

- **Su gran ventaja:** perdona un tamaño de paso mal elegido (se verifica con datos en la diapositiva 19).
- **Lo que no es:** no es magia ni siempre más rápido; un SGD bien afinado puede empatarlo.
- Evitar el zigzag lleva al óptimo en menos pasos, y por tanto el aprendizaje es menos costoso.

### AdamW: encoger los pesos parejo (diapositiva 10)

Para no sobreajustar, en cada paso se encogen un poco los números del modelo. La analogía es un **impuesto**:

| Variante | Peso grande (4,0) | Peso pequeño (0,5) | Analogía |
|---|---|---|---|
| Adam con L2 | 0,65 | $-0{,}04$ (cae a cero) | Impuesto mal diseñado: el pequeño queda en cero y el grande apenas paga |
| AdamW | 2,68 | 0,33 | Todos pagan el mismo porcentaje (−33 % ambos) |

- AdamW es el **estándar actual** en los modelos de lenguaje (LLM).
- Es la misma idea de **Ridge** (semana 5): castigar números grandes para que el modelo no memorice.

### El paso también cambia durante el viaje (diapositiva 11)

Como manejar un carro: arrancar suave, ir rápido y frenar al llegar. El tamaño del paso sigue un horario:

1. **Calentar:** crece desde cero hasta el máximo (el modelo no sabe nada al inicio y un paso enorme lo desordena).
2. **Ir bajando suave** a medida que pasan las iteraciones.
3. **Frenar al llegar:** pasos pequeños para no pasarse del fondo.

Así se entrenan casi todos los modelos grandes hoy.

### Los nombres técnicos (diapositiva 12)

| Si leen… | Quiere decir… |
|---|---|
| Gradiente | La pendiente: hacia dónde sube el error |
| Learning rate (tasa de aprendizaje) | El tamaño del paso |
| Época (epoch) | Una vuelta completa a todos los datos |
| Batch / mini-batch | Cuántos datos se miran antes de cada paso |
| Momentum | Inercia: recordar los pasos anteriores |
| Adam, AdamW | Inercia + paso a la medida; AdamW además encoge los pesos parejo |
| Weight decay | Encoger los pesos un poquito en cada paso |
| Autodiff, `backward()` | La máquina calcula la pendiente sola |
| Scheduler | El horario del tamaño del paso |

### Prediga antes de correr (diapositiva 13)

Tres preguntas para votar antes de verificar en Python (se resuelven en la parte 2):

1. Con un paso 10 veces más grande de lo normal, ¿quién llega al fondo? **Adam** (SGD se dispara).
2. Con Adam, el error durante el entrenamiento… **baja con algunos rebotes**, no en línea recta.
3. Si se cambia SGD por AdamW… **solo cambia la forma de dar los pasos**; ni el modelo ni los datos.

---

## 3. Parte 2: entrenar en PyTorch (diapositivas 14 a 20)

### Las herramientas en 2026 (diapositiva 15)

| Herramienta | Versión | Para qué |
|---|---|---|
| PyTorch | 2.15 | Calcular pendientes y entrenar modelos (ya viene en Colab) |
| JAX + Optax | 0.12 / 0.2.9 | Lo mismo con otro estilo; muy usado en investigación |
| pytorch-optimizer | 4.1 | Más de cien optimizadores para experimentar |
| schedulefree | 1.4 | Optimizadores que no necesitan horario del paso |

### La máquina saca la pendiente sola (diapositiva 16)

La **diferenciación automática** calcula derivadas sin derivar a mano. Con millones de parámetros, `backward()` calcula **todas las pendientes de una vez**, y eso es lo que hace posible entrenar redes enormes: la pendiente es exacta, rápida y automática.

```python
import torch
x = torch.tensor([3.0], requires_grad=True)
y = x**2 + 2*x + 1      # una montaña cualquiera
y.backward()            # calcula la pendiente
print(x.grad.item())    # 8.0
```

En $x=3$ la pendiente es 8: por cada paso a la derecha, la función sube 8 unidades (es la recta tangente en ese punto).

### El caso: demanda eléctrica mensual de Costa Rica (diapositiva 17)

Datos reales de Ember, de enero de 2019 a octubre de 2026: **94 meses**, promedio de 1 012 GWh al mes.

- Se filtra `Area == 'Costa Rica'` y `Electricity source == 'Demand'`; el resto del código es manipulación de datos.
- **Modelo:** la demanda depende de una **tendencia** que sube y del **mes del año** (12 columnas de entrada). Son pocos números por aprender, a propósito, para ver con claridad qué hace cada optimizador.

### El bucle de entrenamiento en 5 pasos (diapositiva 18)

Es el esqueleto de casi cualquier modelo que aprende, repetido en un `for` (200 épocas aquí):

```python
for epoca in range(200):
    opt.zero_grad()                  # 1. borrar la pendiente anterior
    pred = modelo(X).squeeze()       # 2. predecir
    loss = torch.mean((pred - y)**2) # 3. medir el error
    loss.backward()                  # 4. calcular la pendiente
    opt.step()                       # 5. dar el paso
```

Secuencia: borrar, predecir, medir, pendiente, paso. La función de pérdida es el error cuadrático medio.

- SGD y Adam llegan al **mismo fondo: 31,1 GWh**, el mejor error que puede lograr este modelo.
- Adam baja más rápido al inicio (se estabiliza hacia la época 50; SGD, hacia la 100) y muestra algunos rebotes.

> **Nota:** en este ejemplo cada paso usa los 94 datos (lote completo), por lo que SGD es en rigor descenso de gradiente clásico; PyTorch lo llama `SGD` por el nombre de la clase.

### La ventaja real de Adam: perdona errores (diapositiva 19)

Mismo modelo y datos, distinto tamaño de paso; el error final se compara con el mínimo de 31,1 GWh:

| Paso | SGD | Adam |
|---|---|---|
| 0,01 | 38,5 (aún no llega en 200 épocas) | 31,2 |
| 0,1 a 0,5 | 31,1 | 31,1 |
| 1,0, 1,5, 3,0 | **se dispara** | 31,1 |

- En el rango cómodo **empatan**; con paso 1,0 o más SGD se dispara y Adam sigue llegando al mismo error.
- La ventaja de Adam no es llegar más lejos, sino que **no hay que adivinar tan bien el paso**. Para alguien que empieza, esa tolerancia vale oro.

### Cambiar de optimizador: una línea (diapositiva 20)

El modelo y los datos no se tocan:

```python
opt = torch.optim.SGD(modelo.parameters(), lr=0.1)
opt = torch.optim.SGD(modelo.parameters(), lr=0.1, momentum=0.9)
opt = torch.optim.Adam(modelo.parameters(), lr=0.1)
opt = torch.optim.AdamW(modelo.parameters(), lr=0.1, weight_decay=0.01)
```

- **Qué elegir:** empezar con **AdamW con paso de 0,001 a 0,01**. Si hay tiempo para afinar, SGD con momentum puede igualarlo.
- **El encogimiento, verificado:** con 40 pasos y pesos iniciales 4,0 y 0,5, Adam deja `[0.651, -0.035]` (el pequeño desaparece) y AdamW deja `[2.676, 0.334]` (ambos bajan 33 %).

---

## 4. Para el proyecto integrador (diapositiva 21)

Si el modelo aprende algo, por debajo hay pasos:

- **Redes y series:** reportar qué optimizador y qué tamaño de paso se usaron, y mostrar la curva de entrenamiento.
- **Epidemias y crecimiento:** un SEIR o una curva de crecimiento también se pueden calibrar con Adam en PyTorch.
- **Todos (sensibilidad):** probar dos o tres tamaños de paso y mostrar que el resultado no cambia es un buen argumento.

Frase modelo para el informe: *"entrenamos con AdamW (paso 0,01); con SGD el entrenamiento se volvía inestable a partir de paso 1,0"*. Este tipo de análisis eleva un informe.

---

## 5. Cierre (diapositivas 22 y 23)

- **Aprender es bajar:** mirar hacia dónde baja el error y dar un paso; el tamaño del paso lo es todo.
- **Trucos para bajar mejor:** momentum da inercia, Adam además ajusta el paso, AdamW encoge los pesos parejo.
- **Adam perdona:** funciona aunque el paso no esté bien elegido.

**Próxima clase (semana 12, 26 de noviembre): métodos heurísticos.** Todo lo de hoy se basaba en la pendiente; la pregunta es *¿y si no hay pendiente que seguir?* Temas: algoritmos genéticos (evolución de soluciones), recocido simulado (aceptar a veces un paso peor) y cuándo conviene cada enfoque.

### Conceptos clave

1. Un modelo grande **aprende a pasos**: ver hacia dónde baja el error y avanzar en esa dirección (descenso de gradiente).
2. Nueva posición = posición actual − tamaño del paso × pendiente.
3. **Tamaño del paso** (learning rate): muy pequeño es lento y caro; muy grande rebota y se dispara.
4. **Mini-lote:** equilibrio entre dirección exacta (todos los datos) y rapidez (un dato).
5. **Momentum:** inercia que cancela el zigzag en valles angostos (271 a 99 pasos en el ejemplo).
6. **Adam:** inercia más paso a la medida (corto en terreno empinado, largo en plano); su ventaja es **perdonar un paso mal elegido**.
7. **AdamW:** encoge los pesos parejo (weight decay); es la misma idea de Ridge y el estándar en LLM.
8. El paso varía en el entrenamiento: calentar, bajar suave y frenar (scheduler).
9. **Autodiff:** `backward()` calcula todas las pendientes automáticamente.
10. **Bucle de 5 pasos:** borrar, predecir, medir, pendiente, paso.
11. Cambiar de optimizador es cambiar **una línea**; punto de partida recomendado: AdamW con paso 0,001 a 0,01.
12. En el informe: reportar optimizador, tamaño de paso y curva de entrenamiento, y probar varios pasos como sensibilidad.

---

## Fuera del PDF — logística, tareas y metodología

### Práctica en salas (actividad complementaria, diapositiva 24)

- **Tarea moral:** no se entrega ni se califica. No hubo tiempo de trabajarla en clase, por lo que queda para hacerla durante la semana, como complemento. Es grupal (grupos del proyecto), en un notebook de Colab sin instalar nada (PyTorch ya viene), guardado en Drive o GitHub con un nombre como `Clase11_Optimizadores_Grupo.ipynb`.
- Primero se escribe la **predicción** en una celda de texto, luego se corre el código y se compara. La parte 2 (los tres optimizadores con la demanda real) es la más interesante. Se permite IA si se entiende cada línea copiada y se escriben los comentarios propios.

| Parte | Qué se hace | Resultado de referencia |
|---|---|---|
| 1. El paso (15 min) | Minimizar $f(x)=x^2$ desde $x=4$ con $x_{n+1}=x_n-\eta\cdot 2x_n$ y pasos 0,1, 0,5, 0,9, 1,1 | 0,1: llega lento. 0,5: llega en un paso. 0,9: llega rebotando. 1,1: cada rebote crece, se dispara |
| 2. Optimizadores (20 min) | SGD, Adam y AdamW con paso 0,1 sobre la demanda eléctrica; graficar las curvas | Error en épocas 1, 10, 50, 200: SGD `[98.2, 42.9, 34.0, 31.1]`, Adam `[98.2, 37.5, 31.2, 31.1]`, AdamW `[98.2, 37.6, 31.2, 31.1]` |
| 3. Robustez (15 min) | Tabla de error final con pasos 0,01 a 3,0 | Igual que la diapositiva 19: SGD se dispara con paso ≥ 1,0 |
| 4. Decisión (10 min) | Tres respuestas cortas en una celda de texto | Ver abajo |

- En la parte 1, 0,9 y 0,1 se acercan igual de rápido, pero 0,9 rebota y 0,1 no. Con esta función la regla es $x_{n+1}=(1-2\eta)\,x_n$: se converge si $\eta<1$ y se diverge si $\eta>1$.
- En la parte 2, AdamW sale igual a Adam porque aquí el encogimiento de pesos es muy pequeño.
- Preguntas de la parte 4: (a) qué optimizador recomendar a alguien que entrena por primera vez y no sabe qué paso usar, (b) explicar sin fórmulas qué hace el momentum, (c) si el modelo del proyecto aprende o se calibra con algún optimizador y cuál usaría.

### Presentación grupal de tema complementario

- **10 %** de la nota. Se presenta en la **semana 13 (3 de diciembre)**, dos semanas antes de la entrega final del proyecto (semana 15). Los temas ya se asignaron hoy, sin repetirse.
- **Duración:** 15 a 20 minutos (unos 18). **Estructura:** motivación, la idea sin derivar, aplicaciones, demostración con código, ventajas y limitaciones, y cierre. Cada tema trae preguntas guía, una demostración sugerida y lecturas de partida, además de la rúbrica.

| Tema | Asignado a |
|---|---|
| 1. Redes neuronales sobre grafos | Grupo 2 |
| 2. Optimización bayesiana con procesos gaussianos | Grupo 3 |
| 3. Modelos de lenguaje, cadenas de Markov, RLHF y DPO | Cuarto grupo (la persona que trabaja individual) |
| 4. Redes neuronales informadas por física (PINNs) | Grupo 1 |
| 5. Multi-armed bandits para pruebas A/B y recomendación | Sin asignar |

### Evaluación y calendario

- Quedan **cuatro clases** después de esta. El proyecto integrador **ya no tiene avances**: solo la entrega final, en la semana 15.
- **Pendientes de la semana:** terminar las partes abiertas de la práctica, pensar si el proyecto entrena o calibra algún modelo y avanzar la entrega final.

| Clase | Fecha | Tema |
|---|---|---|
| Semana 12 | 26 de noviembre | Métodos heurísticos (algoritmos genéticos, recocido simulado) |
| Semana 13 | 3 de diciembre | Presentaciones grupales de tema complementario |
| Semana 15 | — | Entrega final del proyecto integrador |

### Actividad opcional del docente

Prueba de concepto de una plataforma web de preparación para certificaciones (piloto: DP-900). Es un favor personal del docente, ajeno a la universidad. Se hace un diagnóstico (puede responderse al azar), se revisa la lección recomendada y se envía por correo retroalimentación con capturas de pantalla. Quien la haga recibe **3 % extra**.
