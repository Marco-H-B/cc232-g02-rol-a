# CC-232 G02 — Rol A: Ledger, Deduplicación y Ventana

- **Estudiante:** Marco Antonio Huamani Bonifacio (`20232741D`)
- **Curso:** CC-232 Algoritmos y Estructuras de Datos (UNI, 2026-2)
- **Repositorio integrado:** [CC232-Proyecto-Final](https://github.com/Marco-H-B/CC232-Proyecto-Final)

## Alcance del Rol A
- **Semanas:** 1, 2, 4, 8, 9 y aporte **CS166-A** (materialización exacta de vecindarios).
- **Código propio:** `src/comun/` (`Transfer`, `IntList`, `CsvIO`) y `src/a_ledger/` (`TransferLedger`, `TransferWindow`, `AccountOrder` [S04], `ChainedHashMap`, `TransferIds`, `ExactNeighborhoods`, `Generator`, `IbmImporter`).
- **Nota de atribución:** `AccountOrder.deactivateAccount` (baja en BST con *splice*, semana S05) corresponde al aporte del **Rol C** (Enrique Alejandro Paul Flores).

## Compilación, ejecución y pruebas
Requisitos: JDK 17+ (`javac --release 17`), sin bibliotecas externas ni colecciones de `java.util` en el núcleo.

```bash
# Compilar módulos del Rol A
javac --release 17 -d out src/comun/*.java src/a_ledger/*.java

# Ejecutar pruebas del Rol A (cuando estén integradas con el resto del proyecto)
bash test.sh --case S01
bash test.sh --case S02
bash test.sh --case S04
bash test.sh --case S08
bash test.sh --case S09
bash test.sh --case CS166A

# Ejecución completa en el repositorio integrado
bash run.sh
```

## Rutas de entregables
- **Código fuente:** `src/comun/`, `src/a_ledger/`
- **Pruebas:** `tests/TestsA.java`
- **Evidencia (13 semanas):** [docs/evidencia/A.md](docs/evidencia/A.md)
- **Investigación CS166:** [docs/research/A.md](docs/research/A.md)
- **Contribuciones y atribuciones:** [CONTRIBUTIONS.md](CONTRIBUTIONS.md)
- **Declaraciones:** [DECLARACIONES.md](DECLARACIONES.md)
- **Protocolo y resultados:** [experiments/](experiments/) y [results/](results/)
