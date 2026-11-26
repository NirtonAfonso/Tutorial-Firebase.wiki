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

![Arquitetura em Camadas: Padrão MVC e Proxy de Banco de Dados](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/diagrama-mvc-proxy.png)

Veja o papel de cada pacote no nosso projeto:

| Camada / Pacote | Responsabilidade | O que fica lá no nosso projeto |
| :--- | :--- | :--- |
| **`model`** | Representa os dados e entidades do negócio. Não sabe nada sobre Swing nem sobre Firebase! | `Cargo` (abstrata), `CargoProporcional`, `CargoMajoritario`, `Candidato`, `Voto`, `TipoVoto`, `LinhaRelatorio`. |
| **`view`** | Apenas exibe informações na tela e captura cliques do usuário. Delega as regras ao `Controller`. | `TelaUrnaEletronica`, `TelaRelatorioEleicao`. |
| **`controller`** | Orquestra as regras de negócio: valida a senha `99999`, controla a passagem do 1º para o 2º cargo, gera a zerésima e calcula a apuração. | `EleicaoController`. |
| **`proxy`** | Isola 100% da comunicação com o banco de dados (leitura do `.env`, autenticação, envio/leitura no Firebase). | `UrnaRepository` (interface), `MemoriaUrnaProxy`, `FirestoreProxy` (Maven) ou `FirestoreProxyRest` (Java comum), `ConfiguracaoEnv`. |
| **`exception`** | Exceções personalizadas da aplicação. | `BancoDadosException`, `EleicaoException`. |

---

## 3. O Padrão Proxy de Serviço (`ServiceCandidatoProxy`) + Interfaces

Lembra da nossa **Aula 07 de POO (Interfaces e Polimorfismo)**? É exatamente aqui que esse conceito faz toda a diferença na arquitetura do projeto!

Para ilustrar como isso funciona na prática, vamos usar a mesma ideia arquitetural do projeto real de referência **[NirtonAfonso/urna-eletronica](https://github.com/NirtonAfonso/urna-eletronica)** (originalmente feito em Java Swing + MongoDB) e adaptá-la para **Cloud Firestore + `.env`**:

Naquela arquitetura em camadas, temos:
1. **`presentation` / `view` (Interface Gráfica Swing):** Exibe os componentes e captura os cliques. **Nunca instancia o banco de dados diretamente!**
2. **`service` (Classe Proxy — ex: `ServiceCandidatoProxy`):** Atua como **intermediária (proxy)** entre a interface gráfica e a camada de persistência. Ela recebe os pedidos da tela, valida as regras e **lança exceções personalizadas claras** (`CandidatoInexistenteException`, `NumeroErradoException`, `BancoDadosException`) quando algo não existe ou falha.
3. **`common / interfaces` (Contrato — ex: `UrnaRepository`):** Define o que a persistência precisa saber fazer (`listarCandidatos`, `buscarCandidatoPorNumero`, `buscarPartidoPorNumero`, `salvarVoto`, `listarVotos`).
4. **`persistence` (Acesso ao Banco — ex: `FirestoreProxy`, `FirestoreProxyRest` ou `MemoriaUrnaProxy`):** É a única camada que conhece o banco real (Cloud Firestore ou memória) e lê as configurações do `.env`.

### Veja o código da classe Proxy (`ServiceCandidatoProxy.java`)

Baseada diretamente na ideia da classe `ServiceCandidato` do repositório `urna-eletronica`, já evoluída para trabalhar com interface (`UrnaRepository`) e boas práticas de banco em nuvem:

```java
public class ServiceCandidatoProxy {

    private UrnaRepository persistencia;

    // Recebe qualquer persistencia (Memoria ou Firebase) via polimorfismo!
    public ServiceCandidatoProxy(UrnaRepository persistencia) {
        this.persistencia = persistencia;
    }

    public String obterInformacoesCandidato(String numero) throws CandidatoInexistenteException {
        // Boa pratica: faz a consulta UMA unica vez e guarda o resultado em variavel
        // (evita chamar o banco duas vezes — economiza leituras no Firebase!)
        String candidatoEncontrado = persistencia.buscarCandidatoPorNumero(numero);
        if (candidatoEncontrado == null) {
            throw new CandidatoInexistenteException("CANDIDATO INEXISTENTE para o numero: " + numero);
        }
        return candidatoEncontrado;
    }

    public String obterInformacoesPartido(String numeroPartido) throws NumeroErradoException {
        String partidoEncontrado = persistencia.buscarPartidoPorNumero(numeroPartido);
        if (partidoEncontrado == null) {
            throw new NumeroErradoException("NUMERO ERRADO: nenhum partido cadastrado com " + numeroPartido);
        }
        return partidoEncontrado;
    }
}
```

### Evolução importante: de banco local (MongoDB) para nuvem (Firebase + `.env`)

Compare como essa separação facilita evoluir o projeto sem quebrar a interface gráfica:

| Aspecto | Projeto local tradicional (ex: MongoDB) | Projeto em nuvem com Boas Práticas (Firebase) |
| :--- | :--- | :--- |
| **Conexão** | URL local escrita no código (`mongodb://localhost:27017`) | Lida externamente do arquivo **`.env`** via `ConfiguracaoEnv` |
| **Camada de serviço (Proxy)** | `ServiceCandidato` valida retornos `null` e lança `CandidatoInexistenteException` / `NumeroErradoException` | `ServiceCandidatoProxy` mantém exatamente a mesma proteção, mas guarda o resultado em variável para consultar o banco **1 vez só** |
| **Camada de persistência** | Classe `Votacao` implementando interfaces de consulta/votação | `FirestoreProxy` (Maven) ou `FirestoreProxyRest` (Java comum) implementando `UrnaRepository` |
| **Troca entre testes e produção** | Precisava do banco rodando local | Troca **1 única linha** no `main()`: `new MemoriaUrnaProxy()` ↔ `new FirestoreProxy(...)`! |

```java
// Para testar localmente sem internet:
UrnaRepository persistencia = new MemoriaUrnaProxy();
ServiceCandidatoProxy servico = new ServiceCandidatoProxy(persistencia);

// Para rodar conectado ao Firebase real (muda apenas a persistencia injetada!):
// UrnaRepository persistencia = new FirestoreProxy(FirebaseConexao.obterFirestore());
// ServiceCandidatoProxy servico = new ServiceCandidatoProxy(persistencia);
```

**Vantagens da classe Proxy + Interface:**
1. A tela Swing **nunca recebe `null` solto** nem precisa saber se os dados vieram de memória, MongoDB ou Cloud Firestore.
2. Toda validação de negócio e lançamento de exceções (`CandidatoInexistenteException`, `NumeroErradoException`) fica concentrada no Proxy.
3. Economiza consultas na nuvem (1 leitura por busca, em vez de consultar uma vez no `if` e outra no `return`!).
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

Você verá no console o leitor de `.env` funcionando e o **`ServiceCandidatoProxy`** tanto em consultas válidas quanto lançando `NumeroErradoException` e `CandidatoInexistenteException` para números inválidos:

```text
=== 1. Testando leitura de configuracao (.env) ===
Arquivo carregado: .env.example
Projeto Firebase : urna-poo-grupo-01
Caminho da chave : C:\credenciais\urna-firebase-chave.json
Ambiente         : DESENVOLVIMENTO

=== 2. Testando a camada Proxy (ServiceCandidatoProxy -> UrnaRepository) ===
Candidatos disponiveis:
 - 91001 - Golfe (PEsp)
 - 91002 - Beisebol (PEsp)
 - 92001 - Rock (PMus)
 - 93001 - Astronauta (PProf)
Partido 91     : PEsp - Partido dos Esportes
Candidato 91001: 91001 - Golfe (PEsp)
[Persistencia] Salvando voto no repositorio: 91001
[Persistencia] Salvando voto no repositorio: BRANCO
Tentando buscar partido 88...
[EXCECAO CAPTURADA] NUMERO ERRADO: nenhum partido cadastrado com 88
Tentando buscar candidato 99998...
[EXCECAO CAPTURADA] CANDIDATO INEXISTENTE para o numero: 99998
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
