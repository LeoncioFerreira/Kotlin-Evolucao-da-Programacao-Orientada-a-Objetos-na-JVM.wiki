<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Kotlin e aplicações mobile com Jetpack Compose</h1><p><strong>Responsável:</strong> André Wesley</p><h2>Kotlin no desenvolvimento Android</h2><p>O <strong>Kotlin</strong> é uma linguagem de programação moderna, estaticamente tipada e interoperável com Java. No desenvolvimento Android, ele é amplamente utilizado por possuir uma sintaxe concisa, recursos de segurança contra valores nulos e integração com as APIs da plataforma Android.</p><p>Kotlin pode ser utilizado tanto para implementar a lógica de uma aplicação quanto para desenvolver sua interface gráfica.</p><p>Um exemplo simples de função em Kotlin:</p><pre><code class="language-kotlin">fun saudacao(nome: String): String {
    return "Olá, $nome!"
}
</code></pre><p>A mesma função pode ser escrita de maneira mais concisa:</p><pre><code class="language-kotlin">fun saudacao(nome: String) = "Olá, $nome!"
</code></pre><p>No desenvolvimento Android moderno, Kotlin também pode ser utilizado em conjunto com o <strong>Jetpack Compose</strong> para construir interfaces diretamente através de código Kotlin.</p><hr><h2>Introdução ao Jetpack Compose</h2><p>O <strong>Jetpack Compose</strong> é o toolkit moderno do Android para criação de interfaces de usuário.</p><p>Com ele, componentes da interface podem ser definidos diretamente utilizando Kotlin, reduzindo a necessidade de criar arquivos XML separados para representar cada tela.</p><p>As interfaces no Compose são construídas principalmente através de funções chamadas <strong>Composable Functions</strong>, identificadas pela anotação <code inline="">@Composable</code>.</p><p>Exemplo:</p><pre><code class="language-kotlin">@Composable
fun Saudacao() {
    Text(text = "Olá, mundo!")
}
</code></pre><p>Nesse exemplo, a função <code inline="">Saudacao()</code> representa uma parte da interface e exibe um texto.</p><p>Uma função <code inline="">@Composable</code> pode utilizar outras funções composables, permitindo criar componentes menores e reutilizáveis.</p><p>Exemplo:</p><pre><code class="language-kotlin">@Composable
fun TelaPrincipal() {
    Column {
        Text("Bem-vindo!")

        Button(
            onClick = { }
        ) {
            Text("Continuar")
        }
    }
}
</code></pre><p>Nesse exemplo:</p><ul><li><p><code inline="">Column</code> organiza os elementos verticalmente;</p></li><li><p><code inline="">Text</code> apresenta um texto;</p></li><li><p><code inline="">Button</code> cria um botão;</p></li><li><p><code inline="">onClick</code> define o comportamento executado quando o botão é pressionado.</p></li></ul><hr><h2>Interface declarativa</h2><p>Uma das principais características do Jetpack Compose é a utilização de uma abordagem <strong>declarativa</strong>.</p><p>Em uma interface declarativa, o desenvolvedor descreve como a interface deve aparecer de acordo com o <strong>estado atual da aplicação</strong>.</p><p>Em vez de localizar manualmente um componente da tela e alterar seu conteúdo, o desenvolvedor informa qual conteúdo deve ser apresentado.</p><p>Exemplo:</p><pre><code class="language-kotlin">@Composable
fun Saudacao(nome: String) {
    Text(text = "Olá, $nome!")
}
</code></pre><p>A interface depende diretamente do valor recebido na variável <code inline="">nome</code>.</p><p>De maneira simplificada:</p><pre><code class="language-text">Estado da aplicação
        ↓
Função Composable
        ↓
Interface apresentada
</code></pre><p>Quando algum estado utilizado por uma função composable muda, o Jetpack Compose pode executar novamente as partes necessárias da interface.</p><p>Esse processo é chamado de <strong>recomposição</strong>.</p><p>Por exemplo, se inicialmente tivermos:</p><pre><code class="language-text">nome = "André"
</code></pre><p>A interface apresenta:</p><pre><code class="language-text">Olá, André!
</code></pre><p>Caso o estado seja alterado para:</p><pre><code class="language-text">nome = "Pedro"
</code></pre><p>A interface poderá ser recomposta e apresentar:</p><pre><code class="language-text">Olá, Pedro!
</code></pre><p>Dessa forma, a interface permanece sincronizada com os dados da aplicação.</p><hr><h2>Componentes e estado</h2><h3>Componentes</h3><p>No Jetpack Compose, uma interface é construída combinando diversos componentes reutilizáveis.</p><p>Um dos componentes mais básicos é o <code inline="">Text</code>:</p><pre><code class="language-kotlin">Text("Olá, mundo!")
</code></pre><p>Também é possível criar botões:</p><pre><code class="language-kotlin">Button(
    onClick = { }
) {
    Text("Clique aqui")
}
</code></pre><p>Campos de entrada podem ser criados utilizando <code inline="">TextField</code>:</p><pre><code class="language-kotlin">TextField(
    value = "",
    onValueChange = { }
)
</code></pre><p>Além dos componentes visuais, existem componentes responsáveis pela organização dos elementos.</p><h3>Column</h3><p>A <code inline="">Column</code> organiza componentes verticalmente.</p><pre><code class="language-kotlin">Column {
    Text("Primeiro elemento")
    Text("Segundo elemento")
    Text("Terceiro elemento")
}
</code></pre><p>Visualmente:</p><pre><code class="language-text">Primeiro elemento
Segundo elemento
Terceiro elemento
</code></pre><h3>Row</h3><p>A <code inline="">Row</code> organiza componentes horizontalmente.</p><pre><code class="language-kotlin">Row {
    Text("Esquerda")
    Text("Direita")
}
</code></pre><p>Visualmente:</p><pre><code class="language-text">Esquerda    Direita
</code></pre><h3>Estado</h3><p>O <strong>estado</strong> representa informações que podem mudar durante a execução da aplicação.</p><p>Alguns exemplos de estado são:</p><ul><li><p>texto digitado pelo usuário;</p></li><li><p>quantidade de vezes que um botão foi pressionado;</p></li><li><p>usuário autenticado;</p></li><li><p>opção selecionada;</p></li><li><p>produtos adicionados ao carrinho;</p></li><li><p>informações recebidas de um banco de dados.</p></li></ul><p>No Jetpack Compose, um estado pode ser criado utilizando <code inline="">mutableStateOf</code>.</p><p>Exemplo:</p><pre><code class="language-kotlin">@Composable
fun Contador() {

    var contador by remember {
        mutableStateOf(0)
    }

    Button(
        onClick = {
            contador++
        }
    ) {
        Text("Cliques: $contador")
    }
}
</code></pre><p>Nesse exemplo:</p><pre><code class="language-kotlin">mutableStateOf(0)
</code></pre><p>cria um estado cujo valor inicial é <code inline="">0</code>.</p><p>A função:</p><pre><code class="language-kotlin">remember
</code></pre><p>permite manter o valor durante as recomposições enquanto aquele componente permanecer na composição.</p><p>Quando o botão é pressionado:</p><pre><code class="language-kotlin">contador++
</code></pre><p>o estado é modificado.</p><p>O Compose identifica essa mudança e pode atualizar a interface para apresentar o novo valor.</p><p>Por exemplo:</p><pre><code class="language-text">Cliques: 0
</code></pre><p>Após um clique:</p><pre><code class="language-text">Cliques: 1
</code></pre><p>Após outro clique:</p><pre><code class="language-text">Cliques: 2
</code></pre><hr><h3>Fluxo unidirecional de dados</h3><p>Outro conceito importante no Jetpack Compose é o <strong>fluxo unidirecional de dados</strong>.</p><p>Nesse modelo, o estado é enviado para a interface, enquanto os eventos realizados pelo usuário são enviados de volta para a lógica responsável por controlar o estado.</p><p>De maneira simplificada:</p><pre><code class="language-text">Estado
  ↓
Interface
  ↑
Eventos
</code></pre><p>Exemplo:</p><pre><code class="language-kotlin">@Composable
fun Contador(
    contador: Int,
    aoClicar: () -&gt; Unit
) {
    Button(
        onClick = aoClicar
    ) {
        Text("Cliques: $contador")
    }
}
</code></pre><p>Nesse caso, a função não controla diretamente o estado.</p><p>Ela recebe:</p><ul><li><p><code inline="">contador</code>: valor que deve ser apresentado;</p></li><li><p><code inline="">aoClicar</code>: ação que deve acontecer quando o botão for pressionado.</p></li></ul><p>Essa abordagem ajuda a separar a interface da lógica da aplicação.</p><hr><h2>Comparação com interfaces Android tradicionais</h2><p>Antes da adoção do Jetpack Compose, interfaces Android eram tradicionalmente desenvolvidas utilizando o sistema de <strong>Views</strong>, muitas vezes combinado com arquivos XML.</p><p>Nesse modelo, a estrutura visual da aplicação normalmente fica em arquivos XML, enquanto a lógica é escrita em Kotlin ou Java.</p><h3>Interface utilizando XML</h3><p>Um botão poderia ser declarado da seguinte maneira:</p><pre><code class="language-xml">&lt;Button
    android:id="@+id/botao"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Clique aqui" /&gt;
</code></pre><p>Posteriormente, o código Kotlin poderia acessar esse elemento e definir seu comportamento.</p><h3>Interface utilizando Jetpack Compose</h3><p>No Compose, um botão semelhante pode ser criado diretamente em Kotlin:</p><pre><code class="language-kotlin">Button(
    onClick = {
        println("Botão pressionado")
    }
) {
    Text("Clique aqui")
}
</code></pre><p>Dessa forma, a declaração visual e parte do comportamento ficam mais próximas no código.</p><h3>Comparação</h3>
Característica | Android tradicional | Jetpack Compose
-- | -- | --
Linguagem da interface | XML e Kotlin/Java | Kotlin
Modelo | Predominantemente imperativo | Declarativo
Texto | TextView | Text
Botão | Button no XML/View | Button composable
Organização vertical | LinearLayout | Column
Organização horizontal | LinearLayout | Row
Atualização da interface | Alteração manual das Views | Estado e recomposição
Componentes reutilizáveis | Views e layouts | Funções @Composable
Estado | Normalmente controlado separadamente | Integrado ao modelo declarativo

<p>O Jetpack Compose não exige que aplicações antigas sejam completamente reescritas.</p><p>Compose e o sistema tradicional de Views podem coexistir dentro de um mesmo projeto, permitindo uma migração gradual.</p><hr><h2>Exemplos</h2><h3>Exemplo 1 — Texto simples</h3><pre><code class="language-kotlin">@Composable
fun Mensagem() {
    Text("Minha primeira interface com Compose")
}
</code></pre><p>A função apresenta apenas um texto na tela.</p><hr><h3>Exemplo 2 — Botão</h3><pre><code class="language-kotlin">@Composable
fun MeuBotao() {

    Button(
        onClick = {
            println("Botão pressionado")
        }
    ) {
        Text("Clique")
    }
}
</code></pre><p>Quando o usuário pressiona o botão, o código definido dentro do <code inline="">onClick</code> é executado.</p><hr><h3>Exemplo 3 — Contador</h3><pre><code class="language-kotlin">@Composable
fun Contador() {

    var contador by remember {
        mutableStateOf(0)
    }

    Column {

        Text(
            text = "Quantidade: $contador"
        )

        Button(
            onClick = {
                contador++
            }
        ) {
            Text("Adicionar")
        }
    }
}
</code></pre><p>Nesse exemplo, o estado <code inline="">contador</code> é alterado sempre que o botão é pressionado.</p><p>A interface é então atualizada para apresentar o novo valor.</p><hr><h3>Exemplo 4 — Campo de texto</h3><pre><code class="language-kotlin">@Composable
fun CampoNome() {

    var nome by remember {
        mutableStateOf("")
    }

    TextField(
        value = nome,
        onValueChange = {
            nome = it
        },
        label = {
            Text("Nome")
        }
    )
}
</code></pre><p>Nesse exemplo, o valor digitado pelo usuário é armazenado na variável <code inline="">nome</code>.</p><p>O parâmetro:</p><pre><code class="language-kotlin">value = nome
</code></pre><p>define o texto atual do campo.</p><p>Enquanto:</p><pre><code class="language-kotlin">onValueChange = {
    nome = it
}
</code></pre><p>atualiza o estado quando o usuário digita alguma informação.</p><hr><h3>Exemplo 5 — Tela simples de login</h3><pre><code class="language-kotlin">@Composable
fun TelaLogin() {

    var email by remember {
        mutableStateOf("")
    }

    var senha by remember {
        mutableStateOf("")
    }

    Column {

        Text("Login")

        TextField(
            value = email,
            onValueChange = {
                email = it
            },
            label = {
                Text("E-mail")
            }
        )

        TextField(
            value = senha,
            onValueChange = {
                senha = it
            },
            label = {
                Text("Senha")
            }
        )

        Button(
            onClick = {
                println("Login solicitado")
            }
        ) {
            Text("Entrar")
        }
    }
}
</code></pre><p>Nesse exemplo existem dois estados:</p><pre><code class="language-kotlin">email
</code></pre><p>e:</p><pre><code class="language-kotlin">senha
</code></pre><p>Cada um armazena as informações digitadas pelo usuário.</p><p>Os componentes utilizados são:</p><ul><li><p><code inline="">Column</code>;</p></li><li><p><code inline="">Text</code>;</p></li><li><p><code inline="">TextField</code>;</p></li><li><p><code inline="">Button</code>.</p></li></ul><p>Esse exemplo demonstra como funções, estados e componentes podem ser combinados para construir uma interface Android utilizando somente Kotlin.</p><hr><h2>Vantagens e limitações</h2><h3>Vantagens</h3><p>O Jetpack Compose apresenta diversas vantagens para o desenvolvimento Android moderno.</p><h4>Código mais conciso</h4><p>A construção das interfaces pode exigir menos código repetitivo quando comparada a determinadas implementações baseadas em Views e XML.</p><p>Por exemplo:</p><pre><code class="language-kotlin">Text("Olá")
</code></pre><p>é suficiente para criar um componente de texto simples.</p><h4>Interface declarativa</h4><p>O desenvolvedor descreve como a interface deve aparecer de acordo com o estado atual da aplicação.</p><p>Isso reduz a necessidade de modificar manualmente componentes sempre que os dados mudam.</p><h4>Componentes reutilizáveis</h4><p>Funções <code inline="">@Composable</code> podem ser utilizadas como componentes reutilizáveis.</p><p>Exemplo:</p><pre><code class="language-kotlin">@Composable
fun BotaoPrincipal(texto: String) {
    Button(
        onClick = { }
    ) {
        Text(texto)
    }
}
</code></pre><p>Depois, o mesmo componente pode ser utilizado em diferentes partes da aplicação:</p><pre><code class="language-kotlin">BotaoPrincipal("Entrar")
BotaoPrincipal("Cadastrar")
BotaoPrincipal("Continuar")
</code></pre><h4>Integração com Kotlin</h4><p>A interface é criada utilizando a própria linguagem Kotlin.</p><p>Isso permite aproveitar recursos como:</p><ul><li><p>funções;</p></li><li><p>classes;</p></li><li><p>lambdas;</p></li><li><p>condicionais;</p></li><li><p>coleções;</p></li><li><p>propriedades;</p></li><li><p>tratamento de nulidade.</p></li></ul><h4>Gerenciamento de estado</h4><p>O Compose possui APIs específicas para trabalhar com estados e atualizar a interface quando determinadas informações mudam.</p><h4>Interoperabilidade</h4><p>Jetpack Compose pode coexistir com aplicações Android que ainda utilizam Views e XML.</p><p>Isso permite que projetos existentes adotem Compose gradualmente.</p><hr><h3>Limitações</h3><p>Apesar de suas vantagens, existem alguns desafios.</p><h4>Curva de aprendizado</h4><p>Desenvolvedores acostumados com XML e Views precisam aprender novos conceitos, como:</p><ul><li><p>composição;</p></li><li><p>recomposição;</p></li><li><p>estado;</p></li><li><p>state hoisting;</p></li><li><p>funções composables.</p></li></ul><h4>Gerenciamento de estado</h4><p>Em aplicações maiores, deixar todos os estados dentro das funções composables pode dificultar a manutenção.</p><p>Por isso, é importante utilizar uma arquitetura adequada e separar interface, regras de negócio e estado.</p><h4>Recomposição</h4><p>O desenvolvedor precisa compreender como o processo de recomposição funciona.</p><p>Uma implementação inadequada pode provocar processamento desnecessário.</p><h4>Projetos legados</h4><p>Aplicações antigas podem possuir uma grande quantidade de código baseado em XML e Views.</p><p>Nesse cenário, migrar toda a aplicação de uma única vez pode ser trabalhoso e desnecessário.</p><h4>Mudança de paradigma</h4><p>A abordagem declarativa exige uma maneira diferente de pensar em interfaces.</p><p>No modelo tradicional, o desenvolvedor poderia pensar:</p><pre><code class="language-text">Encontre o TextView
↓
Altere seu texto
</code></pre><p>No Compose, o pensamento passa a ser:</p><pre><code class="language-text">Este é o estado atual
↓
Esta é a interface correspondente
</code></pre><p>Essa mudança pode exigir adaptação por parte de desenvolvedores acostumados ao modelo tradicional.</p><hr><h2>Referências</h2><ul><li><p><a href="https://developer.android.com/compose">Android Developers — Jetpack Compose</a></p></li><li><p><a href="https://developer.android.com/develop/ui/compose/documentation">Android Developers — Get started with Jetpack Compose</a></p></li><li><p><a href="https://developer.android.com/develop/ui/compose/mental-model">Android Developers — Thinking in Compose</a></p></li><li><p><a href="https://developer.android.com/develop/ui/compose/state">Android Developers — State and Jetpack Compose</a></p></li><li><p><a href="https://developer.android.com/develop/ui/compose/state-hoisting">Android Developers — State hoisting in Jetpack Compose</a></p></li><li><p><a href="https://developer.android.com/develop/ui/views/layout/declaring-layout">Android Developers — Layouts in Views</a></p></li><li><p><a href="https://developer.android.com/kotlin">Android Developers — Kotlin and Android</a></p></li><li><p><a href="https://kotlinlang.org/docs/android-overview.html">Kotlin Documentation — Kotlin for Android</a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># Kotlin e aplicações mobile com Jetpack Compose

**Responsável:** André Wesley

## Kotlin no desenvolvimento Android

O **Kotlin** é uma linguagem de programação moderna, estaticamente tipada e interoperável com Java. No desenvolvimento Android, ele é amplamente utilizado por possuir uma sintaxe concisa, recursos de segurança contra valores nulos e integração com as APIs da plataforma Android.

Kotlin pode ser utilizado tanto para implementar a lógica de uma aplicação quanto para desenvolver sua interface gráfica.

Um exemplo simples de função em Kotlin:

```kotlin
fun saudacao(nome: String): String {
    return "Olá, $nome!"
}
```

A mesma função pode ser escrita de maneira mais concisa:

```kotlin
fun saudacao(nome: String) = "Olá, $nome!"
```

No desenvolvimento Android moderno, Kotlin também pode ser utilizado em conjunto com o **Jetpack Compose** para construir interfaces diretamente através de código Kotlin.

---

## Introdução ao Jetpack Compose

O **Jetpack Compose** é o toolkit moderno do Android para criação de interfaces de usuário.

Com ele, componentes da interface podem ser definidos diretamente utilizando Kotlin, reduzindo a necessidade de criar arquivos XML separados para representar cada tela.

As interfaces no Compose são construídas principalmente através de funções chamadas **Composable Functions**, identificadas pela anotação `@Composable`.

Exemplo:

```kotlin
@Composable
fun Saudacao() {
    Text(text = "Olá, mundo!")
}
```

Nesse exemplo, a função `Saudacao()` representa uma parte da interface e exibe um texto.

Uma função `@Composable` pode utilizar outras funções composables, permitindo criar componentes menores e reutilizáveis.

Exemplo:

```kotlin
@Composable
fun TelaPrincipal() {
    Column {
        Text("Bem-vindo!")

        Button(
            onClick = { }
        ) {
            Text("Continuar")
        }
    }
}
```

Nesse exemplo:

* `Column` organiza os elementos verticalmente;
* `Text` apresenta um texto;
* `Button` cria um botão;
* `onClick` define o comportamento executado quando o botão é pressionado.

---

## Interface declarativa

Uma das principais características do Jetpack Compose é a utilização de uma abordagem **declarativa**.

Em uma interface declarativa, o desenvolvedor descreve como a interface deve aparecer de acordo com o **estado atual da aplicação**.

Em vez de localizar manualmente um componente da tela e alterar seu conteúdo, o desenvolvedor informa qual conteúdo deve ser apresentado.

Exemplo:

```kotlin
@Composable
fun Saudacao(nome: String) {
    Text(text = "Olá, $nome!")
}
```

A interface depende diretamente do valor recebido na variável `nome`.

De maneira simplificada:

```text
Estado da aplicação
        ↓
Função Composable
        ↓
Interface apresentada
```

Quando algum estado utilizado por uma função composable muda, o Jetpack Compose pode executar novamente as partes necessárias da interface.

Esse processo é chamado de **recomposição**.

Por exemplo, se inicialmente tivermos:

```text
nome = "André"
```

A interface apresenta:

```text
Olá, André!
```

Caso o estado seja alterado para:

```text
nome = "Pedro"
```

A interface poderá ser recomposta e apresentar:

```text
Olá, Pedro!
```

Dessa forma, a interface permanece sincronizada com os dados da aplicação.

---

## Componentes e estado

### Componentes

No Jetpack Compose, uma interface é construída combinando diversos componentes reutilizáveis.

Um dos componentes mais básicos é o `Text`:

```kotlin
Text("Olá, mundo!")
```

Também é possível criar botões:

```kotlin
Button(
    onClick = { }
) {
    Text("Clique aqui")
}
```

Campos de entrada podem ser criados utilizando `TextField`:

```kotlin
TextField(
    value = "",
    onValueChange = { }
)
```

Além dos componentes visuais, existem componentes responsáveis pela organização dos elementos.

### Column

A `Column` organiza componentes verticalmente.

```kotlin
Column {
    Text("Primeiro elemento")
    Text("Segundo elemento")
    Text("Terceiro elemento")
}
```

Visualmente:

```text
Primeiro elemento
Segundo elemento
Terceiro elemento
```

### Row

A `Row` organiza componentes horizontalmente.

```kotlin
Row {
    Text("Esquerda")
    Text("Direita")
}
```

Visualmente:

```text
Esquerda    Direita
```

### Estado

O **estado** representa informações que podem mudar durante a execução da aplicação.

Alguns exemplos de estado são:

* texto digitado pelo usuário;
* quantidade de vezes que um botão foi pressionado;
* usuário autenticado;
* opção selecionada;
* produtos adicionados ao carrinho;
* informações recebidas de um banco de dados.

No Jetpack Compose, um estado pode ser criado utilizando `mutableStateOf`.

Exemplo:

```kotlin
@Composable
fun Contador() {

    var contador by remember {
        mutableStateOf(0)
    }

    Button(
        onClick = {
            contador++
        }
    ) {
        Text("Cliques: $contador")
    }
}
```

Nesse exemplo:

```kotlin
mutableStateOf(0)
```

cria um estado cujo valor inicial é `0`.

A função:

```kotlin
remember
```

permite manter o valor durante as recomposições enquanto aquele componente permanecer na composição.

Quando o botão é pressionado:

```kotlin
contador++
```

o estado é modificado.

O Compose identifica essa mudança e pode atualizar a interface para apresentar o novo valor.

Por exemplo:

```text
Cliques: 0
```

Após um clique:

```text
Cliques: 1
```

Após outro clique:

```text
Cliques: 2
```

---

### Fluxo unidirecional de dados

Outro conceito importante no Jetpack Compose é o **fluxo unidirecional de dados**.

Nesse modelo, o estado é enviado para a interface, enquanto os eventos realizados pelo usuário são enviados de volta para a lógica responsável por controlar o estado.

De maneira simplificada:

```text
Estado
  ↓
Interface
  ↑
Eventos
```

Exemplo:

```kotlin
@Composable
fun Contador(
    contador: Int,
    aoClicar: () -> Unit
) {
    Button(
        onClick = aoClicar
    ) {
        Text("Cliques: $contador")
    }
}
```

Nesse caso, a função não controla diretamente o estado.

Ela recebe:

* `contador`: valor que deve ser apresentado;
* `aoClicar`: ação que deve acontecer quando o botão for pressionado.

Essa abordagem ajuda a separar a interface da lógica da aplicação.

---

## Comparação com interfaces Android tradicionais

Antes da adoção do Jetpack Compose, interfaces Android eram tradicionalmente desenvolvidas utilizando o sistema de **Views**, muitas vezes combinado com arquivos XML.

Nesse modelo, a estrutura visual da aplicação normalmente fica em arquivos XML, enquanto a lógica é escrita em Kotlin ou Java.

### Interface utilizando XML

Um botão poderia ser declarado da seguinte maneira:

```xml
<Button
    android:id="@+id/botao"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Clique aqui" />
```

Posteriormente, o código Kotlin poderia acessar esse elemento e definir seu comportamento.

### Interface utilizando Jetpack Compose

No Compose, um botão semelhante pode ser criado diretamente em Kotlin:

```kotlin
Button(
    onClick = {
        println("Botão pressionado")
    }
) {
    Text("Clique aqui")
}
```

Dessa forma, a declaração visual e parte do comportamento ficam mais próximas no código.

### Comparação

| Característica            | Android tradicional                  | Jetpack Compose                 |
| ------------------------- | ------------------------------------ | ------------------------------- |
| Linguagem da interface    | XML e Kotlin/Java                    | Kotlin                          |
| Modelo                    | Predominantemente imperativo         | Declarativo                     |
| Texto                     | `TextView`                           | `Text`                          |
| Botão                     | `Button` no XML/View                 | `Button` composable             |
| Organização vertical      | `LinearLayout`                       | `Column`                        |
| Organização horizontal    | `LinearLayout`                       | `Row`                           |
| Atualização da interface  | Alteração manual das Views           | Estado e recomposição           |
| Componentes reutilizáveis | Views e layouts                      | Funções `@Composable`           |
| Estado                    | Normalmente controlado separadamente | Integrado ao modelo declarativo |

O Jetpack Compose não exige que aplicações antigas sejam completamente reescritas.

Compose e o sistema tradicional de Views podem coexistir dentro de um mesmo projeto, permitindo uma migração gradual.

---

## Exemplos

### Exemplo 1 — Texto simples

```kotlin
@Composable
fun Mensagem() {
    Text("Minha primeira interface com Compose")
}
```

A função apresenta apenas um texto na tela.

---

### Exemplo 2 — Botão

```kotlin
@Composable
fun MeuBotao() {

    Button(
        onClick = {
            println("Botão pressionado")
        }
    ) {
        Text("Clique")
    }
}
```

Quando o usuário pressiona o botão, o código definido dentro do `onClick` é executado.

---

### Exemplo 3 — Contador

```kotlin
@Composable
fun Contador() {

    var contador by remember {
        mutableStateOf(0)
    }

    Column {

        Text(
            text = "Quantidade: $contador"
        )

        Button(
            onClick = {
                contador++
            }
        ) {
            Text("Adicionar")
        }
    }
}
```

Nesse exemplo, o estado `contador` é alterado sempre que o botão é pressionado.

A interface é então atualizada para apresentar o novo valor.

---

### Exemplo 4 — Campo de texto

```kotlin
@Composable
fun CampoNome() {

    var nome by remember {
        mutableStateOf("")
    }

    TextField(
        value = nome,
        onValueChange = {
            nome = it
        },
        label = {
            Text("Nome")
        }
    )
}
```

Nesse exemplo, o valor digitado pelo usuário é armazenado na variável `nome`.

O parâmetro:

```kotlin
value = nome
```

define o texto atual do campo.

Enquanto:

```kotlin
onValueChange = {
    nome = it
}
```

atualiza o estado quando o usuário digita alguma informação.

---

### Exemplo 5 — Tela simples de login

```kotlin
@Composable
fun TelaLogin() {

    var email by remember {
        mutableStateOf("")
    }

    var senha by remember {
        mutableStateOf("")
    }

    Column {

        Text("Login")

        TextField(
            value = email,
            onValueChange = {
                email = it
            },
            label = {
                Text("E-mail")
            }
        )

        TextField(
            value = senha,
            onValueChange = {
                senha = it
            },
            label = {
                Text("Senha")
            }
        )

        Button(
            onClick = {
                println("Login solicitado")
            }
        ) {
            Text("Entrar")
        }
    }
}
```

Nesse exemplo existem dois estados:

```kotlin
email
```

e:

```kotlin
senha
```

Cada um armazena as informações digitadas pelo usuário.

Os componentes utilizados são:

* `Column`;
* `Text`;
* `TextField`;
* `Button`.

Esse exemplo demonstra como funções, estados e componentes podem ser combinados para construir uma interface Android utilizando somente Kotlin.

---

## Vantagens e limitações

### Vantagens

O Jetpack Compose apresenta diversas vantagens para o desenvolvimento Android moderno.

#### Código mais conciso

A construção das interfaces pode exigir menos código repetitivo quando comparada a determinadas implementações baseadas em Views e XML.

Por exemplo:

```kotlin
Text("Olá")
```

é suficiente para criar um componente de texto simples.

#### Interface declarativa

O desenvolvedor descreve como a interface deve aparecer de acordo com o estado atual da aplicação.

Isso reduz a necessidade de modificar manualmente componentes sempre que os dados mudam.

#### Componentes reutilizáveis

Funções `@Composable` podem ser utilizadas como componentes reutilizáveis.

Exemplo:

```kotlin
@Composable
fun BotaoPrincipal(texto: String) {
    Button(
        onClick = { }
    ) {
        Text(texto)
    }
}
```

Depois, o mesmo componente pode ser utilizado em diferentes partes da aplicação:

```kotlin
BotaoPrincipal("Entrar")
BotaoPrincipal("Cadastrar")
BotaoPrincipal("Continuar")
```

#### Integração com Kotlin

A interface é criada utilizando a própria linguagem Kotlin.

Isso permite aproveitar recursos como:

* funções;
* classes;
* lambdas;
* condicionais;
* coleções;
* propriedades;
* tratamento de nulidade.

#### Gerenciamento de estado

O Compose possui APIs específicas para trabalhar com estados e atualizar a interface quando determinadas informações mudam.

#### Interoperabilidade

Jetpack Compose pode coexistir com aplicações Android que ainda utilizam Views e XML.

Isso permite que projetos existentes adotem Compose gradualmente.

---

### Limitações

Apesar de suas vantagens, existem alguns desafios.

#### Curva de aprendizado

Desenvolvedores acostumados com XML e Views precisam aprender novos conceitos, como:

* composição;
* recomposição;
* estado;
* state hoisting;
* funções composables.

#### Gerenciamento de estado

Em aplicações maiores, deixar todos os estados dentro das funções composables pode dificultar a manutenção.

Por isso, é importante utilizar uma arquitetura adequada e separar interface, regras de negócio e estado.

#### Recomposição

O desenvolvedor precisa compreender como o processo de recomposição funciona.

Uma implementação inadequada pode provocar processamento desnecessário.

#### Projetos legados

Aplicações antigas podem possuir uma grande quantidade de código baseado em XML e Views.

Nesse cenário, migrar toda a aplicação de uma única vez pode ser trabalhoso e desnecessário.

#### Mudança de paradigma

A abordagem declarativa exige uma maneira diferente de pensar em interfaces.

No modelo tradicional, o desenvolvedor poderia pensar:

```text
Encontre o TextView
↓
Altere seu texto
```

No Compose, o pensamento passa a ser:

```text
Este é o estado atual
↓
Esta é a interface correspondente
```

Essa mudança pode exigir adaptação por parte de desenvolvedores acostumados ao modelo tradicional.

---

## Referências

* [[Android Developers — Jetpack Compose](https://developer.android.com/compose)](https://developer.android.com/compose)
* [[Android Developers — Get started with Jetpack Compose](https://developer.android.com/develop/ui/compose/documentation)](https://developer.android.com/develop/ui/compose/documentation)
* [[Android Developers — Thinking in Compose](https://developer.android.com/develop/ui/compose/mental-model)](https://developer.android.com/develop/ui/compose/mental-model)
* [[Android Developers — State and Jetpack Compose](https://developer.android.com/develop/ui/compose/state)](https://developer.android.com/develop/ui/compose/state)
* [[Android Developers — State hoisting in Jetpack Compose](https://developer.android.com/develop/ui/compose/state-hoisting)](https://developer.android.com/develop/ui/compose/state-hoisting)
* [[Android Developers — Layouts in Views](https://developer.android.com/develop/ui/views/layout/declaring-layout)](https://developer.android.com/develop/ui/views/layout/declaring-layout)
* [[Android Developers — Kotlin and Android](https://developer.android.com/kotlin)](https://developer.android.com/kotlin)
* [[Kotlin Documentation — Kotlin for Android](https://kotlinlang.org/docs/android-overview.html)](https://kotlinlang.org/docs/android-overview.html)