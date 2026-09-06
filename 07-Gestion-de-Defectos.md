# 07 — Gestión de defectos

---

## Tabla de defectos

| ID | Defecto | Esperado | Obtenido | Detectado por | Estado |
|----|---------|----------|----------|---------------|--------|
| 01 | Documento no positivo aceptado | `INVALID` | `VALID` | `shouldRejectWhenIdIsZeroOrNegative` | Resuelto (iter. 3) |
| 02 | Menor de edad registrado | `UNDERAGE` | `VALID` | `shouldRejectUnderageAt17` | Resuelto (iter. 4) |
| 03 | Edad imposible clasificada como minoría de edad | `INVALID_AGE` | `UNDERAGE` / `VALID` | `shouldRejectNegativeAge`, `shouldRejectInvalidAgeOver120` | Resuelto (iter. 5) |
| 04 | Documento duplicado aceptado | `DUPLICATED` | `VALID` | `shouldReturnDuplicatedWhenSameIdRegisteredTwice` | Resuelto (iter. 6) |
| 05 | Un rechazo consume el documento *(simulado)* | `VALID` | `DUPLICATED` | `shouldNotRegisterIdWhenPersonIsRejected` | Resuelto (revertido) |
| 06 | `Registry` duplicado en el árbol de pruebas | Una sola clase | Dos, sombreándose | `git ls-files` | Resuelto |
| 07 | Una prueba anulaba su `@BeforeEach` | Instancia limpia | Variable local que la sombrea | Revisión de código | Resuelto |
| 08 | Dos mutantes vivos con 100 % de cobertura | Score ≥ 60 % | 91,67 %, 2 vivos | Reporte de PIT | Resuelto (`PersonTest`) |

---

## Los defectos no vinieron todos del mismo sitio

| Origen | Defectos | Cómo se detectaron |
|---|---|---|
| **Dominio** | 01 – 04 | La barra roja del ciclo TDD |
| **Simulado** | 05 | Inyección deliberada de un fallo |
| **Configuración** | 06, 07 | Revisión del proyecto |
| **Herramienta** | 08 | Reporte de mutación de PIT |

---

## Un defecto

### Defecto 03 — Una regla implementada puede ser incorrecta

El único defecto del taller que no fue una regla ausente, sino una regla mal ordenada. Tras implementar R5 (`edad < 18 → UNDERAGE`), una edad de `-1` devolvía `UNDERAGE`. Técnicamente coherente —`-1 < 18`— y funcionalmente equivocado: `-1` no describe a un menor de edad, describe un dato imposible. El sistema estaba ocultando un error de captura de datos detrás de una respuesta de negocio plausible.

> La corrección no fue añadir código, sino insertarlo en el punto correcto de la secuencia. De ahí que el orden de evaluación esté fijado con pruebas explícitas y no solo documentado.

## Qué nos llevamos de la gestión de defectos

**Un defecto sin prueba no está cerrado.** Los ocho tienen una prueba asociada. Cerrar un defecto arreglando el código y siguiendo adelante deja abierta la puerta a que vuelva; la prueba es lo que convierte la corrección en permanente.

**El mensaje de fallo es información, no ruido.** `expected: <INVALID_AGE> but was: <UNDERAGE>` y `but was: <VALID>` describen dos problemas distintos: en el primero otra regla está respondiendo, en el segundo no hay regla. Leer con atención el valor obtenido ahorró la mitad del diagnóstico del defecto 03.

**Ninguna herramienta encuentra todo.** El ciclo TDD encontró los defectos de dominio, pero no vio los getters sin verificar. PIT encontró esos, pero no habría detectado el `Registry` duplicado. La revisión del proyecto encontró ese, pero no sustituye a ninguna de las otras dos.
