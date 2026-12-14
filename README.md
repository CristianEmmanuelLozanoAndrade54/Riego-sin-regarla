# Riego sin Regarla — Supervisión del Riego por Inundación en una Nogalera

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Equipo:** Equipo 1 — Los Umisumi (EQ01)  
**Docente:** Ruth Aivi Chávez Rodríguez  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada y sin sensores instalados.  
**Última actualización:** 13 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** En una pequeña nogalera el riego por inundación y el control de compuertas entre melgas se realizan de forma completamente manual y mediante observación visual del agua. Esto exige vigilancia constante del productor o encargado, puede provocar distribución poco uniforme o desperdicio de agua y no deja un historial confiable de las zonas regadas ni de los cambios de flujo realizados.
- **Objetivo:** Proponer un sistema de apoyo al control del riego por inundación que valide las lecturas recibidas del sensor, evalúe las condiciones de riego considerando nivel de agua, tiempo y terreno, notifique al productor para que conserve la autorización explícita de cada cambio de flujo y conserve un historial de zonas regadas y movimientos entre melgas.
- **Alcance:** Incluye validación de lecturas del sensor (`RF-GENESIS-01`), evaluación de condiciones de riego por zona (`RF-CRISTIAN-01`), notificación y autorización obligatoria del productor para cambios de flujo (`RF-CRISTIAN-02`), registro de cambios de flujo (`RF-ANA-01`), registro de zonas regadas (`RF-GENESIS-02`) y conservación de registros tras reiniciar la aplicación (`RNF-ANA-02`). Quedan fuera administrar el agua del distrito de riego, elaborar calendarios agrícolas completos, sustituir la decisión del productor y ejecutar cambios automáticos sin autorización.
- **Logros del proyecto (puntos fuertes):** Se construyó trazabilidad completa de U1 a U5 sobre seis requisitos verificables (cinco funcionales y uno no funcional), un boceto exploratorio en Figma complementado en `docs/U3/prototipo/`, siete diagramas UML editables en `docs/U4/modelos/`, y dos cadenas completas de calidad bajo ISO/IEC 25010:2023 con pruebas diseñadas y metas propuestas en el informe final (`docs/U5/U5-E01_RiegoSinRegarla_CalidadYCierre.pdf`).

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| BERMEJO RODRÍGUEZ Ana Cristina | Análisis | Coordinación y Desarrollo | Análisis | Calidad y Documentación | Coordinación y Desarrollo |
| LÓPEZ MEDINA Génesis Marisol | Desarrollo | Análisis | Desarrollo y Coordinación | Análisis | Calidad y Documentación |
| LOZANO ANDRADE Cristian Emmanuel | Proyecto Flux* | Calidad y Documentación | Calidad y Documentación | Desarrollo y Coordinación | Análisis |

**Cambios de integrantes o proyecto:** Al concluir la Unidad 1 salieron del equipo Erick Martínez Rocha y Yahir Alejandro Vázquez Maciel, e ingresó Cristian Emmanuel Lozano Andrade al inicio de la Unidad 2 (documentado en `docs/U2/U2-E01_RiegoSinRegarla_ModeloNegocio.pdf`). El proyecto se mantuvo sin cambios durante todo el semestre.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Problema en la nogalera, propuesta inicial, acta de organización, investigación técnica y análisis individuales de casos. | [Evidencias U1](docs/U1/) |
| U2 | Delimitación del proceso, modelado AS-IS y TO-BE, propuesta de valor, supuestos, riesgos y análisis individuales. | [Evidencias U2](docs/U2/) |
| U3 | Especificación de seis requisitos verificables (5 RF y 1 RNF), criterios de aceptación, backlog, trazabilidad y boceto exploratorio. | [Evidencias U3](docs/U3/) |
| U4 | Modelo de análisis integrado UML (casos de uso, dominio, clases, objeto y secuencia) y tres escenarios individuales. | [Informe U4](docs/U4/U4-E01_RiegoSinRegarla_ModeloAnalisis.pdf) |
| U5 | Plan de calidad (ISO/IEC 25010), seguridad (NIST SP 800-218), mantenimiento, aseguramiento, revisión cruzada, continuidad, análisis individuales (G) y bitácoras (H). | [Informe U5](docs/U5/U5-E01_RiegoSinRegarla_CalidadYCierre.pdf) |

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | Integrados en [U2-E01](https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/blob/main/docs/U2/U2-E01_Umisumi_ModeloNegocio.pdf) |
| U3: prototipo o wireframes | [Prototipo en Figma](https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/tree/main/docs/U3/prototipo) 
| U4: casos de uso, dominio, clases y secuencia del proyecto e individuales | [Abrir editables UML](https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/tree/main/docs/U4/modelos) |
| U5: flujo de revisión por Pull Requests | [Abrir editable](https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/blob/main/docs/U5/Figuras/U5_Flujo_Revision_PR.drawio) |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del informe U5.

## 5. Seguimiento y colaboración

- **Trello:** [Tablero del proyecto Riego sin Regarla](https://trello.com/b/9fPSPRCr/riego-sin-regarla1).
- **Actividad principal de U5:** Integración final del informe A–I [ACT-106 Integrar el informe grupal U5-E01](https://trello.com/c/0eyGHfhx/58-act-106-integrar-el-informe-grupal-u5-e01), dictamen de observaciones cruzadas [ACT-103 Registrar las observaciones cruzadas recibidas](https://trello.com/c/Zx2jm7s4/55-act-103-registrar-las-observaciones-cruzadas-recibidas), homologación de archivos, actualización de `README.md` y verificación en `main`.
- **PR individuales U5:**[Ana Cristina Bermejo](https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/pulls?q=is%3Apr+state%3Aclosed+author%3ACristina-Bermejo) [Marisol Lopez](https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/pulls?q=is%3Apr+state%3Aclosed+author%3AMarilopez22) [Cristian Lozano] (https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/pulls?q=is%3Apr+state%3Aclosed+author%3ACristianEmmanuelLozanoAndrade54)
- **Rama de integración U5:**[RI U5](https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/tree/U5-Rama-de-Integracion)
- **PR general hacia main:**(https://github.com/CristianEmmanuelLozanoAndrade54/Riego-sin-regarla/pull/20)

## 6. Revisión cruzada y continuidad

- **Proyecto que nos revisó:** Fichados (revisión recibida sobre `U4-E01`).
- **Observaciones y decisiones:** consultar el Apartado E (Tabla 4) del [informe U5](docs/U5/U5-E01_RiegoSinRegarla_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el Apartado F (Tabla 5) del mismo informe.
- **Siguiente paso prioritario:** Validar en una nueva entrevista de campo con el productor César Ramírez Grimaldo los valores concretos de nivel de agua y tiempo de riego por zona, los criterios técnicos de lectura no confiable y el respaldo manual ante fallos del sensor (`RF-GENESIS-01`, `RF-CRISTIAN-01` y `RF-CRISTIAN-02`), además de completar la depuración de `RegistroRiego` y del bloque `alt` de rechazo en los modelos UML antes de iniciar cualquier implementación.

