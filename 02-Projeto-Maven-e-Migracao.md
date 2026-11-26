# 02. Projeto Maven: Conceitos, Vantagens e Migração Segura

[⬅️ Aula Anterior: Projeto Java Comum](01-Projeto-Java-Comum) · [🏠 Início](Home) · [Próxima Aula: Java Swing ➡️](03-Java-Swing-e-Interface-da-Urna)

---

## 📋 Sumário

1. [O que é o Maven e por que ele existe?](#1-o-que-é-o-maven-e-por-que-ele-existe)
2. [Estrutura padrão de pastas de um projeto Maven](#2-estrutura-padrão-de-pastas-de-um-projeto-maven)
3. [Entendendo o arquivo `pom.xml` passo a passo](#3-entendendo-o-arquivo-pomxml-passo-a-passo)
4. [Criando um projeto Maven do zero (IntelliJ e NetBeans)](#4-criando-um-projeto-maven-do-zero-intellij-e-netbeans)
5. [Como abrir os exemplos Maven deste repositório](#5-como-abrir-os-exemplos-maven-deste-repositório)
6. [Como migrar seu Projeto Java Comum para Maven sem dor de cabeça](#6-como-migrar-seu-projeto-java-comum-para-maven-sem-dor-de-cabeça)
7. [Comandos Maven mais usados](#7-comandos-maven-mais-usados)
8. [Problemas comuns e soluções](#8-problemas-comuns-e-soluções)

---

## 1. O que é o Maven e por que ele existe?

Imagine a seguinte cena muito comum em trabalhos em grupo:

1. Um integrante baixa manualmente 5 arquivos `.jar` (por exemplo, o SDK do Firebase e suas dependências) e configura tudo na IDE dele.
2. Ele faz `git push` só do código `.java`.
3. O outro integrante faz `git pull`, abre o projeto no IntelliJ e **todos os `import` ficam vermelhos**!
4. A equipe perde horas mandando arquivos `.jar` por WhatsApp ou Google Drive — e descobre que o SDK do Firebase depende de outros **mais de 40 arquivos `.jar`** internos (*dependências transitivas*)!

O **Apache Maven** resolve exatamente esse problema. Ele é uma ferramenta de **gerenciamento de dependências e automação de build** para projetos Java.

### Principais vantagens do Maven no trabalho da Urna:
- ✅ **Download automático de bibliotecas:** Você escreve apenas 5 linhas no arquivo `pom.xml` pedindo o `firebase-admin`, e o Maven baixa automaticamente o SDK oficial do Firebase **e todas as bibliotecas internas que ele precisa** a partir do repositório global (**Maven Central**).
- ✅ **Projeto idêntico em qualquer computador:** Seja no Windows, macOS ou Linux, no IntelliJ ou no NetBeans, todos da equipe compilam com a mesma versão do Java e das bibliotecas.
- ✅ **Estrutura padronizada:** Qualquer desenvolvedor Java que abrir seu repositório sabe exatamente onde está o código (`src/main/java`) e onde estão as fotos (`src/main/resources`).
- ✅ **Facilidade na integração com Firebase e JavaFX:** Basta declarar a dependência no `pom.xml`, sem precisar caçar `.jar` na internet.

```mermaid
flowchart TD
    A["pom.xml<br/>(Declara Firebase Admin SDK)"] --> B["Maven lê as dependências"]
    B --> C["Baixa do Maven Central<br/>(Na 1ª vez precisa de internet)"]
    C --> D["Salva no cache local<br/>(pasta ~/.m2/repository)"]
    D --> E["Monta o Classpath automaticamente"]
    E --> F["Compila e executa o projeto<br/>igual em todas as máquinas!"]
```

---

## 2. Estrutura padrão de pastas de um projeto Maven

Todo projeto Maven segue uma convenção fixa de diretórios:

```text
meu-projeto-urna/
├── pom.xml                           ← "Coração" do Maven: versão do Java, bibliotecas e plugins
├── .env                              ← Credenciais locais (NUNCA sobe no Git!)
├── .env.example                      ← Modelo sem senhas (sobe no Git)
├── .gitignore                        ← Ignora .env, chaves .json e a pasta target/
├── src/
│   ├── main/
│   │   ├── java/                     ← Todo seu código-fonte (.java e .form do NetBeans)
│   │   │   └── br/edu/urna/...
│   │   └── resources/                ← Fotos, ícones e arquivos estáticos
│   │       └── fotos/
│   │           ├── golfe.png
│   │           └── beisebol.png
│   └── test/
│       └── java/                     ← Testes automatizados (se o grupo criar)
└── target/                           ← Pasta gerada automaticamente pelo Maven (NUNCA sobe no Git!)
```

> 💡 **Onde ficam as fotos no Maven?** Sempre em **`src/main/resources/fotos/`**. Na hora da compilação, o Maven copia tudo de `src/main/resources/` para a raiz do classpath, então `getClass().getResource("/fotos/golfe.png")` funciona automaticamente!

---

## 3. Entendendo o arquivo `pom.xml` passo a passo

POM significa *Project Object Model*. Veja um `pom.xml` real e limpo (o mesmo do nosso Exemplo 05):

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 1. Identificação do seu projeto (coordenadas Maven) -->
    <groupId>br.edu.urna</groupId>
    <artifactId>urna-eletronica</artifactId>
    <version>1.0.0</version>

    <!-- 2. Propriedades globais (versão do Java e acentuação UTF-8) -->
    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- 3. Bibliotecas externas que o Maven vai baixar automaticamente -->
    <dependencies>
        <dependency>
            <groupId>com.google.firebase</groupId>
            <artifactId>firebase-admin</artifactId>
            <version>9.4.3</version>
        </dependency>
    </dependencies>
</project>
```

O que significa cada bloco?
- **`groupId`**: Identifica a organização ou disciplina (parecido com o início dos pacotes Java, ex: `br.edu.urna`).
- **`artifactId`**: Nome do projeto (sem espaços, ex: `urna-eletronica`).
- **`version`**: Versão do projeto (ex: `1.0.0` ou `1.0-SNAPSHOT`).
- **`properties`**: Define variáveis reutilizáveis, como a versão do compilador Java (`17` — funciona tanto em JDK 17 quanto em JDK 21) e o padrão de caracteres (`UTF-8`).
- **`dependencies`**: Lista de bibliotecas externas. Cada biblioteca tem seu próprio `groupId`, `artifactId` e `version` (você pode pesquisar qualquer biblioteca em [central.sonatype.com](https://central.sonatype.com/)).
- **Obs. sobre Swing:** O **Java Swing** já faz parte do JDK padrão, então **você NÃO precisa adicionar nenhuma dependência no `pom.xml` para usar Swing!**

---

## 4. Criando um projeto Maven do zero (IntelliJ e NetBeans)

### No IntelliJ IDEA (já vem com Maven embutido!)

Você **não precisa instalar o Maven separado** se usar o IntelliJ, porque ele já traz um Maven integrado:

1. Vá em **File → New → Project...**
2. Escolha **Java** na coluna da esquerda.
3. Preencha o nome do projeto (ex: `urna-eletronica`).
4. Em **Build system**, marque **Maven** (em vez de IntelliJ).
5. Em **JDK**, selecione seu **JDK 17** ou **JDK 21**.
6. Abra **Advanced Settings** (opcional) e preencha `GroupId: br.edu.urna`.
7. Clique em **Create**.
8. Aguarde a barra de progresso no canto inferior direito terminar de sincronizar o projeto.

> 🔄 **Sempre que alterar o `pom.xml` no IntelliJ:** Clique no ícone de **Reload Maven Changes** (um pequeno `M` com setinhas circulares que aparece no canto superior direito do editor) ou abra a aba lateral **Maven → Reload All Maven Projects**. Só assim o IntelliJ baixa as novas bibliotecas!

### No Apache NetBeans (também vem com Maven embutido!)

1. Vá em **File → New Project...**
2. Em **Categories**, escolha **Java with Maven**.
3. Em **Projects**, escolha **Java Application** e clique em **Next**.
4. Preencha **Project Name** (`urna-eletronica`), **Group Id** (`br.edu.urna`) e clique em **Finish**.
5. Para baixar dependências após editar o `pom.xml`, clique com o botão direito no projeto → **Build with Dependencies** (ou **Reload POM**).

---

## 5. Como abrir os exemplos Maven deste repositório

Os exemplos Maven estão em **[exemplos/maven/](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven)**. Cada subpasta tem o seu próprio `pom.xml` independente!

### No IntelliJ IDEA
1. Clique em **File → Open...**
2. Selecione **a pasta específica do exemplo** (ex: `exemplos/maven/02-swing-urna-fotos`) ou o arquivo `pom.xml` dentro dela.
3. Se o IntelliJ perguntar, clique em **Open as Project** (e **Trust Project**).
4. Aguarde o Maven carregar as dependências (canto inferior direito).
5. Abra a classe principal (ex: `MainUrnaSimples.java`) e clique no botão verde **▶ Run**.

### No NetBeans
1. Clique em **File → Open Project...**
2. Navegue até a pasta do exemplo desejado (elas aparecem com o ícone azulzinho **MA** de Maven) e clique em **Open Project**.
3. Clique com o botão direito na classe principal → **Run File**.

---

## 6. Como migrar seu Projeto Java Comum para Maven sem dor de cabeça

Se o seu grupo já construiu telas e classes em um projeto Java normal (no IntelliJ ou no NetBeans) e agora quer migrar para Maven para usar o Firebase Admin SDK, **não tente converter a pasta antiga por cima correndo risco de perder código**. O caminho mais seguro leva **menos de 5 minutos**:

### Passo a passo da migração segura

1. **Faça um backup (ou commit no Git)** do projeto antigo funcionando antes de começar.
2. **Crie um projeto Maven novo ao lado** (ex: `urna-eletronica-maven`), seguindo a [seção 4](#4-criando-um-projeto-maven-do-zero-intellij-e-netbeans).
3. **Configure o `pom.xml`** com `<maven.compiler.release>17</maven.compiler.release>` e `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`.
4. **Copie suas pastas de pacotes Java** (ex: `br/edu/urna/...`) de dentro do antigo `src/` para dentro do novo **`src/main/java/`**.
   - ⚠️ **Usou o GUI Builder do NetBeans?** Copie **tanto o arquivo `.java` quanto o arquivo `.form`** juntos para o mesmo pacote dentro de `src/main/java/`!
   - ⚠️ Se o seu `.java` antigo estava solto sem declaração `package`, crie um pacote (ex: `package br.edu.urna;`) e coloque os arquivos em `src/main/java/br/edu/urna/`.
5. **Copie suas imagens/fotos** da pasta antiga (`fotos/` ou `recursos/fotos/`) para dentro de **`src/main/resources/fotos/`**.
   - Confira se no código elas estão sendo carregadas com `getClass().getResource("/fotos/nome.png")` e **não** com caminhos fixos tipo `C:\Users\...`.
6. **Substitua os `.jar` manuais por dependências no `pom.xml`:**
   - Se você usava algum `.jar` baixado à mão (como Gson, MySQL, etc.), procure o nome dele em [central.sonatype.com](https://central.sonatype.com/), copie o bloco `<dependency>` para o `pom.xml` e recarregue o Maven.
   - Se o NetBeans usava `AbsoluteLayout` (`org.netbeans.lib.awtextra.AbsoluteLayout`), troque o layout da tela no NetBeans para **Free Design** ou **BorderLayout/GridLayout**, ou adicione a dependência `org.netbeans.external:AbsoluteLayout` no `pom.xml`.
7. **Teste antes de adicionar o Firebase:**
   - Execute a classe `main()` no novo projeto Maven.
   - Verifique se as telas abrem, os botões respondem e todas as fotos aparecem normalmente.
8. **Só depois que tudo funcionar 100%**, adicione a dependência `firebase-admin` no `pom.xml` seguindo a **[Aula 08 — Conectando ao Firebase com Maven](08-Conectando-Java-ao-Firebase-Com-Maven)**!

| No projeto antigo (Java Comum) | Vai para onde no projeto Maven? |
| :--- | :--- |
| `src/br/edu/urna/*.java` | `src/main/java/br/edu/urna/*.java` |
| `src/br/edu/urna/Tela.form` (NetBeans) | `src/main/java/br/edu/urna/Tela.form` (junto do `.java`!) |
| `src/fotos/*.png` ou `recursos/fotos/*.png` | `src/main/resources/fotos/*.png` |
| `lib/*.jar` | Bloco `<dependencies>` dentro do `pom.xml` |
| `.env` | Raiz do projeto (ao lado do `pom.xml`) |

---

## 7. Comandos Maven mais usados

Se você tiver o Maven instalado no terminal (ou usar a aba **Maven → Lifecycle** no IntelliJ):

| Comando | O que faz |
| :--- | :--- |
| `mvn clean` | Apaga a pasta `target/` com arquivos compilados antigos |
| `mvn compile` | Baixa dependências (se necessário) e compila todo o código de `src/main/java` |
| `mvn clean compile` | Limpa tudo e compila do zero (ótimo para tirar "erros fantasma") |
| `mvn exec:java` | Executa a classe principal configurada no `<exec.mainClass>` do `pom.xml` |
| `mvn package` | Compila, roda testes e gera o `.jar` dentro da pasta `target/` |

---

## 8. Problemas comuns e soluções

| Erro | Causa provável | Como resolver |
| :--- | :--- | :--- |
| `package com.google.firebase does not exist` mesmo estando no `pom.xml` | O IntelliJ/NetBeans ainda não recarregou o `pom.xml` | Clique em **Reload All Maven Projects** (IntelliJ) ou **Build with Dependencies** (NetBeans) |
| `Fatal error compiling: invalid target release: 21` | O projeto pede JDK 21 mas a IDE está usando JDK 17 | Nossos exemplos usam `<maven.compiler.release>17</maven.compiler.release>` para evitar isso. Confira o SDK do projeto em **Project Structure** |
| Fotos pararam de aparecer após migrar | As fotos foram colocadas em `src/main/java` em vez de `src/main/resources` | Mova a pasta `fotos/` para `src/main/resources/fotos/` e rode **Rebuild Project** |
| Erro de download / timeout no Maven Central | Sem internet ou firewall bloqueando na primeira vez | Conecte-se a uma rede com acesso à internet e execute **Reload All Maven Projects** (depois fica salvo em cache local) |
| `The goal you specified requires a project` | Você rodou `mvn` em uma pasta que não contém `pom.xml` | Use `cd` no terminal para entrar na pasta exata onde está o `pom.xml` |

---

👉 **Próxima aula:** **[03. Java Swing e Interface Gráfica da Urna](03-Java-Swing-e-Interface-da-Urna)** — vamos aprender Swing do zero e entender exatamente como fazer a foto do candidato aparecer automaticamente!
