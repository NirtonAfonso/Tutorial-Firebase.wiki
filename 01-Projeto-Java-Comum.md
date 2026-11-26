# 01. Começando com um Projeto Java Comum (Sem Maven)

[⬅️ Voltar ao Início](Home) · [Próxima Aula: Projeto Maven e Migração ➡️](02-Projeto-Maven-e-Migracao)

---

## 📋 Sumário

1. [Como o Java compila e executa seu código](#1-como-o-java-compila-e-executa-seu-código)
2. [Conferindo o JDK instalado](#2-conferindo-o-jdk-instalado)
3. [Criando um Projeto Java Comum no IntelliJ IDEA](#3-criando-um-projeto-java-comum-no-intellij-idea)
4. [Criando um Projeto Java Comum no NetBeans](#4-criando-um-projeto-java-comum-no-netbeans)
5. [Como abrir e rodar os exemplos deste repositório](#5-como-abrir-e-rodar-os-exemplos-deste-repositório)
6. [Onde colocar as fotos dos candidatos (Classpath)](#6-onde-colocar-as-fotos-dos-candidatos-classpath)
7. [Como adicionar bibliotecas `.jar` manualmente](#7-como-adicionar-bibliotecas-jar-manualmente)
8. [Problemas comuns e soluções](#8-problemas-comuns-e-soluções)

---

## 1. Como o Java compila e executa seu código

Antes de mexer em telas gráficas ou banco de dados, vale revisar rapidamente o que acontece quando você aperta o botão **Run (▶)** na IDE. Entender esse processo ajuda muito na hora de resolver erros de *"classe não encontrada"* ou *"imagem não aparece"*.

```mermaid
flowchart LR
    A["Arquivo .java<br/>(Seu código-fonte)"] --> B["Compilador javac<br/>(Verifica sintaxe e tipos)"]
    B -->|Sem erros| C["Arquivo .class<br/>(Bytecode Java)"]
    B -->|Erro de compilação| D["IDE sublinha em vermelho<br/>Corrija antes de rodar"]
    C --> E["JVM (comando java)<br/>Executa o metodo main()"]
    F["Classpath:<br/>Pasta de fotos + Arquivos .jar"] --> E
```

Guarde três termos que vão aparecer o tempo todo durante o projeto:

- **JDK (Java Development Kit):** Conjunto de ferramentas para desenvolver em Java. Inclui o compilador (`javac`), a máquina virtual (`java`) e todas as bibliotecas padrão — inclusive o **Java Swing**, que já vem pronto no JDK!
- **Classpath:** É a lista de pastas e arquivos `.jar` onde o Java procura suas classes compiladas (`.class`), suas imagens (`.png`) e bibliotecas externas na hora de compilar e executar.
- **JAR (Java Archive):** É um arquivo compactado (parecido com um `.zip`) que agrupa classes compiladas de uma biblioteca pronta feita por terceiros (por exemplo, o `gson.jar`, que usaremos para conversar com o Firebase em projetos Java comuns).

---

## 2. Conferindo o JDK instalado

Abra o terminal (PowerShell no Windows, ou Terminal no Linux/macOS) e digite:

```bash
java -version
javac -version
```

**Resultado esperado:** os dois comandos devem mostrar a versão do JDK (**Java 17** ou **Java 21** — todos os exemplos deste repositório funcionam nas duas versões!).

> ⚠️ **Atenção:** Se o comando `java -version` funcionar mas `javac -version` der erro, significa que você tem apenas o JRE (ambiente de execução) ou o `PATH` não está apontando para a pasta `bin` do JDK. No **IntelliJ**, confira em **File → Project Structure → Project → SDK**. No **NetBeans**, confira em **Tools → Java Platforms**.

---

## 3. Criando um Projeto Java Comum no IntelliJ IDEA

Em sala de aula trabalhamos com o **IntelliJ IDEA**. Para criar um projeto Java tradicional (sem Maven):

1. Abra o IntelliJ e clique em **File → New → Project...**
2. No menu à esquerda, selecione **Java**.
3. Preencha:
   - **Name:** `UrnaEletronica` (evite acentos e espaços no nome da pasta)
   - **Location:** escolha uma pasta fácil de localizar (ex: `C:\Projetos`)
   - **Build system:** selecione **IntelliJ** (essa opção cria o projeto Java tradicional, sem Maven)
   - **JDK:** selecione seu **JDK 17** ou **JDK 21**
4. Clique em **Create**.

A estrutura criada será simples e direta:

```text
UrnaEletronica/
├── src/                  ← Onde ficam seus pacotes e arquivos .java
├── recursos/             ← (Você cria esta pasta) Onde ficam as fotos dos candidatos
│   └── fotos/
└── lib/                  ← (Você cria esta pasta) Onde coloca os .jar baixados
```

---

## 4. Criando um Projeto Java Comum no NetBeans

Para a parte visual em Swing, recomendei o **Apache NetBeans** por causa do editor visual (*GUI Builder* — arrastar e soltar componentes). Para criar um projeto Java comum no NetBeans:

1. Clique em **File → New Project...**
2. Em **Categories**, escolha **Java with Ant**.
3. Em **Projects**, escolha **Java Application** e clique em **Next**.
4. Dê o nome do projeto (ex: `UrnaEletronica`), confira a pasta e clique em **Finish**.

A estrutura padrão do NetBeans (Java with Ant) fica assim:

```text
UrnaEletronica/
├── src/                  ← Source Packages (arquivos .java, .form e pasta fotos/)
├── lib/                  ← Pasta recomendada para guardar seus arquivos .jar
└── nbproject/            ← Configurações do NetBeans
```

> 💡 **Dica importante do NetBeans:** Quando você cria uma tela usando **New → JFrame Form**, o NetBeans gera **dois arquivos**: `TelaUrna.java` e `TelaUrna.form`. O arquivo `.form` guarda o desenho visual da tela. **Sempre envie os dois arquivos para o GitHub** para que seus colegas consigam abrir a aba **Design** normalmente!

---

## 5. Como abrir e rodar os exemplos deste repositório

Os exemplos da trilha sem Maven ficam em **[exemplos/java-comum/](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum)**. Cada pasta é um mini-projeto isolado.

### Pelo IntelliJ IDEA (Recomendado)

1. Baixe e extraia o ZIP do repositório (ou faça `git clone`).
2. No IntelliJ, clique em **File → Open...** e selecione **uma pasta de exemplo específica**, por exemplo:
   `exemplos/java-comum/01-swing-basico`
3. Confira o JDK em **File → Project Structure → Project → SDK** (selecione JDK 17 ou 21).
4. Na árvore de arquivos à esquerda:
   - Clique com o botão direito na pasta `src` → **Mark Directory as → Sources Root** (a pasta fica azul).
   - Se o exemplo tiver a pasta `recursos`, clique com o botão direito em `recursos` → **Mark Directory as → Resources Root** (a pasta ganha o ícone de recursos).
5. Abra a classe com método `main` (ex: `PrimeiraJanela.java`) e clique no botão verde **▶ Run**.

### Pelo NetBeans

1. Crie um novo projeto vazio **Java with Ant → Java Application** (desmarque *Create Main Class*).
2. Copie o conteúdo da pasta `src` do exemplo desejado para dentro da pasta `src` do seu projeto NetBeans.
3. Se o exemplo tiver a pasta `recursos/fotos`, copie a pasta `fotos` inteira para dentro de `src/` (ficando `src/fotos/golfe.png`, etc.).
4. Clique com o botão direito na classe principal e escolha **Run File** (ou `Shift + F6`).

### Pelo Terminal (Windows PowerShell)

Quer testar o Exemplo 01 sem nem abrir a IDE? Entre na pasta `exemplos/java-comum/01-swing-basico` e execute:

```powershell
javac --release 17 -encoding UTF-8 -d out src/br/edu/urna/swingbasico/PrimeiraJanela.java
java -cp out br.edu.urna.swingbasico.PrimeiraJanela
```

Para o Exemplo 02 (que tem imagens na pasta `recursos`), incluímos `recursos` no classpath (`-cp`) separado por ponto e vírgula (`;` no Windows, `:` no Linux/macOS):

```powershell
# Dentro de exemplos/java-comum/02-swing-urna-fotos
javac --release 17 -encoding UTF-8 -d out -sourcepath src src/br/edu/urna/swingfotos/MainUrnaSimples.java
java -cp "out;recursos" br.edu.urna.swingfotos.MainUrnaSimples
```

---

## 6. Onde colocar as fotos dos candidatos (Classpath)

Um erro **muito comum** nos trabalhos de Swing é colocar o caminho fixo do computador do aluno no código, assim:

```java
// ❌ ERRADO! Só funciona no computador do João e quebra na hora da apresentação!
ImageIcon foto = new ImageIcon("C:\\Users\\Joao\\Downloads\\golfe.png");
```

O jeito profissional e portátil é colocar as fotos **dentro do classpath do projeto** e carregar usando `getClass().getResource(...)`:

```java
// ✅ CORRETO! Funciona no Windows, Linux, macOS e no computador de qualquer colega!
URL urlImagem = getClass().getResource("/fotos/golfe.png");
if (urlImagem != null) {
    ImageIcon icone = new ImageIcon(urlImagem);
    rotuloFoto.setIcon(icone);
}
```

Onde colocar a pasta `fotos/` para que `getResource("/fotos/golfe.png")` funcione:

| IDE | Onde criar a pasta | Configuração extra |
| :--- | :--- | :--- |
| **IntelliJ IDEA** | `recursos/fotos/golfe.png` | Botão direito em `recursos` → **Mark Directory as → Resources Root** |
| **NetBeans (Ant)** | `src/fotos/golfe.png` | Nenhuma — o NetBeans copia automaticamente arquivos de `src/` para `build/classes/` |

> ⚠️ **Atenção a maiúsculas e minúsculas:** `Golfe.PNG` é diferente de `golfe.png`! Mantenha todos os nomes de arquivos de imagem em **letras minúsculas, sem espaços e sem acentos** (ex: `golfe.png`, `beisebol.png`, `maria_esporte.png`).

---

## 7. Como adicionar bibliotecas `.jar` manualmente

Nos exemplos 01 a 04 não precisamos de nenhuma biblioteca externa. Mas na **[Aula 07 — Firebase sem Maven](07-Conectando-Java-ao-Firebase-Sem-Maven)**, você vai precisar adicionar a biblioteca **Gson** (`gson-2.11.0.jar` ou `gson-2.13.1.jar`).

Apenas jogar o `.jar` dentro da pasta do projeto **não faz o Java enxergá-lo**. É preciso registrá-lo na IDE:

### No IntelliJ IDEA
1. Crie uma pasta chamada `lib` na raiz do seu projeto e cole o arquivo `.jar` dentro dela.
2. Vá em **File → Project Structure...** (`Ctrl + Alt + Shift + S`).
3. No menu lateral, clique em **Modules** → aba **Dependencies**.
4. Clique no botão **`+`** → **JARs or Directories...**
5. Selecione o arquivo `.jar` dentro da pasta `lib/` e clique em **OK**.
6. Confira se a caixinha ao lado dele está marcada e o escopo está em **Compile**, depois clique em **Apply** e **OK**.

### No NetBeans (Java with Ant)
1. Copie o arquivo `.jar` para a pasta `lib/` do seu projeto.
2. Na aba **Projects** (lado esquerdo), clique com o botão direito no nome do projeto → **Properties**.
3. Selecione **Libraries** no menu lateral.
4. Na guia **Compile** (ou **Classpath**), clique em **Add JAR/Folder...**
5. Selecione o arquivo `.jar` dentro de `lib/` e clique em **OK**.

---

## 8. Problemas comuns e soluções

| Sintoma / Erro | Causa provável | Como resolver |
| :--- | :--- | :--- |
| Botão verde ▶ (Run) não aparece no IntelliJ | A pasta `src` não está marcada como *Sources Root* | Botão direito em `src` → **Mark Directory as → Sources Root** |
| `getResource("/fotos/golfe.png")` retorna `null` | A pasta de fotos não está no classpath ou o nome do arquivo difere | No IntelliJ marque `recursos` como *Resources Root*; no NetBeans coloque em `src/fotos/`; confira o nome exato do `.png` |
| `package com.google.gson does not exist` | O `.jar` do Gson não foi adicionado às dependências | Siga a [seção 7](#7-como-adicionar-bibliotecas-jar-manualmente) e adicione o `.jar` ao Classpath |
| `NoClassDefFoundError` na hora de rodar | O `.jar` entrou na compilação, mas faltou no classpath de execução | No terminal inclua o `.jar` no `-cp`; na IDE confira se o escopo está como **Compile** / **Runtime** |
| Acentos aparecem quebrados (`VotaÃ§Ã£o`) | Codificação diferente de UTF-8 | Use `-encoding UTF-8` no `javac` e confira **Settings → Editor → File Encodings → UTF-8** na IDE |

---

👉 **Próximo passo:** Se você quer conhecer o **Maven** (e aprender como migrar um projeto Java comum para Maven), siga para a **[Aula 02 — Projeto Maven e Migração](02-Projeto-Maven-e-Migracao)**. Se já decidiu continuar com Java comum, pule direto para a **[Aula 03 — Java Swing e Interface da Urna](03-Java-Swing-e-Interface-da-Urna)**!
