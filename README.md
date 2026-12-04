aprobame profe

# Trabajo Practico: API REST CRUD con Spring Boot y Kotlin

## Objetivo

Construir una API REST completa para gestionar un **Inventario de Instrumentos Musicales** utilizando Spring Boot y Kotlin, siguiendo un enfoque guiado por tests (TDD).

Al finalizar este TP, el estudiante sera capaz de:

- Comprender el uso de **anotaciones** en Kotlin para Spring
- Implementar el patron **Null Safety** con tipos nullable (`?`)
- Crear endpoints RESTful para operaciones CRUD
- Utilizar MockMvc para testing de controladores

---

## Dominio: Inventario de Instrumentos Musicales

Se gestionara una unica entidad: **Instrumento** con los siguientes campos:

- `id`: Int (obligatorio)
- `nombre`: String (obligatorio)
- `descripcion`: String? (opcional)

---

## Seccion 0: Capsule Teorica

### 0.1 Anotaciones en Kotlin y Spring

Las **anotaciones** son metadatos que se agregan al codigo para proporcionar informacion adicional al compilador o al framework. En Spring, las anotaciones le dicen al framework como gestionar las clases.

**Sintaxis:**

```kotlin
@NombreDeAnotacion
class MiClase
```

**Anotaciones fundamentales de Spring:**

| Anotacion                | Proposito                                                |
| ------------------------ | -------------------------------------------------------- |
| `@SpringBootApplication` | Marca la clase principal de la aplicacion                |
| `@RestController`        | Marca una clase como controlador REST                    |
| `@GetMapping`            | Mapea solicitudes GET a un metodo                        |
| `@PostMapping`           | Mapea solicitudes POST a un metodo                       |
| `@PutMapping`            | Mapea solicitudes PUT a un metodo                        |
| `@DeleteMapping`         | Mapea solicitudes DELETE a un metodo                     |
| `@RequestBody`           | Indica que el parametro viene del cuerpo de la solicitud |
| `@PathVariable`          | Indica que el parametro viene de la URL                  |
| `@Service`               | Marca una clase como servicio de negocio                 |

**Ejemplo de uso:**

```kotlin
@RestController
@RequestMapping("/api/instrumentos")
class InstrumentoControlador(
    @Autowired private val servicio: InstrumentoServicio
) {
    @GetMapping("/{id}")
    fun buscarPorId(@PathVariable id: Int): ResponseEntity<Instrumento> {
        return ResponseEntity.ok(Instrumento(1, "Guitarra", null))
    }
}
```

---

### 0.2 Null Safety en Kotlin

Kotlin tiene un sistema de **Null Safety** integrado en el tipo de datos. Por defecto, ninguna variable puede ser `null`. Para permitir valores nulos, se usa el simbolo `?`.

**Tipos nullable:**

```kotlin
// Esta variable puede contener un String o null
var descripcion: String? = null

// Esta variable SIEMPRE tendra un String (nunca null)
var nombre: String = "Guitarra"
```

**Acceso seguro con `?`:**

```kotlin
val descripcion: String? = null

// Acceso seguro: retorna null en lugar de lanzar excepcion
val longitud = descripcion?.length

// Operador Elvis: valor por defecto si es null
val longitud = descripcion?.length ?: 0
```

**En funciones:**

```kotlin
// Esta funcion puede retornar null
fun buscarPorId(id: Int): Instrumento? {
    return instrumentos.find { it.id == id }
}
```

---

## Seccion 1: El Modelo

### Requerimiento

Crear la clase de dominio `Instrumento` que represente un instrumento musical.

**Reglas:**

- `id`: tipo `Int`, obligatorio
- `nombre`: tipo `String`, obligatorio
- `descripcion`: tipo `String?` (nullable), opcional

### Implementacion

```kotlin
package etec.crud.model

data class Instrumento(val id: Int, var nombre: String, var descripcion: String?)
```

---

## Seccion 2: El Servicio (Logica de Negocio)

### Requerimiento

Crear la clase `InstrumentoServicio` que gestione una lista en memoria (`MutableList`) con las operaciones CRUD.

**Operaciones requeridas:**

- `guardar(instrumento: Instrumento): Instrumento` - Agrega un instrumento
- `listarTodos(): List<Instrumento>` - Lista todos los instrumentos
- `buscarPorId(id: Int): Instrumento?` - Busca por ID (nullable!)
- `actualizar(id: Int, instrumento: Instrumento): Instrumento?` - Actualiza (nullable!)
- `eliminar(id: Int): Boolean` - Elimina (retorna true/false)

### Implementacion

```kotlin
package etec.crud.service

import etec.crud.model.Instrumento
import org.springframework.stereotype.Service

@Service
class InstrumentoServicio {
    private val instrumentos = mutableListOf<Instrumento>()

    fun guardar(instrumento: Instrumento): Instrumento {
        instrumentos.add(instrumento)
        return instrumento
    }

    fun listarTodos(): List<Instrumento> = instrumentos.toList()

    fun buscarPorId(id: Int): Instrumento? {
        return instrumentos.find { it.id == id }
    }

    fun actualizar(id: Int, instrumento: Instrumento): Instrumento? {
        val indice = instrumentos.indexOfFirst { it.id == id }
        if (indice == -1) return null
        instrumentos[indice] = instrumento
        return instrumento
    }

    fun eliminar(id: Int): Boolean {
        return instrumentos.removeIf { it.id == id }
    }
}
```

---

## Seccion 3: El Controlador (API REST)

### Requerimiento

Crear el controlador REST `InstrumentoControlador` con los siguientes endpoints:

| Metodo | Endpoint                 | Descripcion                  | Estado de exito                |
| ------ | ------------------------ | ---------------------------- | ------------------------------ |
| GET    | `/api/instrumentos`      | Lista todos los instrumentos | 200 OK                         |
| GET    | `/api/instrumentos/{id}` | Obtiene uno por ID           | 200 OK / 404 Not Found         |
| POST   | `/api/instrumentos`      | Crea un nuevo instrumento    | 201 Created / 400 Bad Request  |
| PUT    | `/api/instrumentos/{id}` | Actualiza un instrumento     | 200 OK / 400 Bad Request / 404 Not Found |
| DELETE | `/api/instrumentos/{id}` | Elimina un instrumento       | 204 No Content / 404 Not Found |

**Validacion:** El campo `nombre` no puede estar vacio en POST y PUT.

### Implementacion

```kotlin
package etec.crud.controller

import etec.crud.model.Instrumento
import etec.crud.service.InstrumentoServicio
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.DeleteMapping
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.PathVariable
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.PutMapping
import org.springframework.web.bind.annotation.RequestBody
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/api/instrumentos")
class InstrumentoControlador(
    @Autowired private val servicio: InstrumentoServicio
) {

    @GetMapping
    fun listarTodos(): List<Instrumento> {
        return servicio.listarTodos()
    }

    @GetMapping("/{id}")
    fun buscarPorId(@PathVariable id: Int): ResponseEntity<Instrumento> {
        val instrumento = servicio.buscarPorId(id)
        return if (instrumento == null) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.ok(instrumento)
        }
    }

    @PostMapping
    fun crear(@RequestBody instrumento: Instrumento): ResponseEntity<Instrumento> {
        if (instrumento.nombre.isBlank()) {
            return ResponseEntity.badRequest().build()
        }
        val guardado = servicio.guardar(instrumento)
        return ResponseEntity.status(201).body(guardado)
    }

    @PutMapping("/{id}")
    fun actualizar(@PathVariable id: Int, @RequestBody instrumento: Instrumento): ResponseEntity<Instrumento> {
        if (instrumento.nombre.isBlank()) {
            return ResponseEntity.badRequest().build()
        }
        val actualizado = servicio.actualizar(id, instrumento)
        return if (actualizado == null) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.ok(actualizado)
        }
    }

    @DeleteMapping("/{id}")
    fun eliminar(@PathVariable id: Int): ResponseEntity<Void> {
        val eliminado = servicio.eliminar(id)
        return if (!eliminado) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.noContent().build()
        }
    }
}
```

---

## Comandos para Ejecutar los Tests

Desde la raiz del proyecto:

```bash
# Ejecutar todos los tests
./mvnw test

# Ejecutar solo los tests de una seccion especifica
./mvnw test -Dtest=InstrumentoTests
./mvnw test -Dtest=InstrumentoServicioTests
./mvnw test -Dtest=InstrumentoControladorTests
```

---

## Criterios de Aprobacion

Para aprobar este TP, debes:

1. **Seccion 1:** Los tests de `InstrumentoTests` pasan (verde)
2. **Seccion 2:** Los tests de `InstrumentoServicioTests` pasan (verde)
3. **Seccion 3:** Los tests de `InstrumentoControladorTests` pasan (verde)

Todos los tests deben estar en verde para considerar el TP como aprobado.

---

## Estructura de Archivos

```
crud/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── kotlin/etec/crud/
│   │   │   ├── CrudApplication.kt
│   │   │   ├── model/
│   │   │   │   └── Instrumento.kt
│   │   │   ├── service/
│   │   │   │   └── InstrumentoServicio.kt
│   │   │   └── controller/
│   │   │       └── InstrumentoControlador.kt
│   │   └── resources/
│   │       └── application.yaml
│   └── test/
│       └── kotlin/etec/crud/
│           ├── CrudApplicationTests.kt
│           ├── model/
│           │   └── InstrumentoTests.kt
│           ├── service/
│           │   └── InstrumentoServicioTests.kt
│           └── controller/
│               └── InstrumentoControladorTests.kt
└── README.md
```

---

## Recursos Adicionales

- [Kotlin Null Safety](https://kotlinlang.org/docs/null-safety.html)
- [Spring Boot Annotations](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-annotations)
- [MockMvc Testing](https://spring.io/guides/gs/testing-web/)

## 1. Soluciones a los TEST del Modelo de Evaluación

**Tests existentes del proyecto (ya pasan):**

- `InstrumentoTests`: valida el `data class` y que `descripcion` acepte `null`.
- `InstrumentoServicioTests`: valida guardar, listar, buscar, actualizar y eliminar, incluidos los casos `null`/`false`.
- `InstrumentoControladorTests`: valida con MockMvc los códigos 200, 201, 204, 400 y 404.
- `CrudApplicationTests`: verifica que el contexto de Spring levante correctamente.

Los desafíos que el docente puede pedir en vivo son los siguientes.

### TEST 1: Búsqueda por nombre (Desafío 1)

**Endpoint:** `GET /api/instrumentos/buscar?nombre={texto}`  
**Regla:** devuelve coincidencias parciales, sin distinguir mayúsculas; si no hay resultados, `[]` con 200.

- **En `InstrumentoServicio.kt`:**

```kotlin
fun buscarPorNombre(nombre: String): List<Instrumento> =
    instrumentos.filter { it.nombre.contains(nombre, ignoreCase = true) }
```

- **En `InstrumentoControlador.kt`** (agregar el import `org.springframework.web.bind.annotation.RequestParam`):

```kotlin
@GetMapping("/buscar")
fun buscarPorNombre(@RequestParam nombre: String): List<Instrumento> =
    servicio.buscarPorNombre(nombre)
```

- **Test de servicio:**

```kotlin
@Test
fun `buscarPorNombre debe filtrar sin distinguir mayusculas`() {
    servicio.guardar(Instrumento(1, "Guitarra", null))
    servicio.guardar(Instrumento(2, "Piano", null))

    val resultado = servicio.buscarPorNombre("gui")

    assertEquals(1, resultado.size)
    assertEquals("Guitarra", resultado[0].nombre)
}
```

- **Test de controlador:**

```kotlin
@Test
fun `GET buscar debe retornar coincidencias`() {
    every { instrumentoServicio.buscarPorNombre("gui") } returns
        listOf(Instrumento(1, "Guitarra", null))

    api.get("/api/instrumentos/buscar?nombre=gui")
        .andExpect {
            status { isOk() }
            jsonPath("$.length()") { value(1) }
            jsonPath("$[0].nombre") { value("Guitarra") }
        }
}
```

> `/buscar` es una ruta literal y tiene prioridad sobre `/{id}`, así que no hay conflicto con `GET /api/instrumentos/{id}`.

### TEST 2: Conteo (Desafío 2)

**Endpoint:** `GET /api/instrumentos/contar`  
**Respuesta:** `{ "total": N }`

- **En `InstrumentoServicio.kt`:**

```kotlin
fun contar(): Int = instrumentos.size
```

- **En `InstrumentoControlador.kt`:**

```kotlin
@GetMapping("/contar")
fun contar(): Map<String, Int> = mapOf("total" to servicio.contar())
```

- **Test de servicio:**

```kotlin
@Test
fun `contar debe retornar la cantidad de instrumentos`() {
    servicio.guardar(Instrumento(1, "Guitarra", null))
    servicio.guardar(Instrumento(2, "Piano", null))

    assertEquals(2, servicio.contar())
}
```

- **Test de controlador:**

```kotlin
@Test
fun `GET contar debe retornar el total`() {
    every { instrumentoServicio.contar() } returns 2

    api.get("/api/instrumentos/contar")
        .andExpect {
            status { isOk() }
            jsonPath("$.total") { value(2) }
        }
}
```

### TEST 3: Validación de ID positivo (Desafío 3)

**Regla:** si `id <= 0`, responder `400 Bad Request` con:

```json
{ "error": "ID debe ser un número positivo" }
```

- **En `InstrumentoControlador.kt`:** cambiar el retorno de los métodos que reciben `{id}` a `ResponseEntity<Any>` y validar antes de llamar al servicio.

```kotlin
@GetMapping("/{id}")
fun buscarPorId(@PathVariable id: Int): ResponseEntity<Any> {
    if (id <= 0) {
        return ResponseEntity.badRequest()
            .body<Any>(mapOf("error" to "ID debe ser un número positivo"))
    }

    val instrumento = servicio.buscarPorId(id)
    return if (instrumento == null) {
        ResponseEntity.notFound().build<Any>()
    } else {
        ResponseEntity.ok<Any>(instrumento)
    }
}
```

- **Repetir la misma validación** al inicio de `actualizar` y `eliminar`:

```kotlin
if (id <= 0) {
    return ResponseEntity.badRequest()
        .body<Any>(mapOf("error" to "ID debe ser un número positivo"))
}
```

- En las respuestas sin body usar `build<Any>()`; por ejemplo, en `eliminar`:

```kotlin
return if (!eliminado) {
    ResponseEntity.notFound().build<Any>()
} else {
    ResponseEntity.noContent().build<Any>()
}
```

- **Test de controlador** (sirve para GET; repetir con PUT y DELETE):

```kotlin
@Test
fun `GET id cero debe retornar 400`() {
    api.get("/api/instrumentos/0")
        .andExpect {
            status { isBadRequest() }
            jsonPath("$.error") { value("ID debe ser un número positivo") }
        }
}
```

> El servicio no cambia: la validación del ID es responsabilidad del controlador.

### Extra opcional: KDoc (Desafío 4)

```kotlin
/**
 * Busca instrumentos cuyo nombre contenga [nombre], sin distinguir mayúsculas.
 *
 * Ejemplo: servicio.buscarPorNombre("gui") // [Instrumento(id=1, nombre=Guitarra, ...)]
 */
fun buscarPorNombre(nombre: String): List<Instrumento> =
    instrumentos.filter { it.nombre.contains(nombre, ignoreCase = true) }
```

Repetir el mismo formato en `guardar`, `listarTodos`, `buscarPorId`, `actualizar`, `eliminar` y `contar`.

---

## 2. Comandos para correr el proyecto

Abrir PowerShell en la carpeta del proyecto:

```powershell
cd C:\Users\Amir\Documents\TRABAJO\DDS-CRUD
```

> **Requisito:** Java 21. En esta máquina está instalado en `C:\Users\Amir\.jdks\openjdk-21.0.2`, pero no está en el PATH. Si `java -version` da error, ejecutar esto **en la misma terminal** antes de Maven:

```powershell
$env:JAVA_HOME = "C:\Users\Amir\.jdks\openjdk-21.0.2"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
java -version
```

### Ejecutar los tests

```powershell
# Todos los tests (21 en total)
.\mvnw.cmd test

# Solo un grupo de tests
.\mvnw.cmd test -Dtest=InstrumentoTests
.\mvnw.cmd test -Dtest=InstrumentoServicioTests
.\mvnw.cmd test -Dtest=InstrumentoControladorTests

# Limpiar y volver a ejecutar todo
.\mvnw.cmd clean test
```

### Levantar el servidor

```powershell
.\mvnw.cmd spring-boot:run
```

- URL base: `http://localhost:8080`
- Listar: `http://localhost:8080/api/instrumentos`
- Detener: `Ctrl + C`

### Generar y ejecutar el JAR

```powershell
.\mvnw.cmd clean package
java -jar target\crud-0.0.1-SNAPSHOT.jar
```

### Si usás Git Bash

```bash
./mvnw test
./mvnw spring-boot:run
```

### Probar rápido desde PowerShell

```powershell
Invoke-RestMethod http://localhost:8080/api/instrumentos

Invoke-RestMethod -Method Post `
  -Uri http://localhost:8080/api/instrumentos `
  -ContentType "application/json" `
  -Body '{"id":1,"nombre":"Guitarra","descripcion":null}'
```

---

## 3. Qué cargar en Postman

### Configuración general

1. Crear una colección llamada `DDS-CRUD`.
2. (Opcional) Crear la variable `baseUrl` con valor `http://localhost:8080` y usar `{{baseUrl}}/api/instrumentos`.
3. Para POST y PUT: `Body` → `raw` → `JSON`.
4. Header `Content-Type: application/json` (Postman lo agrega solo al elegir JSON).
5. No se necesita Authorization.
6. El servidor guarda en memoria: al reiniciarlo se borran los datos.
7. En este TP el `id` lo envía el cliente en el body del POST; el servidor **no** lo genera automáticamente. Usar IDs distintos para cada instrumento.
8. `descripcion` puede ser `null`.

### Requests de la colección

| # | Método | URL | Body | Éxito | Caso de error |
|---|--------|-----|------|-------|----------------|
| 1 | GET | `/api/instrumentos` | — | 200 + array | Lista vacía `[]` (200) |
| 2 | GET | `/api/instrumentos/1` | — | 200 + instrumento | 404 con `/999` |
| 3 | POST | `/api/instrumentos` | JSON nuevo | 201 + instrumento | 400 con `nombre` vacío |
| 4 | PUT | `/api/instrumentos/1` | JSON actualizado | 200 + instrumento | 404 con `/999` o 400 con `nombre` vacío |
| 5 | DELETE | `/api/instrumentos/1` | — | 204 sin body | 404 con `/999` |
| 6 | GET | `/api/instrumentos/buscar?nombre=gui` | — | 200 + array | 200 + `[]` |
| 7 | GET | `/api/instrumentos/contar` | — | 200 + `{"total":N}` | — |
| 8 | GET | `/api/instrumentos/0` | — | — | 400 + mensaje de error |

### Bodies para copiar

**POST (éxito):**

```json
{
  "id": 1,
  "nombre": "Guitarra",
  "descripcion": "Guitarra acústica"
}
```

**POST (error 400):**

```json
{
  "id": 2,
  "nombre": "",
  "descripcion": null
}
```

**PUT (éxito):**

```json
{
  "id": 1,
  "nombre": "Guitarra eléctrica",
  "descripcion": "Fender Stratocaster"
}
```

**PUT (error 400):**

```json
{
  "id": 1,
  "nombre": "   ",
  "descripcion": null
}
```

> En el PUT, usar el mismo `id` en la URL y en el body para evitar confusiones.

### Tests para la pestaña "Tests" de Postman

**GET todos (200):**

```javascript
pm.test("200 OK", () => pm.response.to.have.status(200));
pm.test("Devuelve un array", () => pm.expect(pm.response.json()).to.be.an("array"));
```

**GET por ID (200):**

```javascript
pm.test("200 OK", () => pm.response.to.have.status(200));
pm.test("ID correcto", () => pm.expect(pm.response.json().id).to.eql(1));
```

**GET por ID inexistente (404):**

```javascript
pm.test("404 Not Found", () => pm.response.to.have.status(404));
```

**POST (201):**

```javascript
pm.test("201 Created", () => pm.response.to.have.status(201));
pm.test("Nombre correcto", () => pm.expect(pm.response.json().nombre).to.eql("Guitarra"));
```

**POST nombre vacío (400):**

```javascript
pm.test("400 Bad Request", () => pm.response.to.have.status(400));
```

**PUT (200):**

```javascript
pm.test("200 OK", () => pm.response.to.have.status(200));
pm.test("Nombre actualizado", () => pm.expect(pm.response.json().nombre).to.eql("Guitarra eléctrica"));
```

**PUT inexistente (404):**

```javascript
pm.test("404 Not Found", () => pm.response.to.have.status(404));
```

**DELETE (204):**

```javascript
pm.test("204 No Content", () => pm.response.to.have.status(204));
```

**DELETE inexistente (404):**

```javascript
pm.test("404 Not Found", () => pm.response.to.have.status(404));
```

**Buscar por nombre (200):**

```javascript
pm.test("200 OK", () => pm.response.to.have.status(200));
pm.test("Devuelve un array", () => pm.expect(pm.response.json()).to.be.an("array"));
```

**Contar (200):**

```javascript
pm.test("200 OK", () => pm.response.to.have.status(200));
pm.test("Total numérico", () => pm.expect(pm.response.json().total).to.be.a("number"));
```

**ID inválido (400):**

```javascript
pm.test("400 Bad Request", () => pm.response.to.have.status(400));
pm.test("Mensaje de error", () => pm.expect(pm.response.json().error).to.eql("ID debe ser un número positivo"));
```

### Orden recomendado para la demostración

1. `GET /api/instrumentos` → lista vacía.
2. `POST /api/instrumentos` → 201, se crea el id 1.
3. `GET /api/instrumentos` → aparece el instrumento.
4. `GET /api/instrumentos/1` → 200.
5. `PUT /api/instrumentos/1` → 200 con los datos cambiados.
6. `GET /api/instrumentos/1` → se ve el cambio.
7. `DELETE /api/instrumentos/1` → 204.
8. `GET /api/instrumentos/1` → 404.

---

## 4. Preguntas teóricas probables (respuestas cortas)

| Pregunta | Respuesta corta |
|----------|-----------------|
| ¿Qué significa `Instrumento?`? | Que la función puede devolver un `Instrumento` o `null`. Kotlin obliga a verificar el null antes de usarlo; así se evitan los `NullPointerException`. |
| ¿Por qué `buscarPorId` devuelve `Instrumento?`? | Porque el ID puede no existir. Si no existe, devuelve `null` y el controlador responde 404. |
| ¿Diferencia entre `@RestController` y `@Controller`? | `@RestController` = `@Controller` + `@ResponseBody`: devuelve datos (JSON) directamente, no nombres de vistas HTML. |
| ¿Para qué sirve `@Autowired`? | Le dice a Spring que inyecte la dependencia. En el constructor, Spring busca el bean `InstrumentoServicio` (anotado `@Service`) y lo pasa. |
| ¿Por qué POST devuelve 201? | Porque se creó un recurso nuevo. 200 es un éxito genérico. |
| ¿PUT o PATCH? | PUT reemplaza el recurso completo; PATCH modifica solo algunos campos. |
| ¿Qué hace `ResponseEntity.notFound().build()`? | Devuelve una respuesta HTTP 404 sin body. |
| ¿Qué hace `ResponseEntity.ok()`? | Devuelve HTTP 200; si recibe un argumento, lo envía como body. |
| ¿Qué es un `data class`? | Una clase de Kotlin que genera `equals`, `hashCode`, `toString`, `copy` y `componentN`; ideal para modelos de datos. |
| ¿Por qué `data class` y no `class`? | Porque `Instrumento` es un objeto de valores, no una entidad con identidad propia. `data class` genera automáticamente `equals`, `hashCode`, `toString`, `copy` y `componentN`; con `class` habría que escribirlos a mano. Ver explicación detallada abajo. |
| ¿Qué estructura usa el servicio? | Una `MutableList<Instrumento>` en memoria. No hay base de datos, por eso los datos se pierden al reiniciar. |
| ¿Qué pasa si el ID es duplicado en POST? | Esta implementación no lo valida; se agregaría otra entrada con el mismo ID. En una app real se validaría o se generaría el ID en el servidor. |

### ¿Por qué `data class` y no `class` en `Instrumento`?

En este caso `Instrumento` es un **objeto de datos**: solo transporta `id`, `nombre` y `descripcion`, y no tiene comportamiento propio. Para ese rol, `data class` es mejor porque el compilador genera automáticamente lo que una `class` común tendría que implementar a mano:

| Método generado | Para qué sirve en este TP |
|-----------------|---------------------------|
| `equals()` / `hashCode()` | Compara instrumentos por sus **valores**, no por su dirección de memoria. Sirve para comparar un objeto esperado contra uno creado en otra parte, y para usar instrumentos en listas, sets o búsquedas por igualdad. Con una `class` común habría que escribir `equals()` y `hashCode()` a mano. |
| `toString()` | Muestra el contenido completo al depurar: `Instrumento(id=1, nombre=Guitarra, descripcion=null)`. |
| `copy()` | Crea una copia cambiando solo lo necesario sin mutar el original: `instrumento.copy(nombre = "Guitarra eléctrica")`. |
| `componentN()` | Permite hacer destructuring: `val (id, nombre, descripcion) = instrumento`. |

Así está declarado el modelo:

```kotlin
data class Instrumento(
    val id: Int,
    val nombre: String,
    val descripcion: String?
)
```

Con una `class` común, dos objetos con los mismos datos se considerarían distintos:

```kotlin
val a = Instrumento(1, "Guitarra", null)
val b = Instrumento(1, "Guitarra", null)

println(a == b) // true con data class; false con class común
```

En una `class` común, `a == b` da `false` porque compara referencias. Para que dé `true` habría que sobrescribir `equals()` y `hashCode()` manualmente. Lo mismo pasa con `toString()` y con una función `copy()`: habría que escribirlas a mano.

**En resumen:** `Instrumento` representa un **valor** (los datos de un instrumento), no una entidad con identidad propia ni comportamiento complejo. Por eso `data class` es la opción correcta: menos código, comparación por valor, `toString()` legible y `copy()` gratis. Una `class` común tendría sentido si el objeto tuviera comportamiento complejo, estado mutable controlado o identidad propia, que no es el caso de este TP.

> Ojo: `data class` no vuelve al objeto inmutable por sí solo. Para aprovechar sus ventajas, declarar las propiedades como `val` (como está `Instrumento`) y, si hay que actualizar, usar `copy(...)` en lugar de modificar el objeto original.

---

## 5. Checklist final antes de la defensa

- [ ] `.\mvnw.cmd clean test` termina con **21 tests, 0 failures, BUILD SUCCESS**.
- [ ] `.\mvnw.cmd spring-boot:run` levanta en `http://localhost:8080`.
- [ ] La colección de Postman tiene los 5 requests CRUD y al menos 2 tests por endpoint.
- [ ] Puedo explicar modelo → servicio → controlador sin mirar el código.
- [ ] Puedo implementar en vivo los TEST 1, 2 y 3.
- [ ] Sé explicar por qué `buscarPorId` devuelve `Instrumento?`.
- [ ] Sé explicar la diferencia entre 200, 201, 204, 400 y 404.
