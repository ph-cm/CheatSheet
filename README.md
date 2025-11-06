# CheatSheet

## Start
````Java
public class Hello {
  //main method
  public static ovid main(String[] args) {
      //Output: Hello World
      System.out.println("Hello World");
  }
}
````

Compiling and running
 - $ javac Hello.java
 - java Hello
Hello World

## Variables

````Java
int num = 5;
float floatNum = 5.99f;
char letter = 'D';
boolean bool = true;
String name = "Pedro";
````

## Primitive Data Type

| Tipo de Dado | Tamanho | Valor Padrão | Faixa de Valores            |
|---------------|----------|---------------|-----------------------------|
| `byte`        | 1 byte   | 0             | -128 a 127                 |
| `short`       | 2 bytes  | 0             | -2¹⁵ a 2¹⁵ - 1             |
| `int`         | 4 bytes  | 0             | -2³¹ a 2³¹ - 1             |
| `long`        | 8 bytes  | 0             | -2⁶³ a 2⁶³ - 1             |
| `float`       | 4 bytes  | 0.0f          | N/A                        |
| `double`      | 8 bytes  | 0.0d          | N/A                        |
| `char`        | 2 bytes  | `\u0000`      | 0 a 65.535                 |
| `boolean`     | N/A      | `false`       | `true` / `false`           |


## Strings

 ````Java
String first = "Pedro";
String last = "Henrique";
String name = first + " " + last;
System.out.println(name);
````
## Loops

````Java
String word = "Pedro";
for (char c: word.toCharArray()) {
  System.out.println(c + "-");
}
// P-e-d-r-o
````

## Array

````Java
char[] chars = new char[10];
chars[0] = 'a';
chars[1] = 'b';

String[] letters = {"A", "B", "C"};
int[] myList = {100, 200};
boolean[] answers = {true, false};
````

## Swap

````Java
int a= 1;
int b = 2;

intt temp = a;
a = b;
b = temp;
System.out.println(a + " " + b);
````

## Type Casting

````Java
// Widening
// byte<short<int<long<float<double
int i = 10;
long l = i;               // 10

// Narrowing 
double d = 10.02;
long l = (long)d;         // 10

String.valueOf(10);       // "10"
Integer.parseInt("10");   // 10
Double.parseDouble("10"); // 10.0
````

## Conditionals

````Java
int j = 10;

if (j == 10) {
  System.out.println("I get printed");
} else if (j > 10) {
  System.out.println("I don't");
} else {
  System.out.println("I also don't");
}
````

## User Input

````Java
Scanner in = new Scanner(System.in);
String str = in.nextLine();
System.out.println(str);

int num = in.nextInt();
System.out.println(num);
````

## Strings Java

````
String str1 = "value"; 
String str2 = new String("value");
String str3 = String.valueOf(123);


String s = 3 + "str" + 3;     // 3str3
String s = 3 + 3 + "str";     // 6str
String s = "3" + 3 + "str";   // 33str
String s = "3" + "3" + "23";  // 3323
String s = "" + 3 + 3 + "23"; // 3323
String s = 3 + 3 + 23;        // 29
````
### StringBuilder

````
StringBuilder sb = new StringBuilder(10);

┌───┬───┬───┬───┬───┬───┬───┬───┬───┐
|   |   |   |   |   |   |   |   |   |
└───┴───┴───┴───┴───┴───┴───┴───┴───┘
0   1   2   3   4   5   6   7   8   9

sb.append("QuickRef");

┌───┬───┬───┬───┬───┬───┬───┬───┬───┐
| Q | u | i | c | k | R | e | f |   |
└───┴───┴───┴───┴───┴───┴───┴───┴───┘
0   1   2   3   4   5   6   7   8   9

sb.delete(5,9);

┌───┬───┬───┬───┬───┬───┬───┬───┬───┐
| Q | u | i | c | k |   |   |   |   |
└───┴───┴───┴───┴───┴───┴───┴───┴───┘
0   1   2   3   4   5   6   7   8   9

sb.insert(0, "My");

┌───┬───┬───┬───┬───┬───┬───┬───┬───┐
| M | y |   | Q | u | i | c | k |   |
└───┴───┴───┴───┴───┴───┴───┴───┴───┘
0   1   2   3   4   5   6   7   8   9

sb.append("!");

┌───┬───┬───┬───┬───┬───┬───┬───┬───┐
| M | y |   | Q | u | i | c | k | ! |
└───┴───┴───┴───┴───┴───┴───┴───┴───┘
0   1   2   3   4   5   6   7   8   9

````

### Comparison

````
String s1 = new String("QuickRef"); 
String s2 = new String("QuickRef"); 

s1 == s2          // false
s1.equals(s2)     // true

"AB".equalsIgnoreCase("ab")  // true
````

### Manipulation

````
String str = "Abcd";

str.toUpperCase();     // ABCD
str.toLowerCase();     // abcd
str.concat("#");       // Abcd#
str.replace("b", "-"); // A-cd

"  abc ".trim();       // abc
"ab".toCharArray();    // {'a', 'b'}
````

### Information

````
String str = "abcd";

str.charAt(2);       // c
str.indexOf("a")     // 0
str.indexOf("z")     // -1
str.length();        // 4
str.toString();      // abcd
str.substring(2);    // cd
str.substring(2,3);  // c
str.contains("c");   // true
str.endsWith("d");   // true
str.startsWith("a"); // true
str.isEmpty();       // false
````

### Immutable

````
String str = "hello";
str.concat("world");

// Outputs: hello
System.out.println(str);
````

## Array Java

````
int[] a1;
int[] a2 = {1, 2, 3};
int[] a3 = new int[]{1, 2, 3};

int[] a4 = new int[3];
a4[0] = 1;
a4[2] = 2;
a4[3] = 3;
````

### Modify

````
int[] a = {1, 2, 3};
System.out.println(a[0]); // 1

a[0] = 9;
System.out.println(a[0]); // 9

System.out.println(a.length); // 3
````

### Loop (read&modify)

````
int[] arr = {1, 2, 3};
for (int i=0; i < arr.length; i++) {
    arr[i] = arr[i] * 2;
    System.out.print(arr[i] + " ");
}
// Outputs: 2 4 6
````

### Loop (read)

````
String[] arr = {"a", "b", "c"};
for (int a: arr) {
    System.out.print(a + " ");
}
// Outputs: a b c 
````

### Multidimensional Array

````
int[][] matrix = { {1, 2, 3}, {4, 5} };

int x = matrix[1][0];  // 4
// [[1, 2, 3], [4, 5]]
Arrays.deepToString(matrix)

for (int i = 0; i < a.length; ++i) {
  for(int j = 0; j < a[i].length; ++j) {
    System.out.println(a[i][j]);
  }
}
// Outputs: 1 2 3 4 5 6 7 
````

### Sort

````
char[] chars = {'b', 'a', 'c'};
Arrays.sort(chars);

// [a, b, c]
Arrays.toString(chars);
````

## Conditions Java

## Operadores

### Operadores Aritméticos
| Operador | Descrição                  | Exemplo        |
|-----------|---------------------------|----------------|
| `+`       | Adição                    | `a + b`        |
| `-`       | Subtração                 | `a - b`        |
| `*`       | Multiplicação             | `a * b`        |
| `/`       | Divisão                   | `a / b`        |
| `%`       | Módulo (resto da divisão) | `a % b`        |
| `++`      | Incremento                | `a++` ou `++a` |
| `--`      | Decremento                | `a--` ou `--a` |

---

### Operador de Atribuição
| Operador | Descrição     | Exemplo  |
|-----------|----------------|----------|
| `=`       | Atribuição de valor | `a = b` |

---

### Operadores de Comparação (Relacionais)
| Operador | Descrição                  | Exemplo   |
|-----------|---------------------------|------------|
| `==`      | Igual a                   | `a == b`   |
| `!=`      | Diferente de              | `a != b`   |
| `>`       | Maior que                 | `a > b`    |
| `>=`      | Maior ou igual a          | `a >= b`   |
| `<`       | Menor que                 | `a < b`    |
| `<=`      | Menor ou igual a          | `a <= b`   |

---

### Operadores Lógicos
| Operador | Descrição               | Exemplo          |
|-----------|------------------------|------------------|
| `&&`      | E lógico (AND)         | `a && b`         |
| `||`      | OU lógico (OR)         | `a || b`         |
| `!`       | Negação lógica (NOT)   | `!a`             |
| `?:`      | Operador ternário      | `cond ? x : y`   |

---

### Operador de Tipo
| Operador       | Descrição                          | Exemplo                    |
|----------------|------------------------------------|-----------------------------|
| `instanceof`   | Verifica se um objeto é de um tipo específico | `obj instanceof String`     |

---

### Operadores Bit a Bit
| Operador | Descrição                            | Exemplo     |
|-----------|-------------------------------------|--------------|
| `~`       | Complemento bit a bit (NOT)         | `~a`         |
| `<<`      | Desloca bits para a esquerda        | `a << 2`     |
| `>>`      | Desloca bits para a direita (com sinal) | `a >> 2`  |
| `>>>`     | Desloca bits para a direita (sem sinal) | `a >>> 2` |
| `&`       | E bit a bit (AND)                   | `a & b`     |
| `^`       | OU exclusivo (XOR) bit a bit        | `a ^ b`     |
| `|`       | OU bit a bit (OR)                   | `a | b`     |

### if else

````
int k = 15;
if (k > 20) {
  System.out.println(1);
} else if (k > 10) {
  System.out.println(2);
} else {
  System.out.println(3);
}
````

### Switch

````
int month = 3;
String str;
switch (month) {
  case 1:
    str = "January";
    break;
  case 2:
    str = "February";
    break;
  case 3:
    str = "March";
    break;
  default:
    str = "Some other month";
    break;
}

// Outputs: Result March
System.out.println("Result " + str);
````

### Ternary

```
int a = 10;
int b = 20;
int max = (a > b) ? a : b;

// Outputs: 20
System.out.println(max);
````

## Loops Java

### For Loop

````
for (int i = 0; i < 10; i++) {
  System.out.print(i);
}
// Outputs: 0123456789
````

### Enhanced For Loop

````
int[] numbers = {1,2,3,4,5};

for (int number: numbers) {
  System.out.print(number);
}
// Outputs: 12345
````

### While Loop

````
int count = 0;

while (count < 5) {
  System.out.print(count);
  count++;
}
// Outputs: 01234
````

### Do While Loop

````
int count = 0;

do {
  System.out.print(count);
  count++;
} while (count < 5);
// Outputs: 01234
````

### Continue Statement

````
for (int i = 0; i < 5; i++) {
  if (i == 3) {
    continue;
  }
  System.out.print(i);
}
// Outputs: 01245
````

### Break Statement

````
for (int i = 0; i < 5; i++) {
  System.out.print(i);
  if (i == 3) {
    break;
  }
}
// Outputs: 0123
````

## Java Collectons Framework

| Collection / Classe              | Interface        | Ordered | Sorted | Thread Safe | Duplicate | Nullable         |
|----------------------------------|------------------|----------|---------|--------------|------------|------------------|
| `ArrayList`                      | List             | ✅       | ❌      | ❌           | ✅         | ✅               |
| `Vector`                         | List             | ✅       | ❌      | ✅           | ✅         | ✅               |
| `LinkedList`                     | List, Deque      | ✅       | ❌      | ❌           | ✅         | ✅               |
| `CopyOnWriteArrayList`           | List             | ✅       | ❌      | ✅           | ✅         | ✅               |
| `HashSet`                        | Set              | ❌       | ❌      | ❌           | ❌         | One `null`       |
| `LinkedHashSet`                  | Set              | ✅       | ❌      | ❌           | ❌         | One `null`       |
| `TreeSet`                        | Set              | ✅       | ✅      | ❌           | ❌         | ❌               |
| `CopyOnWriteArraySet`            | Set              | ✅       | ❌      | ✅           | ❌         | One `null`       |
| `ConcurrentSkipListSet`          | Set              | ✅       | ✅      | ✅           | ❌         | ❌               |
| `HashMap`                        | Map              | ❌       | ❌      | ❌           | ❌ (key)   | One `null` (key) |
| `Hashtable`                      | Map              | ❌       | ❌      | ✅           | ❌ (key)   | ❌ (key)         |
| `LinkedHashMap`                  | Map              | ✅       | ❌      | ❌           | ❌ (key)   | One `null` (key) |
| `TreeMap`                        | Map              | ✅       | ✅      | ❌           | ❌ (key)   | ❌ (key)         |
| `ConcurrentHashMap`              | Map              | ❌       | ❌      | ✅           | ❌ (key)   | ❌               |
| `ConcurrentSkipListMap`          | Map              | ✅       | ✅      | ✅           | ❌ (key)   | ❌               |
| `ArrayDeque`                     | Deque            | ✅       | ❌      | ❌           | ✅         | ❌               |
| `PriorityQueue`                  | Queue            | ✅       | ❌      | ❌           | ✅         | ❌               |
| `ConcurrentLinkedQueue`          | Queue            | ✅       | ❌      | ✅           | ✅         | ❌               |
| `ConcurrentLinkedDeque`          | Deque            | ✅       | ❌      | ✅           | ✅         | ❌               |
| `ArrayBlockingQueue`             | Queue            | ✅       | ❌      | ✅           | ✅         | ❌               |
| `LinkedBlockingDeque`            | Deque            | ✅       | ❌      | ✅           | ✅         | ❌               |
| `PriorityBlockingQueue`          | Queue            | ✅       | ❌      | ✅           | ✅         | ❌               |

---

### 🧭 Legenda
- `One null` = Apenas um valor `null` permitido  
- `(key)` = Restrição aplicada apenas às **chaves** (em `Map`)

---

💡 **Dica:**  
Use `Collections.synchronizedList()` e outros métodos utilitários da classe `Collections` para criar versões **thread-safe** de listas, conjuntos e mapas que originalmente não são sincronizados.

### ArrayList

````
List<Integer> nums = new ArrayList<>();

// Adding
nums.add(2);
nums.add(5);
nums.add(8);

// Retrieving
System.out.println(nums.get(0));

// Indexed for loop iteration
for (int i = 0; i < nums.size(); i++) {
    System.out.println(nums.get(i));
}

nums.remove(nums.size() - 1);
nums.remove(0); // VERY slow

for (Integer value : nums) {
    System.out.println(value);
}
````
### HashMap

````
Map<Integer, String> m = new HashMap<>();
m.put(5, "Five");
m.put(8, "Eight");
m.put(6, "Six");
m.put(4, "Four");
m.put(2, "Two");

// Retrieving
System.out.println(m.get(6));

// Lambda forEach
m.forEach((key, value) -> {
    String msg = key + ": " + value;
    System.out.println(msg);
});
````

### HashSet

````
Set<String> set = new HashSet<>();
if (set.isEmpty()) {
    System.out.println("Empty!");
}

set.add("dog");
set.add("cat");
set.add("mouse");
set.add("snake");
set.add("bear");

if (set.contains("cat")) {
    System.out.println("Contains cat");
}

set.remove("cat");
for (String element : set) {
    System.out.println(element);
}
````

### ArrayDeque

````
Deque<String> a = new ArrayDeque<>();

// Using add()
a.add("Dog");

// Using addFirst()
a.addFirst("Cat");

// Using addLast()
a.addLast("Horse");

// [Cat, Dog, Horse]
System.out.println(a);

// Access element
System.out.println(a.peek());

// Remove element
System.out.println(a.pop());
````

## Misc 

| Modificador   | Classe | Pacote | Subclasse | Mundo (outros pacotes) |
|----------------|:------:|:-------:|:----------:|:----------------------:|
| `public`       | ✅     | ✅      | ✅         | ✅                     |
| `protected`    | ✅     | ✅      | ✅         | ❌                     |
| *(sem modificador)* | ✅ | ✅      | ❌         | ❌                     |
| `private`      | ✅     | ❌      | ❌         | ❌                     |

---

### 🧭 Explicação rápida

- **`public`** → acessível de qualquer lugar.  
- **`protected`** → acessível dentro do mesmo pacote e por subclasses (mesmo em outros pacotes).  
- ***(sem modificador) / package-private*** → acessível apenas dentro do mesmo pacote.  
- **`private`** → acessível apenas dentro da própria classe.  

---

💡 **Dica:**  
Usar o modificador correto ajuda a manter o **encapsulamento** e proteger a integridade dos dados no seu código Java.

### Regular expressions

````
String text = "I am learning Java";
// Removing All Whitespace
text.replaceAll("\\s+", "");

// Splitting a String
text.split("\\|");
text.split(Pattern.quote("|"));
````

### Keywords

|   |   |   |   |   |   |
|---|---|---|---|---|---|
| `abstract` | `continue` | `for` | `new` | `switch` | `assert` |
| `default` | `goto` | `package` | `synchronized` | `boolean` | `do` |
| `if` | `private` | `this` | `break` | `double` | `implements` |
| `protected` | `throw` | `byte` | `else` | `import` | `public` |
| `throws` | `case` | `enum` | `instanceof` | `return` | `transient` |
| `catch` | `extends` | `int` | `short` | `try` | `char` |
| `final` | `interface` | `static` | `void` | `class` | `finally` |
| `long` | `strictfp` | `volatile` | `const` | `float` | `native` |
| `super` | `while` |   |   |   |   |

---

### Math Methods

| Método | Descrição |
|---------|------------|
| `Math.max(a, b)` | Retorna o **maior** valor entre `a` e `b`. |
| `Math.min(a, b)` | Retorna o **menor** valor entre `a` e `b`. |
| `Math.abs(a)` | Retorna o **valor absoluto** de `a`. |
| `Math.sqrt(a)` | Retorna a **raiz quadrada** de `a`. |
| `Math.pow(a, b)` | Retorna `a` elevado à potência `b`. |
| `Math.round(a)` | Retorna o **inteiro mais próximo** de `a`. |
| `Math.sin(ang)` | Retorna o **seno** de `ang` (em radianos). |
| `Math.cos(ang)` | Retorna o **cosseno** de `ang` (em radianos). |
| `Math.tan(ang)` | Retorna a **tangente** de `ang` (em radianos). |
| `Math.asin(ang)` | Retorna o **arco-seno** de `ang` (em radianos). |
| `Math.log(a)` | Retorna o **logaritmo natural (base e)** de `a`. |
| `Math.toDegrees(rad)` | Converte um ângulo em **radianos** para **graus**. |
| `Math.toRadians(deg)` | Converte um ângulo em **graus** para **radianos**. |

---

### 💡 Exemplo de uso

```java
public class ExemploMath {
    public static void main(String[] args) {
        double a = 9.0;
        double b = 4.0;

        System.out.println("Maior: " + Math.max(a, b));
        System.out.println("Raiz quadrada: " + Math.sqrt(a));
        System.out.println("a^b: " + Math.pow(a, b));
        System.out.println("Seno de 90°: " + Math.sin(Math.toRadians(90)));
    }
}
````

## try/catch/finally

````
try {

} catch (Exception e){
  e.printStackTrace();
} finally {
  System.out.println("Always printed");
}
````



