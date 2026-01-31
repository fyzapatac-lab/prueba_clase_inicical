# Análisis de Preferencias de Estudiantes

## 📋 Descripción General
Este proyecto es un **cuaderno interactivo de Jupyter (Notebook)** que contiene un análisis completo de las preferencias de lenguajes de programación de los estudiantes. Utiliza visualización de datos con gráficos de barras, gráficos de pastel y análisis estadístico para contar y mostrar los gustos de cada estudiante.

## 🎯 Objetivos del Proyecto
- Crear una lista de preferencias de estudiantes sobre lenguajes de programación
- Contar la frecuencia de cada preferencia usando la librería `Counter`
- Visualizar los datos mediante gráficos interactivos
- Realizar análisis estadísticos sobre las preferencias
- Mostrar representaciones visuales claras y comprensibles

## 📁 Contenido del Proyecto

### `cuaderno.ipynb`
El archivo principal del proyecto contiene 8 secciones:

1. **Introducción y Descripción**
   - Título: "Análisis de Preferencias de Estudiantes"
   - Explicación general del proyecto

2. **Importar Librerías Necesarias**
   - `matplotlib.pyplot`: Para crear visualizaciones gráficas
   - `collections.Counter`: Para contar frecuencias de elementos
   - `numpy`: Para operaciones numéricas

3. **Crear Lista de Gustos y Visualización en Barras**
   - Se crea una lista de 15 estudiantes con sus preferencias
   - Se usa `Counter` para contar la frecuencia de cada lenguaje
   - Se genera un **gráfico de barras** que muestra:
     - Eje X: Lenguajes de programación
     - Eje Y: Cantidad de estudiantes
     - Valores encima de cada barra para mayor claridad

4. **Análisis Estadístico**
   - Total de estudiantes
   - Cantidad de lenguajes diferentes
   - Lenguaje más popular
   - Lenguaje menos popular
   - Detalle con conteos y porcentajes

5. **Visualización de Conteo Gráfico (ASCII Art)**
   - Representación visual usando caracteres Unicode (█)
   - Muestra barras de texto para cada lenguaje
   - Fácil de interpretar en cualquier terminal

6. **Gráfica de Pastel (Pie Chart)**
   - Visualiza la distribución porcentual de preferencias
   - Mostración de porcentajes en la gráfica
   - Resalta el elemento con mayor preferencia

## 📊 Ejemplo de Datos

### Lista de Gustos de Estudiantes
```python
gustos_estudiantes = ['python', 'javascript', 'python', 'java', 'javascript', 
                       'python', 'c++', 'javascript', 'python', 'java',
                       'python', 'javascript', 'c++', 'java', 'python']
```

### Resultados
| Lenguaje | Cantidad | Porcentaje |
|----------|----------|-----------|
| Python | 6 | 40.0% |
| JavaScript | 4 | 26.7% |
| Java | 3 | 20.0% |
| C++ | 2 | 13.3% |

## 🛠️ Librerías Utilizadas

- **matplotlib**: Librería para crear gráficos y visualizaciones
- **collections**: Módulo estándar de Python con `Counter` para contar elementos
- **numpy**: Librería para cálculos numéricos (opcional)

## 🚀 Cómo Usar

1. **Abrir el cuaderno**
   ```bash
   jupyter notebook cuaderno.ipynb
   ```

2. **Ejecutar todas las celdas**
   - Presiona `Shift + Enter` para ejecutar cada celda
   - O usa el botón "Run All" en la barra de herramientas

3. **Modificar los datos**
   - Edita la variable `gustos_estudiantes` con tus propios datos
   - Ejecuta nuevamente para ver los cambios en los gráficos

4. **Personalizar los colores**
   - Modifica el parámetro `color` en la creación de gráficos
   - Usa códigos hexadecimales como `['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728']`

## 📈 Visualizaciones Incluidas

1. **Gráfico de Barras (Bar Chart)**
   - Muestra la cantidad absoluta de estudiantes por lenguaje
   - Incluye valores numéricos sobre cada barra
   - Fondo con líneas de cuadrícula para mejor lectura

2. **Gráfico de Pastel (Pie Chart)**
   - Muestra la proporción porcentual de cada preferencia
   - Destaca el lenguaje más popular
   - Incluye porcentajes en la visualización

3. **Representación ASCII**
   - Barras de caracteres Unicode (█)
   - Útil para análisis en terminal
   - Fácil de copiar y compartir

## 📝 Análisis Estadístico Incluido

- **Total de estudiantes**: 15
- **Lenguajes únicos**: 4
- **Lenguaje más popular**: Python (6 estudiantes, 40%)
- **Lenguaje menos popular**: C++ (2 estudiantes, 13.3%)
- **Tabla ordenada por popularidad**: Descendente

## 🎨 Características Destacadas

✅ Código comentado y bien documentado
✅ Variables claramente nombradas
✅ Salida formateada con separadores visuales
✅ Múltiples formas de visualización de datos
✅ Análisis estadístico completo
✅ Fácil de personalizar y extender

## 📚 Conceptos Aprendidos

- Uso de listas en Python
- Conteo de frecuencias con `Counter`
- Creación de gráficos con matplotlib
- Manipulación de datos
- Análisis estadístico básico
- Visualización de información

## ✉️ Notas Adicionales

Este proyecto es ideal para:
- Aprender visualización de datos en Python
- Entender el conteo y análisis de frecuencias
- Prácticar con Jupyter Notebooks
- Crear reportes visuales de datos
- Enseñanza de conceptos básicos de análisis de datos