# Contribuciones — Rol A (Marco Antonio Huamani Bonifacio)

- **Código de estudiante:** `20232741D`
- **Repositorio personal:** `https://github.com/Marco-H-B/cc232-g02-rol-a`
- **Repositorio integrado del equipo:** [CC232-Proyecto-Final](https://github.com/Marco-H-B/CC232-Proyecto-Final)

## Tareas y alcance propio
| Semana / Aporte | Operación / Módulo | Archivo principal | Pruebas |
|---|---|---|---|
| **S01** | Arreglo dinámico con crecimiento geométrico (`appendTransfer`) | `src/a_ledger/TransferLedger.java` | `S01` |
| **S02** | Ventana temporal con lista doblemente enlazada con centinela (`DLList` vs `SLList`) | `src/a_ledger/TransferWindow.java` | `S02` |
| **S04** | Búsqueda y ordenamiento en BST (`findAccount`) | `src/a_ledger/AccountOrder.java` | `S04` |
| **S08 / S09** | Tabla hash con encadenamiento, rehash (`resize`) y detección `NEW`/`RESEND`/`CONFLICT` | `src/a_ledger/ChainedHashMap.java`, `src/a_ledger/TransferIds.java` | `S08`, `S09` |
| **CS166-A** | Materialización exacta de vecindarios `N(u)` como baseline y oráculo de I2 | `src/a_ledger/ExactNeighborhoods.java` | `CS166A` |
| **Común y datos** | Modelos base (`Transfer`, `IntList`, `CsvIO`), generador sintético e importador IBM | `src/comun/`, `Generator.java`, `IbmImporter.java` | — |

## Colaboración y atribución cruzada
- **Rol B (Steven Alexander Villanueva Navarro, `20244660D`):** consume `Transfer` y conduce la reversión LIFO por lotes invocando `TransferIds.removeId` y `TransferWindow.removeLast` ante `CONFLICTO`.
- **Rol C (Enrique Alejandro Paul Flores, `20222166G`):**
  - `AccountOrder.deactivateAccount` (baja en BST con dos hijos y *splice*, semana **S05**) es aporte del **Rol C** integrado en `src/a_ledger/AccountOrder.java`.
  - Consume `TransferWindow.WindowList` (`expireBefore`) y valida el invariante I2 contra `ExactNeighborhoods.materialize`.

## Registro de cambios hacia la integración
- **Bloque 1 (subido al integrado):** `src/comun/{Transfer,IntList,CsvIO}.java` y `src/a_ledger/{ChainedHashMap,ExactNeighborhoods}.java`.
- **Bloque 2 (subido al integrado):** `AccountOrder.java` (`6c2bff86f`), `TransferLedger.java` (`c371c7584`), `TransferIds.java` (`a084422e9`), `TransferWindow.java` (`b8b3e6e23`).
- **Bloque 3 (subido al integrado):** `Generator.java` (`85731880b`), `IbmImporter.java` (`ec46d5544`), `TestsA.java` (`afe783877`), `docs/evidencia/A.md` (`ce81b5de7`), `docs/research/A.md` (`487eeb0b0`).
- *(Los SHA finales personal e integrado se registran en Moodle al cierre de la entrega, sin incluirlos dentro del propio commit que identifican).*
