# Sesión 15 — Toma de decisiones basadas en IA básica

**Curso:** Algoritmo y Estructura de Datos Basado en IA · **Lenguaje:** Java · **Lideratec Academy**

## Propósito de la sesión — texto para comenzar la clase

Imagina que un estudiante entra a una plataforma educativa y solicita una recomendación de cursos. La aplicación conoce su edad, su interés principal y el nivel que declara haber alcanzado. ¿Cómo decide qué curso mostrar? Un programa que responde sin explicar sus criterios resulta difícil de comprobar y mejorar. Hoy construiremos soluciones pequeñas que permitan seguir cada decisión hasta su consecuencia observable. Comenzaremos por un árbol con preguntas y hojas, después ampliaremos las condiciones de edad, interés y nivel. A continuación cambiaremos de problema: un grafo representa conexiones y costos; con una búsqueda heurística intentaremos encontrar una ruta de bajo costo. También recorreremos un grafo social con BFS y DFS, y finalmente utilizaremos antecedentes académicos para producir recomendaciones razonadas.

El énfasis no será copiar una estructura que parece inteligente, sino identificar qué información recibe cada método, por qué necesita cada campo y qué regla explica la salida. Al terminar, podremos contrastar decisiones simbólicas, que dependen de reglas escritas, con aprendizaje automático, que requiere procedimientos distintos para ajustar modelos a partir de datos. La evidencia consistirá en cinco programas pequeños, una salida verificable por ejemplo y una modificación independiente por cada solución.

## Resultado de aprendizaje — lectura sugerida del docente

Al finalizar serás capaz de diseñar un árbol de decisión elemental, ejecutar recomendaciones con entradas distintas, distinguir el costo real de una ruta de la estimación heurística, reconocer conjuntos conectados de usuarios y justificar una sugerencia basada en historial. No bastará con ver un mensaje correcto en la consola: tendrás que señalar la condición o el enlace específico que permitió llegar a ese resultado. Por ejemplo, si se recomienda Java Intermedio a quien ya terminó Java Básico, deberás localizar la regla que identifica ese antecedente, explicar qué ocurriría si no se hubiese completado y comprobar ambas entradas. La misma disciplina se aplicará a la ruta A→D y a las visitas BFS y DFS.

**Criterio de dominio:** mostrar el código compilado, predecir su salida, ejecutar una prueba diferente y explicar por qué cambia —o se mantiene— la decisión.

## Antes de iniciar

**Debes saber:** clases, métodos, variables, `if`, `while`, listas, colas, mapas y nociones de árbol/grafo ya trabajadas en el curso. **Necesitas:** JDK con `javac` y `java` disponibles, editor de texto o IDE Java y una terminal. No se requieren librerías externas ni conexión a servicios de IA; aquí se estudian algoritmos simbólicos implementados localmente.

**Comprobación del entorno:** abre una terminal y ejecuta `javac -version` y `java -version`. Si alguno no se reconoce, verifica la instalación del JDK y la variable PATH de tu equipo antes de continuar. Crea una carpeta `Sesion15` y guarda allí cada archivo con el nombre exacto indicado. Para compilar uno, desde esa carpeta ejecuta `javac NOMBRE.java`; luego `java NOMBRE_SIN_EXTENSION`. Si hay un error `class ... is public, should be declared in a file named ...`, corrige el nombre del archivo para que coincida con la clase pública.

## Organización de 120 minutos

**Apertura y preparación, 15 min.** Reconocer diferencia entre árbol de decisión y BST. **Ejemplos EJ01 y EJ02, 35 min.** Construir y probar recomendaciones por ramas. **EJ03, 25 min.** Rutas, costos y heurística. **EJ04, 20 min.** Recorridos y comunidades. **EJ05, 15 min.** Recomendación por reglas y evidencia explicable. **Cierre, 10 min.** Preguntas de control y asignación de tareas espejo. Las cinco tareas T01–T05 se completan como trabajo autónomo y no se supone que quepan íntegramente dentro de los 120 minutos.

**Alcance:** los árboles de decisión usan preguntas y hojas (no ordenación de valores numéricos). A* se demuestra en un grafo pequeño con costos positivos y heurística consistente; no se afirma que este ejemplo sea un navegador GPS industrial. Un componente conectado no equivale por sí solo a un cluster obtenido mediante aprendizaje automático. No se entrena un modelo de machine learning en esta sesión.


---

# EJ01 — Árbol de decisión con nodos dinámicos

## Objetivo técnico — Qué vamos a hacer y qué aprenderemos

Un recomendador no debe confundir una condición con el curso final. Construiremos una jerarquía de preguntas con nodos internos y hojas, y seguiremos una sola ruta hasta recomendar un curso. Primero reconoceremos qué información requiere el problema y qué responsabilidad le corresponde a cada estructura. Después escribiremos, en el orden indicado, los componentes del programa. Antes de ejecutar anticiparemos una salida, la contrastaremos con Java y finalmente modificaremos una entrada para confirmar qué condición cambia el resultado. Lo importante será poder justificar cada conexión o decisión sin depender de que el programa simplemente compile.

## ¿Qué problema concreto resolveremos?

Distinguir pregunta, rama y hoja en una recomendación según el interés declarado.

**Archivo:** `EJ01_ArbolCursos.java`. **Punto de partida:** crea este archivo vacío en `Sesion15`. El ejemplo se construirá mediante los fragmentos siguientes. Las llaves que cierran la clase principal se añaden al final, según el archivo completo. Los bloques se muestran en el orden en que aparecen en el archivo final.


## Paso 1 — Definir una pieza que represente preguntas y respuestas

**Antes de escribir.** Aún no existe el programa; el objetivo es establecer su primera responsabilidad. Necesitamos incorporar esta parte para que definir una pieza que represente preguntas y respuestas. En el archivo `EJ01_ArbolCursos.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    static class Nodo {
        String texto;
        Nodo si, no;
        Nodo(String texto) { this.texto = texto; }
        boolean esHoja() { return si == null && no == null; }
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** La clase Nodo es necesaria porque cada pregunta debe apuntar a posibles continuaciones. texto guarda una pregunta o un resultado; si y no guardan referencias, no copias. El constructor permite crear cada nodo con su etiqueta. esHoja no usa el valor numérico de un BST: reconoce una decisión final porque no hay hijos.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 2 — Recorrer únicamente la rama que corresponde

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que recorrer únicamente la rama que corresponde. En el archivo `EJ01_ArbolCursos.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    static String recomendar(Nodo actual, boolean interesTecnologia) {
        while (!actual.esHoja()) {
            actual = interesTecnologia ? actual.si : actual.no;
        }
        return actual.texto;
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** recomendar recibe el nodo desde el que empezamos y la preferencia del estudiante. El while continúa solo mientras queden preguntas. El operador condicional elige exactamente una referencia: si cuando la preferencia coincide, no en caso contrario. Al llegar a una hoja, return entrega el nombre del curso; no devuelve una estructura entera.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 3 — Conectar la pregunta a dos hojas y comprobar la ruta

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que conectar la pregunta a dos hojas y comprobar la ruta. En el archivo `EJ01_ArbolCursos.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    public static void main(String[] args) {
        Nodo raiz = new Nodo("¿Te interesa tecnología?");
        raiz.si = new Nodo("Curso Java");
        raiz.no = new Nodo("Curso Gestión");
        boolean tecnologia = true;
        System.out.println("Recomendación: " + recomendar(raiz, tecnologia));
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** main construye primero la raíz, después conecta dos hojas explícitas y finalmente declara la entrada de prueba tecnologia=true. Los puntos .si y .no son enlaces del árbol; el recorrido no elige por orden alfabético ni por valores numéricos. println permite contrastar la salida con la predicción hecha antes de ejecutar.

**Estado después del paso.** Ahora todas las piezas del programa están declaradas. El siguiente paso es anticipar y comprobar el resultado, no agregar código sin objetivo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Archivo completo al terminar EJ01

Este es el estado canónico que debe quedar en `EJ01_ArbolCursos.java`. Los fragmentos previos no son programas independientes; forman este único archivo final.

```java
public class EJ01_ArbolCursos {
    static class Nodo {
        String texto;
        Nodo si, no;
        Nodo(String texto) { this.texto = texto; }
        boolean esHoja() { return si == null && no == null; }
    }
    static String recomendar(Nodo actual, boolean interesTecnologia) {
        while (!actual.esHoja()) {
            actual = interesTecnologia ? actual.si : actual.no;
        }
        return actual.texto;
    }
    public static void main(String[] args) {
        Nodo raiz = new Nodo("¿Te interesa tecnología?");
        raiz.si = new Nodo("Curso Java");
        raiz.no = new Nodo("Curso Gestión");
        boolean tecnologia = true;
        System.out.println("Recomendación: " + recomendar(raiz, tecnologia));
    }
}
```

## Antes de ejecutar: predicción

Si el interés es tecnologia, el recorrido llegará a Curso Java sin visitar la hoja de negocios.

## Ejecutar y validar

Desde la carpeta `Sesion15`, ejecuta:

```bash
javac EJ01_ArbolCursos.java
java EJ01_ArbolCursos
```

**Salida esperada:**

```text
Recomendación: Curso Java
```

**Interpretación:** Un recomendador no debe confundir una condición con el curso final. Construiremos una jerarquía de preguntas con nodos internos y hojas, y seguiremos una sola ruta hasta recomendar un curso. El resultado mostrado debe relacionarse con las condiciones o enlaces que acabas de construir, no únicamente con el nombre del archivo.

**Variación A — cambiar una entrada:** Cambiar la entrada a negocios y comprobar Curso Gestión. Vuelve a compilar y ejecutar; anota la nueva salida y qué rama cambió.

**Variación B — una comprobación adicional:** antes de ejecutar, predice qué ocurre si se repite la entrada inicial después de una prueba distinta; confirma que el algoritmo no conserva decisiones de otra ejecución.

**Error o caso límite controlado:** Dejar sin configurar la rama no de una pregunta provoca una referencia nula al evaluar negocios. **Corrección razonada:** Crear ambas ramas antes de iniciar el recorrido.

**Preguntas para explicar con tus palabras:** ¿qué entradas usa el programa?, ¿qué instrucción selecciona la alternativa?, ¿qué salida esperabas antes de ejecutar?, ¿cómo sabes que el cambio funciona?

## T01 — Tarea espejo de EJ01

**Enunciado.** Añade una segunda prueba con tecnologia=false para recorrer la rama no y validar Curso Gestión sin modificar la estructura original. Trabaja sobre una copia del archivo `EJ01_ArbolCursos.java`. No cambies las firmas ni sustituyas el algoritmo por una solución completamente distinta. **Pista:** identifica la condición o conexión que falta, agrega solamente ese caso y prepara una entrada que lo alcance. **Evidencia:** entrega el archivo modificado, una captura o transcripción de salida y una explicación de dos o tres oraciones que señale la regla activada. **Criterio de validación:** debe poder observarse `Recomendación: Curso Gestión` y deben conservarse los escenarios anteriores pertinentes.


---

# EJ02 — Evaluación de edad, interés y nivel

## Objetivo técnico — Qué vamos a hacer y qué aprenderemos

Una recomendación basada únicamente en interés puede ser inadecuada para el estudiante. Incorporaremos edad, interés y nivel en una secuencia explícita y explicaremos por qué se verifica cada condición antes de emitir la recomendación. Primero reconoceremos qué información requiere el problema y qué responsabilidad le corresponde a cada estructura. Después escribiremos, en el orden indicado, los componentes del programa. Antes de ejecutar anticiparemos una salida, la contrastaremos con Java y finalmente modificaremos una entrada para confirmar qué condición cambia el resultado. Lo importante será poder justificar cada conexión o decisión sin depender de que el programa simplemente compile.

## ¿Qué problema concreto resolveremos?

Evitar recomendar un curso avanzado a alguien que todavía necesita el nivel básico, sin descartar intereses válidos.

**Archivo:** `EJ02_ReglasCursos.java`. **Punto de partida:** crea este archivo vacío en `Sesion15`. El ejemplo se construirá mediante los fragmentos siguientes. Las llaves que cierran la clase principal se añaden al final, según el archivo completo. Los bloques se muestran en el orden en que aparecen en el archivo final.


## Paso 1 — Declarar datos necesarios y el contrato de la recomendación

**Antes de escribir.** Aún no existe el programa; el objetivo es establecer su primera responsabilidad. Necesitamos incorporar esta parte para que declarar datos necesarios y el contrato de la recomendación. En el archivo `EJ02_ReglasCursos.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    static String recomendar(int edad, String interes, String nivel) {
        if (edad < 12) return "Revisar edad mínima";
        if (interes == null || nivel == null) return "Datos incompletos";
        String area = interes.trim().toLowerCase();
        String etapa = nivel.trim().toLowerCase();
```

**Qué hace cada elemento y por qué se ha introducido aquí.** La firma de recomendar recibe tres entradas porque cada una responde a una pregunta distinta. La edad se comprueba primero para evitar clasificar un caso fuera del rango definido para este ejercicio. Las referencias nulas se revisan antes de llamar a trim. trim elimina espacios accidentales y toLowerCase normaliza texto para que Tecnología y tecnologia puedan interpretarse de modo consistente si se escribe sin tilde como en la prueba.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 2 — Decidir por interés y después por nivel

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que decidir por interés y después por nivel. En el archivo `EJ02_ReglasCursos.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
        if (area.equals("tecnologia")) {
            if (etapa.equals("basico")) return "Java Básico";
            if (etapa.equals("intermedio")) return "Java Intermedio";
            if (etapa.equals("avanzado")) return "Java Avanzado";
            return "Nivel no reconocido";
        }
        if (area.equals("negocios")) return "Gestión Inicial";
        if (area.equals("arte")) return "Diseño Digital";
        return "Interés no reconocido";
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** La primera condición selecciona el área tecnología; dentro de esa rama, la segunda selecciona un único nivel. Cada return cierra el recorrido cuando la hoja queda identificada, por lo que no se emiten varias recomendaciones. Las ramas negocios y arte muestran otras hojas y los retornos finales evitan presentar una sugerencia inventada si la entrada no coincide.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 3 — Crear caso de prueba verificable

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que crear caso de prueba verificable. En el archivo `EJ02_ReglasCursos.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    public static void main(String[] args) {
        int edad = 17;
        String interes = "tecnologia";
        String nivel = "basico";
        System.out.println("Curso recomendado: " + recomendar(edad, interes, nivel));
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** En main construimos un perfil concreto y lo enviamos sin alterar al método. Las variables se mantienen separadas para cambiar una sola dimensión por prueba. La concatenación imprime la hoja devuelta y permite verificar la ruta edad válida → tecnología → básico.

**Estado después del paso.** Ahora todas las piezas del programa están declaradas. El siguiente paso es anticipar y comprobar el resultado, no agregar código sin objetivo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Archivo completo al terminar EJ02

Este es el estado canónico que debe quedar en `EJ02_ReglasCursos.java`. Los fragmentos previos no son programas independientes; forman este único archivo final.

```java
public class EJ02_ReglasCursos {
    static String recomendar(int edad, String interes, String nivel) {
        if (edad < 12) return "Revisar edad mínima";
        if (interes == null || nivel == null) return "Datos incompletos";
        String area = interes.trim().toLowerCase();
        String etapa = nivel.trim().toLowerCase();
        if (area.equals("tecnologia")) {
            if (etapa.equals("basico")) return "Java Básico";
            if (etapa.equals("intermedio")) return "Java Intermedio";
            if (etapa.equals("avanzado")) return "Java Avanzado";
            return "Nivel no reconocido";
        }
        if (area.equals("negocios")) return "Gestión Inicial";
        if (area.equals("arte")) return "Diseño Digital";
        return "Interés no reconocido";
    }
    public static void main(String[] args) {
        int edad = 17;
        String interes = "tecnologia";
        String nivel = "basico";
        System.out.println("Curso recomendado: " + recomendar(edad, interes, nivel));
    }
}
```

## Antes de ejecutar: predicción

Con edad 17, interés tecnologia y nivel basico se obtiene Java Básico; si el nivel pasa a avanzado el resultado es Java Avanzado.

## Ejecutar y validar

Desde la carpeta `Sesion15`, ejecuta:

```bash
javac EJ02_ReglasCursos.java
java EJ02_ReglasCursos
```

**Salida esperada:**

```text
Curso recomendado: Java Básico
```

**Interpretación:** Una recomendación basada únicamente en interés puede ser inadecuada para el estudiante. Incorporaremos edad, interés y nivel en una secuencia explícita y explicaremos por qué se verifica cada condición antes de emitir la recomendación. El resultado mostrado debe relacionarse con las condiciones o enlaces que acabas de construir, no únicamente con el nombre del archivo.

**Variación A — cambiar una entrada:** Cambiar nivel a avanzado y explicar la hoja distinta. Vuelve a compilar y ejecutar; anota la nueva salida y qué rama cambió.

**Variación B — una comprobación adicional:** antes de ejecutar, predice qué ocurre si se repite la entrada inicial después de una prueba distinta; confirma que el algoritmo no conserva decisiones de otra ejecución.

**Error o caso límite controlado:** Usar == para comparar cadenas puede dar resultados distintos de lo esperado. **Corrección razonada:** Comparar cadenas mediante equalsIgnoreCase y validar entradas antes de decidir.

**Preguntas para explicar con tus palabras:** ¿qué entradas usa el programa?, ¿qué instrucción selecciona la alternativa?, ¿qué salida esperabas antes de ejecutar?, ¿cómo sabes que el cambio funciona?

## T02 — Tarea espejo de EJ02

**Enunciado.** Agregar una recomendación para interés negocios cuando nivel es avanzado: Gestión Avanzada; mantener el resto. Trabaja sobre una copia del archivo `EJ02_ReglasCursos.java`. No cambies las firmas ni sustituyas el algoritmo por una solución completamente distinta. **Pista:** identifica la condición o conexión que falta, agrega solamente ese caso y prepara una entrada que lo alcance. **Evidencia:** entrega el archivo modificado, una captura o transcripción de salida y una explicación de dos o tres oraciones que señale la regla activada. **Criterio de validación:** debe poder observarse `Curso recomendado: Gestión Avanzada` y deben conservarse los escenarios anteriores pertinentes.


---

# EJ03 — Ruta mínima con búsqueda heurística A*

## Objetivo técnico — Qué vamos a hacer y qué aprenderemos

Un mapa tiene varias rutas con costos distintos. Usaremos un grafo ponderado sencillo y una cola de prioridad para priorizar el siguiente nodo según el costo acumulado y una estimación restante; comprobaremos la ruta obtenida. Primero reconoceremos qué información requiere el problema y qué responsabilidad le corresponde a cada estructura. Después escribiremos, en el orden indicado, los componentes del programa. Antes de ejecutar anticiparemos una salida, la contrastaremos con Java y finalmente modificaremos una entrada para confirmar qué condición cambia el resultado. Lo importante será poder justificar cada conexión o decisión sin depender de que el programa simplemente compile.

## ¿Qué problema concreto resolveremos?

Encontrar el recorrido menos costoso desde A hasta D sin elegir automáticamente la primera arista disponible.

**Archivo:** `EJ03_AEstrella.java`. **Punto de partida:** crea este archivo vacío en `Sesion15`. El ejemplo se construirá mediante los fragmentos siguientes. Las llaves que cierran la clase principal se añaden al final, según el archivo completo. Los bloques se muestran en el orden en que aparecen en el archivo final.


## Paso 1 — Importar las estructuras y representar cada arista

**Antes de escribir.** Aún no existe el programa; el objetivo es establecer su primera responsabilidad. Necesitamos incorporar esta parte para que importar las estructuras y representar cada arista. En el archivo `EJ03_AEstrella.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
import java.util.*;
public class EJ03_AEstrella {
    static class Arista {
        String destino; int costo;
        Arista(String destino, int costo) { this.destino = destino; this.costo = costo; }
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** import java.util.* habilita Map, List, ArrayList, PriorityQueue y colecciones que mantendrán el grafo y las búsquedas. Arista contiene el nodo de destino y el costo de cruzar ese enlace: dos valores que deben viajar juntos. El constructor asegura que cada arista se cree con ambos datos.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 2 — Representar el estado pendiente de exploración

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que representar el estado pendiente de exploración. En el archivo `EJ03_AEstrella.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    static class Estado {
        String nodo; int g; int f;
        Estado(String nodo, int g, int f) {
            this.nodo = nodo; this.g = g; this.f = f;
        }
    }
    static void agregar(Map<String, List<Arista>> grafo, String desde, String hasta, int costo) {
        grafo.get(desde).add(new Arista(hasta, costo));
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** Estado representa una candidatura para expandir: nodo es la ubicación actual, g es el costo acumulado real y f=g+h es el criterio de prioridad. No es una arista; es un registro de búsqueda. agregar registra una transición dirigida dentro de la lista del nodo origen: primero debe existir esa lista en el mapa.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 3 — Implementar selección por f y registrar el camino

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que implementar selección por f y registrar el camino. En el archivo `EJ03_AEstrella.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    static String buscar(Map<String, List<Arista>> grafo, Map<String, Integer> h,
                         String inicio, String meta) {
        PriorityQueue<Estado> abiertos = new PriorityQueue<>(Comparator.comparingInt(e -> e.f));
        Map<String, Integer> mejor = new HashMap<>();
        Map<String, String> padre = new HashMap<>();
        abiertos.add(new Estado(inicio, 0, h.get(inicio)));
        mejor.put(inicio, 0);
        while (!abiertos.isEmpty()) {
            Estado actual = abiertos.poll();
            if (actual.g != mejor.get(actual.nodo)) continue;
            if (actual.nodo.equals(meta)) {
                LinkedList<String> ruta = new LinkedList<>();
                for (String x = meta; x != null; x = padre.get(x)) ruta.addFirst(x);
                return "Ruta: " + String.join(" -> ", ruta) + " | costo: " + actual.g;
            }
            for (Arista arista : grafo.get(actual.nodo)) {
                int nuevo = actual.g + arista.costo;
                if (nuevo < mejor.getOrDefault(arista.destino, Integer.MAX_VALUE)) {
                    mejor.put(arista.destino, nuevo);
                    padre.put(arista.destino, actual.nodo);
                    abiertos.add(new Estado(arista.destino, nuevo, nuevo + h.get(arista.destino)));
                }
            }
        }
        return "No existe ruta";
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** La PriorityQueue extrae el Estado con menor f, calculado como g+h. mejor almacena la menor distancia conocida para cada nodo, evitando conservar estados antiguos peores. padre recuerda desde dónde se llegó cuando mejora un costo. poll extrae una candidatura; si ya existe una mejor, continue la descarta. Al encontrar la meta reconstruimos hacia atrás usando padre y addFirst invierte ese orden para imprimir origen→destino. En cada arista sumamos el costo real al g anterior y solo actualizamos si existe mejora. La heurística influye en la prioridad, pero no se suma al costo real registrado. Aquí las aristas tienen costos positivos y se emplea una heurística consistente.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 4 — Construir mapa pequeño y ejecutar

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que construir mapa pequeño y ejecutar. En el archivo `EJ03_AEstrella.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    public static void main(String[] args) {
        Map<String, List<Arista>> grafo = new HashMap<>();
        for (String n : Arrays.asList("A", "B", "C", "D")) grafo.put(n, new ArrayList<>());
        agregar(grafo, "A", "B", 1);
        agregar(grafo, "A", "D", 9);
        agregar(grafo, "B", "C", 2);
        agregar(grafo, "C", "D", 1);
        Map<String, Integer> h = new HashMap<>();
        h.put("A", 3); h.put("B", 2); h.put("C", 1); h.put("D", 0);
        System.out.println(buscar(grafo, h, "A", "D"));
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** El mapa asigna una lista de salidas a cada nodo, incluso D, que no tiene salidas. Las llamadas agregar representan exactamente cuatro conexiones dirigidas con costos explícitos. h estima la distancia restante hasta D y vale cero en la meta. La última instrucción muestra el camino elegido junto con g, no con f.

**Estado después del paso.** Ahora todas las piezas del programa están declaradas. El siguiente paso es anticipar y comprobar el resultado, no agregar código sin objetivo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Archivo completo al terminar EJ03

Este es el estado canónico que debe quedar en `EJ03_AEstrella.java`. Los fragmentos previos no son programas independientes; forman este único archivo final.

```java
import java.util.*;
public class EJ03_AEstrella {
    static class Arista {
        String destino; int costo;
        Arista(String destino, int costo) { this.destino = destino; this.costo = costo; }
    }
    static class Estado {
        String nodo; int g; int f;
        Estado(String nodo, int g, int f) {
            this.nodo = nodo; this.g = g; this.f = f;
        }
    }
    static void agregar(Map<String, List<Arista>> grafo, String desde, String hasta, int costo) {
        grafo.get(desde).add(new Arista(hasta, costo));
    }
    static String buscar(Map<String, List<Arista>> grafo, Map<String, Integer> h,
                         String inicio, String meta) {
        PriorityQueue<Estado> abiertos = new PriorityQueue<>(Comparator.comparingInt(e -> e.f));
        Map<String, Integer> mejor = new HashMap<>();
        Map<String, String> padre = new HashMap<>();
        abiertos.add(new Estado(inicio, 0, h.get(inicio)));
        mejor.put(inicio, 0);
        while (!abiertos.isEmpty()) {
            Estado actual = abiertos.poll();
            if (actual.g != mejor.get(actual.nodo)) continue;
            if (actual.nodo.equals(meta)) {
                LinkedList<String> ruta = new LinkedList<>();
                for (String x = meta; x != null; x = padre.get(x)) ruta.addFirst(x);
                return "Ruta: " + String.join(" -> ", ruta) + " | costo: " + actual.g;
            }
            for (Arista arista : grafo.get(actual.nodo)) {
                int nuevo = actual.g + arista.costo;
                if (nuevo < mejor.getOrDefault(arista.destino, Integer.MAX_VALUE)) {
                    mejor.put(arista.destino, nuevo);
                    padre.put(arista.destino, actual.nodo);
                    abiertos.add(new Estado(arista.destino, nuevo, nuevo + h.get(arista.destino)));
                }
            }
        }
        return "No existe ruta";
    }
    public static void main(String[] args) {
        Map<String, List<Arista>> grafo = new HashMap<>();
        for (String n : Arrays.asList("A", "B", "C", "D")) grafo.put(n, new ArrayList<>());
        agregar(grafo, "A", "B", 1);
        agregar(grafo, "A", "D", 9);
        agregar(grafo, "B", "C", 2);
        agregar(grafo, "C", "D", 1);
        Map<String, Integer> h = new HashMap<>();
        h.put("A", 3); h.put("B", 2); h.put("C", 1); h.put("D", 0);
        System.out.println(buscar(grafo, h, "A", "D"));
    }
}
```

## Antes de ejecutar: predicción

A→B cuesta 1, B→C cuesta 2 y C→D cuesta 1: total 4, menos que A→D de costo 9.

## Ejecutar y validar

Desde la carpeta `Sesion15`, ejecuta:

```bash
javac EJ03_AEstrella.java
java EJ03_AEstrella
```

**Salida esperada:**

```text
Ruta: A -> B -> C -> D | costo: 4
```

**Interpretación:** Un mapa tiene varias rutas con costos distintos. Usaremos un grafo ponderado sencillo y una cola de prioridad para priorizar el siguiente nodo según el costo acumulado y una estimación restante; comprobaremos la ruta obtenida. El resultado mostrado debe relacionarse con las condiciones o enlaces que acabas de construir, no únicamente con el nombre del archivo.

**Variación A — cambiar una entrada:** Cambiar la heurística a cero: el algoritmo conserva la ruta de menor costo en este grafo y se comporta como Dijkstra. Vuelve a compilar y ejecutar; anota la nueva salida y qué rama cambió.

**Variación B — una comprobación adicional:** antes de ejecutar, predice qué ocurre si se repite la entrada inicial después de una prueba distinta; confirma que el algoritmo no conserva decisiones de otra ejecución.

**Error o caso límite controlado:** Una heurística que sobreestima puede perder la garantía de encontrar la ruta óptima. **Corrección razonada:** Usar h=0 para todas las posiciones o una estimación admisible respaldada por el mapa.

**Preguntas para explicar con tus palabras:** ¿qué entradas usa el programa?, ¿qué instrucción selecciona la alternativa?, ¿qué salida esperabas antes de ejecutar?, ¿cómo sabes que el cambio funciona?

## T03 — Tarea espejo de EJ03

**Enunciado.** Incorporar la arista directa A-D de costo 3 y comprobar que la ruta óptima cambia a A -> D, costo 3. Trabaja sobre una copia del archivo `EJ03_AEstrella.java`. No cambies las firmas ni sustituyas el algoritmo por una solución completamente distinta. **Pista:** identifica la condición o conexión que falta, agrega solamente ese caso y prepara una entrada que lo alcance. **Evidencia:** entrega el archivo modificado, una captura o transcripción de salida y una explicación de dos o tres oraciones que señale la regla activada. **Criterio de validación:** debe poder observarse `Ruta: A -> D | costo: 3` y deben conservarse los escenarios anteriores pertinentes.


---

# EJ04 — Grafo social: BFS, DFS y componentes

## Objetivo técnico — Qué vamos a hacer y qué aprenderemos

Una red social no se modela adecuadamente como una lista lineal: cada persona puede tener varias amistades. Construiremos un grafo no dirigido, recorreremos sus conexiones con BFS y DFS y contaremos grupos desconectados. Primero reconoceremos qué información requiere el problema y qué responsabilidad le corresponde a cada estructura. Después escribiremos, en el orden indicado, los componentes del programa. Antes de ejecutar anticiparemos una salida, la contrastaremos con Java y finalmente modificaremos una entrada para confirmar qué condición cambia el resultado. Lo importante será poder justificar cada conexión o decisión sin depender de que el programa simplemente compile.

## ¿Qué problema concreto resolveremos?

Identificar quién es alcanzable desde Ana y cuántas comunidades conectadas hay en una red pequeña.

**Archivo:** `EJ04_GrafoSocial.java`. **Punto de partida:** crea este archivo vacío en `Sesion15`. El ejemplo se construirá mediante los fragmentos siguientes. Las llaves que cierran la clase principal se añaden al final, según el archivo completo. Los bloques se muestran en el orden en que aparecen en el archivo final.


## Paso 1 — Definir la red y agregar amistades en ambos sentidos

**Antes de escribir.** Aún no existe el programa; el objetivo es establecer su primera responsabilidad. Necesitamos incorporar esta parte para que definir la red y agregar amistades en ambos sentidos. En el archivo `EJ04_GrafoSocial.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
import java.util.*;
public class EJ04_GrafoSocial {
    static Map<String, List<String>> red = new LinkedHashMap<>();
    static void usuario(String nombre) { red.put(nombre, new ArrayList<>()); }
    static void amistad(String a, String b) {
        red.get(a).add(b);
        red.get(b).add(a);
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** La variable red relaciona cada usuario con una lista de vecinos; LinkedHashMap mantiene el orden de inserción para que la traza sea reproducible. usuario crea la lista vacía antes de conectarla. amistad agrega dos aristas dirigidas recíprocas para representar una amistad no dirigida: si se omitiera la segunda, la red tendría una relación unilateral que no coincide con el caso.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 2 — Explorar por capas mediante BFS

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que explorar por capas mediante bfs. En el archivo `EJ04_GrafoSocial.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    static List<String> bfs(String inicio) {
        List<String> orden = new ArrayList<>();
        Set<String> vistos = new HashSet<>();
        Queue<String> cola = new ArrayDeque<>();
        vistos.add(inicio); cola.add(inicio);
        while (!cola.isEmpty()) {
            String actual = cola.remove(); orden.add(actual);
            for (String vecino : red.get(actual)) {
                if (vistos.add(vecino)) cola.add(vecino);
            }
        }
        return orden;
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** BFS necesita una cola FIFO porque primero procesa los vecinos descubiertos antes que los siguientes niveles. vistos evita que Ana y Beto se agreguen indefinidamente entre sí; HashSet.add devuelve true solo si el usuario todavía no estaba registrado. Al retirar un usuario, lo añadimos al orden observable y encolamos únicamente vecinos nuevos.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 3 — Recorrer en profundidad y contar componentes

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que recorrer en profundidad y contar componentes. En el archivo `EJ04_GrafoSocial.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    static void dfs(String actual, Set<String> vistos, List<String> orden) {
        if (!vistos.add(actual)) return;
        orden.add(actual);
        for (String vecino : red.get(actual)) dfs(vecino, vistos, orden);
    }
    static int componentes() {
        Set<String> vistos = new HashSet<>();
        int grupos = 0;
        for (String persona : red.keySet()) {
            if (!vistos.contains(persona)) {
                grupos++;
                dfs(persona, vistos, new ArrayList<>());
            }
        }
        return grupos;
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** DFS primero marca la persona actual y avanza recursivamente a sus vecinos antes de retroceder. El if inicial evita repetir una visita y detiene el ciclo. componentes recorre todas las claves del mapa: cada usuario no visitado inaugura un grupo nuevo y su DFS marca todos los miembros accesibles. Contamos grupos conectados; no estamos aplicando una técnica de clustering estadístico.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 4 — Preparar las amistades y comparar recorridos

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que preparar las amistades y comparar recorridos. En el archivo `EJ04_GrafoSocial.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    public static void main(String[] args) {
        for (String n : Arrays.asList("Ana", "Beto", "Carla", "Diego", "Eva")) usuario(n);
        amistad("Ana", "Beto");
        amistad("Ana", "Carla");
        amistad("Beto", "Diego");
        System.out.println("BFS desde Ana: " + bfs("Ana"));
        List<String> profundidad = new ArrayList<>();
        dfs("Ana", new HashSet<>(), profundidad);
        System.out.println("DFS desde Ana: " + profundidad);
        System.out.println("Componentes: " + componentes());
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** Registramos cinco personas y tres relaciones, dejando a Eva aislada para que existan exactamente dos componentes. El primer println permite observar el orden por capas. Después creamos un registro independiente para DFS y lo imprimimos: ambos llegan al mismo conjunto conectado, aunque el orden cambia. El último println cuenta también a Eva como un grupo propio.

**Estado después del paso.** Ahora todas las piezas del programa están declaradas. El siguiente paso es anticipar y comprobar el resultado, no agregar código sin objetivo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Archivo completo al terminar EJ04

Este es el estado canónico que debe quedar en `EJ04_GrafoSocial.java`. Los fragmentos previos no son programas independientes; forman este único archivo final.

```java
import java.util.*;
public class EJ04_GrafoSocial {
    static Map<String, List<String>> red = new LinkedHashMap<>();
    static void usuario(String nombre) { red.put(nombre, new ArrayList<>()); }
    static void amistad(String a, String b) {
        red.get(a).add(b);
        red.get(b).add(a);
    }
    static List<String> bfs(String inicio) {
        List<String> orden = new ArrayList<>();
        Set<String> vistos = new HashSet<>();
        Queue<String> cola = new ArrayDeque<>();
        vistos.add(inicio); cola.add(inicio);
        while (!cola.isEmpty()) {
            String actual = cola.remove(); orden.add(actual);
            for (String vecino : red.get(actual)) {
                if (vistos.add(vecino)) cola.add(vecino);
            }
        }
        return orden;
    }
    static void dfs(String actual, Set<String> vistos, List<String> orden) {
        if (!vistos.add(actual)) return;
        orden.add(actual);
        for (String vecino : red.get(actual)) dfs(vecino, vistos, orden);
    }
    static int componentes() {
        Set<String> vistos = new HashSet<>();
        int grupos = 0;
        for (String persona : red.keySet()) {
            if (!vistos.contains(persona)) {
                grupos++;
                dfs(persona, vistos, new ArrayList<>());
            }
        }
        return grupos;
    }
    public static void main(String[] args) {
        for (String n : Arrays.asList("Ana", "Beto", "Carla", "Diego", "Eva")) usuario(n);
        amistad("Ana", "Beto");
        amistad("Ana", "Carla");
        amistad("Beto", "Diego");
        System.out.println("BFS desde Ana: " + bfs("Ana"));
        List<String> profundidad = new ArrayList<>();
        dfs("Ana", new HashSet<>(), profundidad);
        System.out.println("DFS desde Ana: " + profundidad);
        System.out.println("Componentes: " + componentes());
    }
}
```

## Antes de ejecutar: predicción

Ana alcanza a Beto, Carla y Diego, pero no a Eva, que está en otro componente.

## Ejecutar y validar

Desde la carpeta `Sesion15`, ejecuta:

```bash
javac EJ04_GrafoSocial.java
java EJ04_GrafoSocial
```

**Salida esperada:**

```text
BFS desde Ana: [Ana, Beto, Carla, Diego]
DFS desde Ana: [Ana, Beto, Diego, Carla]
Componentes: 2
```

**Interpretación:** Una red social no se modela adecuadamente como una lista lineal: cada persona puede tener varias amistades. Construiremos un grafo no dirigido, recorreremos sus conexiones con BFS y DFS y contaremos grupos desconectados. El resultado mostrado debe relacionarse con las condiciones o enlaces que acabas de construir, no únicamente con el nombre del archivo.

**Variación A — cambiar una entrada:** Agregar una amistad Diego-Eva y comprobar que ahora hay un solo componente. Vuelve a compilar y ejecutar; anota la nueva salida y qué rama cambió.

**Variación B — una comprobación adicional:** antes de ejecutar, predice qué ocurre si se repite la entrada inicial después de una prueba distinta; confirma que el algoritmo no conserva decisiones de otra ejecución.

**Error o caso límite controlado:** Si no se registran visitados, los enlaces bidireccionales producen ciclos de visitas. **Corrección razonada:** Marcar cada persona visitada antes de encolarla o recorrerla recursivamente.

**Preguntas para explicar con tus palabras:** ¿qué entradas usa el programa?, ¿qué instrucción selecciona la alternativa?, ¿qué salida esperabas antes de ejecutar?, ¿cómo sabes que el cambio funciona?

## T04 — Tarea espejo de EJ04

**Enunciado.** Agregar la amistad Diego-Eva para unir los grupos; comprobar que componentes pasa de 2 a 1. Trabaja sobre una copia del archivo `EJ04_GrafoSocial.java`. No cambies las firmas ni sustituyas el algoritmo por una solución completamente distinta. **Pista:** identifica la condición o conexión que falta, agrega solamente ese caso y prepara una entrada que lo alcance. **Evidencia:** entrega el archivo modificado, una captura o transcripción de salida y una explicación de dos o tres oraciones que señale la regla activada. **Criterio de validación:** debe poder observarse `Componentes: 1` y deben conservarse los escenarios anteriores pertinentes.


---

# EJ05 — Recomendador por reglas e historial

## Objetivo técnico — Qué vamos a hacer y qué aprenderemos

Un sistema real puede tener información sobre el curso completado previamente. Usaremos reglas explícitas e historial para evitar sugerir el mismo curso y compararemos el alcance de esta IA simbólica frente a un sistema que aprende automáticamente de datos. Primero reconoceremos qué información requiere el problema y qué responsabilidad le corresponde a cada estructura. Después escribiremos, en el orden indicado, los componentes del programa. Antes de ejecutar anticiparemos una salida, la contrastaremos con Java y finalmente modificaremos una entrada para confirmar qué condición cambia el resultado. Lo importante será poder justificar cada conexión o decisión sin depender de que el programa simplemente compile.

## ¿Qué problema concreto resolveremos?

Recomendar el siguiente curso sin repetir uno que el estudiante ya aprobó.

**Archivo:** `EJ05_RecomendadorHistorial.java`. **Punto de partida:** crea este archivo vacío en `Sesion15`. El ejemplo se construirá mediante los fragmentos siguientes. Las llaves que cierran la clase principal se añaden al final, según el archivo completo. Los bloques se muestran en el orden en que aparecen en el archivo final.


## Paso 1 — Definir el formato explícito de una recomendación

**Antes de escribir.** Aún no existe el programa; el objetivo es establecer su primera responsabilidad. Necesitamos incorporar esta parte para que definir el formato explícito de una recomendación. En el archivo `EJ05_RecomendadorHistorial.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
public class EJ05_RecomendadorHistorial {
    static class Resultado {
        String curso; String motivo;
        Resultado(String curso, String motivo) {
            this.curso = curso; this.motivo = motivo;
        }
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** La clase Resultado reúne la decisión y su explicación. Un String único solo mostraría el curso; con dos campos podemos auditar por qué se produjo esa recomendación. El constructor recibe ambos valores al mismo tiempo, lo que impide olvidar el motivo al crear el resultado.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 2 — Introducir reglas basadas en historial real

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que introducir reglas basadas en historial real. En el archivo `EJ05_RecomendadorHistorial.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    static Resultado recomendar(String interes, String completado) {
        if (interes == null || completado == null) {
            return new Resultado("Sin sugerencia", "faltan datos");
        }
        if (interes.equalsIgnoreCase("tecnologia")) {
            if (completado.equalsIgnoreCase("Java Básico")) {
                return new Resultado("Java Intermedio", "completó Java Básico");
            }
            return new Resultado("Java Básico", "aún no registra Java Básico");
        }
        return new Resultado("Curso de orientación", "interés fuera del itinerario Java");
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** Primero evitamos operar sobre datos nulos. equalsIgnoreCase permite reconocer el interés sin exigir idénticas mayúsculas. La regla anidada comprueba si Java Básico ya aparece como completado y, solo entonces, propone Java Intermedio. Si no existe ese antecedente, sugiere la entrada básica. La rama final comunica el alcance limitado de las reglas: no inventamos cursos para cualquier interés.

**Estado después del paso.** Ya se dispone de la pieza estructural inicial, pero todavía no se ha demostrado el comportamiento completo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Paso 3 — Mostrar recomendación y evidencia explicable

**Antes de escribir.** Ya existe el bloque anterior; no lo borres, porque contiene los nombres y estructuras que ahora vamos a usar. Necesitamos incorporar esta parte para que mostrar recomendación y evidencia explicable. En el archivo `EJ05_RecomendadorHistorial.java`, sitúa el fragmento después del bloque anterior, dentro de la clase donde corresponda.

**Escribe ahora:**

```java
    public static void main(String[] args) {
        Resultado r = recomendar("tecnologia", "Java Básico");
        System.out.println("Sugerencia: " + r.curso);
        System.out.println("Motivo: " + r.motivo);
    }
```

**Qué hace cada elemento y por qué se ha introducido aquí.** El perfil de prueba contiene una preferencia y un antecedente concreto. Guardamos el retorno en r para consultar sus dos campos sin recalcular reglas. Las dos salidas permiten comprobar tanto la sugerencia como el criterio que la originó, una ventaja de reglas simbólicas explícitas.

**Estado después del paso.** Ahora todas las piezas del programa están declaradas. El siguiente paso es anticipar y comprobar el resultado, no agregar código sin objetivo. **Comprobación:** localiza en el fragmento cada variable, condición o llamada mencionada en la explicación y di qué valor, referencia o responsabilidad representa.


## Archivo completo al terminar EJ05

Este es el estado canónico que debe quedar en `EJ05_RecomendadorHistorial.java`. Los fragmentos previos no son programas independientes; forman este único archivo final.

```java
public class EJ05_RecomendadorHistorial {
    static class Resultado {
        String curso; String motivo;
        Resultado(String curso, String motivo) {
            this.curso = curso; this.motivo = motivo;
        }
    }
    static Resultado recomendar(String interes, String completado) {
        if (interes == null || completado == null) {
            return new Resultado("Sin sugerencia", "faltan datos");
        }
        if (interes.equalsIgnoreCase("tecnologia")) {
            if (completado.equalsIgnoreCase("Java Básico")) {
                return new Resultado("Java Intermedio", "completó Java Básico");
            }
            return new Resultado("Java Básico", "aún no registra Java Básico");
        }
        return new Resultado("Curso de orientación", "interés fuera del itinerario Java");
    }
    public static void main(String[] args) {
        Resultado r = recomendar("tecnologia", "Java Básico");
        System.out.println("Sugerencia: " + r.curso);
        System.out.println("Motivo: " + r.motivo);
    }
}
```

## Antes de ejecutar: predicción

Si la persona estudia tecnología y terminó Java Básico, debe recibir Java Intermedio; una persona sin historial recibirá Java Básico.

## Ejecutar y validar

Desde la carpeta `Sesion15`, ejecuta:

```bash
javac EJ05_RecomendadorHistorial.java
java EJ05_RecomendadorHistorial
```

**Salida esperada:**

```text
Sugerencia: Java Intermedio
Motivo: completó Java Básico
```

**Interpretación:** Un sistema real puede tener información sobre el curso completado previamente. Usaremos reglas explícitas e historial para evitar sugerir el mismo curso y compararemos el alcance de esta IA simbólica frente a un sistema que aprende automáticamente de datos. El resultado mostrado debe relacionarse con las condiciones o enlaces que acabas de construir, no únicamente con el nombre del archivo.

**Variación A — cambiar una entrada:** Cambiar la entrada historial a Java Intermedio y comprobar la recomendación de Java Avanzado. Vuelve a compilar y ejecutar; anota la nueva salida y qué rama cambió.

**Variación B — una comprobación adicional:** antes de ejecutar, predice qué ocurre si se repite la entrada inicial después de una prueba distinta; confirma que el algoritmo no conserva decisiones de otra ejecución.

**Error o caso límite controlado:** Confundir una regla programada manualmente con aprendizaje automático. **Corrección razonada:** Explicar que las reglas no se ajustan por sí solas a datos nuevos; para aprender deben incorporarse mecanismos de entrenamiento distintos.

**Preguntas para explicar con tus palabras:** ¿qué entradas usa el programa?, ¿qué instrucción selecciona la alternativa?, ¿qué salida esperabas antes de ejecutar?, ¿cómo sabes que el cambio funciona?

## T05 — Tarea espejo de EJ05

**Enunciado.** Añadir una regla que, cuando historial es Java Intermedio, recomiende Java Avanzado con un motivo explícito. Trabaja sobre una copia del archivo `EJ05_RecomendadorHistorial.java`. No cambies las firmas ni sustituyas el algoritmo por una solución completamente distinta. **Pista:** identifica la condición o conexión que falta, agrega solamente ese caso y prepara una entrada que lo alcance. **Evidencia:** entrega el archivo modificado, una captura o transcripción de salida y una explicación de dos o tres oraciones que señale la regla activada. **Criterio de validación:** debe poder observarse `Sugerencia: Java Avanzado` y deben conservarse los escenarios anteriores pertinentes.


---

# Cierre de la sesión: interpretación y pensamiento crítico

El árbol de decisión representa preguntas y resultados de manera interpretable; no es un árbol binario de búsqueda ordenado por claves. A* combina costo real `g(n)` con estimación `h(n)` para decidir qué nodo explorar; su calidad depende de la heurística. BFS y DFS examinan relaciones en grafos, pero el orden de visita depende de cómo se incorporaron los vecinos. El recomendador simbólico explica reglas escritas y no aprende automáticamente de casos nuevos. Compara estas fortalezas con los problemas de mantenimiento de reglas, incertidumbre y escalado que pueden aparecer al crecer las entradas. Como evaluación final, elige una de tus tareas T01–T05, muestra el antes/después y explica la consecuencia de una sola modificación.
