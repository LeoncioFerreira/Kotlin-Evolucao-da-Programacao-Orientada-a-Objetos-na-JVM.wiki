# Interfaces, coleções e inversão de dependência
**Responsável:** Pedro Kauan
## Interfaces em Kotlin

Uma interface define um **contrato**: um conjunto de métodos e propriedades que uma classe se compromete a implementar, sem dizer como. Ela descreve **o que** um tipo deve fazer, não **como** isso é feito internamente — essa separação é a base para os outros conceitos deste documento (encapsulamento, coleções expostas com segurança e inversão de dependência dependem dela).

```kotlin
interface AlunoRepository {
    fun salvar(aluno: Aluno)
    fun buscarPorId(id: Int): Aluno?
    fun listarTodos(): List<Aluno>
}
```

Qualquer classe que implemente `AlunoRepository` é obrigada, pelo compilador, a fornecer corpo para os três métodos acima. Se faltar algum, o código não compila — o contrato é verificado estaticamente, antes mesmo do programa rodar.

**Múltiplas interfaces, uma única classe-mãe:** uma classe Kotlin pode implementar **várias interfaces** ao mesmo tempo, mas só pode herdar de **uma única classe** (`class Filha : ClasseMae()`). Isso evita ambiguidades do tipo "problema do diamante" que a herança múltipla de classes poderia trazer.

**Propriedades em interfaces:** diferente de Java, interfaces Kotlin podem declarar propriedades, não só métodos:

```kotlin
interface AlunoRepository {
    val totalDeRegistros: Int   // contrato de propriedade, sem estado próprio
    fun salvar(aluno: Aluno)
}
```

A interface não guarda estado de fato — ela só obriga a classe implementadora a fornecer um `get()` (e um `set()`, se for `var`).

**Métodos com implementação padrão:** interfaces também podem ter métodos com corpo, compartilhados entre todas as classes que a implementam, sem precisar de herança:

```kotlin
interface Auditavel {
    fun registrarAcao(acao: String) {
        println("Ação registrada: $acao")
    }
}
```

> **Comparação com Java:** interfaces só passaram a suportar métodos com corpo (`default methods`) a partir do Java 8, com sintaxe mais verbosa (`default` explícito). Além disso, interfaces Kotlin permitem declarar propriedades — recurso que Java não oferece de forma direta (o mais próximo seria declarar manualmente um método `getTotalDeRegistros()`).

## Encapsulamento

Encapsulamento é o princípio de esconder os detalhes internos de uma classe, expondo apenas o necessário através de uma interface pública. O objetivo não é só "esconder por esconder": é garantir que o estado interno de um objeto só possa ser alterado através de operações controladas pela própria classe, evitando que código externo deixe o objeto em um estado inconsistente.

```kotlin
class AlunoRepositoryEmMemoria : AlunoRepository {
    private val alunos = mutableListOf<Aluno>()      // estado protegido

    override fun salvar(aluno: Aluno) { alunos.add(aluno) }
    override fun listarTodos(): List<Aluno> = alunos.toList()
}
```

`alunos` é `private` — nenhuma outra classe do sistema consegue obter uma referência direta a essa lista. Toda interação passa obrigatoriamente pelos métodos públicos definidos em `AlunoRepository`.

**Modificadores de visibilidade em Kotlin:**

| Modificador | Visível para |
|---|---|
| `public` (padrão) | Qualquer lugar do código |
| `internal` | Apenas dentro do mesmo módulo |
| `protected` | Classe atual e subclasses |
| `private` | Apenas dentro da própria classe |

Um detalhe importante: em Kotlin, `public` é o modificador **padrão** — se nada for declared, o membro é público. Por isso é preciso marcar explicitamente como `private` tudo que não deveria ser exposto, como a lista `alunos` no exemplo acima.

> **Comparação com Java:** o padrão sem modificador em Java é *package-private* (visível só dentro do mesmo pacote), não `public` como em Kotlin. Para proteger uma lista interna, Java geralmente recorre a `Collections.unmodifiableList(lista)` ou a uma cópia manual dentro do getter — uma proteção que só existe porque foi escrita à mão.

---

## Coleções mutáveis e imutáveis

Kotlin distingue coleções em dois grupos de interfaces:

| Tipo | Somente leitura | Editável |
|---|---|---|
| Lista | `List<T>` | `MutableList<T>` |
| Conjunto | `Set<T>` | `MutableSet<T>` |
| Mapa | `Map<K,V>` | `MutableMap<K,V>` |

A interface imutável (`List`) não expõe métodos como `add()`, `remove()` ou `clear()` — só permite leitura. É importante entender que essa é uma distinção de **interface**, não do objeto em si: o mesmo objeto em memória pode ter uma referência mutável em um lugar do código e uma referência somente-leitura em outro.

```kotlin
val listaMutavel: MutableList<String> = mutableListOf("Ana", "Bruno")
listaMutavel.add("Carla")

val listaImutavel: List<String> = listaMutavel  // "view" somente leitura do MESMO objeto
// listaImutavel.add("Diana") // ERRO de compilação: List não tem add()
```

`listaImutavel` **não é uma cópia**, é apenas uma visão (view) que restringe as operações disponíveis. Para garantir uma cópia de fato independente, usa-se `.toList()`:

```kotlin
private val alunos = mutableListOf<Aluno>()     // uso interno: precisa ser mutável
fun listarTodos(): List<Aluno> = alunos.toList() // exposição externa: cópia somente leitura
```

Se `listarTodos()` retornasse `MutableList<Aluno>` (ou a referência direta de `alunos`), qualquer código externo poderia chamar `.clear()` ou `.add()` e corromper o estado do repositório por fora dos métodos previstos — quebrando o encapsulamento da seção anterior.

`List` simplesmente **não tem** `add()` ou `remove()` disponíveis para chamar — a proteção é verificada na compilação, não em tempo de execução.

> **Comparação com Java:** listas em Java são sempre mutáveis por padrão. A alternativa mais próxima é `Collections.unmodifiableList(lista)`, que lança `UnsupportedOperationException` — mas só se alguém tentar chamar um método de escrita, ou seja, o erro só aparece em tempo de **execução**. Em Kotlin, a proteção é feita em tempo de **compilação**: se o tipo é `List`, o método `add()` simplesmente não existe.

---

## Tipos anuláveis em operações de busca

Operações de busca que podem não encontrar um resultado são um caso clássico de uso de tipos anuláveis (`?`) em Kotlin. Por padrão, todo tipo em Kotlin é **não anulável** — `Aluno` nunca pode ser `null`. Para permitir `null`, é preciso declarar explicitamente `Aluno?`.

```kotlin
fun buscarPorId(id: Int): Aluno? = alunos.find { it.id == id }
```

`alunos.find { it.id == id }` percorre a lista e retorna o primeiro elemento que satisfaz a condição, ou `null` se nenhum for encontrado. O `?` no tipo de retorno avisa: *esse valor pode não existir*. O compilador então **obriga** o tratamento dessa possibilidade antes de qualquer uso do valor.

**Formas de tratar um valor anulável:**

```kotlin
val aluno = repositorio.buscarPorId(5)

// checagem explícita — o compilador faz "smart cast" para Aluno dentro do bloco
if (aluno != null) println(aluno.nome)

// operador Elvis — fornece um valor padrão caso seja null
val nome = repositorio.buscarPorId(5)?.nome ?: "Aluno não encontrado"
```

| Operador | Uso |
|---|---|
| `?.` | Chama só se não for `null` |
| `?:` | Define um valor padrão (Elvis) |
| `!!` | Força não-nulo (evitar) |

O operador `!!` é o único ponto em que Kotlin permite reintroduzir o risco de `NullPointerException`, e deve ser evitado sempre que uma alternativa mais segura resolver o mesmo caso. Não é possível escrever `aluno.nome` diretamente sobre um `Aluno?` sem antes convencer o compilador (via `if`, `?.`, `?:` etc.) de que o valor não é nulo naquele ponto — o erro aparece **na compilação**, não em produção.

> **Comparação com Java:** o método equivalente também poderia retornar `null`, mas nada no tipo `Aluno` em si indica que o valor pode faltar — é preciso saber por convenção, javadoc ou anotações como `@Nullable` (que são apenas dicas para ferramentas de análise, não garantias do compilador). Esquecer uma checagem em Java gera `NullPointerException` em tempo de **execução**, muitas vezes só percebida em produção.

---

## Inversão e injeção de dependência

**O problema sem o princípio:** sem inversão de dependência, uma classe de alto nível criaria diretamente suas próprias dependências:

```kotlin
// SEM inversão de dependência -- fortemente acoplado
class AlunoService {
    private val repositorio = AlunoRepositoryEmMemoria() // criado internamente
    fun matricular(aluno: Aluno) { repositorio.salvar(aluno) }
}
```

O problema é o **acoplamento direto**: se um dia os dados precisarem vir de um banco de dados, será preciso alterar `AlunoService`, mesmo essa classe não tendo nada a ver com **onde** os dados são guardados. Também fica impossível testar `AlunoService` isoladamente.

**Inversão de Dependência** (o princípio) diz que módulos de alto nível não devem depender de implementações concretas — ambos devem depender de **abstrações** (interfaces):

```kotlin
class AlunoService(private val repositorio: AlunoRepository) {
    fun matricular(aluno: Aluno) = repositorio.salvar(aluno)
}

val service = AlunoService(AlunoRepositoryEmMemoria())
```

`AlunoService` depende do **tipo** `AlunoRepository` (a interface), não de `AlunoRepositoryEmMemoria`. Isso significa que ele funciona com **qualquer** implementação de `AlunoRepository`, atual ou futura.

**Injeção de Dependência** (a técnica) é como a implementação concreta chega até quem depende dela — nesse caso, via construtor. Quem decide qual implementação usar é o código que monta o objeto, não a classe `AlunoService`. Isso é a **inversão de controle**: a decisão "sai de dentro" da classe e passa para quem a instancia.

**Vantagens:**
- Testável — dá pra injetar um repositório falso (`AlunoRepositoryFake`) nos testes, sem depender de estado real.
- Flexível — trocar a implementação não muda `AlunoService`.
- Baixo acoplamento — cada classe conhece só as abstrações de que depende.
> **Comparação com Java:** o mesmo padrão é comum com frameworks como Spring, que automatizam a injeção via anotações (`@Autowired`, `@Inject`) e um contêiner de IoC. Em Kotlin, a injeção "manual" via construtor já é extremamente simples e legível por si só — construtores primários concisos tornam viável aplicar o padrão sem framework em projetos pequenos e médios, como o repositório de alunos.

---

## Relação com o projeto

| Conceito | Onde aparece |
|---|---|
| Interface | `AlunoRepository` define o contrato (`salvar`, `buscarPorId`, `listarTodos`) — não sabe onde ou como os dados são armazenados |
| Encapsulamento | `alunos` é `private` dentro de `AlunoRepositoryEmMemoria`; toda alteração passa pelos métodos públicos do contrato |
| Coleções | Lista interna `MutableList<Aluno>` (precisa inserir/remover), exposta como `List<Aluno>` somente leitura em `listarTodos()` |
| Tipo anulável | `buscarPorId(id): Aluno?` trata explicitamente o caso de busca sem resultado, sem risco de `NullPointerException` |
| Inversão/Injeção | Uma futura `AlunoService` dependeria da interface `AlunoRepository`, recebendo `AlunoRepositoryEmMemoria` pronta via construtor |

Esses cinco conceitos não são isolados no projeto — eles se sustentam mutuamente: a interface possibilita a inversão de dependência; o encapsulamento protege o estado real; as coleções tipadas por mutabilidade reforçam esse encapsulamento na fronteira pública da classe; e o tipo anulável documenta, no próprio compilador, um caso de uso esperado (busca sem resultado). Juntos, permitem trocar `AlunoRepositoryEmMemoria` por uma implementação com banco de dados no futuro sem alterar quem depende de `AlunoRepository`, e facilitam testes com repositórios falsos.

## Referências

- [Kotlin Docs — Interfaces](https://kotlinlang.org/docs/interfaces.html)
- [Kotlin Docs — Collections Overview](https://kotlinlang.org/docs/collections-overview.html)
- [Kotlin Docs — Null Safety](https://kotlinlang.org/docs/null-safety.html)
- [Kotlin Docs — Visibility Modifiers](https://kotlinlang.org/docs/visibility-modifiers.html)
- [Martin Fowler — Dependency Injection](https://martinfowler.com/articles/injection.html)
- [Baeldung — Spring Dependency Injection With Kotlin](https://www.baeldung.com/kotlin/spring-dependency-injection)
