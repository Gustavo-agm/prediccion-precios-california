# ¿Cuánto vale una zona? Precios de vivienda en California con Machine Learning

> *Todos los modelos están equivocados, pero algunos son útiles.* — George E. P. Box

## La pregunta de negocio

Imaginemos a un analista de crédito en California a principios de los años noventa. Sobre su escritorio hay una pila de solicitudes, y cada una trae una casa como garantía con un valor que alguien declaró. Algunas cifras parecen razonables y otras no tanto, pero no hay tiempo de mandar un tasador a cada casa. Lo único que sabe el analista es en qué zona está cada una y lo que el censo dice de esa zona.

De esa escena nació la pregunta: **con lo que el censo sabe de una zona, ¿podemos estimar cuánto valen sus casas y avisar cuando un valor declarado parezca demasiado alto?**

En ese uso no todos los errores pesan igual. Si el modelo dice que una zona vale más de lo que vale, el banco podría aceptar una garantía que no alcanza para cubrir el préstamo. Si se queda corto, lo peor que pasa es que el analista revisa una solicitud de más. Por eso la meta quedó así: **estimar el precio típico de cada zona y, con un margen, no pasarnos del precio real en 9 de cada 10 zonas.**

## La respuesta corta

Sí. En el examen final, con 2,064 zonas que el modelo nunca había visto, **se equivocó en promedio por 27,838 dólares**, contra 51,798 de una regla sencilla basada en ingreso y cercanía al mar: la mitad del error. El modelo explica el 85 % de las diferencias de precio entre zonas, y la regla el 56 %. A su estimación le aplicamos un margen conservador del 19.1 %, y con él **solo se pasó del precio real en el 9 % de las zonas**, justo dentro de la meta. El modelo sirve para **ordenar qué solicitudes revisar primero**. No sustituye al tasador.

## Cómo llegamos ahí

Trabajamos con el conjunto *California Housing* del censo de 1990, en la versión de Aurélien Géron. Tiene 20,640 filas, y cada fila no es una casa sino una zona de 600 a 3,000 personas. De cada zona sabemos dónde está, la edad de sus casas, cuántos cuartos, personas y hogares hay, el ingreso típico y qué tan cerca queda del mar. Al revisar los datos encontramos rarezas que marcaron todo el proyecto. Faltaban recámaras en 207 zonas, y **965 zonas valían exactamente 500,001 dólares**: un tope del censo que en realidad significa "500 mil o más". No eliminamos ninguna. Las conservamos y medimos su error por separado.

El hallazgo más importante salió de un mapa. Las zonas caras se concentran en la costa, alrededor de la bahía de San Francisco y de Los Ángeles. Pero estar junto al mar no basta: la costa norte también es barata. La ubicación importa muchísimo, solo que de una forma que la correlación no capta, y el ingreso resultó ser la otra pista fuerte.

![Zonas de California pintadas según su precio](figuras_california/mapa.png)

Con esas dos pistas armamos el rival a vencer: una regla que cualquiera podría calcular con una tabla, con 14 grupos por tramo de ingreso y cercanía al agua, y a cada grupo el precio mediano de sus zonas. Si un modelo complicado no le gana, no vale la pena.

Para no hacernos trampa, separamos las zonas en 80 % para estudiar, 10 % como examen de práctica y 10 % como examen final, que nadie vio hasta el último momento. Todo lo que aprende de los datos, como rellenar faltantes o escalar columnas, vive dentro de un *Pipeline* que solo ve las zonas de estudio. Agregamos medidas por hogar y enseñamos a los modelos a predecir el logaritmo del precio, que es como pensar en porcentajes: fallar por 10 mil dólares es grave en una zona de 100 mil y casi nada en una de 450 mil. Ocho modelos compitieron con validación cruzada, los tres mejores pasaron a un ajuste fino con 25 combinaciones cada uno y ganó **XGBoost**: 754 árboles pequeños en los que cada uno corrige lo que los anteriores todavía fallan.

![Comparación de modelos](figuras_california/modelos.png)

| Medida en el examen final | Resultado | Qué significa |
|---|---|---|
| Error promedio (MAE) | 27,838 USD | En promedio se equivoca por unos 28 mil dólares por zona |
| RMSE | 44,979 USD | Castiga más los errores grandes, sobre todo en zonas caras |
| R² | 0.85 | Explica el 85 % de las diferencias de precio (la regla, 56 %) |
| Zonas sobrestimadas con margen del 19.1 % | 9 % | Cumple la meta de no pasarse en 9 de cada 10 |

## Hasta dónde confiar

Son precios de 1990 y de zonas completas, no de casas individuales. El modelo encuentra qué características van juntas con los precios altos, pero no explica por qué. El siguiente paso no es un modelo más complicado: hay que conseguir datos actuales, compararlo contra avalúos reales y revisar que no trate injustamente a ningún barrio.

## Qué hay en este repositorio

`Prediccion_Precios_California.ipynb` es el notebook completo, explicado paso a paso, de los datos crudos al modelo final con su herramienta de uso. `Informe_California.pdf` cuenta la historia para quien no programa, y su fuente LaTeX es `Informe_California.tex`, con las figuras en `figuras_california/`. En `datos/` están el censo (`housing.csv`), la silueta del estado y el relieve para el mapa, y en `modelo/` el modelo entrenado.

## Cómo reproducirlo

```bash
pip install pandas numpy scipy scikit-learn xgboost matplotlib seaborn joblib jupyter
jupyter notebook Prediccion_Precios_California.ipynb
```

Se desarrolló con Python 3.14. Los datos vienen de [Aurélien Géron, *Hands-On Machine Learning*](https://github.com/ageron/handson-ml2/tree/master/datasets/housing), basados en Pace y Barry (1997).
