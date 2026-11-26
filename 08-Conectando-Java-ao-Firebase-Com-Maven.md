# 08. Conectando ao Firebase com Maven (Firebase Admin SDK)

[⬅️ Aula Anterior: Firebase sem Maven](07-Conectando-Java-ao-Firebase-Sem-Maven) · [🏠 Início](Home) · [Próxima Aula: JavaFX ➡️](09-JavaFX-Guia-Pratico)

> 📁 **Códigos desta aula:**
> - **[exemplos/maven/05-firebase-firestore](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/05-firebase-firestore)**

---

## 📋 Sumário

1. [Por que conectar via Maven + Firebase Admin SDK é tão prático?](#1-por-que-conectar-via-maven--firebase-admin-sdk-é-tão-prático)
2. [Passo 1: Gerar a chave JSON da Conta de Serviço no Firebase Console](#2-passo-1-gerar-a-chave-json-da-conta-de-serviço-no-firebase-console)
3. [Passo 2: Declarar o Firebase Admin SDK no `pom.xml`](#3-passo-2-declarar-o-firebase-admin-sdk-no-pomxml)
4. [Passo 3: Configurar o arquivo `.env`](#4-passo-3-configurar-o-arquivo-env)
5. [Passo 4: Testar a conexão pelo console](#5-passo-4-testar-a-conexão-pelo-console)
6. [Passo 5: Rodar a Urna Swing conectada ao Firebase](#6-passo-5-rodar-a-urna-swing-conectada-ao-firebase)
7. [Entendendo `FirebaseConexao` (Singleton) e `FirestoreProxy` por dentro](#7-entendendo-firebaseconexao-singleton-e-firestoreproxy-por-dentro)
8. [Erros comuns e como resolver](#8-erros-comuns-e-como-resolver)

---

## 1. Por que conectar via Maven + Firebase Admin SDK é tão prático?

Na trilha Maven, usamos o **Firebase Admin SDK oficial do Google para Java** — exatamente o mesmo indicado nos links oficiais do enunciado da AV3 (`https://firebase.google.com/docs/admin/setup?hl=pt-br` e `https://firebase.google.com/docs/firestore/quickstart-server`).

Vantagens principais:
- **Zero download manual de `.jar`:** Basta declarar 1 dependência no `pom.xml` e o Maven baixa tudo automaticamente.
- **Código Java muito mais limpo:** Você não precisa montar JSON nem requisições HTTP na mão — basta usar `banco.collection("votos").add(dados)`!
- **Autenticação por Conta de Serviço (JSON):** Como o Admin SDK autentica com privilégios de servidor/laboratório, ele funciona direto com o Firestore no **modo de produção** sem precisar criar tela de login nem regras personalizadas.

> ⚠️ **Aviso de segurança:** A chave JSON da Conta de Serviço tem acesso administrativo ao banco daquele projeto. Por isso:
> 1. Guarde o arquivo `.json` **FORA da pasta do repositório Git** (ex: `C:\credenciais\urna-firebase-chave.json`).
> 2. **NUNCA** faça commit do arquivo `.json` nem do arquivo `.env` no GitHub!
> 3. Use esse projeto Firebase exclusivamente para o trabalho acadêmico com candidatos fictícios.

> ✅ **Pré-requisito:** Antes de começar, você já deve ter criado o projeto no Firebase, ativado o **Cloud Firestore** e cadastrado os candidatos na coleção **`candidatos`** seguindo a **[Aula 05 — Banco de Dados e Firebase](05-Banco-de-Dados-e-Firebase)**.

---

## 2. Passo 1: Gerar a chave JSON da Conta de Serviço no Firebase Console

1. Acesse o **[Console Firebase](https://console.firebase.google.com/)** e abra o projeto do grupo.
2. No canto superior esquerdo, clique no ícone de **engrenagem ⚙️ → Configurações do projeto** (*Project settings*).
3. Clique na aba **Contas de serviço** (*Service accounts*).
4. Na opção **SDK Admin do Firebase**, selecione **Java** (apenas para visualização) e clique no botão azul **Gerar nova chave privada** (*Generate new private key*).
5. Confirme clicando em **Gerar chave**. O navegador fará o download de um arquivo `.json` (algo como `urna-poo-grupo-01-firebase-adminsdk-xxxxx.json`).
6. **Crie uma pasta fora do seu repositório** — por exemplo `C:\credenciais\` — mova esse arquivo `.json` para lá e renomeie para algo simples como `urna-firebase-chave.json`.
7. Na aba **Geral** das Configurações do projeto, anote o **ID do projeto** (ex: `urna-poo-grupo-01`).

---

## 3. Passo 2: Declarar o Firebase Admin SDK no `pom.xml`

No nosso **[pom.xml do Exemplo 05](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/maven/05-firebase-firestore/pom.xml)**, a dependência já está configurada:

```xml
<dependencies>
    <dependency>
        <groupId>com.google.firebase</groupId>
        <artifactId>firebase-admin</artifactId>
        <version>9.4.3</version>
    </dependency>
</dependencies>
```

Ao abrir a pasta `exemplos/maven/05-firebase-firestore` no **IntelliJ** (via **File → Open**) ou **NetBeans** (via **File → Open Project**), clique em **Reload All Maven Projects** e aguarde a barra de progresso terminar o download das dependências.

---

## 4. Passo 3: Configurar o arquivo `.env`

1. Dentro da pasta `exemplos/maven/05-firebase-firestore` (ao lado do `pom.xml`), faça uma cópia do arquivo `.env.example` chamada **`.env`**.
2. Preencha com o **ID do projeto** e o **caminho completo do arquivo JSON** salvo fora do repositório:

```dotenv
FIREBASE_PROJECT_ID=urna-poo-grupo-01
FIREBASE_CREDENTIALS=C:\credenciais\urna-firebase-chave.json
```

> 💡 Nossa classe `ConfiguracaoEnv` aceita tanto barras invertidas (`C:\credenciais\...`) quanto barras normais (`C:/credenciais/...`) no Windows, sem corromper o caminho!

Confira no terminal antes de fazer qualquer commit no Git:
```bash
git status
```
O arquivo `.env` **não deve aparecer** como untracked (porque está protegido pelo `.gitignore`).

---

## 5. Passo 4: Testar a conexão pelo console

1. Abra **[TestarConexaoFirebase.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/maven/05-firebase-firestore/src/main/java/br/edu/urna/firebase/TestarConexaoFirebase.java)**.
2. Clique no botão verde **▶ Run** (ou pelo terminal, na pasta do `pom.xml`, rode `mvn compile exec:java`).

**Resultado esperado no console:**
```text
=== Teste de Conexao com Cloud Firestore (Maven / Admin SDK) ===
1. Buscando candidatos na colecao 'candidatos'...
   -> 91001 - Golfe (PEsp) [Vereador]
   -> 91002 - Beisebol (PEsp) [Vereador]
2. Gravando um voto de teste na colecao 'votos'...
SUCESSO! Abra o Console Firebase -> Cloud Firestore -> votos para ver o registro.
```

![Estrutura de coleção, documento e campos no Firestore](https://firebase.google.com/static/codelabs/firestore-web/img/img3.png)
*(Imagem ilustrativa da [documentação oficial do Firebase](https://firebase.google.com/codelabs/firestore-web) mostrando como documentos e campos são organizados no Cloud Firestore.)*

---

## 6. Passo 5: Rodar a Urna Swing conectada ao Firebase

Com o teste de console aprovado, execute **[MainUrnaFirebase.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/maven/05-firebase-firestore/src/main/java/br/edu/urna/firebase/MainUrnaFirebase.java)**:

- No **IntelliJ:** clique no botão verde **▶ Run** ao lado do `main()` de `MainUrnaFirebase.java`.
- Pelo **terminal:**
  ```bash
  mvn compile exec:java "-Dexec.mainClass=br.edu.urna.firebase.MainUrnaFirebase"
  ```

Teste na janela:
1. Digite `91001` → confira a foto carregando e aperte **CONFIRMA**.
2. Aperte **BRANCO → CONFIRMA**.
3. Digite `99998` → confira o aviso de **VOTO NULO** e aperte **CONFIRMA**.
4. Abra o Console Firebase → **Firestore Database → Dados → votos** e confira os três votos salvos na nuvem!

---

## 7. Entendendo `FirebaseConexao` (Singleton) e `FirestoreProxy` por dentro

Veja como dividimos as responsabilidades em duas classes super limpas:

### 1. `FirebaseConexao.java` (Padrão Singleton)
- Lê `.env` usando `ConfiguracaoEnv.carregar(".env")`.
- Carrega o arquivo `.json` com `GoogleCredentials.fromStream(...)`.
- Chama `FirebaseApp.initializeApp(opcoes)` **apenas uma única vez** (se tentar chamar duas vezes, o Firebase lança erro!).
- Devolve a mesma instância de `Firestore` para toda a aplicação através de `FirebaseConexao.obterFirestore()`.

### 2. `FirestoreProxy.java` (Padrão Proxy + Interface `UrnaRepository`)
- Recebe o objeto `Firestore` no construtor e implementa `UrnaRepository`.
- **Leitura (`listarCandidatos()`):**
  ```java
  ApiFuture<QuerySnapshot> consulta = banco.collection("candidatos").get();
  QuerySnapshot resultado = consulta.get(10, TimeUnit.SECONDS);
  ```
  O `ApiFuture` representa uma operação de rede em andamento; chamar `.get(10, TimeUnit.SECONDS)` aguarda no máximo 10 segundos para não deixar a urna travada infinitamente se a internet cair!
- **Escrita (`salvarVoto(Voto voto)`):**
  ```java
  Map<String, Object> dados = new HashMap<String, Object>();
  dados.put("cargo", voto.getCargo());
  dados.put("tipo", voto.getTipo());
  dados.put("numeroCandidato", voto.getNumeroCandidato());
  dados.put("dataHora", voto.getDataHora());

  ApiFuture<DocumentReference> operacao = banco.collection("votos").add(dados);
  operacao.get(10, TimeUnit.SECONDS);
  ```
- **Tratamento de exceções:** Captura `InterruptedException`, `TimeoutException` e `ExecutionException`, convertendo tudo para a nossa `BancoDadosException` (preservando a causa original!).

---

## 8. Erros comuns e como resolver

| Erro | Causa provável | Como resolver |
| :--- | :--- | :--- |
| `Arquivo .env nao encontrado` | `.env` não foi criado na pasta do `pom.xml`, ou o *Working Directory* no IntelliJ aponta para outra pasta | Verifique **Run → Edit Configurations → Working directory** e garanta que `.env` (sem `.txt`!) está nessa pasta |
| `Arquivo JSON da conta de servico nao encontrado` | Caminho incorreto em `FIREBASE_CREDENTIALS` | Clique com o botão direito no `.json` no Windows → **Copiar como caminho**, cole no `.env` e confira se o arquivo realmente existe |
| `FirebaseApp name [DEFAULT] already exists` | Tentou chamar `FirebaseApp.initializeApp(...)` duas vezes | Use sempre `FirebaseConexao.obterFirestore()` (nossa classe já verifica `FirebaseApp.getApps().isEmpty()`) |
| `PERMISSION_DENIED` ou `NOT_FOUND` | O `FIREBASE_PROJECT_ID` no `.env` não bate com o projeto da chave JSON, ou o banco `(default)` ainda não foi criado | Confira o `project_id` dentro do arquivo JSON e confirme que o Firestore foi criado na **Aula 05** |
| `SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder"` | Aviso informativo de log do SDK do Firebase | **Não é erro!** O programa continua funcionando normalmente |

---

👉 **Próxima aula:** **[09. JavaFX: Guia Prático](09-JavaFX-Guia-Pratico)** (aula complementar) ou pule direto para a **[Aula 10 — Roteiro Final: AV3 e Extensão](10-Roteiro-do-Trabalho-AV3-e-Extensao)**!
