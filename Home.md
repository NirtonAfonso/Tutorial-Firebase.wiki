# 🗳️ Tutorial Completo: Urna Eletrônica em Java + Swing + JavaFX + Firebase

Bem-vindos ao material oficial de apoio da disciplina de **Programação Orientada a Objetos (POO)**!

Como não tivemos tempo hábil em sala de aula para ministrar os conteúdos finais de **Tratamento de Exceções**, **Interfaces Gráficas (Java Swing e JavaFX)**, **Maven** e **Integração com Banco de Dados NoSQL (Firebase / Cloud Firestore)**, preparei esta Wiki como se fossem **aulas completas passo a passo**, do zero até a entrega do projeto final.

> 💡 **Dica:** Este material também pode ser lido com navegação rápida pelo site oficial: **[Abrir site do tutorial (GitHub Pages)](https://nirtonafonso.github.io/Tutorial-Firebase/)**.

---

## 🎯 Para quais turmas serve este tutorial?

As duas turmas desenvolvem a mesma base técnica (**Urna Eletrônica Simplificada em Java com Swing e Firebase**), com entregas específicas:

| Turma | Projeto | Principais Requisitos Técnicos | Prazo no Canvas |
| :--- | :--- | :--- | :--- |
| **Manhã** | **Extensão Curricular — Urna Cidadã** | Urna em Java Swing + **Cloud Firestore**, 2 cargos (1 proporcional e 1 majoritário), candidatos fictícios, 4 pilares de POO + Desafios 1, 2 e 3 (ODS 16 e 4, material sobre desinformação/deepfakes, oficina e relatório). | **30/11/2026** |
| **Noite** | **Trabalho AV3 (10,0 pontos)** | Urna em Java Swing + **Firebase**, 2 cargos (**Vereador e Prefeito** ou **Governador e Presidente**, sem 2º turno), abertura/fechamento com senha `99999`, zerésima, relatório final separado por cargo, padrão **MVC** e regras de codificação. | **04/12/2026 até 18h** (apresentações às 19h) |

---

## 🧭 Escolha sua trilha: Java Comum ou Maven?

Como não chegamos a ver **Maven** em sala de aula, muitos grupos provavelmente já começaram um **projeto Java comum** (importando bibliotecas `.jar` manualmente). Pensando nisso, **todo o tutorial e todos os códigos de exemplo estão disponíveis nas duas versões**:

![Comparativo entre Projeto Java Comum e Projeto Maven](https://raw.githubusercontent.com/NirtonAfonso/Tutorial-Firebase/main/imagens/diagrama-java-comum-vs-maven.png)

- **Se o seu grupo já está com um projeto Java normal** no IntelliJ ou NetBeans e quer continuar nele sem migrar → comece pela **[Aula 01 — Projeto Java Comum](01-Projeto-Java-Comum)** e depois conecte ao banco pela **[Aula 07 — Firebase sem Maven](07-Conectando-Java-ao-Firebase-Sem-Maven)**.
- **Se o seu grupo quer usar Maven (ou migrar o projeto atual para Maven)** para gerenciar dependências automaticamente → comece pela **[Aula 02 — Projeto Maven e Migração](02-Projeto-Maven-e-Migracao)** e depois conecte ao banco pela **[Aula 08 — Firebase com Maven](08-Conectando-Java-ao-Firebase-Com-Maven)**.

---

## 📚 Roteiro Completo das 10 Aulas

Leia na ordem sugerida. Cada aula explica primeiro o **conceito teórico** (como se estivéssemos em sala) e em seguida apresenta o **código prático comentado** para vocês rodarem e adaptarem.

| # | Aula na Wiki | O que você vai aprender | Pasta de Exemplo |
| :---: | :--- | :--- | :--- |
| **01** | **[Projeto Java Comum (Sem Maven)](01-Projeto-Java-Comum)** | Como o JDK compila e executa, estrutura de pastas no IntelliJ e NetBeans, fotos no classpath e como adicionar arquivos `.jar` manualmente. | `01-swing-basico` |
| **02** | **[Projeto Maven e Migração](02-Projeto-Maven-e-Migracao)** | O que é Maven, `pom.xml`, dependências, comandos essenciais e como migrar um projeto Java normal (inclusive com `.form` do NetBeans) sem perder nada. | `01-swing-basico` |
| **03** | **[Java Swing e Interface da Urna](03-Java-Swing-e-Interface-da-Urna)** | GUI vs Console, `JFrame`, `JPanel`, `JLabel`, `JButton`, Layouts (`Flow`, `Border`, `Grid`), `ActionListener`, **mecanismo da foto automática ao completar os dígitos**, NetBeans GUI Builder e IntelliJ. | `01-swing-basico` e `02-swing-urna-fotos` |
| **04** | **[Tratamento de Exceções](04-Tratamento-de-Excecoes)** | Hierarquia `Throwable`, Checked vs Unchecked, `try/catch/finally`, `try-with-resources`, leitura de *stack trace*, `throw`/`throws`, exceções personalizadas e proteção contra travamentos na tela. | `03-excecoes-java` |
| **05** | **[Banco de Dados e Firebase](05-Banco-de-Dados-e-Firebase)** | Memória RAM vs Persistência, SQL vs NoSQL (Coleções e Documentos), Cloud Firestore vs Realtime Database, passo a passo no Console Firebase e segurança com `.env` e `.gitignore`. | `04-leitura-env-e-proxy` |
| **06** | **[Boas Práticas: MVC, .env e Proxy](06-Boas-Praticas-MVC-Env-e-Proxy)** | Arquitetura MVC, Padrão Proxy + Interface (`UrnaRepository`), leitura segura de `.env` no Windows/Linux/Mac e checklist completo da tabela de inspeção da AV3. | `04-leitura-env-e-proxy` |
| **07** | **[Conectando ao Firebase (Java Comum)](07-Conectando-Java-ao-Firebase-Sem-Maven)** | Configuração do Firebase Authentication, regras `firestore.rules`, biblioteca Gson, explicação linha a linha do `FirestoreProxyRest`, teste no console e urna conectada. | `java-comum/05-firebase-firestore` |
| **08** | **[Conectando ao Firebase (Maven)](08-Conectando-Java-ao-Firebase-Com-Maven)** | Chave JSON de Conta de Serviço, `firebase-admin` no `pom.xml`, `FirebaseConexao` (Singleton), `FirestoreProxy`, teste no console e urna conectada. | `maven/05-firebase-firestore` |
| **09** | **[JavaFX: Guia Prático](09-JavaFX-Guia-Pratico)** | Diferença entre Swing e JavaFX, `Stage`, `Scene`, `VBox`, `HBox`, `GridPane`, `ImageView`, CSS, introdução a FXML e execução com Maven ou JavaFX SDK. | `06-javafx-urna` |
| **10** | **[Roteiro Final: AV3 e Extensão](10-Roteiro-do-Trabalho-AV3-e-Extensao)** | Projeto base MVC completo (2 cargos, senha `99999`, zerésima, apuração no formato oficial), checklist de testes, critérios de avaliação e dicas para a apresentação. | `07-urna-base-trabalho` |

---

## 📁 Mapa dos Exemplos de Código no Repositório

Todos os exemplos foram escritos em **Java clássico de POO** (classes tradicionais, encapsulamento com `private` + `get`/`set`, herança, interfaces e comentários explicativos) e são compatíveis com **Java 17 e Java 21**.

Cada pasta é **100% independente** — você pode abrir apenas o assunto que está estudando sem precisar configurar o Firebase antes da hora!

| Assunto | Trilha Java Comum (Sem Maven) | Trilha Maven |
| :--- | :--- | :--- |
| **01. Primeira Janela e Layouts Swing** | [exemplos/java-comum/01-swing-basico](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/01-swing-basico) | [exemplos/maven/01-swing-basico](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/01-swing-basico) |
| **02. Teclado da Urna e Foto Automática** | [exemplos/java-comum/02-swing-urna-fotos](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/02-swing-urna-fotos) | [exemplos/maven/02-swing-urna-fotos](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/02-swing-urna-fotos) |
| **03. Exceções e Exceções Personalizadas** | [exemplos/java-comum/03-excecoes-java](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/03-excecoes-java) | [exemplos/maven/03-excecoes-java](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/03-excecoes-java) |
| **04. Leitura de `.env` e Padrão Proxy** | [exemplos/java-comum/04-leitura-env-e-proxy](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/04-leitura-env-e-proxy) | [exemplos/maven/04-leitura-env-e-proxy](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/04-leitura-env-e-proxy) |
| **05. Conexão Real com Cloud Firestore** | [exemplos/java-comum/05-firebase-firestore](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/05-firebase-firestore) | [exemplos/maven/05-firebase-firestore](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/05-firebase-firestore) |
| **06. Urna em JavaFX** | [exemplos/java-comum/06-javafx-urna](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/06-javafx-urna) | [exemplos/maven/06-javafx-urna](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/06-javafx-urna) |
| **07. Projeto Base MVC do Trabalho Final** | [exemplos/java-comum/07-urna-base-trabalho](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/07-urna-base-trabalho) | [exemplos/maven/07-urna-base-trabalho](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/07-urna-base-trabalho) |

---

## 🚀 Como baixar os códigos para o seu computador

1. Acesse a [página principal do repositório](https://github.com/NirtonAfonso/Tutorial-Firebase).
2. Clique no botão verde **Code** e escolha:
   - **Download ZIP** (extraia o arquivo em uma pasta fácil, como `C:\Projetos\Tutorial-Firebase`), **ou**
   - Clone pelo terminal com Git:
     ```bash
     git clone https://github.com/NirtonAfonso/Tutorial-Firebase.git
     ```
3. Siga para a **[Aula 01 — Projeto Java Comum](01-Projeto-Java-Comum)** ou **[Aula 02 — Projeto Maven e Migração](02-Projeto-Maven-e-Migracao)**.
