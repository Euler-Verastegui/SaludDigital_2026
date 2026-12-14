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
│   └── job_jenkins5.png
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
└── README.md
