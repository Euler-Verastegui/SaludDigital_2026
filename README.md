# 🏥 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub (`SaludDigital_2026`)

## 📘 Descripción General
El proyecto simula un caso real del sector Salud para el **Centro Médico Bienestar 2026**, abarcando desde la creación y depuración de datos masivos (`100,000` registros), hasta su almacenamiento en una base de datos NoSQL (**MongoDB**) y visualización analítica (**Pandas** y **Matplotlib**), aplicando buenas prácticas de control de versiones con **Git/GitHub** e integración continua con **Jenkins**.

## 🗂️ Estructura del Proyecto
```bash
SaludDigital_2026/
│
├── data/
│   ├── pacientes.csv
│   └── base.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   ├── pacientes_atendidos_por_servicio.png
│   ├── distribución_por_sexo.png
│   ├── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── ci/
│   ├── job_jenkins1.png
│   ├── job_jenkins2.png
│   ├── job_jenkins3.png
│   ├── job_jenkins4.png
│   ├── job_jenkins5.png
│   └── job_jenkins6.png
│
├── git/
│   ├── 1er_commit.png
│   ├── 2do_commit.png
│   ├── 3er_commit.png
│   ├── 4to_commit.png
│   ├── 5to_commit.png
│   └── 6to_commit.png
│
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Turismo.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── .env.example
├── .gitignore
├── main.ipynb
└── README.md
```

## 🔍 Fases del Proyecto
1. **Fase 1 – Creación de Archivos (`1_Crear_Carpetas.ipynb`):** Creación automatizada de la estructura de carpetas (`data`, `database`, `reports`, `ci`, `git`, `scripts`) utilizando `os` y `pathlib`.
2. **Fase 2 – Definición de Esquema (`2_Crear_Estructura.ipynb`):** Definición del esquema estándar en `data/base.csv`.
3. **Fase 3 – Generación de Datos Aleatorios (`3_Generar_Data_Turismo.ipynb`):** Simulación de **100,500 registros** en `data/pacientes.csv` incluyendo valores nulos, cadenas `"NA"`, edades atípicas, formatos de fecha mixtos y 500 registros duplicados.
4. **Fase 4 – Proceso ETL (`4_Proceso_ETL.ipynb`):** Depuración de duplicados, imputación de valores nulos, normalización de categorías y estandarización de fechas (`YYYY-MM-DD`), exportando **100,000 registros limpios** en `database/pacientes_clean.csv`.
5. **Fase 5 – Carga en MongoDB (`5_Loading_MongoDB.ipynb`):** Inserción y verificación de los **100,000 documentos** en la base de datos `SaludDigital_2026`, colección `pacientes`.
6. **Fase 6 – Visualización de Datos (`6_Reportes.ipynb`):** Generación de los 4 reportes analíticos en `reports/` (`pacientes_atendidos_por_servicio.png`, `distribución_por_sexo.png`, `distribución_de_edades.png` y `promedio_de_montos_por_distrito.png`).

## ⚙️ Orquestador del Flujo (`main.ipynb`)
Notebook maestro ubicado en la raíz del proyecto que ejecuta de manera secuencial y automatizada los 6 notebooks de la carpeta `scripts/` (desde la creación de carpetas hasta la exportación de los reportes desde MongoDB).

## 📊 Resultados Visuales y Conclusiones
- **Demanda por Servicio:** Medicina General lidera la atención ambulatoria con más de 22,000 pacientes, seguida de Pediatría y Odontología.
- **Distribución Demográfica:** Se observa una distribución equilibrada entre pacientes de sexo femenino y masculino a lo largo de todos los rangos etarios (1 a 89 años).
- **Impacto del Proceso ETL:** La depuración permitió eliminar el 100 % de duplicados e inconsistencias antes de la persistencia en MongoDB, garantizando integridad analítica.

## 👨‍🏫 Autor
Proyecto desarrollado aplicando conceptos de Big Data, VS Code, Python, MongoDB y Jenkins.  
**Estudiante:** Euler Leonard Verástegui  
**Docente:** Jaime Llanos Bardales  
**Fecha:** 14.12.2026