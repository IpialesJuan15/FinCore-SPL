# FinCore SPL

Proyecto integrador: diseño de una línea de productos de software para una plataforma core bancario y billeteras digitales.

## Estructura

- `feature-model/model.xml`: modelo de características en formato XML de FeatureIDE.
- `configs/`: configuraciones Micro Ecuador, Coop Perú y Enterprise Colombia.
- `architecture/c4-level1.png` y `architecture/c4-level2.png`: diagramas de contexto y contenedores.
- `architecture/feature-model.png`: representación visual del modelo.
- `evidence/configurations-overview.png`: resumen gráfico de las selecciones de producto.
- `docs/informe.pdf`: informe académico con los siete requisitos.

## Abrir y verificar en FeatureIDE

1. Instala Eclipse IDE y el complemento FeatureIDE desde Eclipse Marketplace.
2. Crea un proyecto FeatureIDE (Feature Model Project) llamado `FinCore_SPL`.
3. Sustituye el `model.xml` de ejemplo del proyecto por `feature-model/model.xml`, o usa **File > Import > General > File System** para importar el archivo en la raíz del proyecto.
4. Abre `model.xml` con **FeatureIDE Feature Model Editor**. Confirma que el árbol se renderice y que el panel de errores no reporte restricciones mal formadas.
5. Copia los archivos `.config` de `configs/` al proyecto y ábrelos con **FeatureIDE Configuration Editor**. Comprueba que cada selección sea válida; las restricciones de producto se resumen en el informe.
6. Para evidencia de la aplicación, captura la ventana de Eclipse con el modelo y cada configuración abierta. Las imágenes de `architecture/` y `evidence/` son diagramas/resúmenes generados para la entrega, no capturas de pantalla de Eclipse.

El XML está bien formado y sus configuraciones se validaron contra las restricciones del modelo con una comprobación independiente. La verificación visual dentro de FeatureIDE aún debe realizarse en Eclipse antes de afirmar que el complemento lo abre sin avisos.
