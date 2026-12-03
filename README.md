# Autonoma-4-Cultura-Digital

# Análisis y optimización de ventas en Python

## 1. Descripción del proyecto

Este proyecto tiene como finalidad analizar los datos de ventas de una empresa mediante un programa desarrollado en Python. El programa procesa un archivo CSV y calcula el total general de ventas, las ventas acumuladas por producto y el promedio de ventas por registro válido.

La propuesta surge de la necesidad de mejorar un código que presentaba problemas de legibilidad, redundancia, rendimiento y falta de documentación.

## 2. Objetivo

Optimizar el programa original mediante la aplicación de principios de código limpio, estructuras de datos adecuadas, funciones, validación de datos y manejo de excepciones.

## 3. Malas prácticas identificadas y mejoras

| Mala práctica | Mejora aplicada |
|---|---|
| Variables con nombres poco descriptivos | Uso de nombres claros y representativos. |
| Falta de funciones y modularización | Separación del código en funciones con responsabilidades específicas. |
| Ausencia de documentación | Incorporación de docstrings y README.md. |
| Falta de validación de datos | Comprobación de campos obligatorios y valores numéricos. |
| Repetición de cálculos | Cálculo del importe una sola vez por registro. |
| Estructuras de datos ineficientes | Uso de diccionarios para acumular ventas por producto. |
| Falta de manejo de excepciones | Implementación de bloques try-except. |
| Posible división para cero | Validación de la existencia de registros antes de calcular el promedio. |

## 4. Optimización del rendimiento

Para mejorar el rendimiento del programa se aplicaron las siguientes estrategias:

- Procesamiento de los registros en un solo recorrido.
- Uso de diccionarios para acumular las ventas por producto.
- Implementación de generadores mediante yield para reducir el consumo de memoria.
- Eliminación de cálculos repetitivos.
- Uso de Decimal para mejorar la precisión de los cálculos monetarios.
- Uso de with open() para gestionar correctamente la apertura y cierre del archivo.

El código original realizaba recorridos repetitivos de los datos por cada producto. La versión optimizada procesa cada registro una sola vez, obteniendo una complejidad temporal promedio de O(n).

Las comprensiones de listas y las operaciones vectorizadas son alternativas para otros tipos de análisis, pero no son necesarias para resolver este problema.

## 5. Estructura actual del repositorio

- analisis_ventas.py: contiene el código optimizado.
- ventas.csv: contiene los datos de ventas de ejemplo.
- README.md: contiene la documentación del proyecto.

## 6. Propuesta de estructura modular

Para facilitar el mantenimiento y crecimiento del proyecto, se propone la siguiente organización:

    analisis_ventas/
    ├── main.py
    ├── lectura.py
    ├── procesamiento.py
    ├── reportes.py
    ├── ventas.csv
    ├── README.md
    └── tests/
        └── test_procesamiento.py

Actualmente, el programa funciona en un solo archivo Python, organizado mediante funciones independientes. La estructura anterior representa una propuesta de modularización futura.

## 7. Funciones principales

- validar_registro(): verifica que los datos sean válidos y calcula el importe de la venta.
- leer_ventas(): lee el archivo CSV y genera los registros válidos.
- analizar_ventas(): calcula el total, las ventas por producto y el promedio.
- mostrar_resultados(): presenta los resultados en pantalla.
- main(): coordina la ejecución del programa y controla posibles errores.

Cada función cuenta con un docstring que describe su responsabilidad.

## 8. Requisitos

- Python 3.
- Visual Studio Code, IDLE u otro editor compatible con Python.
- Archivo ventas.csv.

No es necesario instalar bibliotecas externas, ya que el programa utiliza los módulos csv y decimal, incluidos en Python.

## 9. Datos de ejemplo

El archivo ventas.csv debe contener las siguientes columnas:

```csv
producto,cantidad,precio_unitario
Cuaderno,3,1.50
Esfero,5,0.75
Cuaderno,2,1.50
```

## 10. Instrucciones de ejecución

1. Descargar o clonar el repositorio.
2. Verificar que analisis_ventas.py y ventas.csv se encuentren en la misma carpeta.
3. Abrir una terminal en dicha carpeta.
4. Ejecutar el siguiente comando:

```bash
python analisis_ventas.py
```

## 11. Resultados esperados

Al ejecutar el programa con los datos de ejemplo, se obtienen los siguientes resultados:

```text
Total ventas: 11.25
Cuaderno: 7.50
Esfero: 3.75
Promedio: 3.75
```

El promedio corresponde al total de ventas dividido para el número de registros válidos.

## 12. Validación y manejo de errores

El programa permite controlar las siguientes situaciones:

- Archivo inexistente.
- Falta de permisos de lectura.
- Columnas obligatorias inexistentes.
- Nombres de productos vacíos.
- Cantidades o precios no válidos.
- Valores negativos.
- Precios no finitos.
- Ausencia de registros válidos.
- Errores de lectura del archivo CSV.

Los registros con datos inválidos se omiten y se muestra un aviso.

## 13. Plan de depuración y pruebas

Se propone utilizar las siguientes herramientas:

- Visual Studio Code: depuración mediante puntos de interrupción.
- pdb: ejecución paso a paso e inspección de variables.
- unittest: automatización de pruebas unitarias.
- timeit: evaluación del rendimiento del programa.

| Tipo de prueba | Resultado esperado |
|---|---|
| Prueba unitaria | Cada función cumple correctamente su responsabilidad. |
| Prueba de integración | Las funciones trabajan correctamente en conjunto. |
| Prueba funcional | Los totales y promedios son correctos. |
| Prueba de validación | Los registros inválidos se omiten. |
| Prueba de archivo inexistente | Se muestra un mensaje de error controlado. |
| Prueba de archivo sin registros | No se produce una división para cero. |
| Prueba de rendimiento | Se evalúa la eficiencia con grandes cantidades de datos. |

## 14. Conclusión

La optimización del código permite obtener un programa más legible, eficiente, organizado y confiable. La aplicación de funciones, diccionarios, generadores, validaciones y manejo de excepciones facilita su mantenimiento y reutilización en futuros proyectos de análisis de datos.

## 15. Referencias

- PEP 8 – Style Guide for Python Code.
  https://peps.python.org/pep-0008/

- PEP 257 – Docstring Conventions.
  https://peps.python.org/pep-0257/

- Python Documentation.
  https://docs.python.org/3/

## Información académica

- Universidad: Universidad Nacional de Chimborazo.
- Carrera: Ciencia de Datos.
- Asignatura: Cultura Digital y Sociedad.
- Actividad Autónoma 4: Buenas prácticas en programación para Ciencia de Datos.
