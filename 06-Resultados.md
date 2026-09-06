# 06 — Resultados: cobertura y calidad de las pruebas

Dos métricas que responden preguntas distintas:

- **JaCoCo** responde *¿qué código se ejecutó?*
- **PIT** responde *¿si el código cambiara, se enteraría alguna prueba?*

La primera se puede inflar sin escribir una sola aserción. La segunda no.


# Capturas de los reportes


| Reporte | Archivo a abrir en el navegador | Guardar como |
|---|---|---|
| Cobertura JaCoCo | `registraduria/target/site/jacoco/index.html` | <img width="1205" height="227" alt="image" src="https://github.com/user-attachments/assets/5c6ca0dc-111d-4db0-b9f6-65b628acbf91" /> |
| Mutación PIT | `registraduria/target/pit-reports/index.html` | <img width="1032" height="377" alt="image" src="https://github.com/user-attachments/assets/f1b75b9f-b41e-4d4a-9254-2bc46a6bfe59" /> |



---

## Resumen

| Métrica | Resultado | Exigido | Verificado automáticamente |
|---|---|---|---|
| Cobertura de línea | **100 %** | ≥ 80 % | ✅ el build falla si baja |
| Cobertura de rama | **100 %** | ≥ 80 % | ✅ el build falla si baja |
| Cobertura de método | **100 %** | — | — |
| *Mutation score* | **100 %** (24/24) | ≥ 60 % | ✅ el build falla si baja |
| Pruebas | 30 en verde | — | — |


---

## 1. Cobertura de código (JaCoCo)

```bash
mvn clean verify     # -> target/site/jacoco/index.html
```

### Por clase

| Clase | Instrucciones | Ramas | Líneas | Métodos |
|---|---|---|---|---|
| `Registry` | 56 / 56 (100 %) | 14 / 14 (100 %) | 16 / 16 (100 %) | 2 / 2 |
| `Person` | 33 / 33 (100 %) | — | 12 / 12 (100 %) | 6 / 6 |
| `RegisterResult` | 39 / 39 (100 %) | — | 7 / 7 (100 %) | 1 / 1 |
| `Gender` | 21 / 21 (100 %) | — | 2 / 2 (100 %) | 1 / 1 |
| **Total** | **149 / 149** | **14 / 14** | **37 / 37** | **10 / 10** |

### Por paquete

| Paquete | Líneas | Ramas |
|---|---|---|
| `edu.unisabana.tyvs.domain.service` | 100 % | 100 % |
| `edu.unisabana.tyvs.domain.model` | 100 % | — |

### Qué quedó sin cubrir

**Nada.** No hay líneas ni ramas sin ejecutar, por dos razones concretas:

1. El proyecto no tiene controladores, ni configuración de framework, ni adaptadores de base de datos.
2. Se eliminó el código muerto del arquetipo. `App` y `AppTest` (`assertTrue(true)`) se borró.

### La puerta de calidad

```xml
<execution>
  <id>check-coverage</id>
  <phase>verify</phase>
  <goals><goal>check</goal></goals>
  <configuration>
    <rules><rule>
      <element>BUNDLE</element>
      <limits>
        <limit><counter>LINE</counter>  <value>COVEREDRATIO</value><minimum>0.80</minimum></limit>
        <limit><counter>BRANCH</counter><value>COVEREDRATIO</value><minimum>0.80</minimum></limit>
      </limits>
    </rule></rules>
  </configuration>
</execution>
```

Salida de `mvn clean verify`:

```
[INFO] --- jacoco:0.8.12:check (check-coverage) @ registraduria ---
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

---

## 2. Por qué la cobertura no basta

```java
@Test
void pruebaInutil() {
    new Registry().registerVoter(new Person("X", 1, 30, Gender.FEMALE, true));
    // sin ningun assert
}
```

La cobertura sube: la línea se ejecutó y JaCoCo la cuenta. Pero la prueba no verifica nada, si `registerVoter` devolviera `DEAD` en vez de `VALID`, seguiría pasando.

**Respuesta a la pregunta del README — ¿puede tenerse 100 % de cobertura y 0 % de mutación?** Sí, basta con una suite formada únicamente por pruebas como la de arriba. Llamarían a todos los métodos y recorrerían todas las ramas (cobertura del 100 %) y sin una sola aserción, ningún mutante moriría. Mutación 0%.
---

## 3. Pruebas de mutación (PIT)

```bash
mvn test-compile org.pitest:pitest-maven:mutationCoverage    # -> target/pit-reports/index.html
```

### Resultado final

| Clase | Mutantes | Eliminados | Score |
|---|---|---|---|
| `Registry` | 18 | 18 | **100 %** |
| `Person` | 6 | 6 | **100 %** |
| **Total** | **24** | **24** | **100 %** |

### Mutadores aplicados

| Mutador | Cantidad | Qué cambia |
|---|---|---|
| `NullReturnValsMutator` | 8 | Reemplaza el retorno por `null` |
| `NegateConditionalsMutator` | 7 | Invierte una condición (`==` ↔ `!=`, `<` ↔ `>=`) |
| `ConditionalsBoundaryMutator` | 4 | Mueve el borde (`<` → `<=`, `>` → `>=`) |
| `PrimitiveReturnsMutator` | 2 | Reemplaza el retorno numérico por `0` |
| `BooleanTrue/FalseReturnVals` | 2 | Fuerza el retorno booleano |
| `EmptyObjectReturnValsMutator` | 1 | Reemplaza el retorno por `""` |

Los cuatro `ConditionalsBoundaryMutator` son los más informativos: son exactamente los que conviertan `edad < 18` en `edad <= 18`, o `edad > 120` en `edad >= 120`. Mueren gracias a los valores límite `17`/`18` y `120`/`121` de la matriz de equivalencia. Sin las pruebas de borde, esos cuatro mutantes habrían sobrevivido aunque la cobertura siguiera en 100 %.

---

## 4. Análisis del mutante sobreviviente

### El punto de partida

Con las 27 pruebas de `Registry` en verde y **cobertura del 100 %**, PIT reportó:

```
Mutantes generados : 24
Mutantes eliminados: 22
Mutation score     : 91,67 %

MUTANTES SOBREVIVIENTES
-----------------------
[NO_COVERAGE] Person.getGender(), linea 31
   mutador: NullReturnValsMutator
   cambio : replaced return value with null for Person::getGender

[NO_COVERAGE] Person.getName(), linea 19
   mutador: EmptyObjectReturnValsMutator
   cambio : replaced return value with "" for Person::getName
```

### Qué comportamiento no estaba verificado

Se podía romper `Person.getName()` para que devolviera siempre la cadena vacía, y **ninguna de las 27 pruebas se enteraba**.

### La prueba que los elimina

```java
@Test
@DisplayName("Dado los datos de una persona, "
        + "cuando construyo el objeto, entonces cada getter devuelve el valor recibido")
void shouldExposeEveryValueGivenToTheConstructor() {
    // Arrange: un valor distinto y reconocible por cada atributo
    String nombre = "Ana Maria";
    int id = 1234;
    int edad = 30;
    Gender genero = Gender.FEMALE;

    // Act: construir el objeto bajo prueba
    Person person = new Person(nombre, id, edad, genero, true);

    // Assert: ningun atributo se pierde ni se confunde con otro
    assertEquals(nombre, person.getName());
    assertEquals(id, person.getId());
    assertEquals(edad, person.getAge());
    assertEquals(genero, person.getGender());
    assertTrue(person.isAlive());
}
```

Con el mutante `getName() → ""` activo, la primera aserción falla: `expected: <"Ana Maria"> but was: <"">`. Mutante eliminado.

Se añade `shouldKeepUnidentifiedGender`, que verifica que `Gender.UNIDENTIFIED` sobrevive al viaje por el constructor. 

### El resultado

| | Antes de `PersonTest` | Después |
|---|---|---|
| Pruebas | 27 | 30 |
| Cobertura de línea | 100 % | 100 % |
| **Mutation score** | **91,67 %** | **100 %** |
| Mutantes vivos | 2 | 0 |

La cobertura **no se movió**, porque ya estaba al máximo. El *mutation score* subió ocho puntos. Es la demostración más limpia posible de que las dos métricas miden cosas distintas.

---

## 5. Comparación de las dos cifras

| Momento del proyecto | Cobertura | Mutación | Diferencia | Lectura |
|---|---|---|---|---|
| Iteraciones 1–2 *(estado inicial)* | ~89 % | ~64 % | 25 pts | Muchas reglas sin implementar; los getters de `Person` sin verificar |
| Tras implementar R2, R4, R5, R6 | 100 % | 91,67 % | 8,33 pts | Las reglas de negocio quedan verificadas; sobreviven los getters no usados |
| Tras añadir `PersonTest` | 100 % | 100 % | 0 pts | Todo comportamiento del dominio está verificado |
