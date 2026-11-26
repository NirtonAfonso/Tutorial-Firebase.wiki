# 10. Roteiro Final: Do Projeto Base à Entrega (AV3 e Extensão)

[⬅️ Aula Anterior: JavaFX](09-JavaFX-Guia-Pratico) · [🏠 Início](Home)

> 📁 **Projeto Base Completo (MVC + 2 Cargos + Senha `99999` + Zerésima + Apuração):**
> - **[exemplos/java-comum/07-urna-base-trabalho](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/07-urna-base-trabalho)**
> - **[exemplos/maven/07-urna-base-trabalho](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/07-urna-base-trabalho)**

---

## 📋 Sumário

1. [Conhecendo o Projeto Base (`07-urna-base-trabalho`)](#1-conhecendo-o-projeto-base-07-urna-base-trabalho)
2. [Como conectar o Projeto Base ao seu Firebase em 3 passos](#2-como-conectar-o-projeto-base-ao-seu-firebase-em-3-passos)
3. [Checklist completo dos requisitos técnicos (ambas as turmas)](#3-checklist-completo-dos-requisitos-técnicos-ambas-as-turmas)
4. [Orientações específicas — Turma da Noite (Trabalho AV3)](#4-orientações-específicas--turma-da-noite-trabalho-av3)
5. [Orientações específicas — Turma da Manhã (Extensão Urna Cidadã)](#5-orientações-específicas--turma-da-manhã-extensão-urna-cidadã)
6. [Roteiro de testes obrigatórios antes de entregar](#6-roteiro-de-testes-obrigatórios-antes-de-entregar)
7. [Como se preparar para a apresentação (sorteio de apresentador)](#7-como-se-preparar-para-a-apresentação-sorteio-de-apresentador)

---

## 1. Conhecendo o Projeto Base (`07-urna-base-trabalho`)

Para ajudar vocês a entregarem um projeto sólido dentro do prazo, deixei no **Exemplo 07** uma estrutura base comentada, seguindo **100% do padrão MVC**, os **4 pilares da POO** e as **regras de nomenclatura da AV3**!

### Arquitetura de pacotes do Exemplo 07:

```text
br.edu.urna.trabalho/
├── MainUrnaEletronica.java             ← Monta os 2 cargos, escolhe o Proxy e abre a tela
├── model/
│   ├── Cargo.java                      ← Classe ABSTRATA (Abstração + Herança)
│   ├── CargoProporcional.java          ← Subclasse (ex: Vereador - 5 dígitos)
│   ├── CargoMajoritario.java           ← Subclasse (ex: Prefeito - 2 dígitos)
│   ├── Candidato.java                  ← Encapsulamento (private + getters)
│   ├── Voto.java                       ← Registro de cada voto confirmado
│   ├── TipoVoto.java                   ← Enum: NOMINAL, BRANCO, NULO
│   └── LinhaRelatorio.java             ← Formata cada linha exatamente no padrão da AV3
├── exception/
│   ├── BancoDadosException.java        ← Exceção checked para erros do Firebase
│   └── EleicaoException.java           ← Exceção checked para regras da eleição (senha/estado)
├── proxy/
│   ├── UrnaRepository.java             ← Interface de persistência (Polimorfismo!)
│   └── MemoriaUrnaProxy.java           ← Proxy em memória para rodar e testar na hora
├── controller/
│   └── EleicaoController.java          ← Controla senha 99999, 2 cargos, zerésima e apuração
└── view/
    ├── TelaUrnaEletronica.java         ← Interface Swing com barra de mesário + teclado + foto
    └── TelaRelatorioEleicao.java       ← Nova janela com JTabbedPane + JTable + formato oficial
```

### Veja o Exemplo 07 rodando:

**Tela da Urna aberta após informar a senha `99999` (mostrando foto e dados do Vereador `91001`):**

![Tela da Urna Eletrônica MVC aberta em votação](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/swing-06-urna-trabalho-mvc.png)

**Nova janela do Relatório Final separado por cargo (`JTabbedPane` + `JTable` + texto no formato oficial):**

![Janela de Relatório Final com abas por cargo e formato oficial da AV3](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/swing-07-relatorio-apuracao.png)

### Fluxo completo da eleição controlado pelo `EleicaoController`:

```mermaid
flowchart TD
    A["ESTADO: AGUARDANDO_ABERTURA<br/>(Teclado bloqueado)"] -->|Mesário digita senha 99999| B["Exibe janela da ZERÉSIMA<br/>(Todos os candidatos, brancos e nulos = 0)"]
    B --> C["ESTADO: EM_VOTACAO<br/>Cargo 1: Vereador (5 dígitos)"]
    C -->|CONFIRMA| D["Cargo 2: Prefeito (2 dígitos)<br/>(Limpa foto e dados anteriores)"]
    D -->|CONFIRMA| E["Exibe 'FIM!' e grava votos"]
    E --> C
    C -->|Mesário digita senha 99999| F["ESTADO: ENCERRADA<br/>Bloqueia novos votos e abre<br/>Janela do Relatório Final por Cargo"]
```

---

## 2. Como conectar o Projeto Base ao seu Firebase em 3 passos

O Exemplo 07 já vem rodando com `MemoriaUrnaProxy` para você testar toda a lógica em segundos. Para ligar ao **seu Cloud Firestore real**:

1. **Copie as classes do Exemplo 05** para dentro do pacote `proxy` do seu projeto:
   - **Se estiver no Maven:** copie `ConfiguracaoEnv.java`, `FirebaseConexao.java` e `FirestoreProxy.java` (ajustando os `package`/`import` para `br.edu.urna.trabalho.*` e descomentando a dependência `firebase-admin` no `pom.xml`!).
   - **Se estiver no Java Comum:** copie `ConfiguracaoEnv.java` e `FirestoreProxyRest.java` (ajustando os `package`/`import` e adicionando `gson-2.11.0.jar` nas bibliotecas).
2. **Crie seu arquivo `.env`** na raiz do projeto (copiando de `.env.example` — **nunca** dê commit no `.env` nem no `.json`!).
3. **Troque 1 única linha em `MainUrnaEletronica.java`:**
   ```java
   // Antes (teste local em memória):
   // UrnaRepository repositorio = new MemoriaUrnaProxy();

   // Depois (conectado ao Cloud Firestore real!):
   UrnaRepository repositorio = new FirestoreProxy(FirebaseConexao.obterFirestore());
   ```
   *(Na trilha Java comum: `UrnaRepository repositorio = new FirestoreProxyRest(".env");`)*

> 💡 **Personalização do grupo:** Lembre-se de personalizar o projeto com os **candidatos fictícios, partidos e fotos escolhidos pela sua equipe** (você pode usar os personagens do simulador do TSE: *PEsp 91*, *PMus 92*, *PProf 93*, *PFest 94*, *PFolc 95* ou criar os seus próprios candidatos fictícios!). Se preferir **Governador e Presidente**, troque os dois cargos em `MainUrnaEletronica.java` (ambos com 2 dígitos).

---

## 3. Checklist completo dos requisitos técnicos (ambas as turmas)

Confira se o projeto da equipe atende a todos os itens antes da entrega:

- [ ] **Linguagem e Interface:** Java + **Java Swing** com teclado numérico (`0`–`9`), **BRANCO**, **CORRIGE**, **CONFIRMA** e visor.
- [ ] **Dois cargos sem 2º turno:** Cada eleitor vota sequencialmente nos 2 cargos escolhidos (ex: Vereador → Prefeito ou Governador → Presidente).
- [ ] **Exibição automática ao completar os dígitos:** Mostra **Número, Nome, Partido e Foto** somente quando todos os dígitos do cargo atual forem digitados.
- [ ] **Botão CORRIGE:** Apaga os dígitos, limpa nome/partido/foto e permite digitar novamente.
- [ ] **Botão BRANCO:** Informa visualmente o voto em branco e permite confirmar.
- [ ] **Voto Nulo:** Ao digitar número inexistente completo, avisa que o número está errado e que confirmar registrará voto nulo.
- [ ] **Abertura com senha `99999` + Zerésima:** Votação bloqueada antes da senha `99999`; ao abrir, exibe relatório inicial com todos os candidatos, brancos e nulos zerados nos dois cargos.
- [ ] **Encerramento com senha `99999` + Nova Janela de Relatório:** Bloqueia novos votos e abre uma nova janela mostrando a apuração separada por cargo no formato:
  ```text
  Candidato 1 (65358): 54% (563 votos)
  Candidato 2 (36478): 36% (354 votos)
  Candidato 3 (75122): 10% (123 votos)
  Votos Brancos: 2% (12 votos)
  Votos Nulos: 2% (12 votos)
  ```
- [ ] **Persistência no Firebase (NoSQL):** Dados gravados e lidos no **Cloud Firestore**, com classe **Proxy** dedicada e credenciais protegidas via **`.env`** (fora do Git!).
- [ ] **POO e MVC:** Encapsulamento, Herança, Polimorfismo, Abstração, pacotes MVC e sem notação húngara (`lbl...`, `btn...`).

---

## 4. Orientações específicas — Turma da Noite (Trabalho AV3)

- **Valor:** 10,0 pontos.
- **Formação:** Individual ou grupos de até **5 pessoas**.
- **Prazo de entrega:** Enviar o **link do repositório do GitHub no Canvas até 04/12/2026 às 18:00**. Não serão aceitas entregas atrasadas nem por outro meio.
- **Apresentação:** Começa às **19:00** do mesmo dia, com **sorteio da ordem dos grupos** e **sorteio do integrante** que representará a equipe.
  - ⚠️ **Atenção:** Todos os integrantes devem comparecer e saber explicar qualquer parte do código. Quem faltar ou não souber explicar o trabalho receberá nota zero.
- **Inspeção de código (página 5 do PDF):** Revise o checklist da **[Aula 06 — Boas Práticas e Inspeção](06-Boas-Praticas-MVC-Env-e-Proxy#6-checklist-de-inspeção-de-código-tabela-oficial-da-av3)** (MVC, sem notação húngara, PascalCase/camelCase, verbos em métodos, Javadoc e ordem dos elementos da classe).

---

## 5. Orientações específicas — Turma da Manhã (Extensão Urna Cidadã)

- **Formação:** Grupos de até **5 discentes**.
- **Cargos:** Um cargo **proporcional** (ex: Vereador ou Deputado) e um cargo **majoritário** (ex: Prefeito ou Presidente), com candidatos e partidos **100% fictícios e apartidários**.
- **Banco de dados:** **Firebase (Cloud Firestore)**.
- **Prazo institucional no Canvas:** **30/11/2026** para os Desafios (1, 2 e 3):
  - **Desafio 1 — Cronograma:** Preenchido conforme o modelo institucional (UNIJORGE) + repositório funcional da Urna no GitHub.
  - **Desafio 2 — Correlação com os ODS:** Memorial (texto e/ou slides) conectando o projeto ao **ODS 16** (*Paz, Justiça e Instituições Eficazes* — Metas **16.6, 16.7 e 16.10**) e ao **ODS 4** (*Educação de Qualidade* — Meta **4.7**).
  - **Desafio 3 — Relatório Final:** Conforme modelo institucional, incluindo evidências fotográficas da oficina na escola parceira, o **material educativo sobre *fake news* e *deepfakes* em eleições** e a tabulação do **questionário de percepção** (antes e depois da oficina).

---

## 6. Roteiro de testes obrigatórios antes de entregar

Faça este roteiro inteiro com o grupo antes do dia da entrega:

| # | Teste | Resultado Esperado |
| :-: | :--- | :--- |
| 1 | Abrir o programa e tentar clicar nos números antes de abrir a eleição | Urna bloqueada, nenhum voto aceito |
| 2 | Tentar abrir com senha errada (`12345`) | Exibe alerta de senha inválida e continua bloqueada |
| 3 | Abrir com senha `99999` | Exibe a **Zerésima** mostrando todos os candidatos, brancos e nulos com `0` votos (`0%`) nos dois cargos |
| 4 | Digitar apenas 3 de 5 dígitos de Vereador e tentar confirmar | Foto **não** aparece e `CONFIRMA` permanece desabilitado |
| 5 | Completar um número válido (ex: `91001`) e apertar `CORRIGE` | Foto, nome e partido aparecem no 5º dígito e **desaparecem** ao corrigir |
| 6 | Votar nominal no 1º cargo e nominal no 2º cargo | Troca de cargo limpando a foto; ao final do 2º cargo mostra `FIM!` e grava no Firebase |
| 7 | Votar **BRANCO** em um cargo e **NULO** (`99998`) no outro | O console do Firebase e o relatório final distinguem corretamente Brancos e Nulos |
| 8 | Encerrar uma eleição com `99999` **sem nenhum voto** | Relatório abre com `0% (0 votos)` sem dar erro de divisão por zero |
| 9 | Encerrar após vários votos com `99999` | Abre nova janela com as duas abas/cargos somando 100%, e novos votos ficam bloqueados |
| 10 | Clonar o repositório do GitHub em outro computador (ou outra pasta) | Projeto compila e abre sem erros; **nenhum `.env` ou `.json` privado** existe no GitHub; `.env.example` e `README.md` explicam como rodar |

---

## 7. Como se preparar para a apresentação (sorteio de apresentador)

Como qualquer integrante do grupo pode ser sorteado para apresentar, garantam que **todos** saibam responder com naturalidade:

1. **Onde estão os 4 pilares da POO no seu código?**
   - *Encapsulamento:* atributos `private` com getters/setters em `Candidato`, `Voto`, `Cargo`.
   - *Abstração:* classe abstrata `Cargo` e interface `UrnaRepository`.
   - *Herança:* `CargoProporcional extends Cargo` e `CargoMajoritario extends Cargo`.
   - *Polimorfismo:* `EleicaoController` recebe a interface `UrnaRepository`, funcionando tanto com `MemoriaUrnaProxy` quanto com `FirestoreProxy` / `FirestoreProxyRest`.
2. **Como funciona o padrão MVC no seu projeto?**
   - Mostre as pastas `model`, `view`, `controller` e `proxy` e explique que a tela Swing (`view`) não acessa o Firebase diretamente.
3. **Como a foto aparece só quando termina de digitar?**
   - Explique que o número é guardado em `String` e a busca + `ImageIcon` só ocorre quando `numeroDigitado.length() == cargo.getQuantidadeDigitos()`.
4. **O que acontece se a internet cair na hora de votar?**
   - Mostre o `try / catch (BancoDadosException)` e a `Thread` separada com `SwingUtilities.invokeLater`, explicando por que a tela não congela nem fecha.
5. **Por que vocês usaram `.env` e `.gitignore`?**
   - Explique que credenciais não devem ser versionadas no código-fonte nem enviadas para o GitHub.

---

**Bons estudos e excelente trabalho final! Sem esforço não existe recompensa — mãos à obra!** 🚀
