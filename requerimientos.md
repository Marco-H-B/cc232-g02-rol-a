# Requerimientos — Rol A (CC232 Grupo 2)

> **Estudiante:** Marco Antonio Huamani Bonifacio (`20232741D`)
> **Rol:** **A** — `TransferLedger`, deduplicación y ventana
> **Repositorio integrado del grupo:** `E:\marco\UNI\2026-2\CC232-Proyecto-Final`
> **Fuente oficial:** `00_Reglamento_CC232.md`, `01_Entrega_Obligatoria_CC232.md` y `G02_Proyecto.md` (en `E:\marco\UNI\2026-2\CC232-Proyecto-Final\requerimientos.md`).

---

## 1. Fechas Clave Vigentes (Hora de Lima, Perú)

| Hito | Fecha límite | Qué debe quedar listo |
| :--- | :--- | :--- |
| **H3** (sugerido) | **13/12/2026, 23:59** | Integración con Rol B y Rol C en `CC232-Proyecto-Final`, prueba conjunta, piloto y configuración experimental congelada antes de medir. |
| **H4 (OBLIGATORIO)** | **16/12/2026, 23:59** | Entrega individual en Moodle: URL + SHA de este repo personal y del repo integrado, enlace al video, rutas a informe, `DECLARACIONES.md`, manifiesto de datos y protocolo. |
| **Sustentación** | **18/12/2026, 08:00+** | Presencial, 15 min evaluables sobre el SHA final entregado (sin IA ni Internet). Se evalúa un módulo propio de Rol A **y** un módulo de otro integrante (Rol B o C). |

---

## 2. Estructura Obligatoria de este Repositorio Personal

```text
cc232-g02-rol-a/
├── README.md                 # Cómo compilar, ejecutar y probar el módulo Rol A; rutas a entregables
├── CONTRIBUTIONS.md          # Tareas, cambios, pruebas, SHA y vínculo con CC232-Proyecto-Final
├── DECLARACIONES.md          # Originalidad, uso/no uso de IA, fuentes y código de clase adaptado
├── src/                      # Implementación propia Rol A (Java 17+, sin colecciones JDK como núcleo)
├── tests/                    # Pruebas unitarias/falsables de Rol A (S01, S02, S04, S08, S09 + adaptadas)
├── docs/
│   ├── evidencia/
│   │   └── A.md              # 13 filas breves (S01–S13): concepto, operación, código, prueba, traza, SHA
│   └── research/
│       └── A.md              # Ficha CS166 (1–2 págs): 3 opciones, Odd Sketches, lectura, traza, código y prueba
├── experiments/              # Puede enlazar versión y ruta del protocolo común en CC232-Proyecto-Final
├── results/                  # Resultados de pruebas/experimentos propios o enlace sin duplicar
├── run.sh                    # Ejecución independiente del módulo Rol A mediante adaptador mínimo
└── test.sh                   # Ejecución de pruebas del módulo Rol A (`bash test.sh --case SNN`)
```

*Importante:* El repositorio en GitHub debe ser **privado** con acceso de lectura para el docente.

---

## 3. Responsabilidades Técnicas del Rol A

**Posición en el flujo del grupo:** `Eventos validados (Rol A)` -> `Grafo y vecindarios (Rol B)` -> `Ranking explicable y evaluación (Rol C)`.

### Semanas que coordina e implementa el Rol A
| Semana | Modo | Tema | Operación y Archivo Sugerido | Invariante y Prueba Falsable | Costo a Contrastar |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **S01** | **P** | Arreglo dinámico y costo amortizado | `TransferLedger.java / appendTransfer` — Anexar transacciones válidas por lote | Conservar pares ordenados, montos y `tick` al ampliar (`0 <= tamaño <= capacidad`). Hacer que el primer registro tras crecer sea el único de un patrón etiquetado. | Acceso `O(1)`, `add` `O(1)` amortizado, resize `O(n)` (justificar política geométrica). |
| **S02** | **V** | SLList y DLList | `TransferWindow.java / expireTransfer` — Recorrer ventana y retirar transferencia anulada | Orden temporal y totales coinciden entre SLList (`head/tail`) y DLList (`dummy`, `prev/next`). Retirar en medio registros con igual `tick` y luego vaciar la ventana. | Modificar `O(1)` dado predecesor/nodo; localizar `O(n)` peor caso. |
| **S04** | **V** | BST (`root`, `parent`, `n`) | `AccountOrder.java / findAccount` — Examinar cuentas por `id` en auditoría ordenada | Orden global, `parent` y `n` coinciden con catálogo activo. Comparar alta por `id` creciente vs permutación, buscar entre dos claves, probar duplicado y violación de orden global. | Búsqueda/alta `O(h)`, inorder `O(n)`; medir altura creciente vs barajada. |
| **S08** | **P** | Hashing con encadenamiento | `TransferIds.java / registerId` — Deduplicar `id`s y distinguir reenvío de conflicto | Igual bucket permite `id`s distintos sin relajar igualdad. Forzar colisión, consultar ausente y borrar un `id` en bucket compartido sin perder al otro. | `O(1 + k)` por acceso, esperado `O(1)`, peor `O(n)`. |
| **S09** | **P** | Factor de carga y rehashing | `TransferIds.java / growSeen` — Redistribuir `id`s en un lote largo (capacidad `2^d`) | Misma cuenta no cambia agregados al reinsertar `id`s. Probar `n == m` sin crecer, duplicado no crece, `n + 1 > m` sí crece, reemitir dos `id`s y validar alertas. Contratos + terminación obligatorios. | Rehash `Theta(n + m)` / `Theta(n)`; justificar amortización de reconstrucción vs colisiones. |

### Contratos transversales del Rol A
- **Validación de entrada (`accounts.csv`, `tx.csv`):** cabecera y orden de columnas fijo, montos en céntimos exactos (rechazar negativos, cuentas desconocidas y conflictos de `id`; `id` idéntico se cuenta una vez como multiconjunto).
- **Manejo de errores:** archivo ilegible/inválido -> salida distinta de cero; orden rechazada dentro de un lote válido -> registrar por fila estado y motivo sin mutar estado ni dejar índices inconsistentes.
- **Pruebas obligatorias:** cubrir vacío, singleton, entrada inválida, duplicados, empates, secuencias de mutaciones y aserción falsable explicando el defecto que detecta.

### Resto de semanas (`S03`, `S05`, `S06`, `S07`, `S10`, `S11`, `S12`, `S13`)
- En `docs/evidencia/A.md` debes documentar **las 13 filas** (`S01`–`S13`), enlazando la matriz común y pruebas de Rol B / Rol C para las semanas que no implementas directamente, además de comprender todo el flujo para la sustentación.

---

## 4. Extensión CS166 para Rol A (`Odd Sketches`, p. 15)

- **Aporte específico de Rol A:** implementar **materialización exacta de vecindarios** (definidos por dirección/corte de ventana) y **prueba de reenvío** sin duplicar importe/contraparte.
- **Entregable (`docs/research/A.md`, 1–2 páginas):**
  1. Resumen breve de las 3 opciones relacionadas en `Topics_algorithms.pdf` (*Odd Sketches* p. 15, *Tabulation Hashing* p. 12, *HyperLogLog* p. 12) y justificación de *Odd Sketches*.
  2. Referencias consultadas (al menos 2 técnicas relacionadas con la extensión, p. ej. Mitzenmacher, Pagh y Pham 2014; Broder 1997).
  3. Hipótesis, contrato, invariante, complejidad, limitación y al menos **una traza o contraejemplo propio**.
  4. Enlace a tu código, prueba ejecutable y SHA en este repositorio.

---

## 5. Checklist de Entrega Personal (H4 — 16/12/2026)

- [ ] Repositorio personal privado con acceso de lectura al docente, compilable con `javac --release 17`.
- [ ] Módulos `S01`, `S02`, `S04`, `S08`, `S09` y parte de CS166 ejecutables de forma independiente (`run.sh` / `test.sh`) y vinculados al integrado `CC232-Proyecto-Final`.
- [ ] `README.md`, `CONTRIBUTIONS.md` (con SHAs y vínculo al integrado) y `DECLARACIONES.md` completos.
- [ ] `docs/evidencia/A.md` (13 filas) y `docs/research/A.md` (1–2 páginas).
- [ ] Participación individual en el video (8–10 min del grupo) mostrando tu repo, SHA, ejecución, prueba propia, invariante y caso borde.
