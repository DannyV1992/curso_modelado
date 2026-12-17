# Guion y preparación: presentación final del proyecto integrador

**Curso:** BCD5105 Modelado matemático, III cuatrimestre 2026

**Grupo:** 2

**Integrantes:** Daniel Vasquez Gonzalez, Santiago Villareal Arley, Maria José Gonzalez Quesada y Sharis Duarte Alvarado

**Fecha de la presentación:** jueves 17 de diciembre de 2026 (semana 15)

**Duración:** unos 18 minutos + preguntas (ajustar si el profesor indica otro tiempo)

**Archivos:** `Presentacion_Final_Grupo2_PronosticoOrdenes.pptx` (las notas del orador tienen el texto de cada diapositiva), el documento `EntregaFinal_Grupo2_PronosticoOrdenes.pdf` y los dos notebooks, ya ejecutados como respaldo

---

## 1. Reparto y tiempos

| Integrante | Diapositivas | Contenido | Tiempo |
|---|---|---|---|
| Daniel | 1 a 4 | Portada, el problema, las dos escalas, los datos | 3 min 15 s |
| Santiago | 5 a 8 | El acero, patrón semanal y feriados, validación, métodos mensuales | 4 min 30 s |
| María José | 9 a 12 | Resultados mensuales, intervención del acero, intervalos, pronóstico mensual | 4 min 15 s |
| Sharis | 13 a 16 | Métodos diarios, resultados diarios, feriados, pronóstico diario | 4 min |
| Daniel | 17 y 18 | Clásico contra fundación, limitaciones | 1 min 45 s |
| Sharis | 19 | Tres recomendaciones y cierre | 45 s |
| Todos | 20 y 21 | Referencias y preguntas | — |

Total: unos 18 min 30 s. Si hay que recortar, las diapositivas 7 (validación) y 18 (limitaciones) se pueden resumir en 30 s cada una. Ensayar al menos una vez con cronómetro.

No hay demostración en vivo. Tener abiertos el PDF del documento y los notebooks por si piden ver una tabla o una celda.

---

## 2. Cifras que todos deben saber

- Datos: 1,444 días (1 de enero de 2023 a 14 de diciembre de 2026), 218,258 órdenes, 47 meses completos.
- Mensual: SNAIVE_dh, MASE 0.59. Chronos-2_dh, 1.00. Pronóstico de diciembre a febrero: 4,156, 4,485 y 4,687 (13,328 en el trimestre).
- Intervención: desde marzo de 2026, SARIMA_dh 1.56, con persistencia 1.44 y con el plan 1.07.
- Diario: C 0.696, Chronos-2 con covariables 0.725, A1 0.749, SN7 1.155. Pronóstico del 15 al 29 de diciembre: 1,859 órdenes.
- Intervalos: el del modelo SNAIVE_dh cubre el 90 % y 100 % de los meses; el de C, el 79 % y 95 % de los días.

---

## 3. Preguntas probables y respuestas

**¿Por qué el mejor modelo mensual es el más simple?** (María José)
Porque con 47 meses y un patrón anual que se repite casi igual, repetir el mismo mes del año anterior ya captura casi todo. El SARIMA que elige AutoARIMA es, de hecho, casi un ingenuo estacional sobre las órdenes por día hábil, y los modelos más flexibles tienen muy pocos datos para aprender algo mejor.

**Si el SARIMAX con el plan es mejor desde marzo, ¿por qué no es el pronóstico oficial?** (María José)
Porque en el promedio de las 21 ventanas queda apenas detrás de SNAIVE_dh (0.610 contra 0.589), y su ventaja desde marzo usa la proporción de acero que realmente ocurrió, que es una cota optimista. Por eso lo usamos como comprobación: con el acero reabierto da 14,188 en el trimestre e indica que lo más probable es la parte alta del intervalo de SNAIVE_dh.

**¿Qué es el MASE y por qué no usar el error porcentual?** (Santiago)
Es el error absoluto medio del modelo dividido entre el del pronóstico ingenuo estacional en el entrenamiento. Menor que 1 significa que le gana al ingenuo. El error porcentual se vuelve inestable en la escala diaria, donde los sábados y feriados tienen muy pocas órdenes; el MASE no tiene ese problema y permite comparar las dos escalas.

**¿Qué es Chronos-2 y por qué no lo entrenaron con sus datos?** (Sharis)
Es un modelo de fundación de Amazon, preentrenado con miles de series de otros ámbitos. Se usa tal como viene: recibe la historia y las covariables y devuelve la distribución del pronóstico. La pregunta del proyecto era justamente si un modelo así, sin entrenamiento, le gana a los métodos clásicos.

**¿Cómo se calcula el factor de feriado?** (Santiago)
Para cada evento y país, es la mediana, en sus ocurrencias pasadas, del cociente entre las órdenes de ese día y la mediana del mismo día de la semana en las cuatro semanas anteriores sin feriados. Un factor de 0.10 en Thanksgiving significa que ese día llega el 10 % de un día normal de EE. UU.

**¿Por qué corren un día los feriados de Australia y Nueva Zelanda?** (Santiago)
Porque su jornada laboral cae entre la tarde del día anterior y la madrugada en hora de Costa Rica. Lo verificamos: en un feriado australiano entre semana, el mismo día de Costa Rica recibe el 59 % de lo normal y el día anterior el 24 %; la caída está en el día anterior.

**¿Por qué promediar A1 y Chronos-2 y no quedarse con el mejor?** (Sharis)
Porque se equivocan de forma distinta: A1 conoce muy bien los feriados pero es rígido, y Chronos-2 sigue mejor el nivel reciente. El promedio le gana a A1 en 33 de 52 orígenes (p = 0.018) y reduce el error de Chronos-2 en feriados de 1.13 a 0.90.

**¿Por qué el intervalo empírico del avance falló?** (María José)
Porque se calculó con los errores de 2025, un año muy estable, y salió muy angosto (7 % del pronóstico). Cuando llegó el acero en 2026, los errores fueron mucho mayores y solo cubrió la mitad de los meses. En la entrega final cada intervalo se evalúa sin usar información futura.

**¿Qué pasa si la empresa vuelve a cerrar el acero?** (Daniel)
Ningún modelo lo anticipa por sí solo. Si planificación lo comunica, basta cambiar la proporción de acero en el horizonte del SARIMAX_dh y de Chronos-2: es la mejora con más efecto que medimos.

**¿Los datos son públicos?** (Daniel)
Los conteos agregados por día sí: están en el repositorio con la consulta SQL, con autorización de la empresa. La base de casos individuales es interna.

---

## 4. Tres ideas que el público debe llevarse

1. Para el trimestre, la regla simple corregida por días hábiles (SNAIVE_dh) es la mejor; con el acero abierto, hay que planificar hacia la parte alta de su intervalo.
2. Para los turnos, la combinación de A1 y Chronos-2 con covariables es la mejor, y su intervalo cubre lo que promete.
3. Un modelo de fundación no reemplaza el conocimiento del problema: rinde cuando se le dan los feriados, los días hábiles y el plan del acero.
