# Pipeline de Análisis — Heart Disease Dataset
Análisis exploratorio del dataset cardiovascular de la UCI.
El pipeline carga, limpia y analiza 303 registros clínicos
para explorar patrones asociados a enfermedades cardíacas.
## Autor
Américo Farfán Vargas
Instituto de Analítica y Negocios — Lima, Perú
Curso 1: Git & GitHub para Data Science
## Instalación
pip install ucimlrepo pandas matplotlib seaborn
## Ejecución
Abrir y ejecutar el notebook main.ipynb en orden.
## Estructura del proyecto
data/ Datos generados por el notebook (ignorados por Git)
outputs/ Figuras y resúmenes generados (ignorados por Git)
main.ipynb Notebook principal del pipeline
README.md Descripción del proyecto
.gitignore Archivos excluidos del control de versiones

## Historial de la Fase 1
06c326d (HEAD -> main) feat: analisis exploratorio con tres visualizaciones
1fc376c feat: limpieza de valores invalidos y duplicados
54c7a7a feat: inspeccion inicial del dataset
06f7b51 feat: cargar dataset cardiovascular desde UCI
bd52f85 chore: agregar notebook principal del pipeline
4c8c3dc chore: inicializar estructura del proyecto

## Resultado clave
El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.

## Decisiones del historial
En la Fase 2 se usó ‘git reset HEAD~1‘ para deshacer un commit
cuyo mensaje no era descriptivo ("cambios"). Los archivos
modificados se conservaron y se volvieron a commitear con
un mensaje que explica claramente qué cambió y por qué.
Esta práctica es útil antes de hacer push al remoto, cuando
aún es posible reescribir el historial local sin afectar
a otros colaboradores.

- Rama visualizaciones: boxplot de colesterol agregado.
- Rama estadisticas: resumen por grupo de edad agregado.

## Historial final del proyecto 

*   6496ae5 (HEAD -> main) merge: integrar visualizaciones y estadisticas en main
|\  
| * c9e6070 (feature/estadisticas) docs: registrar cambio en README rama estadisticas
| * 40c2e57 feat: agregar resumen estadistico por grupo de edad
* | 8d6e0f6 (feature/visualizaciones) docs: registrar cambio en README rama visualizaciones
* | 842ca1f feat: agregar boxplot de colesterol por condicion
|/  
* 8af926d docs: documentar correccion de historial en README
* 61b7ad7 docs: agregar resultado clave del EDA en README
* 68a9dde docs: registrar historial de fase 1 en README
* 06c326d feat: analisis exploratorio con tres visualizaciones
* 1fc376c feat: limpieza de valores invalidos y duplicados
* 54c7a7a feat: inspeccion inicial del dataset
* 06f7b51 feat: cargar dataset cardiovascular desde UCI
* bd52f85 chore: agregar notebook principal del pipeline
* 4c8c3dc chore: inicializar estructura del proyecto
