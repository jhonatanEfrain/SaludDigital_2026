# 🏥 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub (Jhonatan Efrain Valdivia Mosqueira)


## 📘 Descripción General

El proyecto simula un caso real del sector Salud (Centro Médico Bienestar 2026), desde la creación y depuración de datos hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub e integración continua con Jenkins.

## 🛠️ Tecnologías

Python, Pandas, NumPy, Matplotlib, MongoDB, Visual Studio Code, Git, GitHub y Jenkins.

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
├── data/
│   ├── pacientes.csv          # se genera en la Fase 3
│   └── base.csv
├── database/
│   └── pacientes_clean.csv
├── reports/
│   ├── pacientes_atendidos_por_servicio.png
│   ├── distribución_por_sexo.png
│   ├── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
├── ci/                        # capturas de Jenkins
├── git/                       # capturas de los commits
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Turismo.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
├── main.ipynb                 # orquestador del flujo
├── requirements.txt
└── README.md
```


## 🔍 Fases del Proyecto

| Fase | Notebook | Descripción |
|---|---|---|
| 1 | `1_Crear_Carpetas.ipynb` | Crea las carpetas del proyecto con `os` y `pathlib`. |
| 2 | `2_Crear_Estructura.ipynb` | Genera `base.csv` con el esquema de datos. |
| 3 | `3_Generar_Data_Turismo.ipynb` | Genera 100 000 registros de pacientes con nulos, `NA`, duplicados e inconsistencias. |
| 4 | `4_Proceso_ETL.ipynb` | Elimina duplicados, trata nulos, formatea fechas, valida tipos y guarda `pacientes_clean.csv`. |
| 5 | `5_Loading_MongoDB.ipynb` | Carga los datos limpios en la base `SaludDigital_2026`, colección `pacientes`. |
| 6 | `6_Reportes.ipynb` | Genera los gráficos y el reporte tabular en `reports/`. |

## 🧱 Estructura de Datos

| Campo | Descripción |
|---|---|
| `id_paciente` | Identificador del paciente |
| `nombre` | Nombre y apellido |
| `edad` | Edad en años |
| `sexo` | F / M |
| `distrito` | Distrito del paciente |
| `servicio` | Servicio médico utilizado |
| `fecha_atencion` | Fecha de atención (AAAA-MM-DD) |
| `monto` | Monto pagado (S/) |

## 📊 Resultados

![Pacientes por servicio](reports/pacientes_atendidos_por_servicio.png)
![Distribución por sexo](reports/distribución_por_sexo.png)
![Distribución de edades](reports/distribución_de_edades.png)
![Promedio de montos por distrito](reports/promedio_de_montos_por_distrito.png)

## ✅ Conclusiones

- Se implementó un flujo completo de datos, desde la generación y limpieza hasta el almacenamiento, análisis y visualización de la información de pacientes.
- El proceso ETL permitió tratar duplicados, valores nulos e inconsistencias, lo que mejora la calidad y confiabilidad de los datos para el análisis.
- MongoDB permitió almacenar y consultar de forma flexible un gran volumen de registros.
- Las visualizaciones facilitan identificar la demanda por servicio, el perfil de los pacientes por sexo y edad, y los montos promedio por distrito, como apoyo a la toma de decisiones.
- El uso de Git y GitHub permitió controlar las versiones del proyecto y mantener un registro ordenado de cada avance.
- La integración con Jenkins permite automatizar la ejecución del flujo y detectar fallos de forma temprana.
- Como los datos son simulados, los resultados demuestran el funcionamiento del prototipo, pero no representan la realidad del centro médico.

## 👨‍🏫 Autor

Proyecto desarrollado aplicando conceptos de Big Data, VS Code, Python, MongoDB y Jenkins.

**Jhonatan Efrain Valdivia Mosqueira**

Fecha: 14.12.2026
