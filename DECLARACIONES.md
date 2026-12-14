# Declaraciones: IA y originalidad

## Uso de inteligencia artificial

Este repositorio es una **versión de práctica** del proyecto G02. Lo construyó un asistente de IA (Claude, de Anthropic, usado mediante Claude Code) a pedido del estudiante, para estudiarlo y practicar antes de la sustentación.

La IA hizo lo siguiente:
- Escribió el código de `src/` y `tests/`, los guiones (`*.sh`, `scripts/`), la configuración y todos los documentos (`README.md`, `docs/`, `data/SOURCES.md`, `experiments/protocol.md` y este archivo).
- Ejecutó la compilación, las pruebas, la importación de IBM y las campañas experimentales.

Además:
- **Todos los números** de `results/` salieron del programa (`benchmark.sh`, `run.sh`, `test.sh`). Ningún resultado, dato ni etiqueta fue escrito a mano o inventado. La única excepción es `data/demo/`, que es una entrada de prueba escrita a mano y declarada como tal.
- La descarga del benchmark IBM se hizo desde la URL oficial del enunciado y se verificó con su SHA-256.

**Aviso.** El reglamento original del curso (ExamenFinal_CC232_2026-2, §7) limita el uso de IA en la entrega evaluada. Para presentar este trabajo como propio se deben cumplir esas reglas: entender, rehacer y defender cada parte sin IA. En la sustentación no se permite IA.

## Originalidad y código adaptado

Las estructuras del núcleo se adaptaron de la copia local `CC-232-Java-main` del repositorio del curso (`kapumota/CC-232-Java`; el enunciado fija la versión `16e5c9b`). Cada archivo indica su origen en el encabezado:

| Archivo | Origen en el curso | Cambios principales |
|---|---|---|
| `TransferLedger`, `IntList` | ArrayStack (Semana 1) | Registro de transferencias; conteo de copias y redimensionamientos; invariante 0 ≤ n ≤ capacidad |
| `TransferWindow` | SLList y DLList con centinela (Semana 2) | Retiro por id, expiración por tick, total en céntimos, verificador de enlaces |
| `TransferBatch` | ArrayQueue y LinkedStack (Semana 3) | Reproducción de lotes con reversión LIFO y estados por fila |
| `AccountOrder` | BinarySearchTree (Semanas 4 y 5) | Enlace parent, contador de comparaciones, oráculo de orden global |
| `BalancedAccounts` | AVL (Semana 6) | Carga de un corte, verificador independiente de alturas |
| `AlertRanking` | BinaryHeap (Semana 7) | Comparador total (puntaje, id), heapify, top-k, contadores |
| `ChainedHashMap`, `TransferIds` | ChainedHashTable (Semanas 8 y 9) | Claves long, valor int, rehash por reinserción, longitud de buckets, NEW/RESEND/CONFLICT |
| `AccountStats` | Map y Set (Semana 10) | Frecuencias por par y vecindarios no dirigidos con borrado al llegar a 0 |
| `AccountGraph` | Grafo lista/matriz, BFS y DFS (Semanas 11 y 12) | Marcado al encolar, DFS iterativo con pila de marcos, componentes débiles |
| `FraudEngine` | Integración (Semana 13) | Fuente de verdad + vistas derivadas + verificación por recálculo |

`OddSketch` sigue la descripción del artículo de Mitzenmacher, Pagh y Pham (2014). La función de mezcla es el finalizador público de SplitMix64. No se copió código de terceros.

## Datos

- **IBM AML** (`HI-Small_Trans.csv`): benchmark simulado por IBM, licencia CDLA-Sharing-1.0. Los extractos de `data/external/` llevan su aviso de modificación y el texto de la licencia.
- **Datos sintéticos:** los produce `Generator` con reglas y semillas fijas. Son controles, no evidencia del dominio.
- Ningún archivo contiene datos personales ni transacciones reales.
