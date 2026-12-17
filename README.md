# SICEI: Sistema de Gestión Educativa

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Base de datos en Oracle para la gestión académica: estudiantes, materias, notas, prerrequisitos y cancelaciones.

## El problema

Muchos estudiantes no tienen una forma clara de ver su avance académico semestre a semestre: qué materias llevan, cuáles les faltan y si cumplen los prerrequisitos para inscribir la siguiente. Eso produce errores al planear la carga de cada semestre.

## La propuesta

Un modelo relacional de la vida académica en la universidad, implementado en Oracle con SQL y PL/SQL, que guarda la información y valida las reglas del negocio dentro de la propia base de datos.

- 18 tablas: estudiantes, profesores, directores, materias, grupos, notas, prerrequisitos, programas académicos, centros de estudios, núcleos de formación, preinscripciones, cancelaciones y notificaciones, entre otras.
- Disparadores que validan los prerrequisitos al inscribir, el cupo de cada grupo, los créditos y las horas, y las fechas de ingreso y de registro.
- Vistas para consultar profesores por materia, materias con menos estudiantes, promedio por centro de estudios y notas por materia, con índices sobre las columnas más consultadas.
- Paquetes PL/SQL por actor (`PKG_ESTUDIANTE`, `PKG_PROFESOR`, `PKG_DIRECTOR` y `PKG_VICERRECTORIA`) y roles con permiso solo sobre su paquete.
- Un DTD para exportar el sistema académico en XML.

## Tecnologías

![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=databricks&logoColor=white) ![XML](https://img.shields.io/badge/XML-005FAD?style=flat-square&logo=xml&logoColor=white)

## Estructura del proyecto

Cada etapa tiene una carpeta `persistencia/` (crea los objetos; los archivos que empiezan por `X` los borran) y una carpeta `pruebas/` (casos que deben funcionar, `OK`, y casos que deben fallar, `NoOK`).

```
📦 SICEI-MBDA
 ┣ 📂 docs/diseno/
 ┃ ┗ 📐 SICEI.asta                      # Modelo conceptual y lógico en Astah
 ┣ 📂 sql/
 ┃ ┣ 📂 01-estructura-y-restricciones/  # Tablas, llaves primarias, únicas y foráneas, consultas y datos de prueba
 ┃ ┣ 📂 02-automatizacion/              # Restricciones de tupla, acciones referenciales y disparadores
 ┃ ┣ 📂 03-indices-y-vistas/            # Índices y vistas
 ┃ ┣ 📂 04-componentes/                 # Paquetes PL/SQL: especificación (CRUDE) e implementación (CRUDI)
 ┃ ┣ 📂 05-seguridad/                   # Paquetes por actor, roles y permisos
 ┃ ┗ 📂 06-pruebas-de-aceptacion/       # Pruebas.sql, sin historias escritas
 ┣ 📄 LICENSE                           # Licencia MIT
 ┗ 📄 README.md                         # Este archivo
```

## Requisitos

- Oracle Database (por ejemplo, Oracle Database Free) y un cliente como Oracle SQL Developer.
- Astah, para abrir el modelo.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/SICEI-MBDA.git
cd SICEI-MBDA
```

En SQL Developer, conectado a un esquema vacío, se ejecutan los scripts en el orden de las carpetas:

1. `01-estructura-y-restricciones/persistencia`: `Tablas.sql`, `Atributos.sql`, `Primarias.sql`, `Unicas.sql` y `Foraneas.sql`; luego `pruebas/PoblarOK.sql` para cargar los datos.
2. `02-automatizacion/persistencia`: `Tuplas.sql`, `Acciones.sql` y `Disparadores.sql`.
3. `03-indices-y-vistas/persistencia`: `Indices.sql` y `Vistas.sql`.
4. `04-componentes/persistencia`: `CRUDE.sql` y luego `CRUDI.sql`.
5. `05-seguridad/persistencia`: `ActoresE.sql`, `ActoresI.sql` y `Seguridad.sql`.

Para dejar el esquema limpio se ejecutan los archivos `X…` en el orden inverso.

## Cómo se usa

Consulta de los profesores de cada materia (en `Consultas.sql`):

```sql
SELECT m.nombre, m.idMateria, p.nombre
FROM materias m
         JOIN grupos g ON m.idMateria = g.idMateria
         JOIN profesores p ON g.idProfesor = p.idUsuario;
```

Las operaciones del sistema se hacen por medio de los paquetes, por ejemplo:

```sql
EXEC PKG_DIRECTOR.adicionarCentro(10, 'Centro de Estudios de Matemáticas');
```

## Pruebas

Las pruebas son scripts SQL que se ejecutan a mano en SQL Developer, después de crear los objetos de su etapa:

| Carpeta | Qué prueba |
|---|---|
| `01-estructura-y-restricciones/pruebas` | `PoblarOK` inserta datos válidos; `PoblarNoOk` intenta datos que las restricciones deben rechazar. |
| `02-automatizacion/pruebas` | Restricciones de tupla, acciones referenciales y disparadores, con casos `OK` y `NoOK`. |
| `03-indices-y-vistas/pruebas` | Consultas sobre las vistas. |
| `04-componentes/pruebas` | Llamadas a los paquetes que deben funcionar (`CRUDOK`) y que deben fallar (`CRUDNoOK`). |
| `05-seguridad/pruebas` | Operaciones con los roles de cada actor. |

Este repositorio no tiene pruebas automatizadas.

## Estado y limitaciones conocidas

- `06-pruebas-de-aceptacion/Pruebas.sql` solo tiene los encabezados de los ciclos 1 y 2; las historias no quedaron escritas.
- `xmldata.txt` trae el DTD del sistema académico, pero no hay consultas sobre XML.
- No tiene interfaz: todo se usa desde un cliente SQL.

## Autores

LAURA CATALINA HERRERA CORREA y MARÍA IRMA DÍAZ ROZO  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)
* [MARIANELLA POLO PEÑA](https://github.com/Nella1414)

Modelos y Bases de Datos (MBDA-2 LEC y MBDA-201 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Ingeniería de Software  
Ingeniería de Sistemas e Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2025-1

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/SICEI-MBDA?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)

## Licencia

Distribuido bajo la licencia MIT. Ver [LICENSE](LICENSE).
