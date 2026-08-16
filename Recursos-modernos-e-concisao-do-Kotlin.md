# Recursos modernos e concisão do Kotlin

**Responsável:** Leôncio

A concisão é um dos pilares do desenvolvimento com Kotlin na JVM. Diferente do Java tradicional, onde a verborragia exige dezenas de linhas de código utilitário (*boilerplate*), o Kotlin oferece construções modernas que expressam a intenção do desenvolvedor de forma clara, direta e segura.

Nesta página, apresentamos os principais recursos de concisão do Kotlin aplicados ao nosso **Sistema Acadêmico**, acompanhados de comparações sintáticas com Java e referências da documentação.

---

## Data classes

Em Java tradicional, para criar uma classe de modelo de dados como `Aluno`, é necessário declarar campos privados, getters, setters, além de sobrescrever manualmente os métodos `equals()`, `hashCode()` e `toString()`.

Em Kotlin, a palavra-chave `data class` instrui o compilador a gerar automaticamente:
- Método `equals()` e `hashCode()` baseados nos campos do construtor primário.
- Método `toString()` formatado (ex: `Aluno(id=1, nome=Ana)`).
- Função `copy()` para criar cópias modificadas de forma imutável.
- Funções de componente `component1()`, `component2()` para desestruturação.

### Exemplo no projeto (`Aluno.kt`)

```kotlin
package sistema.alunos.model

data class Aluno(
    val id: String,
    val nome: String,
) {
    init {
        require(id.isNotBlank()) {
            "O identificador do aluno nao pode estar vazio."
        }
        require(nome.isNotBlank()) {
            "O nome do aluno nao pode estar vazio."
        }
    }
}
```

### Exemplo Prático: Comparação de Objetos (Java vs. Kotlin)

Sem a implementação explícita do método `equals()`, o Java utiliza por padrão o método de `java.lang.Object`, que compara **endereços de memória** (igualdade de referência):

```java
// Em Java (sem equals sobrescrito manualmente):
Aluno a1 = new Aluno("101", "Ana Silva");
Aluno a2 = new Aluno("101", "Ana Silva");

System.out.println(a1.equals(a2)); // Imprime: FALSE (são instâncias diferentes na memória)
```

Em **Kotlin**, a `data class` gera automaticamente o `equals()` baseado nos **valores das propriedades** (igualdade estrutural). O operador `==` em Kotlin chama internamente `.equals()`:

```kotlin
// Em Kotlin (usando data class):
val a1 = Aluno("101", "Ana Silva")
val a2 = Aluno("101", "Ana Silva")

println(a1 == a2) // Imprime: TRUE (compara os valores id e nome, não os endereços de memória)
```

> **Conclusão:** Enquanto em Java esquecer de sobrescrever `equals()` e `hashCode()` causa erros silenciosos em buscas e coleções (fazendo objetos idênticos retornarem `false`), a `data class` do Kotlin garante igualdade estrutural automática por padrão.

---

## Funções de extensão

As **funções de extensão** permitem adicionar novos métodos a classes existentes sem precisar herdar da classe nem modificar seu código-fonte original. Isso elimina a necessidade do padrão antirreflexivo de "Classes Utilitárias" estáticas em Java (ex: `AvaliacaoUtils.calcularMedia(lista)`).

### Exemplo no projeto (`Extensoes.kt`)

No projeto, adicionamos o método `calcularMediaGeral()` diretamente à interface `List<Avaliacao>`:

```kotlin
package sistema.alunos.service

import sistema.alunos.model.Avaliacao
import sistema.alunos.model.CalculadoraDeMedia

fun List<Avaliacao>.calcularMediaGeral(): Double {
    if (this.isEmpty()) return 0.0
    val somaDasMedias = this.sumOf { avaliacao ->
        CalculadoraDeMedia(avaliacao.notas[0], avaliacao.notas[1]).calcularMedia()
    }
    return somaDasMedias / this.size
}
```

Qualquer lista de avaliações no sistema agora pode chamar a função com sintaxe natural de método:

```kotlin
val mediaTurma = avaliacoesDoAluno.calcularMediaGeral()
```

---

## Inferência de tipos e Smart Casts

### Inferência de tipos
O compilador de Kotlin deduz automaticamente o tipo das variáveis através do contexto de atribuição:

```kotlin
val aluno = Aluno(id = "101", nome = "Leôncio") // O compilador infere o tipo Aluno
```

### Smart Casts
Enquanto o Java exige verificações com `instanceof` seguidas de um *casting* explícito `(Tipo) objeto`, o compilador do Kotlin realiza o **Smart Cast**: assim que uma checagem de tipo ou de nulo é feita, o objeto é automaticamente tratado como aquele tipo no escopo subsequente.

```kotlin
if (e is AlunoNaoEncontradoException) {
    // O compilador converte 'e' automaticamente para AlunoNaoEncontradoException
    println(e.message)
}
```

---

## Imutabilidade por padrão (`val` vs `var`)

Kotlin incentiva o uso de variáveis e coleções imutáveis:
- **`val` (Value):** Referência imutável (semelhante ao `final` em Java). Uma vez atribuída, não pode ser reatribuída.
- **`var` (Variable):** Referência mutável.

Além das referências, as coleções por padrão são de somente-leitura (`List<T>`), exigindo o uso explícito de `MutableList<T>` caso haja intenção de alteração. Isso previne efeitos colaterais indesejados e favorece a concorrência segura.

---

## Lambdas e funções de alta ordem

Kotlin trata funções como cidadãs de primeira classe. Funções de alta ordem são funções que recebem outras funções como parâmetros ou as retornam.

### Exemplo no projeto (`EstatisticaTurmaService.kt`)

No serviço de estatísticas da turma, encadeamos lambdas idiomáticas sobre coleções (`filter`, `map`, `groupBy`, `average`):

```kotlin
val alunosAvaliados = todosAlunos.filter { aluno ->
    avaliacaoRepository.buscarPorIdAluno(aluno.id).isNotEmpty()
}

val mediaTurma = alunosAvaliados.map { aluno ->
    avaliacaoRepository.buscarPorIdAluno(aluno.id).calcularMediaGeral()
}.average()

val agrupamentoPorSituacao = alunosAvaliados.groupBy { aluno ->
    val mediaAluno = avaliacaoRepository.buscarPorIdAluno(aluno.id).calcularMediaGeral()
    val calculadora = CalculadoraDeMedia(Nota(mediaAluno), Nota(mediaAluno))
    calculadora.determinarSituacao().name
}
```

> **Resultado:** O que em Java exigiria loops `for` aninhados e acumuladores manuais com mutabilidade fica resolvido com expressões declarativas e limpas.

---

## Comparação com Java

| Recurso | Java Tradicional | Kotlin |
|---|---|---|
| **Modelo de Dados** | Classe de modelo com getters, setters, `equals`, `hashCode`, `toString` verbosos | `data class Aluno(val id: String, val nome: String)` |
| **Extensão de APIs** | Classes de métodos estáticos utilitários (`Utils.metodo(obj)`) | Funções de extensão (`obj.metodo()`) |
| **Checagem de Tipo** | `if (obj instanceof Aluno) { Aluno a = (Aluno) obj; }` | `if (obj is Aluno) { obj.nome }` (Smart cast) |
| **Imutabilidade** | Exige o modificador `final` e `UnmodifiableList` | `val` e `List<T>` de somente-leitura por padrão |
| **Transformação de Dados** | Loops imperativos com `for` ou API de Streams verbosa | Lambdas concisas (`filter`, `map`, `groupBy`, `sumOf`) |

---

## Referências

- [W3Schools — Kotlin Tutorial](https://www.w3schools.com/kotlin/)
- [W3Schools — Kotlin Data Classes & OOP](https://www.w3schools.com/kotlin/kotlin_classes.php)
- [W3Schools — Kotlin Syntax & Variables](https://www.w3schools.com/kotlin/kotlin_syntax.php)
- [Kotlin Docs — Language Concepts & Syntax](https://kotlinlang.org/docs/home.html)
- [Kotlin Docs — Data Classes](https://kotlinlang.org/docs/data-classes.html)
- [Kotlin Docs — Extension Functions](https://kotlinlang.org/docs/extensions.html)
