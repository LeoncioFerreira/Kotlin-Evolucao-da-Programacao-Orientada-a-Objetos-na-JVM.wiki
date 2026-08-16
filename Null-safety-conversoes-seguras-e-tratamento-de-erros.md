# Null safety, conversões seguras e tratamento de erros

**Responsável:** Ramona
# Null Safety, Conversões Seguras e Tratamento de Erros em Kotlin

> **Responsável:** Ramona Vitória Clemente Cardoso

## Introdução

A diferença do Kotlin em relação ao Java é a forma como a linguagem lida com valores nulos e com o tratamento de erros. Enquanto em Java o `NullPointerException` é um dos erros mais comuns, Kotlin incorpora o conceito de **Null Safety**, que reduz significativamente esse problema através do próprio sistema de tipos.

Além disso, o Kotlin oferece funções de conversão segura (`toIntOrNull()`, `toDoubleOrNull()`), esses operadores específicos são usados para trabalhar com valores nulos e estruturas modernas de controle de fluxo, como `when`, tornando o código mais legível e simples.

Esses recursos são especialmente úteis para esse projeto, visto que, realiza a entrada e sáida de dados pelo terminal, além de precisa validar informações como notas, matrículas e opções do usuário.

---

## Tipos anuláveis e não anuláveis

No Kotlin, toda variável possui um tipo que determina se ela pode ou não armazenar `null`.

### Tipo não anulável

Por padrão, as variáveis não aceitam valores nulos.

```kotlin
var nome: String = "Ramona"

// nome = null // Erro de compilação
```

Essa verificação acontece durante a compilação, evitando diversos erros que em Java só apareceriam durante a execução.

### Tipo anulável

Quando uma variável pode receber `null`, utiliza-se o operador `?`.

```kotlin
var telefone: String? = null
```

Agora a variável aceita tanto texto quanto `null`.

### Comparação rápida

| Característica | `String` | `String?` |
|---------------|---------|-----------|
| Aceita `null` | Não | Sim |
| Precisa verificar antes do uso | Não | Sim |
| Segurança em tempo de compilação | Sim | Sim |

---

## Operadores de segurança contra nulos

A linguagem oferece operadores específicos para trabalhar com valores anuláveis sem comprometer a segurança do projeto.

### Safe Call (`?.`)

Executa uma operação apenas se o objeto não for nulo.

```kotlin
var nome: String? = "Kotlin"

println(nome?.length)
```

Resultado:

```text
6
```

Se `nome` fosse `null`, o resultado também seria `null`, sem lançar exceção.

### Elvis Operator (`?:`)

Define um valor padrão caso a variável seja nula.

```kotlin
var cidade: String? = null

println(cidade ?: "Cidade não informada")
```

Saída:

```text
Cidade não informada
```

Esse operador é útil para evitar diversos `if` que são apenas para tratar valores nulos.

### Non-null Assertion (`!!`)

Força o Kotlin a tratar uma variável como não nula.

```kotlin
var texto: String? = "Olá"

println(texto!!.length)
```

Se `texto` fosse `null`, ocorreria:

```text
NullPointerException
```

Por isso, é importante evitar seu uso deve ser evitado sempre que possível.

### `let`

Executa um bloco apenas quando o valor existe.

```kotlin
var email: String? = "usuario@email.com"

email?.let {
    println(it.uppercase())
}
```

Obs: Essa abordagem geralmente é utilizada para trabalhar com objetos opcionais.

---

## Leitura e conversão segura de valores

Como o projeto utiliza o fluxo de entrada pelo terminal, é importante converter textos para números sem causar falhas na validação.

### Conversão insegura

```kotlin
val idade = readln().toInt()
```

Se o usuário digitar `"abc"`:

```text
NumberFormatException
```

### Conversão segura com `toIntOrNull()`

```kotlin
val idade = readln().toIntOrNull()

if (idade != null) {
    println("Idade: $idade")
} else {
    println("Valor inválido.")
}
```

A função retorna `null` quando a conversão falha.

### Outras funções semelhantes

| Função | Retorna |
|--------|---------|
| `toIntOrNull()` | `Int?` |
| `toLongOrNull()` | `Long?` |
| `toDoubleOrNull()` | `Double?` |
| `toFloatOrNull()` | `Float?` |

### Exemplo prático

Uma validação de nota poderia ser feita assim:

```kotlin
val nota = readln().toDoubleOrNull()

if (nota == null || nota !in 0.0..10.0) {
    println("Nota inválida.")
} else {
    println("Nota registrada.")
}
```

Esse é o padrão para aplicações de terminal neste projeto. 

---

## Tratamento de erros e exceções

Mesmo usando o Null Safety, algumas situações ainda podem exigem tratamento de exceções.

### `try-catch`

```kotlin
try {
    val numero = "abc".toInt()
    println(numero)
} catch (e: NumberFormatException) {
    println("Número inválido.")
}
```

### `finally`

Executa independentemente do resultado.

```kotlin
try {
    println("Lendo dados")
} finally {
    println("Operação encerrada")
}
```

### `try` como expressão

Em Kotlin, `try` pode retornar um valor.

```kotlin
val numero = try {
    readln().toInt()
} catch (e: NumberFormatException) {
    0
}

println(numero)
```

Obs: Reduz código repetitivo.

---

## Controle de fluxo com `while` e `when`

### `while`

Muito utilizado para repetir uma operação até que a entrada seja válida.

```kotlin
var opcao: Int?

while (true) {
    opcao = readln().toIntOrNull()

    if (opcao != null) break

    println("Digite um número válido.")
}
```

Esse é o padrão comum em menus de terminal.

### `when`

O `when` substitui diversos `if-else` ou `switch` do Java.

```kotlin
when (opcao) {
    1 -> println("Cadastrar aluno")
    2 -> println("Listar alunos")
    3 -> println("Sair")
    else -> println("Opção inválida")
}
```

### `when` com intervalos

```kotlin
when (nota) {
    in 7.0..10.0 -> println("Aprovado")
    in 5.0..6.9 -> println("Recuperação")
    else -> println("Reprovado")
}
```

Já essa sintaxe é mais expressiva do que a equivalente, só que em Java.

---

## Comparação com Java

| Recurso | Java | Kotlin |
|---------|------|---------|
| Tipos anuláveis | Não possui distinção | `String` e `String?` |
| Safe Call | Não | `?.` |
| Valor padrão | `if` ou `Optional` | `?:` |
| Conversão segura | `try-catch` | `toIntOrNull()` |
| `switch` | Limitado | `when` |
| `try` retorna valor | Não | Sim |

### Exemplo

**Java**

```java
if (nome != null) {
    System.out.println(nome.length());
}
```

**Kotlin**

```kotlin
println(nome?.length)
```

Em resumo, O código Kotlin é menor, mais legível e reduz o risco de erros relacionados a `null` em comparação com a linguagem Java.

---

## Exemplos

### Exemplo 1 – Safe Call

```kotlin
var aluno: String? = "Carlos"

println(aluno?.uppercase())
```

### Exemplo 2 – Elvis Operator

```kotlin
var turma: String? = null

println(turma ?: "Sem turma cadastrada")
```

### Exemplo 3 – Conversão segura

```kotlin
val opcao = readln().toIntOrNull()

if (opcao == null) {
    println("Entrada inválida.")
}
```

### Exemplo 4 – Menu com `while` e `when`

```kotlin
var opcao: Int?

while (true) {

    println("1 - Cadastrar")
    println("2 - Listar")
    println("3 - Sair")

    opcao = readln().toIntOrNull()

    when (opcao) {
        1 -> println("Cadastro")
        2 -> println("Listagem")
        3 -> break
        else -> println("Opção inválida")
    }
}
```

No exemplo reúne vários recursos importantes da linguagem, como:

- Conversão segura;
- Controle de fluxo com `while`;
- Decisão com `when`;
- Prevenção de erros causados por entradas inválidas.

---

## Referências

- **Kotlin Documentation** — *Null Safety*. JetBrains.
- **Kotlin Documentation** — *Type Checks and Smart Casts*. JetBrains.
- **Kotlin Documentation** — *Exceptions*. JetBrains.
