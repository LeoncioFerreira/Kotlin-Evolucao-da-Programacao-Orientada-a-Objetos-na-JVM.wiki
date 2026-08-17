# Classes e objetos em Kotlin

**Responsável:** André

## Classes, objetos e construtores

Em Kotlin, uma **classe** funciona como um modelo para representar entidades dentro de um sistema. Ela define quais dados e comportamentos os objetos criados a partir dela terão.

Uma classe simples pode ser declarada utilizando a palavra-chave `class`:

```kotlin
class Pessoa
```

Um **objeto** é uma instância de uma classe. Ou seja, enquanto a classe representa a estrutura, o objeto representa uma ocorrência concreta dessa estrutura.

Exemplo:

```kotlin
class Pessoa(
    val nome: String,
    val idade: Int
)

val pessoa = Pessoa("André", 20)
```

Nesse exemplo:

* `Pessoa` é a classe;
* `nome` e `idade` são propriedades;
* `pessoa` é um objeto da classe `Pessoa`.

O Kotlin permite declarar o **construtor primário** diretamente no cabeçalho da classe:

```kotlin
class Produto(
    val nome: String,
    val preco: Double
)
```

Ao criar um objeto:

```kotlin
val produto = Produto("Teclado", 150.0)
```

Os valores `"Teclado"` e `150.0` são utilizados para inicializar as propriedades do objeto.

Também é possível utilizar construtores secundários com a palavra-chave `constructor`, embora o construtor primário seja normalmente suficiente para casos mais simples.

```kotlin
class Usuario(val nome: String) {

    constructor() : this("Usuário desconhecido")
}
```

---

## Propriedades e métodos

As **propriedades** representam os dados armazenados pelos objetos.

Em Kotlin, elas normalmente são declaradas utilizando `val` ou `var`.

```kotlin
class Aluno(
    val nome: String,
    var idade: Int
)
```

A diferença é:

* `val`: a referência da propriedade não pode receber um novo valor após ser inicializada;
* `var`: permite que o valor seja alterado.

Exemplo:

```kotlin
val aluno = Aluno("Carlos", 19)

println(aluno.nome)

aluno.idade = 20
```

Os **métodos** representam os comportamentos que um objeto pode executar.

Em Kotlin, eles são funções declaradas dentro de uma classe:

```kotlin
class Calculadora {

    fun somar(a: Int, b: Int): Int {
        return a + b
    }
}
```

Utilizando o método:

```kotlin
val calculadora = Calculadora()

val resultado = calculadora.somar(5, 3)

println(resultado)
```

A saída será:

```text
8
```

O operador `.` é utilizado para acessar propriedades e métodos de um objeto:

```kotlin
aluno.nome
calculadora.somar(5, 3)
```

---

## Encapsulamento

O **encapsulamento** é um princípio da Programação Orientada a Objetos que busca controlar o acesso aos dados internos de uma classe.

Em Kotlin, esse controle pode ser realizado utilizando modificadores de visibilidade.

Os principais são:

* `public`: pode ser acessado de qualquer lugar;
* `private`: só pode ser acessado dentro da própria classe ou arquivo, dependendo do local da declaração;
* `protected`: pode ser acessado pela classe e por suas subclasses;
* `internal`: pode ser acessado dentro do mesmo módulo.

Por padrão, membros em Kotlin são `public`.

Exemplo:

```kotlin
class ContaBancaria(
    private var saldo: Double
) {

    fun consultarSaldo(): Double {
        return saldo
    }
}
```

Nesse caso, `saldo` não pode ser alterado diretamente de fora da classe:

```kotlin
val conta = ContaBancaria(1000.0)

println(conta.consultarSaldo())
```

O encapsulamento permite que uma classe controle como seus dados são acessados ou modificados, reduzindo alterações indevidas no estado interno dos objetos.

No projeto desenvolvido, esse conceito também pode aparecer quando propriedades de classes são declaradas como `private`.

Por exemplo:

```kotlin
class CalculadoraDeMedia(
    private val nota: Nota,
    private val nota2: Nota
)
```

As duas notas fazem parte do estado interno da calculadora e são utilizadas pelos métodos da própria classe.

---

## Herança, interfaces e polimorfismo

### Herança

A **herança** permite criar uma classe baseada em outra classe existente.

Em Kotlin, as classes são `final` por padrão. Isso significa que elas não podem ser herdadas, a menos que sejam declaradas utilizando `open`.

Exemplo:

```kotlin
open class Animal {

    open fun emitirSom() {
        println("Som de animal")
    }
}
```

Uma classe pode então herdar de `Animal`:

```kotlin
class Cachorro : Animal() {

    override fun emitirSom() {
        println("Au au")
    }
}
```

O `override` indica que o método da classe pai está sendo sobrescrito.

---

### Interfaces

Uma **interface** define um conjunto de comportamentos que uma classe deve implementar.

Exemplo:

```kotlin
interface Autenticavel {

    fun autenticar()
}
```

Uma classe pode implementar a interface:

```kotlin
class Usuario : Autenticavel {

    override fun autenticar() {
        println("Usuário autenticado")
    }
}
```

Ao implementar a interface, a classe assume o compromisso de implementar os comportamentos definidos por ela.

---

### Polimorfismo

O **polimorfismo** permite que diferentes objetos sejam tratados por meio de um mesmo tipo, mas executem comportamentos diferentes.

Por exemplo:

```kotlin
open class Animal {

    open fun emitirSom() {
        println("Som")
    }
}

class Cachorro : Animal() {

    override fun emitirSom() {
        println("Au au")
    }
}

class Gato : Animal() {

    override fun emitirSom() {
        println("Miau")
    }
}
```

É possível utilizar:

```kotlin
val animais: List<Animal> = listOf(
    Cachorro(),
    Gato()
)

for (animal in animais) {
    animal.emitirSom()
}
```

Saída:

```text
Au au
Miau
```

Apesar de todos os elementos da lista serem tratados como `Animal`, cada objeto executa sua própria implementação de `emitirSom()`.

---

## Comparação com Java

Kotlin e Java utilizam o paradigma de Programação Orientada a Objetos e possuem conceitos semelhantes, como classes, objetos, métodos, propriedades, interfaces e herança.

Entretanto, Kotlin busca reduzir código repetitivo e tornar a declaração de classes mais concisa.

### Classe em Java

```java
public class Pessoa {

    private String nome;
    private int idade;

    public Pessoa(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
    }

    public String getNome() {
        return nome;
    }

    public int getIdade() {
        return idade;
    }
}
```

### Classe equivalente em Kotlin

```kotlin
class Pessoa(
    val nome: String,
    val idade: Int
)
```

Nesse exemplo, Kotlin elimina grande parte do código necessário para declarar atributos, construtor e métodos de acesso.

Outra diferença importante envolve herança.

Em Java, uma classe normalmente pode ser herdada, a menos que seja declarada como `final`.

Em Kotlin acontece o contrário: as classes são `final` por padrão e precisam ser declaradas com `open` para permitirem herança.

Java:

```java
public class Animal {
}
```

Kotlin:

```kotlin
open class Animal
```

Kotlin também possui recursos específicos para simplificar a modelagem de objetos, como `data class`, `object`, propriedades declaradas diretamente no construtor e tratamento mais integrado de `null`.

---

## Exemplos

Um exemplo relacionado ao projeto é a classe responsável pelo cálculo da média:

```kotlin
class CalculadoraDeMedia(
    private val nota: Nota,
    private val nota2: Nota
) {

    fun calcularMedia(): Double {
        return (nota.valor + nota2.valor) / 2
    }

    fun determinarSituacao(): SituacaoAcademica {
        val media = calcularMedia()

        return if (media >= 7.0) {
            SituacaoAcademica.APROVADO
        } else if (media >= 4.0) {
            SituacaoAcademica.RECUPERACAO
        } else {
            SituacaoAcademica.REPROVADO
        }
    }
}
```

Para utilizar essa classe, são criados objetos:

```kotlin
val nota1 = Nota(8.0)
val nota2 = Nota(7.0)

val calculadora = CalculadoraDeMedia(nota1, nota2)

val media = calculadora.calcularMedia()
val situacao = calculadora.determinarSituacao()
```

Nesse exemplo:

* `Nota` é uma classe;
* `nota1` e `nota2` são objetos da classe `Nota`;
* `CalculadoraDeMedia` é uma classe;
* `calculadora` é um objeto de `CalculadoraDeMedia`;
* `nota` e `nota2` são propriedades encapsuladas;
* `calcularMedia()` e `determinarSituacao()` são métodos.

Dessa forma, os conceitos de classes e objetos são utilizados para separar responsabilidades dentro do projeto.

A classe `Nota` representa os valores das notas, enquanto `CalculadoraDeMedia` concentra o comportamento relacionado ao cálculo da média e à determinação da situação acadêmica.

## Referências

* [[Kotlin Documentation — Classes](https://kotlinlang.org/docs/classes.html)](https://kotlinlang.org/docs/classes.html)
* [[Kotlin Documentation — Properties](https://kotlinlang.org/docs/properties.html)](https://kotlinlang.org/docs/properties.html)
* [[Kotlin Documentation — Visibility modifiers](https://kotlinlang.org/docs/visibility-modifiers.html)](https://kotlinlang.org/docs/visibility-modifiers.html)
* [[Kotlin Documentation — Inheritance](https://kotlinlang.org/docs/inheritance.html)](https://kotlinlang.org/docs/inheritance.html)
* [[Kotlin Documentation — Interfaces](https://kotlinlang.org/docs/interfaces.html)](https://kotlinlang.org/docs/interfaces.html)
* [[Kotlin Documentation — Object declarations and expressions](https://kotlinlang.org/docs/object-declarations.html)](https://kotlinlang.org/docs/object-declarations.html)
* [[Kotlin Documentation — Basic syntax](https://kotlinlang.org/docs/basic-syntax.html)](https://kotlinlang.org/docs/basic-syntax.html)