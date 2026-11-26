# Glosario · Live Session IV

Los términos de la sesión, ordenados por bloque y diapositiva y explicados en una o dos frases. Al final de cada bloque tenéis enlaces para ampliar. Muchos los veréis con calma en los vídeos del sprint: aquí basta con reconocerlos.

## Inicio y bloque 01 · qué es pandas · diapositivas 1–5

| Diapositiva | Término | Qué es |
| --- | --- | --- |
| 1 | pandas | La librería de Python para trabajar con tablas: leerlas, limpiarlas, filtrarlas, agruparlas y unirlas. Se importa como `pd`. |
| 1 | CSV | Comma-Separated Values: un fichero de texto con una fila por línea y los valores separados por comas (o por punto y coma). Es el formato más habitual para pasarse tablas. |
| 4 | Array, `np.array` | Lo visteis en el sprint de NumPy: una colección de valores del mismo tipo, a la que se accede por posición. |
| 4 | dtype | El tipo de los datos: `int64` (enteros), `float64` (decimales), texto… En un array todo tiene el mismo dtype. |
| 4 | `<U21` | El dtype de texto de NumPy: cadenas de hasta 21 caracteres. Si mezcláis texto y números en un array, NumPy convierte todo a texto. |
| 4 | `TypeError` | El error que da Python cuando una operación no vale para ese tipo de dato. Aquí, calcular una media sobre texto. |
| 4 | `mean` | La media. `df["distancia"].mean()` calcula la de una columna. |
| 5 | DataFrame | Una tabla de pandas: columnas con nombre y filas con etiqueta. |
| 5 | Series | Una columna de pandas: un array de NumPy con una etiqueta para cada valor. Una fila también se puede sacar como Series. |
| 5 | Índice (index) | Las etiquetas de las filas. Pueden ser números, textos o fechas, y no tienen por qué ser 0, 1, 2… |
| 5 | Columnas (`columns`) | Los nombres de las columnas. Con ellos se llega a los datos sin saber en qué posición están. |
| 5 | `loc` | Selecciona filas y columnas por su nombre, como `df.loc["V03", "distancia"]`. Lo veréis en los vídeos de selección. |

Para ampliar: [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html), el recorrido rápido de la documentación oficial, en inglés.

## Bloque 02 · por qué existe · diapositivas 6–8

| Diapositiva | Término | Qué es |
| --- | --- | --- |
| 7 | 1.048.576 filas | El máximo de filas de una hoja de Excel. Por encima, Excel no abre el fichero entero. |
| 7 | Automatizar | Que el código se ejecute solo, por ejemplo cada mañana o cada vez que llega un fichero, sin que nadie toque nada. |
| 7 | scikit-learn | La librería de machine learning que veréis más adelante. Sus modelos aceptan DataFrames directamente. |
| 7 | `X` | Por convención, la tabla con las columnas que el modelo usa para aprender. Lo que quiere predecir se llama `y`. |
| 8 | Memoria (RAM) | Donde el ordenador guarda lo que está usando en ese momento. pandas carga la tabla entera ahí, así que tiene que caber. |
| 8 | Núcleo del procesador | Cada parte del procesador que puede hacer cálculos por su cuenta. Un portátil tiene varios; la mayoría de operaciones de pandas usa solo uno. |
| 8 | Polars | Una alternativa a pandas escrita en Rust. Usa todos los núcleos y va más rápida con datos grandes. Se escribe con expresiones, como `pl.col("compania")`, en vez de corchetes. |
| 8 | Modo lazy | Polars puede leer la consulta entera antes de ejecutarla y buscar la forma más rápida de hacerla. pandas, en cambio, ejecuta cada línea en cuanto la escribís. |
| 8 | Parquet | Un formato de fichero para tablas que guarda los datos por columnas y comprimidos. Ocupa menos que un CSV y se lee más rápido. |
| 8 | DuckDB | Una base de datos para análisis que funciona dentro de vuestro programa, sin instalar ningún servidor. Permite consultar con SQL ficheros CSV o Parquet y DataFrames. |
| 8 | SQL | El lenguaje para consultar bases de datos: `SELECT ... FROM ... WHERE ...`. |
| 8 | Base de datos | El sistema donde una empresa guarda y actualiza sus datos de forma segura y compartida. |
| 8 | Spark (PySpark) | Herramienta para repartir el cálculo entre muchos ordenadores. PySpark es su versión para Python. |
| 8 | Clúster | Un grupo de ordenadores que trabajan juntos como si fueran uno. |

Para ampliar: si queréis ver cómo se escribe lo mismo fuera de pandas, la [guía de usuario de Polars](https://docs.pola.rs/) y la [documentación de DuckDB](https://duckdb.org/docs/), las dos en inglés.

## Bloque 03 · en el mundo real · diapositivas 9–11

Los datos de estas diapositivas son de ejemplo.

| Diapositiva | Término | Qué es |
| --- | --- | --- |
| 10 | `value_counts` | Cuenta cuántas veces aparece cada valor de una columna, de más a menos. |
| 10 | Filtrar | Quedarse con las filas que cumplen una condición: `df[df["distancia"] > 10000]`. |
| 10 | `groupby` | Separa la tabla en grupos según una columna, calcula algo en cada grupo y junta los resultados. «Distancia media por compañía» es un `groupby`. |
| 10 | `sort_values` | Ordena los valores. Con `ascending=False`, de mayor a menor. |
| 10 | Crear una columna | Asignar el resultado de una operación a un nombre nuevo: `df["consumo_km"] = ...`. La operación se hace con la columna entera, sin bucles. |
| 10 | `isna` | Marca con `True` los valores que faltan. `df.isna().sum()` cuenta los huecos de cada columna. |
| 10 | Tabla dinámica | La herramienta de Excel para resumir por grupos. En pandas, lo mismo se hace con `groupby`. |
| 11 | Datos sucios | Datos con errores de origen: números guardados como texto, huecos, filas repetidas o el mismo valor escrito de dos formas. |
| 11 | `df.info()` | Muestra cada columna con su tipo y cuántos valores no vacíos tiene. Es lo primero que se mira. |
| 11 | `str` | El tipo de las columnas de texto en pandas 3. En los vídeos aparece como `object`. |
| 11 | `astype` | Cambia el tipo de una columna. Falla si algún valor no se puede convertir, como `"64400,5"`. |
| 11 | `pd.to_numeric` | Convierte una columna a número. |
| 11 | `.str.replace` | Reemplaza texto dentro de cada valor de una columna. Aquí cambia la coma decimal por punto. |
| 11 | `duplicated` | Marca las filas que repiten otra anterior. `drop_duplicates()` las quita. |
| 11 | `dropna=False` | Hace que `value_counts` cuente también los huecos. |

Para ampliar: [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html), de la documentación de pandas, explica cómo se detectan y se tratan los huecos.

## Bloque 04 · el sprint · diapositivas 12–14

| Diapositiva | Término | Qué es |
| --- | --- | --- |
| 13 | Alineación de índices | Al operar dos Series, pandas empareja los valores por etiqueta, no por posición. Lo veréis en los vídeos de operaciones. |
| 13 | `iloc` | Selecciona por posición (0, 1, 2…), como una lista de Python. Va junto a `loc` en los vídeos de selección. |
| 13 | Subconjunto | La parte de la tabla que queda después de filtrar, para calcular solo con ella. |
| 13 | Nulos | Valores que faltan. pandas los muestra como `NaN`. |
| 13 | `apply` | Aplica una función vuestra a cada valor de una columna o a cada fila. |
| 13 | Agregación | Resumir un grupo en un valor: contar, sumar, hacer la media. |
| 13 | `transform` | Calcula lo mismo que una agregación por grupo, pero devuelve un valor por fila. |
| 14 | pandas 3 | La versión de enero de 2026. Los vídeos se grabaron con una anterior, por eso algunas salidas y errores no coinciden. |
| 14 | `object` | El tipo que mostraba pandas para el texto antes de la versión 3. Ahora es `str`. |
| 14 | `KeyError` | El error que da Python cuando busca una etiqueta o una columna que no existe. |
| 14 | `ix`, `applymap`, `mad` | Funciones que ya no existen en pandas. Si un vídeo o una IA las usa, cambiadlas por `loc` o `iloc` y `map`. |

Para ampliar: [What's new in 3.0.0](https://pandas.pydata.org/docs/whatsnew/v3.0.0.html) lista todos los cambios de pandas 3, en inglés.

## Para cuando veáis los vídeos · diapositivas 15–23

| Diapositiva | Término | Qué es |
| --- | --- | --- |
| 16 | Etiqueta frente a posición | La etiqueta es el nombre de la fila; la posición, el número de orden. Después de ordenar o filtrar dejan de coincidir. |
| 16 | Rango con `loc` e `iloc` | Con `loc[2:4]` el final se incluye; con `iloc[2:4]`, no. |
| 17 | `NaN` | Not a Number: así marca pandas un dato que falta. Aparece al sumar dos Series si una etiqueta solo está en una de ellas. |
| 17 | `fill_value` | Valor que se usa en lugar del que falta al operar. `a.add(b, fill_value=0)` cuenta como 0 lo que no está. |
| 17 | `.values` | Devuelve los datos como array de NumPy, sin etiquetas. Al operar así se empareja por posición. |
| 18 | `shape` | Filas y columnas del DataFrame, como en NumPy. |
| 18 | `describe` | Resumen de las columnas numéricas: cuántos valores hay, la media, la desviación, el mínimo, el máximo y los cuartiles. |
| 18 | `read_csv` | Lee un CSV y devuelve un DataFrame. |
| 18 | `index_col` | Indica a `read_csv` qué columna usar como índice. |
| 19 | Máscara booleana | Una Series de `True` y `False`, una por fila. Al ponerla entre corchetes, se quedan las filas con `True`. |
| 19 | `&`, `|`, `~` | Y, o y no para máscaras. Cada condición va entre paréntesis. Con `and` y `or` da error. |
| 19 | `isin` | Comprueba si cada valor está en una lista. |
| 19 | Copia | En pandas 3 cualquier selección se comporta como una copia: cambiarla no toca el original. |
| 19 | `ChainedAssignmentError` | El aviso que da pandas 3 cuando asignáis en dos pasos, como `df[mask]["destino"] = ...`. El DataFrame no cambia. |
| 20 | Vectorizar | Escribir la operación sobre la columna entera en vez de recorrerla con un `for`. |
| 20 | `np.select` | Elige un valor según una lista de condiciones, en orden, para toda la columna a la vez. |
| 20 | `timeit`, ms | `timeit` mide cuánto tarda un trozo de código; un ms es la milésima parte de un segundo. |
| 21 | `size`, `sum` | Cuántas filas tiene cada grupo y la suma de cada grupo. |
| 22 | «The truth value of a Series is ambiguous» | Lo que sale al usar `and`, `or` o un `if` con una Series entera. |
| 22 | `df.columns.tolist()` | La lista exacta de nombres de columna, para ver si sobra un espacio o falta una tilde. |
| 22 | La media ignora los NaN | `mean()` calcula con los valores que hay y salta los huecos. Por eso puede no coincidir con un cálculo hecho a mano. |

Para ampliar: [Indexing and selecting data](https://pandas.pydata.org/docs/user_guide/indexing.html), [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html), [Group by](https://pandas.pydata.org/docs/user_guide/groupby.html) y [Copy-on-Write](https://pandas.pydata.org/docs/user_guide/copy_on_write.html), de la documentación oficial de pandas.

## Fuentes

- [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html), documentación de pandas
- [Indexing and selecting data](https://pandas.pydata.org/docs/user_guide/indexing.html), documentación de pandas
- [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html), documentación de pandas
- [Group by: split-apply-combine](https://pandas.pydata.org/docs/user_guide/groupby.html), documentación de pandas
- [Copy-on-Write](https://pandas.pydata.org/docs/user_guide/copy_on_write.html), documentación de pandas
- [What's new in 3.0.0](https://pandas.pydata.org/docs/whatsnew/v3.0.0.html), documentación de pandas
- [Polars user guide](https://docs.pola.rs/), documentación de Polars
- [DuckDB documentation](https://duckdb.org/docs/), documentación de DuckDB
