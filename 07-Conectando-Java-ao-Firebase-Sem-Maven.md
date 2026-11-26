# 07. Conectando ao Firebase sem Maven (Projeto Java Comum)

[⬅️ Aula Anterior: Boas Práticas MVC e Proxy](06-Boas-Praticas-MVC-Env-e-Proxy) · [🏠 Início](Home) · [Ver versão com Maven ➡️](08-Conectando-Java-ao-Firebase-Com-Maven)

> 📁 **Códigos desta aula:**
> - **[exemplos/java-comum/05-firebase-firestore](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/05-firebase-firestore)**

---

## 📋 Sumário

1. [Como o Java Comum conversa com o Firebase sem usar Maven?](#1-como-o-java-comum-conversa-com-o-firebase-sem-usar-maven)
2. [Passo 1: Ativar Authentication e criar um usuário de teste](#2-passo-1-ativar-authentication-e-criar-um-usuário-de-teste)
3. [Passo 2: Obter a Web API Key do projeto](#3-passo-2-obter-a-web-api-key-do-projeto)
4. [Passo 3: Publicar as regras de segurança (`firestore.rules`)](#4-passo-3-publicar-as-regras-de-segurança-firestorerules)
5. [Passo 4: Baixar e adicionar o JAR do Gson](#5-passo-4-baixar-e-adicionar-o-jar-do-gson)
6. [Passo 5: Configurar o arquivo `.env`](#6-passo-5-configurar-o-arquivo-env)
7. [Passo 6: Testar a conexão pelo console](#7-passo-6-testar-a-conexão-pelo-console)
8. [Passo 7: Rodar a Urna Swing conectada ao Firebase](#8-passo-7-rodar-a-urna-swing-conectada-ao-firebase)
9. [Entendendo o `FirestoreProxyRest` por dentro](#9-entendendo-o-firestoreproxyrest-por-dentro)
10. [Erros comuns e como resolver](#10-erros-comuns-e-como-resolver)

---

## 1. Como o Java Comum conversa com o Firebase sem usar Maven?

O **Firebase Admin SDK** oficial exige mais de 40 arquivos `.jar` internos — baixá-los um por um manualmente seria inviável sem Maven.

Mas o Google oferece uma solução limpa e oficial para quem está em um **projeto Java comum**: a **API REST do Cloud Firestore**!

Como ela funciona:
1. O próprio JDK (desde o Java 11) já possui a classe **`HttpClient`**, que faz requisições HTTPS na internet sem precisar de nenhuma biblioteca extra.
2. As mensagens trocadas entre seu programa Java e o Firebase usam o formato **JSON** (texto estruturado com chaves e valores). Para montar e ler JSON com facilidade, adicionamos **apenas 1 único arquivo `.jar`**: a biblioteca **Gson** (também feita pelo Google!).
3. Para proteger o banco, o seu programa faz login usando o **Firebase Authentication (E-mail e Senha)**, recebe um **token de sessão**, e envia esse token junto de cada requisição ao Firestore!

```mermaid
sequenceDiagram
    participant U as TelaUrnaFirebase (Swing)
    participant P as FirestoreProxyRest (Java)
    participant A as Firebase Authentication
    participant F as Cloud Firestore (Nuvem)
    U->>P: listarCandidatos() / salvarVoto()
    P->>A: POST Login (e-mail + senha do .env)
    A-->>P: Devolve idToken (JWT)
    P->>F: GET / POST HTTPS com Authorization: Bearer idToken
    F-->>P: Valida firestore.rules e retorna JSON
    P-->>U: Devolve objetos Candidato / confirma gravacao
```

> ✅ **Pré-requisito:** Antes de começar, você já deve ter criado o projeto no Firebase, ativado o **Cloud Firestore** e cadastrado os documentos na coleção **`candidatos`** seguindo a **[Aula 05 — Banco de Dados e Firebase](05-Banco-de-Dados-e-Firebase)**.

---

## 2. Passo 1: Ativar Authentication e criar um usuário de teste

1. Acesse o **[Console Firebase](https://console.firebase.google.com/)** e abra o projeto da sua equipe.
2. No menu lateral esquerdo, clique em **Criação (Build) → Authentication** e depois em **Começar** (*Get started*).
3. Na aba **Sign-in method (Método de login)**, clique em **E-mail/senha** (*Email/Password*).
4. Ative a primeira chave (**Ativar / Enable**) e clique em **Salvar**. *(Não precisa ativar "Link de e-mail sem senha".)*
5. Agora clique na aba **Users (Usuários)** e depois em **Adicionar usuário (Add user)**.
6. Crie uma conta fictícia exclusiva para a urna do grupo, por exemplo:
   - **E-mail:** `urna.grupo01@teste.com`
   - **Senha:** crie uma senha com pelo menos 6 caracteres (anote-a para colocar no `.env`).
7. Clique em **Adicionar usuário**.

---

## 3. Passo 2: Obter a Web API Key do projeto

1. No menu lateral esquerdo (no topo), clique no ícone de **engrenagem ⚙️ → Configurações do projeto** (*Project settings*).
2. Na aba **Geral**, procure por:
   - **ID do projeto** (ex: `urna-poo-grupo-01`)
   - **Chave da API da Web** (*Web API Key*, uma sequência começando geralmente com `AIza...`)
3. **Não apareceu a Chave da API da Web?** Role para baixo até *Seus aplicativos*, clique no ícone **`</>` (Web)**, dê qualquer apelido (ex: `config-urna`), clique em **Registrar app** e pronto — a `apiKey` aparecerá na tela e também passará a constar na aba Geral! *(Você não precisa usar o código JavaScript que aparece lá; nossa aplicação continua sendo 100% Java Desktop!)*

---

## 4. Passo 3: Publicar as regras de segurança (`firestore.rules`)

Como criamos o Firestore em *modo de produção*, ele bloqueia todas as leituras e gravações até publicarmos uma regra permitindo acesso ao usuário autenticado.

1. No menu lateral, vá em **Firestore Database → aba Regras (Rules)**.
2. Substitua o conteúdo pelo arquivo **[firestore.rules](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/05-firebase-firestore/firestore.rules)** do nosso exemplo:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Permite leitura e gravacao apenas para usuarios autenticados no Authentication
    match /candidatos/{documento} {
      allow read: if request.auth != null;
    }

    match /votos/{documento} {
      allow read, create: if request.auth != null;
    }
  }
}
```

3. Clique no botão **Publicar (Publish)** e aguarde a confirmação.

---

## 5. Passo 4: Baixar e adicionar o JAR do Gson

1. Baixe o arquivo oficial do Gson no Maven Central:
   👉 **[Download gson-2.11.0.jar](https://repo1.maven.org/maven2/com/google/code/gson/gson/2.11.0/gson-2.11.0.jar)**
2. Crie uma pasta chamada **`lib`** dentro de `exemplos/java-comum/05-firebase-firestore` (ou dentro do projeto do seu grupo) e salve o arquivo `gson-2.11.0.jar` lá dentro.
3. Adicione o `.jar` na sua IDE:
   - **IntelliJ IDEA:** **File → Project Structure → Modules → Dependencies → `+` → JARs or Directories** → selecione `lib/gson-2.11.0.jar` → **Apply → OK**.
   - **NetBeans (Ant):** Botão direito no projeto → **Properties → Libraries → Compile → Add JAR/Folder** → selecione `lib/gson-2.11.0.jar` → **OK**.

---

## 6. Passo 5: Configurar o arquivo `.env`

1. Dentro da pasta `exemplos/java-comum/05-firebase-firestore`, faça uma cópia do arquivo `.env.example` e renomeie a cópia para **`.env`** (atenção no Windows para não ficar `.env.txt`!).
2. Abra o `.env` e preencha com os dados reais do seu projeto:

```dotenv
FIREBASE_PROJECT_ID=urna-poo-grupo-01
FIREBASE_API_KEY=AIzaSySuaChaveWebAqui
FIREBASE_EMAIL=urna.grupo01@teste.com
FIREBASE_PASSWORD=sua-senha-de-teste
```

> 🔒 **Lembrete de segurança:** O arquivo `.env` já está listado no `.gitignore`. Nunca suba esse arquivo para o GitHub!

---

## 7. Passo 6: Testar a conexão pelo console

Sempre teste a conexão pelo console antes de abrir a interface gráfica — assim você sabe na hora se o `.env`, a senha e as regras do Firestore estão funcionando!

### Pela IDE (IntelliJ / NetBeans)
1. Abra a pasta `exemplos/java-comum/05-firebase-firestore` (marque `src` como *Sources Root* e `recursos` como *Resources Root* no IntelliJ).
2. Confira se o **Working directory** está apontando para a pasta onde está o `.env`.
3. Execute o `main()` da classe **[TestarConexaoFirebase.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/05-firebase-firestore/src/br/edu/urna/firebase/TestarConexaoFirebase.java)**.

### Pelo Terminal (Windows PowerShell)
Dentro da pasta `exemplos/java-comum/05-firebase-firestore`:

```powershell
javac --release 17 -encoding UTF-8 -cp "lib/gson-2.11.0.jar" -sourcepath src -d out src/br/edu/urna/firebase/TestarConexaoFirebase.java src/br/edu/urna/firebase/MainUrnaFirebase.java
java -cp "out;recursos;lib/gson-2.11.0.jar" br.edu.urna.firebase.TestarConexaoFirebase
```

**Resultado esperado no console:**
```text
=== Teste de Conexao com Cloud Firestore (Java Comum / REST) ===
1. Buscando candidatos cadastrados no Firebase...
   -> 91001 - Golfe (PEsp) [Vereador]
   -> 91002 - Beisebol (PEsp) [Vereador]
2. Gravando um voto de teste na colecao 'votos'...
SUCESSO! Confira o novo documento na colecao 'votos' do Console Firebase.
```

Volte ao Console Firebase → **Firestore Database → Dados** e recarregue a página: a coleção **`votos`** terá aparecido com o seu primeiro registro!

---

## 8. Passo 7: Rodar a Urna Swing conectada ao Firebase

Agora execute **[MainUrnaFirebase.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/05-firebase-firestore/src/br/edu/urna/firebase/MainUrnaFirebase.java)** (pela IDE ou pelo terminal):

```powershell
java -cp "out;recursos;lib/gson-2.11.0.jar" br.edu.urna.firebase.MainUrnaFirebase
```

1. Digite `91001` e observe a foto de **Golfe** aparecer (o candidato foi buscado do seu Firestore!).
2. Aperte **CONFIRMA** e veja a mensagem `"Voto gravado com sucesso no Cloud Firestore!"`.
3. Teste também um voto em **BRANCO** e um voto **NULO** (`99998`) e confira os três documentos no Console Firebase!

---

## 9. Entendendo o `FirestoreProxyRest` por dentro

Abra **[FirestoreProxyRest.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/05-firebase-firestore/src/br/edu/urna/firebase/proxy/FirestoreProxyRest.java)**. Veja como ele está estruturado de forma limpa:

1. **Implementa `UrnaRepository`:** Cumpre o mesmo contrato (`listarCandidatos`, `salvarVoto`, `listarVotos`) da versão Maven e da versão em memória.
2. **Construtor:** Usa `ConfiguracaoEnv.carregar(".env")` para ler `FIREBASE_PROJECT_ID`, `FIREBASE_API_KEY`, `FIREBASE_EMAIL` e `FIREBASE_PASSWORD`.
3. **`autenticarSeNecessario()`:** Faz um `POST` na URL do Firebase Authentication e guarda o `idToken` retornado.
4. **`salvarVoto(Voto voto)`:** Monta o JSON no formato esperado pela API REST do Firestore (onde cada campo declara `"stringValue"`):
   ```json
   {
     "fields": {
       "cargo": { "stringValue": "Vereador" },
       "tipo": { "stringValue": "NOMINAL" },
       "numeroCandidato": { "stringValue": "91001" },
       "dataHora": { "stringValue": "2026-11-26T19:30:00" }
     }
   }
   ```
   E envia via `POST` para `.../databases/(default)/documents/votos` com o cabeçalho `Authorization: Bearer <token>`.
5. **Tratamento de exceções:** Qualquer erro de rede (`IOException`), timeout ou resposta HTTP `401`/`403` é traduzido para `BancoDadosException` com mensagem clara.

---

## 10. Erros comuns e como resolver

| Mensagem de Erro | Causa mais comum | Como resolver |
| :--- | :--- | :--- |
| `Arquivo .env nao encontrado` | O arquivo ainda se chama `.env.example` ou `.env.txt`, ou está na pasta errada | Confirme o nome exato `.env` na raiz do projeto (mesma pasta do **Working directory**) |
| `package com.google.gson does not exist` | O `gson-2.11.0.jar` não foi adicionado às dependências | Confira o [Passo 4](#5-passo-4-baixar-e-adicionar-o-jar-do-gson) |
| `Falha na autenticacao Firebase (HTTP 400)` | E-mail, senha ou `FIREBASE_API_KEY` incorretos, ou login por E-mail/Senha não ativado | Confira no `.env` se não há espaços extras e verifique **Authentication → Sign-in method** |
| `Acesso negado (HTTP 403)` | As regras de segurança do Firestore ainda estão bloqueando tudo (`allow read, write: if false;`) | Publique as regras do [Passo 3](#4-passo-3-publicar-as-regras-de-segurança-firestorerules) |
| Conectou, mas lista de candidatos veio vazia | Coleção criada com nome diferente de `candidatos` (ex: `Candidatos` com C maiúsculo) | Confira se o ID da coleção no Firestore é exatamente `candidatos` (tudo minúsculo) |
| Nome aparece na urna, mas a foto não | Pasta `fotos/` fora do classpath ou nome do campo `foto` no Firestore diferente do nome do PNG | Confira se `recursos` está como *Resources Root* (IntelliJ) ou `src/fotos` (NetBeans) e se o nome no banco bate exatamente com o arquivo `.png` |

---

👉 **Próximos passos:** Confira também a **[Aula 09 — JavaFX](09-JavaFX-Guia-Pratico)** (aula complementar) e siga para a **[Aula 10 — Roteiro Final da AV3 e Extensão](10-Roteiro-do-Trabalho-AV3-e-Extensao)** para integrar tudo no projeto do seu grupo!
