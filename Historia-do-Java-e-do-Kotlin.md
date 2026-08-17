# História do Java e do Kotlin

**Responsável:** Salomão

# A História do Java, da JVM e do Kotlin

Este documento detalha a evolução histórica do Java, sua Máquina Virtual (JVM) e a ascensão do Kotlin, culminando na adoção oficial pelo ecossistema Android. A história da criação do Java e da JVM é marcada por uma mistura de visão técnica refinada, reveses comerciais e um dos piores e melhores momentos de timing da história da computação.

## 1. As Origens do Java e da JVM (1991–1995)

### Contexto Histórico: O Cenário Técnico em 1991
No início da década de 1990, a Sun Microsystems dominava o mercado de estações de trabalho Unix para empresas. No entanto, executivos e engenheiros antenados perceberam uma nova tendência emergente: a conversão de aparelhos eletrônicos do dia a dia em dispositivos digitais e interativos. Em dezembro de 1990, o engenheiro Patrick Naughton escreveu um memorando crítico à diretoria da Sun, afirmando que a empresa estava perdendo a corrida da inovação em software. A resposta de Scott McNealy (CEO) e Bill Joy (cofundador) foi dar liberdade total para Naughton montar uma equipe secreta com os melhores talentos da empresa.

### O Projeto Green e o Dispositivo Star7 (1991–1992)
Em abril de 1991, Naughton uniu-se a **James Gosling** e **Mike Sheridan** para fundar o **Green Project**, instalado em um escritório discreto em Sand Hill Road, na Califórnia.
* **O Objetivo:** Criar um ecossistema de software para dispositivos inteligentes conectados (televisores interativos, decodificadores de TV a cabo, PDAs).
* **O Problema do C e C++:** James Gosling tentou inicialmente criar o projeto usando C++, porém a linguagem apresentava limitações graves para esse cenário. O C++ gerava código compilado específico para uma CPU física (como x86 ou SPARC), significando que se o fabricante mudasse o chip do aparelho, todo o software precisava ser reescrito e recompilado. Além disso, ponteiros e liberação de memória manual causavam vazamentos (*memory leaks*) e travamentos imprevisíveis. Por fim, faltava um ambiente protegido para executar código vindo da rede sem corromper o sistema.

Diante disso, Gosling começou a desenhar uma nova linguagem chamada **Oak** (o protótipo do Java) e um sistema operacional portátil chamado **Green OS**. Em 1992, a equipe produziu o **Star7** (*7), um dispositivo portátil revolucionário com tela sensível ao toque, interface gráfica animada e uma mascote interativa chamada **Duke** (criada por Joe Palrang), que mais tarde se tornaria a mascote oficial do Java.

### A Sacada Genial: A JVM e o Bytecode
Para resolver a incompatibilidade entre diferentes processadores, Gosling aperfeiçoou o conceito de Máquina Virtual e Bytecode (uma ideia com raízes em linguagens como UCSD Pascal e Smalltalk).
1.  **Compilação em Duas Etapas:** O compilador Java (javac) não produz código de máquina diretamente (assembly nativo da CPU). Ele traduz o código-fonte para um formato intermediário abstrato chamado **Bytecode** (`.class`), que é um conjunto de instruções otimizado para uma CPU virtual genérica.
2.  **O Papel da JVM (Java Virtual Machine):** A JVM é o programa concreto instalado no sistema operacional do dispositivo físico (Windows, Linux, macOS, eletrônicos). Ela contém o Class Loader (que carrega as classes na memória), a estrutura de memória dividida em Heap, Stack e Method Area, e o Execution Engine, que traduz o bytecode para instruções nativas do processador em tempo real.
3.  **Garbage Collector:** A JVM assumiu o controle total da alocação de memória. O Garbage Collector rastreia os objetos sem uso no Heap e limpa a memória automaticamente, eliminando a classe mais comum de bugs do C/C++.

### A Crise de 1993 e o Pivô para a Web
Apesar do sucesso técnico do Star7, o projeto comercial falhou. A Sun tentou vender a tecnologia para operadoras de TV a cabo, mas as empresas acharam a arquitetura cara e avançada demais. No entanto, entre 1993 e 1994, o surgimento do navegador NCSA Mosaic e a explosão da World Wide Web transformaram a indústria. Gosling e Naughton perceberam que a Web conectava computadores totalmente heterogêneos e necessitava de conteúdo dinâmico e executável. Em 1994, criaram o **HotJava** (inicialmente WebRunner), um navegador que conseguia baixar pequenos programas pela rede e executá-los com segurança dentro das páginas - nasciam os **Applets**.

### De Oak a Java: O Lançamento em 1995
Quando a Sun decidiu lançar o Oak comercialmente em 1994, descobriu-se que a marca já estava registrada pela Oak Technology. Após um *brainstorming*, escolheram o nome **Java** (inspirado no café da Indonésia que os desenvolvedores consumiam). No dia 23 de Maio de 1995, na conferência SunWorld, a linguagem foi anunciada oficialmente. O evento contou com Marc Andreessen, cofundador da Netscape, anunciando que o Netscape Navigator integraria suporte nativo ao Java.

| Característica | C / C++ (Início dos anos 90) | Java / JVM (1995) |
|---|---|---|
| **Portabilidade** | Compilação direta por arquitetura física | "Write Once, Run Anywhere" via Bytecode |
| **Gestão de Memória** | Manual (malloc/free, new/delete) | Automática via Garbage Collector |
| **Segurança** | Acesso direto a endereços de memória física | *Sandbox* e verificação prévia de Bytecode |
| **Execução em Rede** | Insegura e complexa | Nativa para download e execução segura |

---

## 2. A Ascensão e Domínio do Java (1996–2010)

O Java não conquistou os navegadores em longo prazo, mas o design da JVM provou ser tão eficiente que se tornou o motor por trás dos maiores sistemas bancários, corporativos e de inteligência de dados do mundo.
* **1996:** Lançamento do JDK 1.0. Foco em back-end corporativo devido à robustez, Garbage Collection e threading.
* **1999 (J2EE):** Estabeleceu o Java como padrão para software corporativo (computação distribuída, serviços web).
* **2004 (Java 5.0 - Tiger):** Modernização da linguagem (Generics, anotações, enums).
* **2006 (OpenJDK):** Sun libera a plataforma sob a licença GNU GPL, garantindo longevidade.
* **2010:** Oracle adquire a Sun Microsystems e assume a linguagem.

---

## 3. O Nascimento e a Ascensão do Kotlin (2010–Presente)

### Os Problemas do Java no Final dos Anos 2000
O ecossistema mobile do Google ficou anos "preso" a versões antigas do Java enquanto a linguagem no resto da indústria continuava evoluindo. A JetBrains (criadora do IntelliJ IDEA) sofria com as limitações do Java e iniciou avaliações sobre linguagens alternativas da época, como Scala e Groovy, decidindo por criar sua própria solução.
* **Estagnação e Verbosidade:** O Android operava estagnado no Java 6 (com suporte parcial ao Java 7), limitando o acesso a recursos modernos como lambdas e streams. Lidar com código assíncrono exigia classes anônimas gigantescas e estruturas repetitivas.
* **O "Billion-Dollar Mistake":** Era necessário utilizar código excessivamente defensivo contra chamadas nulas (NullPointerException), gerando frustração crônica.

### O Projeto Kotlin (2011)
Em julho de 2011, Andrey Breslav (Lead Language Designer) anunciou o Kotlin para o mundo. Dmitry Jemerov e a equipe da JetBrains lideraram a criação de uma linguagem pragmática:
* **Interoperabilidade Total:** Seu compilador gerava bytecode totalmente compatível com a versão antiga do Java exigida pelo Android, permitindo que a adoção convivesse com o legado.
* **Segurança de Nulos:** Projetada com foco em segurança nativa contra nulos (*Null Safety*).
* **Concisão e Velocidade:** Objetivos fortes de compilação rápida e escrita simplificada de sintaxe moderna.

---

## 4. A Adoção Oficial pelo Android

O desenvolvimento Android enfrentava o gargalo da máquina virtual antiga (Dalvik e ART) e da intensa batalha judicial entre Oracle e Google pelo uso das APIs do Java.
A comunidade adotou o Kotlin de forma orgânica. Em 2014, Jake Wharton (engenheiro da Square) publicou um estudo de viabilidade demonstrando que o Kotlin não trazia custo de performance para a plataforma. Isso acelerou a adoção por grandes aplicativos, como Pinterest e Trello, antes de qualquer movimento oficial.

* **2017 (Google I/O):** A equipe do Android (incluindo Stephanie Cuthbertson) anuncia o suporte oficial e nativo ao Kotlin como linguagem de primeira classe para Android, integrada diretamente ao Android Studio.
* **2019 ("Kotlin-First"):** O Google oficializou a diretriz "Kotlin-First", passando a focar o desenvolvimento prioritariamente em Kotlin para novas APIs, citando a expressiva redução de travamentos por erro de memória.
* **2021:** Lançamento do Jetpack Compose, novo toolkit declarativo de interface gráfica para Android, construído 100% com recursos avançados do Kotlin.
* **2024+:** Chegada do Kotlin 2.0 com o novo compilador K2 e consolidação do Kotlin Multiplatform (KMP), permitindo compartilhar código de regras de negócio entre Android e iOS.

---

## 5. Objetivos Centrais do Kotlin (Resumo)

Três fatores principais guiaram a decisão estratégica do Google, alinhados aos objetivos da linguagem:
1.  **Pragmatismo e Concisão:** Aumento de produtividade através da redução drástica no volume de código.
2.  **Segurança (*Null Safety*):** A eliminação nativa do *NullPointerException* aumentou a estabilidade dos aplicativos da Play Store e reduziu custos operacionais.
3.  **Interoperabilidade Absoluta:** Nenhuma empresa precisou reescrever projetos inteiros; arquivos `.kt` e `.java` conviviam perfeitamente na mesma aplicação.
4.  **Independência:** Google e JetBrains criaram a Kotlin Foundation para gerenciar a marca e garantir que a linguagem permanecesse neutra e imune a disputas corporativas.
5.  **Multiplataforma (KMP):** Compartilhamento de código entre ecossistemas diferentes, confirmando a robustez de seu design.

---

## 6. Fontes e Referências

**Sobre Java e a JVM:**
* *Java: The Complete Reference* (Herbert Schildt) - Detalha a criação do projeto Oak, a equipe do Green Project, o dispositivo Star7 e o pivô para a Web.
* *The Java History Timeline* (Oracle) - Linha do tempo da linguagem desde a fundação em 1991.
* Especificação da JVM (*The Java Virtual Machine Specification* - Oracle) - Explica a arquitetura interna (Class Loader, Heap, Garbage Collector e Execution Engine).
* Entrevistas e Palestras de James Gosling (IEEE Spectrum, Wired, QCon, JVM Language Summit) - Detalham as frustrações com C/C++.

**Sobre Kotlin e Android:**
* *Kotlin in Action* (Dmitry Jemerov e Svetlana Isakova) - Fonte primária que explica as motivações da JetBrains e as avaliações sobre alternativas da época.
* Post de Lançamento: *Project Kotlin* (Blog da JetBrains, Julho de 2011) - Escrito por Andrey Breslav.
* Vídeo do *Google I/O 2017 - Keynote* (YouTube / Google Developers) - Momento do anúncio nativo.
* Comunicado *Android is Kotlin-first* (Blog de Desenvolvedores Android, Maio de 2019) - Anúncio da mudança de paradigma da plataforma.
* Documentação Oficial (kotlinlang.org) - Confirma dados sobre Null Safety e KMP.