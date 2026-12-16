# 📌 Sistema de Gestión Educativa

> ⚠️ Estado: ***EN DESARROLLO*** Versión académica

Sistema de información desarrollado para la gestión académica de estudiantes, materias y prerrequisitos en programas de pregrado. Permite visualizar el avance académico y validar inscripciones.

---

## 👥 Autores


LAURA CATALINA HERRERA CORREA y MARIA IRMA DIAZ ROZO  
- [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)  
- ​​[MARIANELLA POLO PEÑA](https://github.com/Nella1414) → [marianella.polo-p@mail.escuelaing.edu.co](mailto:marianella.polo-p@mail.escuelaing.edu.co)  

Modelos y Bases de Datos (MBDA-2 y MBDA-201)  
Decanatura Ingeniería de Sistemas (ISIS) → Centro de Estudios de Ingeniería de Software  
Ingeniería de Sistemas e Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2025-1  

---

## 🧠 Índice

- 📌 [Nombre del Proyecto](#-sistema-de-gestión-educativa)
- 👥 [Autores](#-autores)
- 🚀 [Características](#-características)
- ⚙️ [Tecnologías](#️-tecnologías)
- 📦 [Instalación y Requisitos](#-instalación-y-requisitos)
- ▶️ [Uso](#️-uso)
- 🧪 [Pruebas](#-pruebas)
- 📁 [Estructura del Proyecto](#-estructura-del-proyecto)
- 📌 [TODOs / Funcionalidades Futuras](#-todos--funcionalidades-futuras)
- 📊 [Estadísticas del Repositorio](#-estadísticas-del-repositorio)
- 📄 [Licencia](#-licencia)

---

## 🚀 Características

- ✅ Consulta del avance académico del estudiante.
- ✅ Registro de materias, áreas, núcleos de formación y notas.
- ✅ Verificación automática de prerrequisitos.

---

## ⚙️ Tecnologías

![SQL](https://img.shields.io/badge/SQL-F80000?style=flat-square&logo=oracle&logoColor=white) ![XML](https://img.shields.io/badge/XML-0060AC?style=flat-square)

- Lenguaje(s): `SQL`, `XML`
- Herramientas: `Oracle SQL Developer`, `Astah`
- Dependencias: Ninguna externa

---

## 📦 Instalación y Requisitos

### Clonar el repositorio
```bash
git clone https://github.com/JuanGuayazanC/SICEI-MBDA.git
````

### Requisitos

* Oracle Database o entorno SQL compatible
* Oracle SQL Developer / DataGrip / DBeaver
* Scripts ejecutables en formato `.sql`

### Instalación

1. Crear una base de datos vacía.
2. Ejecutar los scripts en orden

---

## ▶️ Uso

> \[!NOTE]
> Ejecutar primero los scripts de creación de tablas antes de correr las consultas.

> \[!WARNING]
> Si usas `RESTRICT` al revocar privilegios, asegúrate que no existan dependencias activas.

> \[!TIP]
> Las vistas materializadas pueden mejorar el rendimiento, pero deben actualizarse periódicamente.

> \[!IMPORTANT]
> El XML debe validarse contra su DTD antes de ejecutar consultas XQuery.

---

## 🧪 Pruebas

```SQL
-- Ejecutar los scripts de las carpetas pruebas/ de cada etapa en sql/
```

---

## 📁 Estructura del Proyecto

Los scripts se ejecutan en el orden de las carpetas.

```
SICEI-MBDA/
├── docs/diseno/SICEI.asta                  ← modelo (Astah)
└── sql/
    ├── 01-estructura-y-restricciones/
    │   ├── persistencia/   Tablas, Atributos, Primarias, Unicas, Foraneas, Consultas, XTablas, xmldata.txt
    │   └── pruebas/        PoblarOK, PoblarNoOk, XPoblar
    ├── 02-automatizacion/
    │   ├── persistencia/   Tuplas, Acciones, Disparadores y sus scripts de borrado (X…)
    │   └── pruebas/        TuplasOK, TuplasNoOK, AccionesOK, DisparadoresOK, DisparadoresNoOK
    ├── 03-indices-y-vistas/
    │   ├── persistencia/   Indices, Vistas, XIndicesVistas
    │   └── pruebas/        IndicesVistasOK
    ├── 04-componentes/
    │   ├── persistencia/   CRUDE (especificación), CRUDI (implementación), XCRUD
    │   └── pruebas/        CRUDOK, CRUDNoOK
    ├── 05-seguridad/
    │   ├── persistencia/   ActoresE, ActoresI, Seguridad, XSeguridad
    │   └── pruebas/        SeguridadOK
    └── 06-pruebas-de-aceptacion/
        └── Pruebas.sql     ← historias complementarias
```

👉 [Modelo Entidad-Relación](./docs/diseno/SICEI.asta)

---

## 📌 TODOs / Funcionalidades Futuras

* [ ] Implementar interfaz gráfica para consultas
* [ ] Agregar validación por semestre
* [ ] Automatizar matrículas y horarios

---

## 📊 Estadísticas del Repositorio

![Lenguaje principal](https://img.shields.io/github/languages/top/JuanGuayazanC/SICEI-MBDA?style=flat-square)
![Tamaño del repositorio](https://img.shields.io/github/repo-size/JuanGuayazanC/SICEI-MBDA?style=flat-square)
![Stars](https://img.shields.io/github/stars/JuanGuayazanC/SICEI-MBDA?style=flat-square)
![Forks](https://img.shields.io/github/forks/JuanGuayazanC/SICEI-MBDA?style=flat-square)
![Issues abiertas](https://img.shields.io/github/issues/JuanGuayazanC/SICEI-MBDA?style=flat-square)

---

## 📄 Licencia

Este proyecto está licenciado bajo propósitos académicos y educativos. Puedes consultar el archivo [LICENSE](./LICENSE) para más información.

---
