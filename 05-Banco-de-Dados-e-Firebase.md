# 05. Fundamentos de Banco de Dados e Criando o Banco no Firebase

[⬅️ Aula Anterior: Tratamento de Exceções](04-Tratamento-de-Excecoes) · [🏠 Início](Home) · [Próxima Aula: Boas Práticas MVC, .env e Proxy ➡️](06-Boas-Praticas-MVC-Env-e-Proxy)

---

## 📋 Sumário

1. [Por que precisamos de um Banco de Dados? (Memória vs Persistência)](#1-por-que-precisamos-de-um-banco-de-dados-memória-vs-persistência)
2. [Banco Relacional (SQL) vs Banco NoSQL](#2-banco-relacional-sql-vs-banco-nosql)
3. [O que é o Firebase? Cloud Firestore vs Realtime Database](#3-o-que-é-o-firebase-cloud-firestore-vs-realtime-database)
4. [Modelando os dados da Urna no Cloud Firestore](#4-modelando-os-dados-da-urna-no-cloud-firestore)
5. [Passo a passo: Criando o projeto e o banco no Console Firebase](#5-passo-a-passo-criando-o-projeto-e-o-banco-no-console-firebase)
6. [Cadastrando os candidatos iniciais no Firestore](#6-cadastrando-os-candidatos-iniciais-no-firestore)
7. [Segurança fundamental: `.env` e `.gitignore`](#7-segurança-fundamental-env-e-gitignore)

---

## 1. Por que precisamos de um Banco de Dados? (Memória vs Persistência)

Até o Exemplo 02, nossos candidatos e votos ficavam guardados em uma `ArrayList` na **memória RAM**. O problema da memória RAM é que ela é **volátil**: assim que você fecha a janela da urna (ou o computador desliga), **todos os votos registrados desaparecem!**

**Persistir dados** significa gravar as informações em um meio durável (disco ou nuvem) para que continuem existindo depois que o programa fechar.

Você poderia até pensar: *"E se eu salvar tudo em um arquivo `.txt` no meu computador?"*
Um arquivo `.txt` serve apenas para testes simples, mas falha rapidamente em sistemas reais:
- Se duas urnas votarem ao mesmo tempo, uma sobrescreve o arquivo da outra;
- É difícil pesquisar, filtrar por cargo ou garantir segurança de quem pode ler/escrever;
- Se você abrir o programa em outro computador (como na apresentação em sala ou na oficina da escola!), os dados não estarão lá.

Um **SGBD (Sistema de Gerenciamento de Banco de Dados)** resolve tudo isso: armazena os dados de forma estruturada, rápida, segura e acessível pela rede.

---

## 2. Banco Relacional (SQL) vs Banco NoSQL

No mercado existem dois grandes paradigmas de bancos de dados:

| Característica | Banco Relacional (SQL) | Banco NoSQL (Orientado a Documentos) |
| :--- | :--- | :--- |
| **Exemplos** | MySQL, PostgreSQL, Oracle, SQL Server | **Firebase Cloud Firestore**, MongoDB |
| **Como organiza os dados** | **Tabelas** rígidas com **Linhas** e **Colunas** | **Coleções** contendo **Documentos** com **Campos** (pares `chave: valor`, estilo JSON) |
| **Relacionamentos** | Chaves estrangeiras (`FOREIGN KEY`) e `JOIN` | Documentos autocontidos ou subcoleções |
| **Esquema (Schema)** | Fixo (precisa criar `CREATE TABLE` antes) | Flexível (basta gravar um documento e a coleção nasce automaticamente) |
| **Infraestrutura** | Geralmente exige instalar servidor local ou contratar hospedagem | No **Firebase**, roda 100% na nuvem do Google no plano gratuito (*Spark*) sem instalar nada! |

### Comparando os nomes para fixar fácil:
- Uma **Tabela** no SQL equivale a uma **Coleção (*Collection*)** no Firestore.
- Uma **Linha (Registro)** no SQL equivale a um **Documento (*Document*)** no Firestore.
- Uma **Coluna** no SQL equivale a um **Campo (*Field*)** dentro do documento.

---

## 3. O que é o Firebase? Cloud Firestore vs Realtime Database

O **Firebase** é a plataforma de desenvolvimento em nuvem do Google. Dentro dela existem vários serviços (autenticação, hospedagem, notificações e bancos de dados).

No enunciado da **AV3** aparecem links tanto do **Realtime Database** quanto do **Cloud Firestore**, e no enunciado da **Extensão (Urna Cidadã)** é pedido especificamente o **Cloud Firestore**. Entenda a diferença:

| Critério | Cloud Firestore (✅ Recomendado e usado neste tutorial) | Realtime Database |
| :--- | :--- | :--- |
| **Estrutura** | Coleções → Documentos → Campos | Uma única árvore gigante em JSON |
| **Consultas e filtros** | Muito mais poderoso (filtrar por cargo, ordenar, paginar) | Consultas bem limitadas |
| **Integração Java** | Suporte excelente via Firebase Admin SDK (Maven) **e** API REST (Java comum) | Mais voltado a apps web/mobile em tempo real |
| **Recomendação** | **Use o Cloud Firestore!** Atende 100% tanto a turma da Manhã (Extensão) quanto a turma da Noite (AV3). | Apenas se o grupo já estiver usando e autorizar com o professor. |

---

## 4. Modelando os dados da Urna no Cloud Firestore

Antes de clicar no console, precisamos desenhar como os dados ficarão organizados. Para a nossa urna, precisamos de apenas **duas coleções** no banco `(default)`:

![Modelagem NoSQL do Cloud Firestore para a Urna](https://raw.githubusercontent.com/NirtonAfonso/Tutorial-Firebase/main/imagens/diagrama-modelo-firestore.png)

### Coleção 1: `candidatos`
Guarda os candidatos fictícios cadastrados pela equipe. Cada documento representa um candidato:
- **ID do documento:** o número do candidato (ou `cargo-numero`, ex: `91001` ou `vereador-91001`)
- **Campos (todos tipo `string`):**
  - `numero`: `"91001"` *(guarde sempre como `string` para nunca perder zeros à esquerda como `"07"`!)*
  - `nome`: `"Golfe"`
  - `partido`: `"PEsp"`
  - `cargo`: `"Vereador"`
  - `foto`: `"golfe.png"` *(guardamos no banco apenas o nome do arquivo PNG; a imagem em si fica nos recursos do projeto Java!)*

### Coleção 2: `votos`
Você **não precisa criar esta coleção manualmente**! Assim que o seu programa Java confirmar o primeiro voto, o Firestore cria a coleção `votos` automaticamente com um documento para cada voto confirmado:
- **ID do documento:** gerado automaticamente pelo Firestore
- **Campos (todos tipo `string`):**
  - `cargo`: `"Vereador"` (ou `"Prefeito"`)
  - `tipo`: `"NOMINAL"`, `"BRANCO"` ou `"NULO"`
  - `numeroCandidato`: `"91001"` (vazio `""` se for `BRANCO`)
  - `dataHora`: `"2026-11-26T19:30:00"`

> 💡 **Por que gravar 1 documento por voto em vez de um contador `totalVotos = 15`?** Porque se duas pessoas (ou duas urnas) votarem no mesmo instante, um contador simples pode perder um voto por concorrência. Gravando um documento por voto confirmado, depois na apuração basta buscar os documentos da coleção `votos` e contar por cargo e número — simples, auditável e à prova de erros!

---

## 5. Passo a passo: Criando o projeto e o banco no Console Firebase

Veja o resumo visual dos 5 passos que vamos fazer agora:

![Roteiro visual dos 5 passos no Console Firebase](https://raw.githubusercontent.com/NirtonAfonso/Tutorial-Firebase/main/imagens/diagrama-passos-firebase.png)

### Passo 1: Criar o projeto no Firebase
1. Acesse **[https://console.firebase.google.com/](https://console.firebase.google.com/)** e entre com sua conta Google.
2. Clique em **Criar um projeto** (ou **Adicionar projeto**).
3. Digite um nome claro para o projeto do grupo, por exemplo: `urna-poo-grupo-01`.
4. Logo abaixo do nome, o Firebase mostra o **ID do projeto** (ex: `urna-poo-grupo-01-a1b2c`). **Anote esse ID exato!** Ele será usado no arquivo `.env`.
5. Clique em **Continuar**.
6. Na tela de *Google Analytics*, você pode **desativar** (não precisamos para a urna) e clicar em **Criar projeto**.
7. Aguarde alguns segundos e clique em **Continuar**.

### Passo 2: Ativar o Cloud Firestore
1. No menu lateral esquerdo do Console Firebase, abra **Criação (Build)** → clique em **Firestore Database**.
2. Clique no botão **Criar banco de dados**.
3. Escolha a edição **Standard** (padrão gratuito), mantenha o ID do banco como **`(default)`** e escolha uma localização próxima (ex: `southamerica-east1` — São Paulo, ou `nam5`). Clique em **Próxima**.
4. Na tela de regras de segurança, selecione **Iniciar no modo de produção** (*Production mode*) e clique em **Criar**.
   - *Por que modo de produção?* Porque bloqueia acessos não autorizados da internet. Na **Aula 07 (Java Comum)** vamos liberar apenas o usuário autenticado do laboratório; na **Aula 08 (Maven)** o Admin SDK usa uma chave de conta de serviço autorizada!

---

## 6. Cadastrando os candidatos iniciais no Firestore

Com o banco criado, você verá a aba **Dados** com três colunas: **Coleções**, **Documentos** e **Campos**.

![Tela oficial da aba Dados do Cloud Firestore mostrando Coleção, Documento e Campos](https://firebase.google.com/static/codelabs/firestore-web/img/img6.png)
*(Imagem da [documentação oficial do Firebase](https://firebase.google.com/codelabs/firestore-web) ilustrando as três colunas do Firestore. No nosso projeto, em vez de restaurantes, teremos as coleções `candidatos` e `votos`.)*

### Passo 3: Criar a coleção `candidatos`
1. Clique em **+ Iniciar coleção**.
2. Em **ID da coleção**, digite exatamente: `candidatos` (tudo minúsculo) e clique em **Próxima**.
3. Crie o primeiro documento:
   - **ID do documento:** `91001`
   - Adicione os 5 campos abaixo, **todos do tipo `string`**:
     - `numero` = `91001`
     - `nome` = `Golfe`
     - `partido` = `PEsp`
     - `cargo` = `Vereador`
     - `foto` = `golfe.png`
4. Clique em **Salvar**.
5. Agora clique em **+ Adicionar documento** dentro de `candidatos` e cadastre os demais candidatos de teste (exemplos do próprio simulador do TSE do enunciado!):

| ID do documento | `numero` | `nome` | `partido` | `cargo` | `foto` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `91001` | `91001` | `Golfe` | `PEsp` | `Vereador` | `golfe.png` |
| `91002` | `91002` | `Beisebol` | `PEsp` | `Vereador` | `beisebol.png` |
| `92001` | `92001` | `Rock` | `PMus` | `Vereador` | `rock.png` |
| `93001` | `93001` | `Astronauta` | `PProf` | `Vereador` | `astronauta.png` |
| `91` | `91` | `Maria Esporte` | `PEsp` | `Prefeito` | `esportes.png` |
| `92` | `92` | `Carlos Ritmo` | `PMus` | `Prefeito` | `musica.png` |

> ⚠️ **Atenção aos nomes dos campos!** Letras maiúsculas/minúsculas fazem diferença: escreva exatamente `numero`, `nome`, `partido`, `cargo` e `foto`, tudo em minúsculo e sem acento!

---

## 7. Segurança fundamental: `.env` e `.gitignore`

Uma das regras de ouro do desenvolvimento profissional (e exigida no nosso trabalho!) é: **NUNCA coloque senhas, chaves de API ou arquivos JSON privados do Firebase dentro do código Java nem no GitHub!**

![Boas práticas de segurança: o que vai para o GitHub vs o que fica local](https://raw.githubusercontent.com/NirtonAfonso/Tutorial-Firebase/main/imagens/diagrama-seguranca-env.png)

### Como funciona o trio `.env` + `.env.example` + `.gitignore`:
1. **`.env`** → Fica **somente no seu computador** (na raiz do projeto), contendo as credenciais reais do seu projeto Firebase.
2. **`.env.example`** → Vai para o **GitHub** contendo apenas os **nomes das variáveis** com valores falsos de exemplo, para que seus colegas (e o professor!) saibam o que precisam preencher quando clonarem o projeto.
3. **`.gitignore`** → Diz ao Git para **nunca incluir** `.env` nem arquivos `*firebase-adminsdk*.json` nos commits!

Antes de cada `git push`, rode no terminal:
```bash
git status
```
Se aparecer `.env` ou algum `.json` de credencial na lista, **PARE e não dê commit!** Confira se o seu `.gitignore` contém estas linhas:
```gitignore
.env
.env.*
!.env.example
*firebase-adminsdk*.json
*service-account*.json
```

---

👉 **Próxima aula:** **[06. Boas Práticas: Arquitetura MVC, `.env` e Padrão Proxy](06-Boas-Praticas-MVC-Env-e-Proxy)** — antes de conectar o Java ao Firebase, vamos entender *como organizar o código do jeito certo* para tirar nota máxima na inspeção da AV3 e da Extensão!
