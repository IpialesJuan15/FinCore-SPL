# FinCore SPL

Proyecto integrador de Fábrica de Software (Universidad Técnica del Norte): diseño de una línea de productos de software para plataformas de core bancario y billeteras digitales.

Equipo: Jhordan Huera, Juan Ipiales y Giuliana Espinoza.

## Estructura

| Carpeta | Contenido |
|---|---|
| `feature-model/` | `model.xml`: modelo de características de FeatureIDE con 34 features y 5 restricciones; cada feature y restricción tiene su descripción. |
| `configs/` | Tres configuraciones en formato `.config` de FeatureIDE: `FinCore_Micro_EC`, `FinCore_Coop_PE` y `FinCore_Enterprise_CO`. |
| `architecture/` | Diagramas C4 de nivel 1 (`c4-level1`) y nivel 2 (`c4-level2`), modelo en notación FODA (`feature-model`) y portafolio (`portfolio`). Cada uno en PNG y en SVG editable. |
| `docs/` | `informe.pdf`: informe en formato IEEE. `informe.docx`: versión editable del mismo informe. |
| `evidence/` | Capturas de FeatureIDE 3.12.0: el modelo y las tres configuraciones abiertas en sus editores. |

## Resultados de la verificación

Verificado con el motor de análisis de FeatureIDE 3.12.0:

| Métrica | Valor |
|---|---|
| Features | 34 (8 abstractas, 26 concretas) |
| Restricciones cross-tree | 5 |
| Configuraciones válidas | 6381 |
| Features muertas | 0 |
| Features falsas opcionales | 0 |
| Restricciones redundantes | 0 |
| Configuraciones de `configs/` | 3 válidas |

## Abrir el modelo en FeatureIDE

1. Instala Eclipse y el complemento FeatureIDE.
2. Crea un proyecto con **File > New > Other > FeatureIDE > FeatureIDE Project**, elige el tipo **Feature Modeling** y llámalo `FinCore_SPL`.
3. Reemplaza el `model.xml` del proyecto por `feature-model/model.xml` y copia los archivos de `configs/` a la carpeta `configs` del proyecto.
4. Abre `model.xml` para ver el diagrama. Las métricas están en **Window > Show View > Other > FeatureIDE > FeatureIDE Statistics**.
5. Abre cada `.config`: el editor indica que es válida.

El formato `.config` guarda solo las features elegidas. Por eso el editor también informa cuántas configuraciones completas son compatibles con cada archivo (30, 8 y 2). En esta línea, las features que no aparecen en el archivo se consideran no seleccionadas; con esa regla cada archivo corresponde a un único producto válido.
