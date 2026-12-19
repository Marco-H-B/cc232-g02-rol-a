# AGENTS.md — CC232-G02-Rol-A (Marco Huamani Bonifacio)

> **Curso:** CC232 Algoritmos y Estructuras de Datos (UNI, 2026-2) | **Docente:** Prof. César Lara Ávila
> **Proyecto:** Grupo 2 — Detección experimental de fraude financiero sintético (`G02`)
> **Estudiante / Rol:** Marco Antonio Huamani Bonifacio (`20232741D`) — **Rol A (`TransferLedger`, deduplicación y ventana)**

---

## 1. Política Estricta de Uso de IA (Reglamento CC232, Sección 7)

Este repositorio personal es parte de la entrega individual sujeta a defensa presencial sin IA. **Toda interacción del agente debe cumplir estrictamente estas reglas:**

### Permitido (con registro obligatorio en `DECLARACIONES.md`)
- Explicar **conceptos teóricos generales** (Java 17+, complejidad asintótica, funcionamiento abstracto de arreglos dinámicos, listas enlazadas, BST, tablas hash y rehashing) **sin recibir ni procesar la consigna (`G02_Proyecto.md`, reglamento, guía) ni el código evaluado**.
- Consultar documentación técnica oficial (JDK 17, `javac`, Bash, Git).
- Corregir superficialmente la **ortografía y redacción** de un texto propio ya escrito por el estudiante, sin alterar ideas técnicas ni redactar secciones nuevas.
- Auditar cumplimiento de formato, fechas, estructura de carpetas y restricciones técnicas contra `requerimientos.md`.

### Prohibido Terminantemente
El agente **DEBE NEGARSE** a ejecutar cualquiera de las siguientes acciones y advertir al estudiante sobre el reglamento:
- Generar, completar, modificar o depurar **código fuente, scripts o pruebas** evaluadas (`src/`, `tests/`, `run.sh`, `test.sh`).
- Generar **pseudocódigo, diseño de módulos, contratos (pre/poscondiciones), invariantes, demostraciones de terminación o casos de prueba falsables** (`S01`, `S02`, `S04`, `S08`, `S09`, ni el resto de `S01`–`S13`).
- Diseñar o generar **experimentos, datos sintéticos, scripts de transformación, resultados, referencias bibliográficas o análisis** para la campaña principal o la extensión CS166 (*Odd Sketches*).
- Redactar o estructurar **informes, fichas o guiones** (`docs/evidencia/A.md`, `docs/research/A.md`, `README.md`, `CONTRIBUTIONS.md`, guion de video).

### Registro de Transparencia (`DECLARACIONES.md`)
Cada vez que el estudiante realice una consulta permitida, recordarle registrar en `DECLARACIONES.md`:
1. Herramienta y fecha.
2. Propósito y resumen fiel de la consulta.
3. Parte afectada y método de verificación independiente empleado.

---

## 2. Mapa de Repositorios y Referencias Locales

- **Repositorio personal (este directorio):** `E:\marco\UNI\2026-2\cc232-g02-rol-a` (repositorio privado con acceso de lectura para el docente).
- **Repositorio integrado del Grupo 2:** `E:\marco\UNI\2026-2\CC232-Proyecto-Final` (contiene `README.md`, `requerimientos.md`, `DECLARACIONES.md` y la integración con Rol B y Rol C).
- **Repositorio de clases del curso (CC232):** `E:\marco\UNI\2026-2\cc-232-Java` (contiene `wiki/index.md`, lecturas, pizarras, código de clase y documentos oficiales del Examen Final en `UNI-Virtual/Semana 16 - Examen Final/Examen Final CC232/`).
  - *Nota:* El reglamento permite adaptar código de clase si se declara su origen y modificaciones en `DECLARACIONES.md` y `CONTRIBUTIONS.md`.

---

## 3. Reglas de Ingeniería y Entorno

- **Compatibilidad Java:** Todo código debe compilar con `javac --release 17` y ejecutarse por consola sin conexión a Internet.
- **Núcleo propio:** Prohibido usar `ArrayList`, `LinkedList`, `ArrayDeque`, `TreeMap`, `TreeSet`, `PriorityQueue`, `HashMap`, `HashSet` o librerías externas de grafos como implementación principal (solo permitidas como verificadores independientes separados y declarados).
- **Convenciones:** Identificadores técnicos en inglés; comentarios, mensajes de consola y documentación en español. Cero emojis en código, commits o documentación.
- **Git:** Usar `git switch` / `git switch -c` (no `git checkout`). No incluir el SHA final de entrega dentro del propio commit que identifica.
- **Metodología de desarrollo (SDD):** Seguir el flujo Spec-Driven Development (`docs/constitution.md`, `specs/NNN-nombre/` en notación EARS, `wiki/index.md` y TDD por tarea). *Nota de integridad:* el estudiante redacta sus propias especificaciones, contratos, pruebas e implementación; el agente únicamente audita consistencia SDD/EARS y cumplimiento de `requerimientos.md`.
