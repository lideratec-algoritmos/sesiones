# Guía del Estudiante — Sesión 14: Árboles en Java y árboles de decisión en IA

**Curso:** Algoritmo y Estructura de Datos Basado en IA · **Lideratec Academy** · **Duración presencial:** 120 minutos · **Lenguaje:** Java.

## Propósito de la sesión: el problema que resolveremos

Un dibujo de un árbol muestra valores conectados, pero Java no interpreta ese dibujo por sí solo. Necesitamos convertirlo en objetos con referencias que permitan acceder a un padre y sus hijos, y después aprender a calcular propiedades de esa estructura. Cuando el árbol sea un BST, utilizaremos comparaciones para insertar y eliminar claves conservando el orden; cuando sea un árbol de decisión, interpretaremos condiciones para obtener una clasificación. Son **dos usos diferentes de la palabra árbol**: el primero organiza claves, el segundo representa decisiones.

Hoy seguiremos un caso concreto en cada ejercicio. Primero veremos el dibujo y una pregunta cuya respuesta podemos anticipar; solo entonces introduciremos cada clase o método por una necesidad observable. Frente a cada llamada recursiva preguntaremos qué subárbol recibe, qué condición detiene esa invocación, qué devuelve y quién utiliza el retorno. El aprendizaje se comprobará con una salida predicha de antemano y con cambios en las referencias, no solo con la compilación del programa.

## Resultado de aprendizaje observable

Al terminar podrás **construir y explicar** árboles binarios en Java; distinguir raíz, hojas, nivel, profundidad y altura; ejecutar y comparar preorden, inorden y postorden; insertar y eliminar en BST considerando hojas, uno o dos hijos; y justificar una clasificación con reglas y entropía. El dominio se evidencia cuando puedes señalar en un dibujo **qué enlace cambia**, explicar por qué se usa `null`, predecir un retorno recursivo y comprobar que el resultado del programa coincide con tu razonamiento.

## Preparación de entorno y primera ejecución

1. Verifica que tienes un JDK con los comandos `java -version` y `javac -version`. No se requieren bibliotecas adicionales ni dependencias externas.
2. Crea una carpeta `S14_Arboles` y dentro de ella un archivo independiente para cada ejemplo. El nombre de la clase `public` debe coincidir exactamente con el nombre del archivo `.java`.
3. Para compilar un ejemplo utiliza `javac EJ01_ArbolConceptos.java`; para ejecutarlo utiliza `java EJ01_ArbolConceptos`. Repite cambiando el nombre por el correspondiente.
4. Si aparece `cannot find symbol`, revisa ortografía, mayúsculas y llaves. Si aparece `NullPointerException`, identifica qué referencia era `null` antes de acceder a un atributo; **no** la cambies por un número para ocultar el problema.

## Cronograma realista de 120 minutos

Apertura y reconocimiento: **15 min**; EJ01 y EJ02, demostraciones centrales: **25 min**; EJ03 inserción: **15 min**; EJ04–EJ06 casos de eliminación: **40 min**; EJ07 aplicación de IA: **15 min**; síntesis y verificación: **10 min**. Las tareas T01–T07 se pueden comenzar en aula y completar autónomamente. No es necesario resolver 14 programas completos dentro de las dos horas.

**Convenciones:** altura y profundidad se miden en aristas; raíz de profundidad 0, hoja de altura 0, subárbol vacío de altura −1. Un BST válido mantiene valores menores a la izquierda y mayores a la derecha, sin duplicados en este laboratorio. El inorden solo garantiza orden ascendente cuando se respeta esa propiedad.

---

# EJ01 — Del dibujo al objeto: árbol, hojas y altura

**Objetivo del ejemplo.** Representar jerarquías sin confundir valor, referencia y ausencia. En este ejercicio no empezaremos copiando métodos: primero identificaremos el resultado que queremos observar y después justificaremos la creación de cada parte del programa. Cada fragmento siguiente se incorpora **dentro de la clase pública `EJ01_ArbolConceptos`**; las declaraciones `static` se ubican fuera de `main` y las instrucciones de creación del árbol se colocan dentro de `main`.

## Paso 1 — Situación: un número no sabe quiénes son sus hijos

Imaginemos un sistema que registra una estructura jerárquica de categorías. Queremos representar cinco valores, con 8 arriba; 4 y 12 como hijos; 2 y 6 como hijos de 4. El objetivo observable no es guardar cinco enteros, sino **construir las conexiones** y obtener dos propiedades: tres hojas y altura dos, medida en aristas. Si escribimos solo `int valor = 8`, perdemos las relaciones. Necesitamos una pieza que contenga un valor y dos referencias a piezas semejantes.

```text
          8
         / \ 
        4   12
       / \ 
      2   6
```

Antes de programar identifica: 8 es la raíz, 4 es un nodo interno y 2, 6, 12 son hojas. El camino 8→4→2 tiene dos aristas, mientras que 8→12 tiene una. Este dibujo será nuestra hipótesis de validación, no un adorno.

## Paso 2 — Crear la pieza que puede enlazarse a sí misma

```java
static class Nodo {
    int valor;
    Nodo izquierda, derecha;
    Nodo(int valor) { this.valor = valor; }
}
```

`static class Nodo` define un tipo interno que puede instanciarse desde `main` sin tener una instancia de la clase exterior. `int valor` guarda el dato **del objeto actual**; no almacena la posición del objeto dentro del árbol. `Nodo izquierda, derecha` declara **referencias**, no otros enteros: cada una puede apuntar a un objeto `Nodo` distinto o permanecer `null`. Por eso escribir `Nodo izquierda` permite que el hijo tenga a su vez sus propias referencias. `Nodo(int valor)` es un constructor: `this.valor` designa el atributo del nuevo objeto y el `valor` a la derecha es el argumento recibido. Java inicializa en `null` las referencias de instancia que no asignamos.

Si un objeto guarda `valor=0` existe un nodo real con ese valor; `null` en una referencia significa que allí **no existe ningún objeto enlazado**. No confundir ambas situaciones.

## Paso 3 — Conectar el árbol antes de analizarlo

```java
Nodo raiz = new Nodo(8);
raiz.izquierda = new Nodo(4);
raiz.derecha = new Nodo(12);
raiz.izquierda.izquierda = new Nodo(2);
raiz.izquierda.derecha = new Nodo(6);
```

La primera instrucción crea el objeto con clave 8 y guarda una referencia en `raiz`. La segunda crea el nodo 4 y coloca **su referencia** en el campo izquierdo de 8. La tercera hace lo mismo con 12 a la derecha. `raiz.izquierda.izquierda` se interpreta por etapas: desde 8 seguimos hacia 4 y luego modificamos el campo izquierdo de 4 para enlazar 2; con `.derecha` enlazamos 6. Es seguro acceder al campo del nodo 4 porque acabamos de crearlo; si `raiz.izquierda` fuese `null` esta cadena produciría `NullPointerException`.

**Comprobación:** explica qué objeto representa cada variable antes de ejecutar los métodos. No hay todavía una operación que imprima la estructura completa.

## Paso 4 — Contar hojas: distinguir nodo inexistente de hoja existente

```java
static int contarHojas(Nodo nodo) {
    if (nodo == null) return 0;
    if (nodo.izquierda == null && nodo.derecha == null) return 1;
    return contarHojas(nodo.izquierda) + contarHojas(nodo.derecha);
}
```

Este método recibe la **raíz del subárbol que se va a examinar**. El primer `if` pregunta si ni siquiera hay objeto; entonces devuelve **0 hojas** y evita leer campos de una referencia inexistente. El segundo `if` solo se evalúa cuando existe nodo. Necesitamos `&&` porque la hoja exige **ambos enlaces vacíos**; si solo faltara el izquierdo pero existiera el derecho, sería un nodo interno. `return 1` contabiliza una hoja encontrada. Si existen hijos, el problema se repite en dos subárboles: contamos las hojas de cada uno y sumamos. Esta es la razón específica de la **recursividad**: el método aplica el mismo criterio a partes de tamaño menor hasta llegar a una hoja o una referencia vacía.

**Traza:** `contarHojas(8)` solicita resultados de 4 y 12; `contarHojas(4)` solicita resultados de 2 y 6; 2 y 6 devuelven 1, por lo que 4 devuelve 2; 12 devuelve 1; 8 devuelve 3. El `return` de una llamada no cancela las demás: el control vuelve a la invocación que estaba esperando su respuesta.

## Paso 5 — Calcular altura: por qué usamos -1 y Math.max

```java
static int altura(Nodo nodo) {
    if (nodo == null) return -1;
    return 1 + Math.max(altura(nodo.izquierda), altura(nodo.derecha));
}
```

La altura pide el **número de aristas del camino descendente más largo**, no el total de nodos. Recibimos un nodo porque queremos calcular la altura de cualquier subárbol. Si el nodo no existe devolvemos `-1` **solo por la convención de altura en aristas**: una hoja calculará `1+max(-1,-1)=0`, lo correcto. Devolver cero para el caso vacío mediría la altura en nodos y cambiaría el resultado. `Math.max` elige la rama más larga; si sumáramos ambas alturas mediríamos una combinación de ramas, no un único camino. El `1` incorpora la arista desde el nodo actual a la rama elegida.

**Traza:** altura(2)=0 y altura(6)=0; altura(4)=1; altura(12)=0; altura(8)=2. Comprueba a mano cada número antes de ejecutar. La profundidad de 6 es 2 porque contamos aristas **desde la raíz hacia 6**; es una medida distinta de la altura.

## Código completo para comprobar el ejemplo

Después de comprender los fragmentos, consolídalos en un solo archivo llamado **`EJ01_ArbolConceptos.java`**. Este es el código final verificable; **no** lo escribas antes de desarrollar y explicar las decisiones anteriores.

```java
public class EJ01_ArbolConceptos {
    static class Nodo {
        int valor;
        Nodo izquierda, derecha;
        Nodo(int valor) { this.valor = valor; }
    }
    static int altura(Nodo nodo) {
        if (nodo == null) return -1;
        return 1 + Math.max(altura(nodo.izquierda), altura(nodo.derecha));
    }
    static int contarHojas(Nodo nodo) {
        if (nodo == null) return 0;
        if (nodo.izquierda == null && nodo.derecha == null) return 1;
        return contarHojas(nodo.izquierda) + contarHojas(nodo.derecha);
    }
    public static void main(String[] args) {
        Nodo raiz = new Nodo(8);
        raiz.izquierda = new Nodo(4);
        raiz.derecha = new Nodo(12);
        raiz.izquierda.izquierda = new Nodo(2);
        raiz.izquierda.derecha = new Nodo(6);
        System.out.println("altura=" + altura(raiz));
        System.out.println("profundidad(6)=2");
        System.out.println("hojas=" + contarHojas(raiz));
    }
}
```

## Predicción y resultado del programa

Antes de ejecutar, dibuja el estado del árbol o de las condiciones. Explica al compañero qué ocurrirá al alcanzar `null`, cómo regresa la llamada recursiva cuando corresponda y qué salida debe imprimir el método.

**Salida comprobada:**

```text
altura=2
profundidad(6)=2
hojas=3
```

## T01 — Tarea espejo: Construye otra jerarquía y explica sus propiedades

**Enunciado:** Utiliza raíz 20, hijo izquierdo 10, hijo derecho 30, hijo izquierdo de 10 con valor 5 e hijo izquierdo de 5 con valor 3. Dibuja antes de escribir. Predice hojas y altura.

**Cómo abordar la modificación:** En el `main` original reemplaza las cinco asignaciones por `new Nodo(20)`, izquierda 10, derecha 30, luego `raiz.izquierda.izquierda = new Nodo(5)` y `raiz.izquierda.izquierda.izquierda = new Nodo(3)`. La recursión existente no cambia.

**Evidencia que entregarás:** archivo `T01_ArbolConceptos.java`, dibujo de la estructura inicial y final o tabla de decisiones, salida real, salida que anticipaste y un párrafo que justifique por qué la condición/retorno concreto produce el resultado.

**Criterio para autocorregirte:** no te limites a comparar números; explica qué referencia, visita o condición causa cada cambio.


---

# EJ02 — El mismo árbol, tres órdenes de visita

**Objetivo del ejemplo.** Predecir qué imprime Java al desplazar la instrucción de visita. En este ejercicio no empezaremos copiando métodos: primero identificaremos el resultado que queremos observar y después justificaremos la creación de cada parte del programa. Cada fragmento siguiente se incorpora **dentro de la clase pública `EJ02_Recorridos`**; las declaraciones `static` se ubican fuera de `main` y las instrucciones de creación del árbol se colocan dentro de `main`.

## Paso 1 — Problema: el orden de visita no se deduce del dibujo

Tenemos un árbol BST de siete nodos, con raíz 8, hijos 4 y 12, y hojas 2, 6, 10, 14. Debemos producir **tres secuencias distintas usando el mismo árbol**, sin mover físicamente ningún nodo. ¿Dónde ubicamos la acción de imprimir: antes, entre o después de procesar los hijos? Esa única elección determina el recorrido.

```text
          8
        /   \ 
       4     12
      / \    / \ 
     2   6  10  14
```

Predice primero el orden de preorden, inorden y postorden en el papel. Este BST permite que inorden aparezca ascendente, pero esa propiedad no vale para un árbol binario arbitrario.

## Paso 2 — Preparar nodos: por qué usamos referencias

```java
static class Nodo {
    int valor;
    Nodo izquierda, derecha;
    Nodo(int valor) { this.valor = valor; }
}
```

Cada nodo conoce solo su número y sus enlaces. No existe un arreglo automático que enumere «el siguiente nodo»; tendremos que seguir las referencias izquierda y derecha. Con `new Nodo(8)` creamos un objeto, mientras que `r.izquierda = new Nodo(4)` conecta otro objeto. Si un enlace queda `null` significa que esa rama terminó. Esta estructura da sentido al argumento `Nodo n` de cada método de recorrido: representa el **nodo actualmente visitable**, no toda la colección.

## Paso 3 — Preorden: visitar antes de descender

```java
static void preorden(Nodo n) {
    if (n == null) return;
    System.out.print(n.valor + " ");
    preorden(n.izquierda);
    preorden(n.derecha);
}
```

Necesitamos un caso base porque al descender después de 2, por ejemplo, el hijo izquierdo no existe. `if (n == null) return;` sale **solo de esa invocación**; la llamada al padre continúa donde quedó. `void` indica que no devolvemos una lista ni otro objeto: nuestra acción observable es imprimir. En preorden imprimimos **antes** de las llamadas, por lo tanto primero aparece la raíz del subárbol. La recursión visita después todo lo que cuelga de la izquierda y luego lo que cuelga de la derecha. La pila de llamadas guarda el punto de retorno a cada padre.

Resultado esperado: `8 4 2 6 12 10 14`. Explica por qué 6 aparece antes de 12 aunque este sea hijo directo de 8.

## Paso 4 — Inorden: dejar la impresión entre las ramas

```java
static void inorden(Nodo n) {
    if (n == null) return;
    inorden(n.izquierda);
    System.out.print(n.valor + " ");
    inorden(n.derecha);
}
```

Conservamos la misma clase y el mismo árbol. Solo cambia el **momento de imprimir**: antes de visitar 8 tenemos que terminar 4, y antes de imprimir 4 debemos terminar 2. El caso base permite volver desde el hijo inexistente de 2 para imprimir 2 y continuar. Como cada rama izquierda contiene claves menores y cada rama derecha mayores **en este BST válido**, el resultado es `2 4 6 8 10 12 14`. El inorden no ordena por sí solo un árbol sin propiedad BST.

## Paso 5 — Postorden: visitar después de ambos descendientes

```java
static void postorden(Nodo n) {
    if (n == null) return;
    postorden(n.izquierda);
    postorden(n.derecha);
    System.out.print(n.valor + " ");
}
```

Las dos llamadas ocurren **antes** de la impresión: ningún padre aparece hasta que hayan concluido ambos subárboles. El resultado esperado es `2 6 4 10 14 12 8`. En una llamada `postorden(4)`, primero termina 2, luego 6 y al final imprime 4. No confundas el orden en que el método es llamado con el instante en que se imprime cada valor.

## Relacionar los métodos con la ejecución real

**Montaje y ejecución.** En `main`, `Nodo r = new Nodo(8)` crea la raíz. Cada asignación `r.izquierda...` o `r.derecha...` conecta un hijo real; primero crea el padre antes de acceder a sus campos. Luego `System.out.print("preorden: ")` escribe una etiqueta, `preorden(r)` visita los siete nodos y `System.out.println()` pasa a la línea siguiente. Las mismas acciones se repiten para inorden y postorden, siempre sobre **la misma referencia `r`**. Ninguno de los recorridos modifica el árbol.

## Código completo para comprobar el ejemplo

Después de comprender los fragmentos, consolídalos en un solo archivo llamado **`EJ02_Recorridos.java`**. Este es el código final verificable; **no** lo escribas antes de desarrollar y explicar las decisiones anteriores.

```java
public class EJ02_Recorridos {
    static class Nodo {
        int valor;
        Nodo izquierda, derecha;
        Nodo(int valor) { this.valor = valor; }
    }
    static void preorden(Nodo n) {
        if (n == null) return;
        System.out.print(n.valor + " ");
        preorden(n.izquierda);
        preorden(n.derecha);
    }
    static void inorden(Nodo n) {
        if (n == null) return;
        inorden(n.izquierda);
        System.out.print(n.valor + " ");
        inorden(n.derecha);
    }
    static void postorden(Nodo n) {
        if (n == null) return;
        postorden(n.izquierda);
        postorden(n.derecha);
        System.out.print(n.valor + " ");
    }
    public static void main(String[] args) {
        Nodo r = new Nodo(8);
        r.izquierda = new Nodo(4); r.derecha = new Nodo(12);
        r.izquierda.izquierda = new Nodo(2);
        r.izquierda.derecha = new Nodo(6);
        r.derecha.izquierda = new Nodo(10);
        r.derecha.derecha = new Nodo(14);
        System.out.print("preorden: "); preorden(r); System.out.println();
        System.out.print("inorden: "); inorden(r); System.out.println();
        System.out.print("postorden: "); postorden(r); System.out.println();
    }
}
```

## Predicción y resultado del programa

Antes de ejecutar, dibuja el estado del árbol o de las condiciones. Explica al compañero qué ocurrirá al alcanzar `null`, cómo regresa la llamada recursiva cuando corresponda y qué salida debe imprimir el método.

**Salida comprobada:**

```text
preorden: 8 4 2 6 12 10 14 
inorden: 2 4 6 8 10 12 14 
postorden: 2 6 4 10 14 12 8
```

## T02 — Tarea espejo: Anticipa las tres secuencias de otro BST

**Enunciado:** Construye raíz 10 con hijos 5 y 15; bajo 5 coloca 3 y 7; bajo 15 coloca 12 y 18. Antes de ejecutar, escribe las tres secuencias y explica en cuál posición se imprime el nodo actual.

**Cómo abordar la modificación:** Conserva los métodos; en `main` sustituye los valores del árbol, no las posiciones de impresión. Comprueba que el árbol sigue cumpliendo la propiedad BST.

**Evidencia que entregarás:** archivo `T02_Recorridos.java`, dibujo de la estructura inicial y final o tabla de decisiones, salida real, salida que anticipaste y un párrafo que justifique por qué la condición/retorno concreto produce el resultado.

**Criterio para autocorregirte:** no te limites a comparar números; explica qué referencia, visita o condición causa cada cambio.


---

# EJ03 — Insertar sin perder enlaces de un BST

**Objetivo del ejemplo.** Crear nuevos nodos mediante comparaciones y retornos. En este ejercicio no empezaremos copiando métodos: primero identificaremos el resultado que queremos observar y después justificaremos la creación de cada parte del programa. Cada fragmento siguiente se incorpora **dentro de la clase pública `EJ03_InsertarBST`**; las declaraciones `static` se ubican fuera de `main` y las instrucciones de creación del árbol se colocan dentro de `main`.

## Paso 1 — Caso real: insertar valores sin dibujar las conexiones una por una

Queremos recibir `8,4,12,2,6,10,14` y formar automáticamente un árbol binario de búsqueda. En vez de escribir cada `raiz.izquierda...`, necesitamos una regla reutilizable: si la clave nueva es menor que el nodo actual, exploramos la izquierda; si es mayor, la derecha. En cuanto lleguemos a `null`, encontramos un lugar libre. Al terminar, el inorden debe mostrar `2 4 6 8 10 12 14`. No admitiremos duplicados en este ejemplo.

## Paso 2 — Representar los nodos y el lugar vacío

```java
static class Nodo {
    int valor;
    Nodo izquierda, derecha;
    Nodo(int valor) { this.valor = valor; }
}
```

Un nodo tiene un valor que podemos comparar y dos enlaces. Cuando escribimos `Nodo raiz = null`, aún **no existe árbol**; esta referencia vacía será precisamente el primer lugar que el algoritmo deberá llenar. El constructor permite crear el nodo cuando encontremos esa posición. No confundas el valor cero con una raíz inexistente: podríamos almacenar un nodo con valor cero.

## Paso 3 — Diseñar el caso base: cuándo crear un nodo

```java
static Nodo insertar(Nodo n, int valor) {
    if (n == null) return new Nodo(valor);
```

El método devuelve `Nodo` porque puede **cambiar la referencia que representa la raíz de un subárbol**. `n` es el nodo que comparamos en esta llamada, y `valor` es la clave que queremos agregar. Si `n == null`, ya no existe ningún nodo con el cual comparar: esta posición está libre. `new Nodo(valor)` crea el objeto real y lo devuelve al llamador. El `return` no guarda mágicamente la referencia en el padre: necesita que el llamador la asigne.

## Paso 4 — Guiar la búsqueda y conservar el enlace retornado

```java
    if (valor < n.valor) n.izquierda = insertar(n.izquierda, valor);
    else if (valor > n.valor) n.derecha = insertar(n.derecha, valor);
    return n;
}
```

La comparación `valor < n.valor` funciona porque un BST mantiene claves menores en el lado izquierdo. Si es mayor, elegimos la derecha. No creamos nodos en cada comparación: descendemos hasta hallar `null`. La **asignación** `n.izquierda = insertar(...)` es la pieza crítica: si insertar creó un objeto, su referencia debe quedar en el campo izquierdo de su padre. Si omitimos el `=`, el nuevo nodo podría crearse pero quedar sin conexión con el árbol. `return n` devuelve la raíz del subárbol ya actualizado a la llamada anterior. Los valores iguales no se insertan porque ambas condiciones son falsas.

**Traza de 6:** 6<8 → izquierda a 4; 6>4 → derecha a `null`; allí se crea Nodo(6); el retorno actualiza `4.derecha` y luego vuelve 4 y vuelve 8. Dibuja estas referencias antes de compilar.

## Paso 5 — Por qué también actualizamos la raíz en main

```java
Nodo raiz = null;
for (int valor : new int[]{8, 4, 12, 2, 6, 10, 14}) {
    raiz = insertar(raiz, valor);
}
```

El ciclo `for-each` toma una clave en cada iteración. La primera vez `raiz` vale `null`, así que `insertar` devuelve un objeto con clave 8. Si escribiéramos solo `insertar(raiz, valor)` y no guardáramos el retorno, `raiz` seguiría `null` tras la primera inserción. Después del primer valor el enlace principal ya existe y las llamadas recursivas actualizan hijos. Predice la forma final antes de ejecutar el inorden.

## Relacionar los métodos con la ejecución real

**Cómo verificamos la estructura.** `inorden` es un recorrido independiente que imprime izquierda, nodo y derecha. Lo usamos como prueba externa: si el BST preservó sus comparaciones, la secuencia debe quedar ascendente. La salida ascendente es evidencia útil, aunque por sí sola no demuestra todas las referencias; revisa también el dibujo construido. `System.out.print("BST: ")` etiqueta la salida y `System.out.println()` cierra la línea.

## Código completo para comprobar el ejemplo

Después de comprender los fragmentos, consolídalos en un solo archivo llamado **`EJ03_InsertarBST.java`**. Este es el código final verificable; **no** lo escribas antes de desarrollar y explicar las decisiones anteriores.

```java
public class EJ03_InsertarBST {
    static class Nodo {
        int valor;
        Nodo izquierda, derecha;
        Nodo(int valor) { this.valor = valor; }
    }
    static Nodo insertar(Nodo n, int valor) {
        if (n == null) return new Nodo(valor);
        if (valor < n.valor) n.izquierda = insertar(n.izquierda, valor);
        else if (valor > n.valor) n.derecha = insertar(n.derecha, valor);
        return n;
    }
    static void inorden(Nodo n) {
        if (n == null) return;
        inorden(n.izquierda);
        System.out.print(n.valor + " ");
        inorden(n.derecha);
    }
    public static void main(String[] args) {
        Nodo raiz = null;
        for (int valor : new int[]{8, 4, 12, 2, 6, 10, 14}) {
            raiz = insertar(raiz, valor);
        }
        System.out.print("BST: "); inorden(raiz); System.out.println();
    }
}
```

## Predicción y resultado del programa

Antes de ejecutar, dibuja el estado del árbol o de las condiciones. Explica al compañero qué ocurrirá al alcanzar `null`, cómo regresa la llamada recursiva cuando corresponda y qué salida debe imprimir el método.

**Salida comprobada:**

```text
BST: 2 4 6 8 10 12 14
```

## T03 — Tarea espejo: Construye otro BST con inserción recursiva

**Enunciado:** Inserta en este orden 15, 8, 22, 4, 11, 19, 27. Explica qué enlace recibe el `Nodo(11)` al regresar desde `null`.

**Cómo abordar la modificación:** Cambia únicamente el arreglo de valores en `main`; la lógica genérica se conserva. La clave 11 se crea cuando `8.derecha` es null y el retorno lo enlaza.

**Evidencia que entregarás:** archivo `T03_InsertarBST.java`, dibujo de la estructura inicial y final o tabla de decisiones, salida real, salida que anticipaste y un párrafo que justifique por qué la condición/retorno concreto produce el resultado.

**Criterio para autocorregirte:** no te limites a comparar números; explica qué referencia, visita o condición causa cada cambio.


---

# EJ04 — Eliminar una hoja sin perder el árbol

**Objetivo del ejemplo.** Comprender por qué un enlace puede convertirse en null. En este ejercicio no empezaremos copiando métodos: primero identificaremos el resultado que queremos observar y después justificaremos la creación de cada parte del programa. Cada fragmento siguiente se incorpora **dentro de la clase pública `EJ04_EliminarHoja`**; las declaraciones `static` se ubican fuera de `main` y las instrucciones de creación del árbol se colocan dentro de `main`.

## Paso 1 — Caso real: quitar una hoja sin tocar sus vecinos

En un BST de siete claves (`8,4,12,2,6,10,14`) queremos eliminar **2**. El nodo 2 está unido como hijo izquierdo de 4 y no tiene descendientes. Esperamos que 4 deje de apuntar a 2, pero que el resto de las relaciones sobreviva. El inorden debe cambiar de `2 4 6 8 10 12 14` a `4 6 8 10 12 14`. El desafío no es borrar un número impreso, sino modificar **el enlace correcto**.

## Paso 2 — Aprovechar la inserción BST para armar la estructura

```java
static Nodo insertar(Nodo n, int v) {
    if (n == null) return new Nodo(v);
    if (v < n.valor) n.izquierda = insertar(n.izquierda, v);
    else if (v > n.valor) n.derecha = insertar(n.derecha, v);
    return n;
}
```

Reutilizamos la lógica conceptual de EJ03: si una referencia es `null` la llenamos con un nodo nuevo, y cada llamada devuelve la raíz del subárbol para conservar el enlace. Esta preparación es importante: **el mismo mecanismo de retornar referencias** permitirá más adelante eliminarlas. Al ejecutar inserciones iniciales obtenemos la estructura que vamos a modificar, no siete nodos independientes.

## Paso 3 — Buscar el dato: por qué comparar y por qué detenerse en null

```java
static Nodo eliminar(Nodo n, int v) {
    if (n == null) return null;
    if (v < n.valor) n.izquierda = eliminar(n.izquierda, v);
    else if (v > n.valor) n.derecha = eliminar(n.derecha, v);
    else {
```

`n` es la raíz del subárbol actual y `v` la clave que debemos encontrar. Si `n == null`, llegamos a una rama sin nodo: esa ruta no contiene el valor y debemos regresar sin acceder a `n.valor`. Para buscar 2 comparamos primero con 8 (menor, izquierda), luego con 4 (menor, izquierda), hasta encontrar 2. Guardamos `n.izquierda = eliminar(...)` porque **el hijo puede haber desaparecido**: el padre debe recibir y conservar la nueva referencia. `else` significa que las dos comparaciones fallaron y, por lo tanto, encontramos la clave buscada (sin duplicados).

## Paso 4 — Resolver el caso hoja mediante el retorno

```java
        if (n.izquierda == null) return n.derecha;
        if (n.derecha == null) return n.izquierda;
```

Para la hoja 2 ambos campos son `null`. Al evaluar la primera condición, es verdadera y devuelve `n.derecha`, que **también es null**. Así la llamada anterior asigna `4.izquierda = null` y el nodo 2 deja de ser alcanzable desde la raíz. No es necesario «borrar» manualmente un objeto; Java puede recuperar los objetos sin referencias accesibles. Las dos líneas también cubren los casos de un único hijo; todavía no los necesitamos para el valor 2, pero el método general los contempla.

## Paso 5 — Completar la eliminación general sin confundir casos

```java
        Nodo sucesor = n.derecha;
        while (sucesor.izquierda != null) sucesor = sucesor.izquierda;
        n.valor = sucesor.valor;
        n.derecha = eliminar(n.derecha, sucesor.valor);
    }
    return n;
}
```

Estas líneas solo se alcanzan si el nodo encontrado tiene **ambos hijos**: no se usan al borrar 2. Elegimos el sucesor (menor valor del subárbol derecho) y eliminamos su posición original, conservando el orden BST. Se incluyen para que `eliminar` sea un método consistente que usaremos en EJ05 y EJ06. Para el caso hoja, lo importante es el retorno `null` hacia el padre, que actualiza su enlace izquierdo.

## Relacionar los métodos con la ejecución real

**Validación antes y después.** Las llamadas a `inorden(raiz)` imprimen los valores accesibles desde la raíz. `raiz = eliminar(raiz, 2)` conserva la referencia devuelta incluso si la raíz misma pudiera cambiar; para esta hoja 2, la raíz sigue siendo 8. El primer listado contiene 2 y el segundo no; 4, 6, 8, 10, 12 y 14 deben permanecer.

## Código completo para comprobar el ejemplo

Después de comprender los fragmentos, consolídalos en un solo archivo llamado **`EJ04_EliminarHoja.java`**. Este es el código final verificable; **no** lo escribas antes de desarrollar y explicar las decisiones anteriores.

```java
public class EJ04_EliminarHoja {
    static class Nodo {
        int valor;
        Nodo izquierda, derecha;
        Nodo(int valor) { this.valor = valor; }
    }
    static Nodo insertar(Nodo n, int v) {
        if (n == null) return new Nodo(v);
        if (v < n.valor) n.izquierda = insertar(n.izquierda, v);
        else if (v > n.valor) n.derecha = insertar(n.derecha, v);
        return n;
    }
    static Nodo eliminar(Nodo n, int v) {
        if (n == null) return null;
        if (v < n.valor) n.izquierda = eliminar(n.izquierda, v);
        else if (v > n.valor) n.derecha = eliminar(n.derecha, v);
        else {
            if (n.izquierda == null) return n.derecha;
            if (n.derecha == null) return n.izquierda;
            Nodo sucesor = n.derecha;
            while (sucesor.izquierda != null) sucesor = sucesor.izquierda;
            n.valor = sucesor.valor;
            n.derecha = eliminar(n.derecha, sucesor.valor);
        }
        return n;
    }
    static void inorden(Nodo n) {
        if (n == null) return;
        inorden(n.izquierda);
        System.out.print(n.valor + " ");
        inorden(n.derecha);
    }
    public static void main(String[] args) {
        Nodo raiz = null;
        for (int v : new int[]{8, 4, 12, 2, 6, 10, 14}) raiz = insertar(raiz, v);
        System.out.print("antes: "); inorden(raiz); System.out.println();
        raiz = eliminar(raiz, 2);
        System.out.print("despues: "); inorden(raiz); System.out.println();
    }
}
```

## Predicción y resultado del programa

Antes de ejecutar, dibuja el estado del árbol o de las condiciones. Explica al compañero qué ocurrirá al alcanzar `null`, cómo regresa la llamada recursiva cuando corresponda y qué salida debe imprimir el método.

**Salida comprobada:**

```text
antes: 2 4 6 8 10 12 14 
despues: 4 6 8 10 12 14
```

## T04 — Tarea espejo: Quita otra hoja y dibuja el enlace eliminado

**Enunciado:** Del árbol inicial elimina la hoja 14. Escribe el inorden esperado y explica qué referencia pasa a `null`.

**Cómo abordar la modificación:** Sustituye `eliminar(raiz, 2)` por `eliminar(raiz, 14)`. No modifiques la lógica general ni los nodos iniciales.

**Evidencia que entregarás:** archivo `T04_EliminarHoja.java`, dibujo de la estructura inicial y final o tabla de decisiones, salida real, salida que anticipaste y un párrafo que justifique por qué la condición/retorno concreto produce el resultado.

**Criterio para autocorregirte:** no te limites a comparar números; explica qué referencia, visita o condición causa cada cambio.


---

# EJ05 — Eliminar un nodo y conservar su único hijo

**Objetivo del ejemplo.** Reconectar un enlace sin dejar descendientes desconectados. En este ejercicio no empezaremos copiando métodos: primero identificaremos el resultado que queremos observar y después justificaremos la creación de cada parte del programa. Cada fragmento siguiente se incorpora **dentro de la clase pública `EJ05_EliminarUnHijo`**; las declaraciones `static` se ubican fuera de `main` y las instrucciones de creación del árbol se colocan dentro de `main`.

## Paso 1 — Caso real: retirar 10 sin sacrificar 11

Insertamos `8,4,12,2,6,10,14,11`. El nodo 10 tiene un único hijo, 11, por la derecha. Queremos eliminar 10, **pero conservar 11** como hijo izquierdo de 12. Si devolviéramos `null` como cuando borrábamos la hoja 2, perderíamos también la conexión hacia 11. El resultado inorden debe pasar de `2 4 6 8 10 11 12 14` a `2 4 6 8 11 12 14`.

## Paso 2 — Crear y localizar: mantener la propiedad BST

```java
static Nodo eliminar(Nodo n, int v) {
    if (n == null) return null;
    if (v < n.valor) n.izquierda = eliminar(n.izquierda, v);
    else if (v > n.valor) n.derecha = eliminar(n.derecha, v);
    else {
```

Reutilizamos la clase `Nodo` y el método `insertar` del ejemplo anterior. `eliminar` debe **devolver una referencia** porque la raíz del subárbol podría cambiar. Para buscar 10, desde 8 vamos a la derecha (12) y luego a la izquierda (10). Cada padre conservará la referencia que le retorne su hijo. La comparación con `null` impide acceder a datos inexistentes y representa también la búsqueda infructuosa. Cuando encontramos 10 entramos en `else` y examinamos sus hijos.

## Paso 3 — Reconectar: devolver el hijo superviviente

```java
        if (n.izquierda == null) return n.derecha;
        if (n.derecha == null) return n.izquierda;
```

Como el 10 **no tiene hijo izquierdo**, la primera condición es verdadera; ahora `n.derecha` no es `null`, sino la referencia hacia el objeto 11. Por lo tanto, devolvemos **11**. Al regresar a la llamada que estaba en 12 se ejecuta `12.izquierda = referenciaA11`; el enlace deja de apuntar a 10 y pasa a apuntar a 11. La rama entera permanece conectada. Si el único hijo hubiera sido el izquierdo, la segunda condición haría la operación simétrica. Este es el contraste central con EJ04: la misma línea puede devolver `null` o un nodo real dependiendo del estado de los hijos.

## Paso 4 — Por qué siguen existiendo las líneas del sucesor

```java
        Nodo sucesor = n.derecha;
        while (sucesor.izquierda != null) sucesor = sucesor.izquierda;
        n.valor = sucesor.valor;
        n.derecha = eliminar(n.derecha, sucesor.valor);
    }
    return n;
}
```

El bloque de sucesor solo aplica cuando el nodo encontrado tiene **dos hijos**. No interviene al borrar 10, porque ya devolvimos 11. `return n` devuelve las raíces de los subárboles que no fueron reemplazadas. Comprueba el dibujo de enlaces antes y después: el valor 11 debe seguir en el subárbol izquierdo de 12 y continuar siendo mayor que 8.

## Relacionar los métodos con la ejecución real

**Validación antes y después.** El método `insertar` construye el BST tal como en EJ03 y `inorden` muestra sus claves. `raiz = eliminar(raiz, 10)` captura el retorno porque una eliminación puede alterar la raíz de cualquier subárbol, aunque en este caso la raíz general sigue en 8. Confirma específicamente el enlace `12.izquierda → 11`, no solo la ausencia del número 10 en la impresión.

## Código completo para comprobar el ejemplo

Después de comprender los fragmentos, consolídalos en un solo archivo llamado **`EJ05_EliminarUnHijo.java`**. Este es el código final verificable; **no** lo escribas antes de desarrollar y explicar las decisiones anteriores.

```java
public class EJ05_EliminarUnHijo {
    static class Nodo {
        int valor;
        Nodo izquierda, derecha;
        Nodo(int valor) { this.valor = valor; }
    }
    static Nodo insertar(Nodo n, int v) {
        if (n == null) return new Nodo(v);
        if (v < n.valor) n.izquierda = insertar(n.izquierda, v);
        else if (v > n.valor) n.derecha = insertar(n.derecha, v);
        return n;
    }
    static Nodo eliminar(Nodo n, int v) {
        if (n == null) return null;
        if (v < n.valor) n.izquierda = eliminar(n.izquierda, v);
        else if (v > n.valor) n.derecha = eliminar(n.derecha, v);
        else {
            if (n.izquierda == null) return n.derecha;
            if (n.derecha == null) return n.izquierda;
            Nodo sucesor = n.derecha;
            while (sucesor.izquierda != null) sucesor = sucesor.izquierda;
            n.valor = sucesor.valor;
            n.derecha = eliminar(n.derecha, sucesor.valor);
        }
        return n;
    }
    static void inorden(Nodo n) {
        if (n == null) return;
        inorden(n.izquierda);
        System.out.print(n.valor + " ");
        inorden(n.derecha);
    }
    public static void main(String[] args) {
        Nodo raiz = null;
        for (int v : new int[]{8, 4, 12, 2, 6, 10, 14, 11}) raiz = insertar(raiz, v);
        System.out.print("antes: "); inorden(raiz); System.out.println();
        raiz = eliminar(raiz, 10);
        System.out.print("despues: "); inorden(raiz); System.out.println();
    }
}
```

## Predicción y resultado del programa

Antes de ejecutar, dibuja el estado del árbol o de las condiciones. Explica al compañero qué ocurrirá al alcanzar `null`, cómo regresa la llamada recursiva cuando corresponda y qué salida debe imprimir el método.

**Salida comprobada:**

```text
antes: 2 4 6 8 10 11 12 14 
despues: 2 4 6 8 11 12 14
```

## T05 — Tarea espejo: Conserva el único hijo izquierdo al borrar 14

**Enunciado:** Inserta `8,4,12,2,6,10,14,13` y elimina 14, que tiene un único hijo izquierdo 13. Dibuja antes/después y señala qué nodo sustituye el enlace derecho de 12.

**Cómo abordar la modificación:** Ajusta el arreglo de inserción para incluir 13 y cambia el objetivo de eliminación a 14. Se ejecutará `if (n.derecha == null) return n.izquierda`.

**Evidencia que entregarás:** archivo `T05_EliminarUnHijo.java`, dibujo de la estructura inicial y final o tabla de decisiones, salida real, salida que anticipaste y un párrafo que justifique por qué la condición/retorno concreto produce el resultado.

**Criterio para autocorregirte:** no te limites a comparar números; explica qué referencia, visita o condición causa cada cambio.


---

# EJ06 — Eliminar un nodo con dos hijos usando sucesor

**Objetivo del ejemplo.** Sustituir una clave y eliminar su antigua ubicación. En este ejercicio no empezaremos copiando métodos: primero identificaremos el resultado que queremos observar y después justificaremos la creación de cada parte del programa. Cada fragmento siguiente se incorpora **dentro de la clase pública `EJ06_EliminarDosHijos`**; las declaraciones `static` se ubican fuera de `main` y las instrucciones de creación del árbol se colocan dentro de `main`.

## Paso 1 — Caso real: eliminar la raíz con dos ramas

Partimos del BST `8,4,12,2,6,10,14` y ahora eliminamos **8**, que es raíz y tiene dos hijos. No podemos devolver simplemente 4 ni 12 sin tratar con cuidado los demás nodos: podríamos romper la propiedad BST. Elegimos un valor que pueda reemplazar a 8 manteniendo menores a su izquierda y mayores a su derecha. En este ejemplo utilizaremos el **sucesor inorden**, 10. El inorden final será `2 4 6 10 12 14`.

## Paso 2 — Buscar el nodo que debe desaparecer

```java
static Nodo eliminar(Nodo n, int v) {
    if (n == null) return null;
    if (v < n.valor) n.izquierda = eliminar(n.izquierda, v);
    else if (v > n.valor) n.derecha = eliminar(n.derecha, v);
    else {
        if (n.izquierda == null) return n.derecha;
        if (n.derecha == null) return n.izquierda;
```

`n == null` expresa que no encontramos el dato en esa rama; comparar con `null` **antes de acceder a `n.valor`** evita una excepción. Las comparaciones menor/mayor permiten buscar sin visitar todos los nodos. Los retornos por ausencia de hijo resuelven hojas y casos de un hijo. Como buscamos 8 en la raíz y ambos hijos existen, ninguna condición de retorno temprano aplica: ahora sí debemos resolver el caso de dos hijos.

## Paso 3 — Encontrar sucesor: por qué ir a derecha y luego izquierda

```java
        Nodo sucesor = n.derecha;
        while (sucesor.izquierda != null) sucesor = sucesor.izquierda;
```

Todos los valores del subárbol derecho son mayores que 8. Entre ellos necesitamos el **menor**, porque es el reemplazo inmediato que respeta el orden BST. Por eso partimos en 12 (`n.derecha`) y bajamos todo lo posible a la izquierda: llegamos a 10. La comparación `sucesor.izquierda != null` pregunta si todavía existe un hijo menor; cuando ya no existe, hemos alcanzado el mínimo. No es el mismo `null` que el caso base de búsqueda: aquí define el **fin del descenso al mínimo**.

## Paso 4 — Sustituir y retirar la copia antigua

```java
        n.valor = sucesor.valor;
        n.derecha = eliminar(n.derecha, sucesor.valor);
    }
    return n;
}
```

Primero copiamos el valor 10 al objeto que era la raíz 8: el **objeto raíz permanece**, pero su clave cambia. En ese momento existirían dos nodos con clave 10 si no continuáramos. La llamada `eliminar(n.derecha, 10)` retira el 10 original, y la asignación a `n.derecha` conserva la nueva raíz de la rama derecha. Finalmente `return n` devuelve la raíz del árbol actualizado; por eso `main` guarda `raiz = eliminar(raiz, 8)`.

**Diferencia institucional importante:** el máximo del subárbol izquierdo (6) sería un **predecesor** alternativo igualmente válido, pero aquí se implementa el sucesor para practicar el mínimo de la derecha. No llamar sucesor al máximo de la izquierda.

## Relacionar los métodos con la ejecución real

**Verificación visual obligatoria.** Después de `raiz = eliminar(raiz, 8)` el objeto raíz contiene 10; su rama izquierda sigue iniciando en 4 y la derecha en 12, cuyo enlace izquierdo queda vacío tras retirar el antiguo 10. El inorden final prueba que no queda repetido 10. `inorden` imprime, no elimina ni reordena los nodos.

## Código completo para comprobar el ejemplo

Después de comprender los fragmentos, consolídalos en un solo archivo llamado **`EJ06_EliminarDosHijos.java`**. Este es el código final verificable; **no** lo escribas antes de desarrollar y explicar las decisiones anteriores.

```java
public class EJ06_EliminarDosHijos {
    static class Nodo {
        int valor;
        Nodo izquierda, derecha;
        Nodo(int valor) { this.valor = valor; }
    }
    static Nodo insertar(Nodo n, int v) {
        if (n == null) return new Nodo(v);
        if (v < n.valor) n.izquierda = insertar(n.izquierda, v);
        else if (v > n.valor) n.derecha = insertar(n.derecha, v);
        return n;
    }
    static Nodo eliminar(Nodo n, int v) {
        if (n == null) return null;
        if (v < n.valor) n.izquierda = eliminar(n.izquierda, v);
        else if (v > n.valor) n.derecha = eliminar(n.derecha, v);
        else {
            if (n.izquierda == null) return n.derecha;
            if (n.derecha == null) return n.izquierda;
            Nodo sucesor = n.derecha;
            while (sucesor.izquierda != null) sucesor = sucesor.izquierda;
            n.valor = sucesor.valor;
            n.derecha = eliminar(n.derecha, sucesor.valor);
        }
        return n;
    }
    static void inorden(Nodo n) {
        if (n == null) return;
        inorden(n.izquierda);
        System.out.print(n.valor + " ");
        inorden(n.derecha);
    }
    public static void main(String[] args) {
        Nodo raiz = null;
        for (int v : new int[]{8, 4, 12, 2, 6, 10, 14}) raiz = insertar(raiz, v);
        System.out.print("antes: "); inorden(raiz); System.out.println();
        raiz = eliminar(raiz, 8);
        System.out.print("despues: "); inorden(raiz); System.out.println();
    }
}
```

## Predicción y resultado del programa

Antes de ejecutar, dibuja el estado del árbol o de las condiciones. Explica al compañero qué ocurrirá al alcanzar `null`, cómo regresa la llamada recursiva cuando corresponda y qué salida debe imprimir el método.

**Salida comprobada:**

```text
antes: 2 4 6 8 10 12 14 
despues: 2 4 6 10 12 14
```

## T06 — Tarea espejo: Elimina un nodo interno con dos hijos

**Enunciado:** En el BST original elimina 4, cuyo sucesor dentro de su subárbol derecho es 6. Dibuja la posición definitiva de 6 y escribe el inorden final.

**Cómo abordar la modificación:** Sustituye `eliminar(raiz, 8)` por `eliminar(raiz, 4)`. Rastrea `n.valor = sucesor.valor` y luego la eliminación de la antigua posición de 6.

**Evidencia que entregarás:** archivo `T06_EliminarDosHijos.java`, dibujo de la estructura inicial y final o tabla de decisiones, salida real, salida que anticipaste y un párrafo que justifique por qué la condición/retorno concreto produce el resultado.

**Criterio para autocorregirte:** no te limites a comparar números; explica qué referencia, visita o condición causa cada cambio.


---

# EJ07 — Clasificar estudiantes mediante un árbol de decisión

**Objetivo del ejemplo.** Conectar reglas de clasificación con entropía y ganancia. En este ejercicio no empezaremos copiando métodos: primero identificaremos el resultado que queremos observar y después justificaremos la creación de cada parte del programa. Cada fragmento siguiente se incorpora **dentro de la clase pública `EJ07_ArbolDecision`**; las declaraciones `static` se ubican fuera de `main` y las instrucciones de creación del árbol se colocan dentro de `main`.

## Paso 1 — Caso de IA: decidir aprobación a partir de atributos

Queremos analizar cuatro registros de estudiantes y clasificar `APRUEBA` o `DESAPRUEBA` usando dos atributos cualitativos: **nota alta/baja** y **asistencia alta/baja**. Un árbol de decisión no sigue «menor izquierda, mayor derecha» como el BST: un nodo de decisión evalúa una **condición** y una hoja entrega la etiqueta de clase. Separaremos dos tareas: (a) calcular cuánto desorden tiene un conjunto mediante entropía; (b) ejecutar una regla de clasificación ilustrativa. Una regla escrita a mano **no es un árbol entrenado automáticamente**.

Distribución didáctica: 3 aprueban y 1 desaprueba. Para el atributo `nota`, el grupo `alta` contiene 2 que aprueban y el grupo `baja` contiene 1 que aprueba y 1 que desaprueba. Compararemos incertidumbre antes y después de esa división.

## Paso 2 — Definir entropía: por qué necesitamos proporciones y logaritmos

```java
static double entropia(int positivos, int negativos) {
    int total = positivos + negativos;
    if (total == 0) return 0.0;
    double p = (double) positivos / total;
    double q = (double) negativos / total;
```

`positivos` y `negativos` cuentan las dos clases. `double` permite devolver valores fraccionarios: la entropía no es necesariamente entera. Si `total == 0`, no podemos dividir por cero, por eso devolvemos 0 como convención operativa para un grupo vacío. El cast `(double)` evita la **división entera**: para 3 de 4 necesitamos 0.75, no 0. `p` y `q` son proporciones complementarias. El cálculo se basa en `H = -p·log₂(p) - q·log₂(q)` para dos clases.

## Paso 3 — Gestionar probabilidades cero y terminar la fórmula

```java
    double a = p == 0 ? 0 : -p * (Math.log(p) / Math.log(2));
    double b = q == 0 ? 0 : -q * (Math.log(q) / Math.log(2));
    return a + b;
}
```

`Math.log` usa logaritmo natural; dividir por `Math.log(2)` convierte a logaritmo en base dos. Los condicionales `p == 0 ? 0 : ...` y `q == 0 ? 0 : ...` evitan evaluar `log(0)`: matemáticamente tomamos el límite del término como 0. `a` y `b` son contribuciones de cada clase, y la suma es la entropía total. Para dos clases equilibradas (1 y 1), H=1; para un grupo homogéneo (2 y 0), H=0. Para 3 y 1, H≈0.811.

## Paso 4 — Implementar una decisión explícita con dos atributos

```java
static String clasificar(boolean notaAlta, boolean asistenciaAlta) {
    if (notaAlta) return "APRUEBA";
    if (asistenciaAlta) return "APRUEBA";
    return "DESAPRUEBA";
}
```

Esta es una **regla manual para practicar condiciones**: primero comprobamos la nota; si es alta, devolvemos la hoja `APRUEBA` y no consultamos asistencia. Si es baja, consultamos si la asistencia es alta; solo si tampoco lo es devolvemos `DESAPRUEBA`. Los `return` detienen la evaluación al obtener una clase. Los booleanos permiten representar resultados sí/no, no guardan notas numéricas. La regla no ha sido calculada mediante ganancia de información: mostrar el cálculo de entropía por separado no significa que el programa haya entrenado el árbol.

## Paso 5 — Comparar incertidumbre: ganancia de información

```java
double inicial = entropia(3, 1);
double despuesNota = 0.5 * entropia(2, 0) + 0.5 * entropia(1, 1);
System.out.printf("H inicial=%.3f%n", inicial);
System.out.printf("Ganancia nota=%.3f%n", inicial - despuesNota);
```

La entropía inicial mide la incertidumbre **antes de dividir**. `0.5` es el peso de cada grupo porque hay dos registros con nota alta y dos con nota baja, en un conjunto de cuatro. La entropía ponderada posterior es `0.5·0 + 0.5·1 = 0.5`; la ganancia es `0.811 - 0.5 = 0.311` aproximadamente. `printf("%.3f")` presenta tres decimales, sin alterar la precisión interna. Este cálculo ilustra cómo valorar un atributo; para decidir de forma aprendida entre varios atributos necesitaríamos también sus distribuciones y una etapa de construcción del modelo que aquí **no** implementamos.

## Relacionar los métodos con la ejecución real

**Salidas de clasificación.** `clasificar(true,false)` devuelve APRUEBA por la primera condición; `clasificar(false,true)` devuelve APRUEBA por la segunda; `clasificar(false,false)` devuelve DESAPRUEBA. En `System.out.println("alta/baja: " + ...)` la cadena inicial describe el caso de prueba. Si cambiamos el orden de los `if` o sus condiciones, cambia el recorrido lógico de la decisión; esa es la habilidad que se quiere verificar.

## Código completo para comprobar el ejemplo

Después de comprender los fragmentos, consolídalos en un solo archivo llamado **`EJ07_ArbolDecision.java`**. Este es el código final verificable; **no** lo escribas antes de desarrollar y explicar las decisiones anteriores.

```java
public class EJ07_ArbolDecision {
    static double entropia(int positivos, int negativos) {
        int total = positivos + negativos;
        if (total == 0) return 0.0;
        double p = (double) positivos / total;
        double q = (double) negativos / total;
        double a = p == 0 ? 0 : -p * (Math.log(p) / Math.log(2));
        double b = q == 0 ? 0 : -q * (Math.log(q) / Math.log(2));
        return a + b;
    }
    static String clasificar(boolean notaAlta, boolean asistenciaAlta) {
        if (notaAlta) return "APRUEBA";
        if (asistenciaAlta) return "APRUEBA";
        return "DESAPRUEBA";
    }
    public static void main(String[] args) {
        double inicial = entropia(3, 1);
        double despuesNota = 0.5 * entropia(2, 0) + 0.5 * entropia(1, 1);
        System.out.printf("H inicial=%.3f%n", inicial);
        System.out.printf("Ganancia nota=%.3f%n", inicial - despuesNota);
        System.out.println("alta/baja: " + clasificar(true, false));
        System.out.println("baja/alta: " + clasificar(false, true));
        System.out.println("baja/baja: " + clasificar(false, false));
    }
}
```

## Predicción y resultado del programa

Antes de ejecutar, dibuja el estado del árbol o de las condiciones. Explica al compañero qué ocurrirá al alcanzar `null`, cómo regresa la llamada recursiva cuando corresponda y qué salida debe imprimir el método.

**Salida comprobada:**

```text
H inicial=0.811
Ganancia nota=0.311
alta/baja: APRUEBA
baja/alta: APRUEBA
baja/baja: DESAPRUEBA
```

## T07 — Tarea espejo: Cambia una regla y observa cómo cambia la decisión

**Enunciado:** Prueba las cuatro combinaciones de nota alta/baja y asistencia alta/baja. Después cambia la regla para exigir que ambas condiciones sean altas. Diferencia el cálculo de entropía de la regla programada.

**Cómo abordar la modificación:** Reemplaza el cuerpo de `clasificar` por `if (notaAlta && asistenciaAlta) return "APRUEBA"; return "DESAPRUEBA";` y añade la prueba true/true; deja la distribución de entropía intacta.

**Evidencia que entregarás:** archivo `T07_ArbolDecision.java`, dibujo de la estructura inicial y final o tabla de decisiones, salida real, salida que anticipaste y un párrafo que justifique por qué la condición/retorno concreto produce el resultado.

**Criterio para autocorregirte:** no te limites a comparar números; explica qué referencia, visita o condición causa cada cambio.

---

# Cierre de la clase: explica, no recites

Responde sin mirar el código: ¿por qué un `Nodo` necesita referencias a otros `Nodo`? ¿Qué significa `null` en un recorrido, en inserción y en eliminación? ¿Por qué `return n` no equivale a imprimir `n`? ¿En qué instante se visita la raíz durante inorden? ¿Por qué el sucesor del nodo con dos hijos se busca en la rama derecha? ¿Qué diferencia existe entre un BST y las condiciones de un árbol de decisión?

Para demostrar dominio, entrega el diagrama correspondiente, el código que compila, la predicción anterior a la ejecución, la salida de Java y una interpretación que vincule cada decisión con el resultado.
