# ITLA en Cifras: predicción de inscripciones por carrera y sexo

Proyecto de aprendizaje automático que predice cuántos estudiantes se inscriben en cada carrera tecnológica del ITLA, separados por sexo, a partir de 20 años de datos históricos de inscripción (2006 – 2025).

Se desarrolló como proyecto del curso de la carrera de Inteligencia Artificial del Instituto Tecnológico de las Américas (ITLA), con la metodología CRISP-DM.

## Resultados

| Indicador | Resultado |
|---|---|
| Mejor modelo | Gradient Boosting Regressor |
| R² en datos de prueba | 0.951 (Random Forest: 0.922) |
| Error absoluto medio (MAE) | 22.4 estudiantes por registro (Random Forest: 26.5) |
| RMSE | 54.5 (Random Forest: 69.1) |
| Validación contra datos reales, septiembre – diciembre 2025 | 6,854 estudiantes predichos frente a 6,709 reales, una diferencia de 145 (2.16 % de error en el total) |
| Predicción para enero – abril 2026 | 7,213 estudiantes en 16 carreras |

La comparación contra septiembre – diciembre 2025 se hizo con datos que el modelo no vio durante el entrenamiento. El error de 2.16 % se mide sobre el total; por carrera y sexo las diferencias individuales pueden ser mayores (ver MAE).

## Datos

- **Archivo:** `Estadisticas-Inscritos-Educacion-Superior-2006-2025.xlsx`
- **Fuente:** [indicar la fuente de los datos]
- **Tamaño:** 475 filas y 5 columnas (`Carrera`, `Estudiantes femeninos`, `Estudiantes masculinos`, `Cuatrimestre`, `Año`)
- **Cobertura:** del año 2006 al 2025, con tres cuatrimestres por año (enero – abril, mayo – agosto y septiembre – diciembre)
- **Volumen histórico:** 137,782 inscripciones en total, 78.3 % masculinas y 21.7 % femeninas

### Hallazgos del análisis descriptivo
- La matrícula crece de forma sostenida desde 2006, con aumentos marcados desde 2017 y los valores más altos en 2024 y 2025.
- Septiembre – diciembre es el cuatrimestre con más inscripciones, con más de 48,100 en el histórico.
- Tecnólogo en Desarrollo de Software concentra más de 10,000 inscripciones históricas, más del doble que la segunda carrera.

## Metodología

Se siguieron las seis fases de CRISP-DM:

1. **Comprensión del negocio:** definir qué se predice (inscritos por carrera y sexo en dos cuatrimestres futuros) y cómo se evalúa.
2. **Comprensión de los datos:** exploración de carreras, cuatrimestres, género y evolución anual con gráficas.
3. **Preparación de los datos:**
   - Se verificaron valores nulos (0) y filas duplicadas (0).
   - Se limpiaron espacios y se unificaron nombres inconsistentes: los 20 nombres de carrera registrados se redujeron a 16 carreras, y se corrigió el formato de un cuatrimestre.
   - Se reestructuró la tabla con `melt` para que el sexo sea una variable (`Sexo`) en lugar de dos columnas.
   - Se crearon dos variables nuevas: la antigüedad de la carrera y el crecimiento respecto al periodo anterior.
   - Se aplicó codificación one-hot a `Carrera` y `Sexo`.
4. **Modelado:** se entrenaron y se afinaron con `GridSearchCV` (validación cruzada de 3 particiones) dos modelos:
   - Gradient Boosting: 24 combinaciones de hiperparámetros.
   - Random Forest: 144 combinaciones de hiperparámetros.
   - División de los datos: 80 % para entrenamiento (734 registros) y 20 % para prueba (184 registros).
5. **Evaluación:** comparación con R², MAE y RMSE. Ganó Gradient Boosting con `learning_rate=0.2`, `max_depth=5`, `min_samples_split=2` y `n_estimators=200`.
6. **Despliegue:** el modelo ganador se usó para predecir septiembre – diciembre 2025 (comparado con los datos reales) y enero – abril 2026.

## Estructura del repositorio

```
ITLA-EN-CIFRA/
├── Code_Oficial_Proyecto_ITLA_en_Cifra.ipynb      # Análisis, modelado y predicciones
├── Estadisticas-Inscritos-Educacion-Superior-2006-2025.xlsx   # Datos históricos
└── README.md
```

## Cómo ejecutarlo

Requisitos: Python 3.13.9 (recomendado) y, de preferencia, VS Code con las extensiones de Python y Jupyter.

```bash
# 1. Crear y activar el entorno virtual
python -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate

# 2. Instalar las dependencias
pip install pandas matplotlib seaborn numpy scikit-learn openpyxl jupyter
```

3. Abrir `Code_Oficial_Proyecto_ITLA_en_Cifra.ipynb`, seleccionar el entorno virtual como kernel y ejecutar todas las celdas. El archivo de Excel debe estar en la misma carpeta que el notebook.

## Tecnologías

Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Jupyter Notebook · Excel

## Limitaciones y mejoras futuras

- **División temporal:** la partición entrenamiento-prueba es aleatoria. Una validación que respete el orden del tiempo (entrenar con años anteriores y probar con los siguientes) mediría mejor la capacidad real de predecir el futuro.
- **Variable de crecimiento:** el crecimiento respecto al periodo anterior se calcula a partir del mismo número de estudiantes que se quiere predecir. Conviene revisar que esa variable no le dé información al modelo que no tendría en una predicción real.
- **Predicción de 2026:** usa la tasa de crecimiento de septiembre – diciembre 2025 como supuesto para enero – abril 2026.
- **Métrica de efectividad:** el 97.84 % se calcula sobre el total, donde los errores positivos y negativos se compensan. Reportar el error por carrera sería más exigente.
- **Variables externas:** se podrían incorporar factores como oferta académica, becas o egresados de bachillerato.

## Autores

- Ángel Gabriel Núñez Beltré ([AngelGab006](https://github.com/AngelGab006))
- Alejandro Amado Matos Presinal
- Adam Sanchez Pichardo
