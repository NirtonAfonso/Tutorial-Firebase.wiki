# 06. Boas Práticas: Arquitetura MVC, Leitura de `.env` e Padrão Proxy

[⬅️ Aula Anterior: Banco de Dados e Firebase](05-Banco-de-Dados-e-Firebase) · [🏠 Início](Home) · [Próxima Aula: Firebase sem Maven ➡️](07-Conectando-Java-ao-Firebase-Sem-Maven)

> 📁 **Códigos desta aula:**
> - **Exemplo 04 (Leitura segura de `.env` e Padrão Proxy):** [Java Comum](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/04-leitura-env-e-proxy) · [Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/04-leitura-env-e-proxy)

---

## 📋 Sumário

1. [Por que NÃO misturar código de banco dentro da tela Swing?](#1-por-que-não-misturar-código-de-banco-dentro-da-tela-swing)
2. [Padrão MVC (Model – View – Controller)](#2-padrão-mvc-model--view--controller)
3. [O Padrão Proxy + Interface (`UrnaRepository`)](#3-o-padrão-proxy--interface-urnarepository)
4. [Lendo o arquivo `.env` em Java sem armadilhas no Windows](#4-lendo-o-arquivo-env-em-java-sem-armadilhas-no-windows)
5. [Testando o Exemplo 04 na prática](#5-testando-o-exemplo-04-na-prática)
6. [Checklist de Inspeção de Código (Tabela Oficial da AV3)](#6-checklist-de-inspeção-de-código-tabela-oficial-da-av3)

---

## 1. Por que NÃO misturar código de banco dentro da tela Swing?

Um erro clássico em projetos de faculdade é escrever **tudo dentro da classe da janela (`TelaUrna.java`)**: desenho dos botões, cálculo de percentual, senha `99999`, credenciais do Firebase e chamadas de banco tudo misturado num único arquivo de 900 linhas!

Quando você faz isso:
- Qualquer mudança no banco quebra a interface gráfica;
- Você não consegue testar a urna sem internet;
- Fica quase impossível dividir tarefas entre os 5 integrantes do grupo (todo mundo edita o mesmo arquivo e dá conflito no Git!);
- O projeto falha nos critérios de **MVC** e **POO** da avaliação.

A solução profissional é **separar responsabilidades em camadas**.

---

## 2. Padrão MVC (Model – View – Controller)

O enunciado da AV3 (página 5, item 1.0) pede expressamente a aplicação do **padrão MVC**:

![Arquitetura em Camadas: Padrão MVC e Proxy de Banco de Dados](https://raw.githubusercontent.com/NirtonAfonso/Tutorial-Firebase/main/imagens/diagrama-mvc-proxy.png)

Veja o papel de cada pacote no nosso projeto:

| Camada / Pacote | Responsabilidade | O que fica lá no nosso projeto |
| :--- | :--- | :--- |
| **`model`** | Representa os dados e entidades do negócio. Não sabe nada sobre Swing nem sobre Firebase! | `Cargo` (abstrata), `CargoProporcional`, `CargoMajoritario`, `Candidato`, `Voto`, `TipoVoto`, `LinhaRelatorio`. |
| **`view`** | Apenas exibe informações na tela e captura cliques do usuário. Delega as regras ao `Controller`. | `TelaUrnaEletronica`, `TelaRelatorioEleicao`. |
| **`controller`** | Orquestra as regras de negócio: valida a senha `99999`, controla a passagem do 1º para o 2º cargo, gera a zerésima e calcula a apuração. | `EleicaoController`. |
| **`proxy`** | Isola 100% da comunicação com o banco de dados (leitura do `.env`, autenticação, envio/leitura no Firebase). | `UrnaRepository` (interface), `MemoriaUrnaProxy`, `FirestoreProxy` (Maven) ou `FirestoreProxyRest` (Java comum), `ConfiguracaoEnv`. |
| **`exception`** | Exceções personalizadas da aplicação. | `BancoDadosException`, `EleicaoException`. |

---

## 3. O Padrão Proxy + Interface (`UrnaRepository`)

Lembra da nossa **Aula 07 de POO (Interfaces e Polimorfismo)**? É aqui que aquele conceito brilha na prática!

Em vez de a tela ou o controlador chamarem diretamente métodos do Firebase, criamos uma **interface** chamada **`UrnaRepository`**:

```java
public interface UrnaRepository {
    List<Candidato> listarCandidatos() throws BancoDadosException;
    void salvarVoto(Voto voto) throws BancoDadosException;
    List<Voto> listarVotos() throws BancoDadosException;
}
```

Em seguida, criamos uma **classe Proxy** que implementa essa interface e atua como **intermediária oficial** entre o seu sistema e o banco de dados:
- Durante o desenvolvimento das telas, usamos **`MemoriaUrnaProxy`** (guarda tudo em `ArrayList`, roda offline em 1 segundo).
- Quando o Firebase estiver pronto, trocamos **uma única linha** no `main()` para usar **`FirestoreProxy`** (Maven) ou **`FirestoreProxyRest`** (Java comum)!

```java
// Para testar localmente sem internet:
UrnaRepository repositorio = new MemoriaUrnaProxy();

// Para rodar conectado ao Firebase real (troca apenas ESTA linha!):
// UrnaRepository repositorio = new FirestoreProxy(FirebaseConexao.obterFirestore());
```

**Vantagens da classe Proxy de banco:**
1. A tela Swing e o `EleicaoController` **não precisam mudar nenhuma linha** quando você muda do modo em memória para o Firebase!
2. Toda tradução entre objetos Java (`Candidato`, `Voto`) e documentos do Firestore fica centralizada em um único lugar.
3. Toda exceção técnica de rede ou do SDK do Firebase é convertida pelo Proxy em `BancoDadosException` com mensagem clara.
4. Na apresentação do trabalho, você consegue explicar perfeitamente onde estão **Abstração**, **Encapsulamento**, **Herança** e **Polimorfismo**!

---

## 4. Lendo o arquivo `.env` em Java sem armadilhas no Windows

O Java puro não carrega arquivos `.env` automaticamente. Por isso criamos uma classe dedicada e reutilizável: **[ConfiguracaoEnv.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/04-leitura-env-e-proxy/src/br/edu/urna/proxy/ConfiguracaoEnv.java)**.

> ⚠️ **Por que NÃO usamos `java.util.Properties.load()`?**
> Em `Properties`, a barra invertida `\` do Windows (como `C:\credenciais\chave.json`) é interpretada como caractere de escape (`\c`, `\n`, `\t`), corrompendo o caminho silenciosamente! Nossa classe `ConfiguracaoEnv` lê linha a linha com `BufferedReader`, preserva todas as barras do Windows intactas, ignora comentários `#`, remove aspas acidentais e avisa exatamente qual variável faltou preencher!

Veja como é simples usar `ConfiguracaoEnv`:

```java
ConfiguracaoEnv configuracao = ConfiguracaoEnv.carregar(".env");
String projetoId = configuracao.obterObrigatorio("FIREBASE_PROJECT_ID");
String caminhoChave = configuracao.obterObrigatorio("FIREBASE_CREDENTIALS");
```

---

## 5. Testando o Exemplo 04 na prática

Abra a pasta **`04-leitura-env-e-proxy`** (em `java-comum` ou `maven`) e execute **[MainTesteProxy.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/04-leitura-env-e-proxy/src/br/edu/urna/proxy/MainTesteProxy.java)**.

Você verá no console:

```text
=== 1. Testando leitura de configuracao (.env) ===
Arquivo carregado: .env.example
Projeto Firebase : urna-poo-grupo-01
Caminho da chave : C:\credenciais\urna-firebase-chave.json
Ambiente         : DESENVOLVIMENTO

=== 2. Testando o padrao Proxy com Interface ===
Candidatos carregados:
 - 91001 - Golfe (PEsp)
 - 91002 - Beisebol (PEsp)
 - 92001 - Rock (PMus)
[MemoriaUrnaProxy] Salvando voto em memoria: 91001
[MemoriaUrnaProxy] Salvando voto em memoria: BRANCO
Total de votos gravados: 2
```

Experimente criar uma cópia chamada `.env` nessa mesma pasta, mudar o `FIREBASE_PROJECT_ID` e rodar de novo — veja que o programa passa a ler automaticamente o seu `.env`!

---

## 6. Checklist de Inspeção de Código (Tabela Oficial da AV3)

No enunciado da AV3 (página 5), existe uma tabela de **Inspeção de Implementação** que vale nota. Todos os exemplos deste repositório já seguem 100% dessas regras — confira o seu código antes de entregar:

| Item | Regra Oficial | Exemplo ✅ Correto | Exemplo ❌ Errado |
| :---: | :--- | :--- | :--- |
| **1.0 / 1.1** | Padrão MVC e interface desktop em Java Swing | Pacotes `model`, `view`, `controller`, `proxy` | Tudo misturado em uma única classe `Urna.java` |
| **2.0** | Camada de Negócio oferece interface uniforme para a apresentação | `TelaUrnaEletronica` chama métodos do `EleicaoController` | Tela acessando direto `HashMap` ou `Firestore` |
| **3.0** | **Sem notação húngara**, sem palavras reservadas, apenas ASCII nos identificadores, palavras completas | `rotuloFoto`, `botaoConfirmar`, `campoSenha` | `lblFoto`, `btnConf`, `txtPwd`, `numCand` |
| **3.1** | Classes e Interfaces em **PascalCase**, no **singular** e significativas | `Candidato`, `EleicaoController`, `UrnaRepository` | `candidatos`, `Tela1`, `Dados` |
| **3.2** | Ordem dos elementos do arquivo `.java` | 1. Cabeçalho → 2. `package` → 3. `import` → 4. `class` | — |
| **3.3** | Ordem interna na classe | 1. Javadoc da classe → 2. Declaração → 3. Constantes `static` → 4. Atributos (`public`, `protected`, default, `private`) → 5. Construtores → 6. Métodos agrupados por funcionalidade | Atributos espalhados no meio dos métodos |
| **3.4** | Métodos em **camelCase** contendo **verbo** / ação | `buscarCandidato()`, `salvarVoto()`, `calcularPercentual()` | `Candidato()`, `voto()`, `Calc()` |
| **3.5** | Atributos, variáveis e parâmetros em **camelCase** com palavras completas (`i, j, k, m, n` permitidos em laços `for`) | `quantidadeDigitos`, `numeroDigitado`, `for (int i = 0; ...)` | `qtdDig`, `n`, `x1` |
| **3.6** | Contratos só com métodos abstratos e constantes `static final` devem ser **`interface`** | `public interface UrnaRepository` | `public abstract class UrnaRepository` sem atributos/implementação |

---

👉 **Agora escolha a aula de conexão correspondente à sua trilha:**
- Se você está usando **Projeto Java Comum (sem Maven)** → siga para a **[Aula 07 — Conectando Java Comum ao Firebase](07-Conectando-Java-ao-Firebase-Sem-Maven)**.
- Se você está usando **Projeto Maven** → pule para a **[Aula 08 — Conectando Maven ao Firebase](08-Conectando-Java-ao-Firebase-Com-Maven)**.
