# Clasificador de Vulnerabilidad Urbana Distrital (RENAMU 2026)

Prototipo web desarrollado en **Python** y **Streamlit** que implementa un modelo de clasificación multiclase (**Regresión Logística**) entrenado en **Orange Data Mining** (`Nivel_vulnerabilidad.pkcls`) para categorizar automáticamente los distritos del Perú en tres niveles de vulnerabilidad urbana (*Alto*, *Medio* o *Bajo*) a partir de microdatos municipales del **INEI (RENAMU 2026)**.

---

## 1. Archivos del Repositorio

* `app.py`: Aplicación web en Streamlit con las funciones de predicción individual, carga masiva en Excel y transformación de variables categóricas.
* `Nivel_vulnerabilidad.pkcls`: Modelo serializado de Regresión Logística exportado desde Orange Data Mining.
* `requirements.txt`: Librerías requeridas (`streamlit`, `orange3`, `pandas`, `numpy`, `openpyxl`).
* `README.md`: Guía técnica de replicación y despliegue.

---

## 2. Replicación del Modelo en Orange Data Mining

Para reconstruir el archivo `Nivel_vulnerabilidad.pkcls` desde el conjunto de datos consolidado (`RENAMU2026_F01_columnas_seleccionadas`, 1,892 registros distritales):

1. **Preparación de datos:**
   * Reemplazar los 120 registros `#¡NULO!` de la columna `P19_1_T` por celdas vacías.
   * Definir la variable objetivo `Nivel_Vulnerabilidad` (`Alto`, `Medio`, `Bajo`) según la cobertura acumulada de los 6 servicios básicos (`P23_1`, `P29_1`, `P30_1`, `P34_1`, `P48_1`, `P70_1`).
2. **Construcción del Workflow:**
   * **File $\rightarrow$ Select Columns:** Configurar `ubigeo`, `departamento`, `provincia` y `distrito` como *Metas*; `Tipomuni`, `P19_1_T`, `P23_1`, `P29_1`, `P30_1`, `P34_1`, `P48_1` y `P70_1` como *Features*; y `Nivel_Vulnerabilidad` como *Target*.
   * **Data Sampler:** Particionar de forma estratificada y determinística en **80 % entrenamiento** (1,514 registros) y **20 % prueba** (378 registros).
   * **Impute $\rightarrow$ Rank $\rightarrow$ Continuize:** Imputar valores faltantes en `P19_1_T`, evaluar importancia mediante *Information Gain* (8 atributos) y codificar variables categóricas con la opción *First value as base* manteniendo `P19_1_T` sin cambios (*Keep as it is*).
   * **Logistic Regression $\rightarrow$ Save Model:** Entrenar el algoritmo y exportar el clasificador con el nombre exacto `Nivel_vulnerabilidad.pkcls`.

---

## 3. Despliegue Local del Prototipo Web

1. **Clonar el repositorio:**
   ```bash
  git clone https://github.com/20251003-lgtm/clasificador-vulnerabilidad-renamu-2026.git
cd clasificador-vulnerabilidad-renamu-2026

```

2. **Crear y activar el entorno virtual (Python 3.10 / 3.11):**
* **Windows (CMD):**
```cmd
python -m venv entornovirtual
entornovirtual\Scripts\activate

```


* **macOS / Linux:**
```bash
python3 -m venv entornovirtual
source entornovirtual/bin/activate

```




3. **Instalar dependencias:**
```bash
pip install -r requirements.txt

```


4. **Ejecutar la aplicación:**
```bash
streamlit run app.py

```



---

## 4. Estructura de Datos para Ejecución

El prototipo admite ingreso manual o carga masiva mediante archivos Excel (`.xlsx`) que incluyan las siguientes columnas exactas:

| Variable | Descripción | Valores admitidos |
| --- | --- | --- |
| `Tipomuni` | Tipo de municipalidad | `1` (Provincial), `2` (Distrital) |
| `P19_1_T` | Total de personal municipal | Valor numérico entero |
| `P23_1` | Servicio de serenazgo | `1` (Sí), `2` (No) |
| `P29_1` | Recojo de residuos sólidos | `1` (Sí), `2` (No) |
| `P30_1` | Limpieza pública | `1` (Sí), `2` (No) |
| `P34_1` | Mantenimiento de parques y jardines | `1` (Sí), `2` (No) |
| `P48_1` | Abastecimiento de agua potable | `1` (Sí), `2` (No) |
| `P70_1` | Alcantarillado y saneamiento | `1` (Sí), `2` (No) |

La descarga en lote genera un archivo `.csv` con las columnas adicionales `Vulnerabilidad_Predicha`, `Prob_Alto`, `Prob_Medio` y `Prob_Bajo`.
