# 04. Tratamento de Exceções em Java

[⬅️ Aula Anterior: Java Swing](03-Java-Swing-e-Interface-da-Urna) · [🏠 Início](Home) · [Próxima Aula: Banco de Dados e Firebase ➡️](05-Banco-de-Dados-e-Firebase)

> 📁 **Códigos desta aula:**
> - **Exemplo 03 (Exceções e Exceções Personalizadas):** [Java Comum](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/03-excecoes-java) · [Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/03-excecoes-java)

---

## 📋 Sumário

1. [O que é uma Exceção?](#1-o-que-é-uma-exceção)
2. [Os 3 tipos de situações anormais](#2-os-3-tipos-de-situações-anormais)
3. [Hierarquia de Exceções em Java (`Throwable`)](#3-hierarquia-de-exceções-em-java-throwable)
4. [A estrutura `try`, `catch` e `finally`](#4-a-estrutura-try-catch-e-finally)
5. [Fechando arquivos com segurança: `try-with-resources`](#5-fechando-arquivos-com-segurança-try-with-resources)
6. [Como ler um Stack Trace (pilha de chamadas) no console](#6-como-ler-um-stack-trace-pilha-de-chamadas-no-console)
7. [`throw`, `throws` e Exceções Personalizadas](#7-throw-throws-e-exceções-personalizadas)
8. [Boas práticas de exceções na Urna Eletrônica (e como não travar a tela)](#8-boas-práticas-de-exceções-na-urna-eletrônica-e-como-não-travar-a-tela)

---

## 1. O que é uma Exceção?

Quando escrevemos um programa, sempre planejamos o **"caminho feliz"**: o usuário digita um número válido, o arquivo `.env` existe, a foto está na pasta certa e a internet funciona perfeitamente.

No mundo real, porém, coisas dão errado durante a execução:
- A internet cai no exato segundo em que o eleitor aperta **CONFIRMA**;
- O aluno esqueceu de criar o arquivo `.env` na pasta do projeto;
- Uma eleição é encerrada com 0 votos e alguém tenta calcular o percentual dividindo por `0`;
- Um texto inválido (`"abc"`) é passado para `Integer.parseInt(...)`.

Em Java, uma **exceção (*Exception*)** é um **objeto criado automaticamente pela JVM (ou lançado pelo programador)** que representa uma condição anormal ocorrida em tempo de execução.

Se você **não tratar** a exceção, o fluxo normal é interrompido, a exceção sobe pela pilha de chamadas até o `main()` e **o programa fecha abruptamente (quebra)** com um erro vermelho no console. O tratamento de exceções permite **separar o código normal do código de tratamento de erros**, recuperando o sistema e mostrando uma mensagem clara ao usuário.

---

## 2. Os 3 tipos de situações anormais

Conforme o conteúdo da nossa **Aula 08 de POO**, classificamos as situações anormais em três grupos:

1. **Erros de lógica de programação:** Geralmente são bugs que o programador deve corrigir no código.
   - *Exemplos:* acessar posição inexistente de um array (`ArrayIndexOutOfBoundsException`), divisão inteira por zero (`ArithmeticException`), tentar chamar um método em um objeto `null` (`NullPointerException`).
2. **Erros devido a condições do ambiente de execução:** Fogem ao controle do programador, mas **podem e devem ser contornados**!
   - *Exemplos:* arquivo `.env` ou `.json` não encontrado (`FileNotFoundException` / `IOException`), queda de internet ao gravar no Firebase, senha de autenticação incorreta.
3. **Erros graves da JVM (`Error`):** Não há recuperação possível pelo programa.
   - *Exemplos:* falta total de memória RAM (`OutOfMemoryError`), estouro de pilha por recursão infinita (`StackOverflowError`).

---

## 3. Hierarquia de Exceções em Java (`Throwable`)

Toda exceção em Java é uma classe que herda de `java.lang.Throwable`. Entender essa árvore é fundamental:

![Hierarquia de Exceções em Java](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/diagrama-hierarquia-excecoes.png)

### Diferença entre *Checked* e *Unchecked*

| Tipo | Classes | Comportamento do Compilador | Quando usar |
| :--- | :--- | :--- | :--- |
| **Checked (Verificadas)** | Herdam diretamente de `Exception` (exceto `RuntimeException`), ex: `IOException`, `BancoDadosException`, `VotoInvalidoException`. | O compilador **OBRIGA** você a tratar com `try/catch` ou declarar `throws` na assinatura do método. Sem isso, o código nem compila! | Falhas recuperáveis de ambiente ou regras críticas de negócio (ler arquivo `.env`, conectar no Firebase, validar regra da eleição). |
| **Unchecked (Não verificadas)** | Herdam de `RuntimeException`, ex: `NullPointerException`, `NumberFormatException`, `ArithmeticException`, `IllegalArgumentException`. | O compilador **não obriga** `try/catch`, mas se ocorrerem sem tratamento derrubam o programa. | Erros de programação ou validações de argumentos que devem ser prevenidos com `if` (ex: checar `if (total == 0)` antes de dividir!). |

---

## 4. A estrutura `try`, `catch` e `finally`

O mecanismo de tratamento de exceções em Java funciona com três blocos:

```java
try {
    // 1. Código "arriscado" que pode lançar uma exceção
    int votos = Integer.parseInt(textoVotos);
    int percentual = (votos * 100) / totalVotos;
    System.out.println("Resultado: " + percentual + "%");
} catch (NumberFormatException erroFormato) {
    // 2. Só executa se ocorrer NumberFormatException
    System.out.println("O texto informado nao e um numero valido.");
    System.out.println("Detalhe: " + erroFormato.getMessage());
} catch (ArithmeticException erroMatematico) {
    // 3. Só executa se ocorrer divisão por zero
    System.out.println("Nao e possivel dividir por zero!");
} catch (Exception erroGenerico) {
    // 4. Último recurso: captura qualquer outra Exception não prevista acima
    System.out.println("Erro inesperado: " + erroGenerico.getMessage());
} finally {
    // 5. SEMPRE executa — ocorrendo erro ou não!
    System.out.println("Operacao finalizada.");
}
```

### Regras essenciais (cai sempre na prática!)
1. **Ordem dos blocos `catch`:** O `catch` mais **específico** (`FileNotFoundException`, `NumberFormatException`) deve vir **SEMPRE ANTES** do `catch` mais genérico (`IOException`, `Exception`). Se você colocar `catch (Exception e)` primeiro, o compilador acusa erro porque os blocos de baixo nunca seriam alcançados.
2. **Fluxo após o tratamento:** Quando uma exceção é capturada por um `catch`, o restante do bloco `try` é pulado, o `catch` correspondente roda, o `finally` roda (se existir) e **o programa continua normalmente** na linha seguinte ao `try/catch`!
3. **Use `getMessage()`:** Todo objeto de exceção possui o método `e.getMessage()`, que retorna o texto explicativo do motivo da falha.
4. **NUNCA deixe um `catch` vazio!**
   ```java
   // ❌ PÉSSIMA PRÁTICA — "Engole" o erro e você nunca descobre por que o voto não salvou!
   try {
       repositorio.salvarVoto(voto);
   } catch (Exception e) {
   }
   ```
   Sempre registre o erro no console (`System.err.println(...)` ou `e.printStackTrace()`) **e** avise o usuário na interface!

> 🧪 **Teste na prática:** Rode **[ExemploTryCatch.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/03-excecoes-java/src/br/edu/urna/excecoes/ExemploTryCatch.java)** no Exemplo 03 e acompanhe as 3 execuções (`"50"/200`, `"abc"/200` e `"10"/0`) vendo como o programa termina sem travar!

---

## 5. Fechando arquivos com segurança: `try-with-resources`

Sempre que abrimos um arquivo (como o `.env` ou o arquivo `.json` da chave do Firebase), precisamos fechá-lo ao terminar — mesmo que dê erro no meio da leitura. Em Java, fazemos isso de forma automática com **`try-with-resources`**:

```java
// O BufferedReader e fechado automaticamente ao sair do bloco try (com sucesso ou com erro!)
try (BufferedReader leitor = new BufferedReader(new FileReader(".env"))) {
    String linha = leitor.readLine();
    System.out.println(linha);
} catch (IOException erro) {
    System.out.println("Erro ao ler o arquivo: " + erro.getMessage());
}
```

Repare nos parênteses logo após a palavra `try (...)`: qualquer recurso que implemente a interface `AutoCloseable` (como `BufferedReader`, `FileInputStream`, `Scanner`) é fechado automaticamente, dispensando um bloco `finally` gigante só para dar `.close()`.

---

## 6. Como ler um Stack Trace (pilha de chamadas) no console

Quando ocorre uma exceção não tratada (ou quando você chama `erro.printStackTrace()`), o Java imprime no console o **Stack Trace** (rastro da pilha). Não se assuste com o texto vermelho — ele é o seu melhor amigo para depurar bugs!

Veja um exemplo real:

```text
java.lang.NullPointerException: Cannot invoke "Candidato.getNome()" because "candidato" is null
    at br.edu.urna.view.TelaUrna.atualizarVisor(TelaUrna.java:142)
    at br.edu.urna.view.TelaUrna.digitarNumero(TelaUrna.java:98)
    at br.edu.urna.Main.main(Main.java:21)
```

Como ler em 3 segundos:
1. **Primeira linha:** Diz **qual foi a exceção** (`NullPointerException`) e **o motivo** (`candidato` estava `null` quando tentamos chamar `getNome()`).
2. **Primeira linha com o nome do SEU pacote (`br.edu.urna...`):** Mostra **exatamente o arquivo e a linha** onde o problema aconteceu (`TelaUrna.java`, linha `142`).
3. **Linhas de baixo:** Mostram quem chamou quem até chegar ali (`main` na linha 21 → chamou `digitarNumero` na linha 98 → chamou `atualizarVisor` na linha 142).
4. **Se aparecer `Caused by:` lá embaixo:** Leia também! Quando uma biblioteca (como o Firebase) falha por dentro, a causa raiz real (por exemplo, falta de internet ou permissão negada) costuma estar na seção `Caused by:`.

---

## 7. `throw`, `throws` e Exceções Personalizadas

Você não precisa usar apenas as exceções prontas do Java — em POO, criamos **nossas próprias classes de exceção** para representar erros específicos do nosso domínio (como um voto inválido ou uma falha no Firebase).

### Passo 1: Criar a classe de exceção (herdando de `Exception`)

Veja **[BancoDadosException.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/03-excecoes-java/src/br/edu/urna/excecoes/BancoDadosException.java)**:

```java
public class BancoDadosException extends Exception {

    // Construtor 1: apenas mensagem amigável
    public BancoDadosException(String mensagem) {
        super(mensagem);
    }

    // Construtor 2: mensagem amigável + causa técnica original (encadeamento)
    public BancoDadosException(String mensagem, Throwable causa) {
        super(mensagem, causa);
    }
}
```

### Passo 2: Entender a diferença entre `throw` e `throws`

| Palavra-chave | Onde fica | O que faz |
| :--- | :--- | :--- |
| **`throw`** (sem "s") | **Dentro** do corpo do método | **Dispara/lança** de fato um objeto de exceção naquele instante: `throw new VotoInvalidoException("Senha incorreta!");` |
| **`throws`** (com "s") | Na **assinatura** do método | **Avisa** quem vai chamar esse método que ele pode lançar aquela exceção checked (repassando a responsabilidade de tratar). |

Veja no **[ExemploExcecaoPersonalizada.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/03-excecoes-java/src/br/edu/urna/excecoes/ExemploExcecaoPersonalizada.java)**:

```java
// "throws" na assinatura avisa quem chama que o metodo pode falhar
public static void registrarVoto(String numeroDigitado, boolean servidorDisponivel)
        throws VotoInvalidoException, BancoDadosException {

    if (!numeroDigitado.matches("[0-9]{5}")) {
        // "throw" efetivamente cria e lanca a excecao agora
        throw new VotoInvalidoException("O numero deve conter exatamente 5 digitos.");
    }

    if (!servidorDisponivel) {
        throw new BancoDadosException("Nao foi possivel conectar ao Firebase.");
    }
}
```

Quem chama `registrarVoto(...)` (por exemplo, a tela Swing ou o `main`) é obrigado a envolver a chamada em `try / catch` e decidir o que mostrar ao usuário!

---

## 8. Boas práticas de exceções na Urna Eletrônica (e como não travar a tela)

### Tabela de proteção para o seu projeto final

| Cenário na Urna | O que NÃO fazer | O que FAZER |
| :--- | :--- | :--- |
| Eleitor digita um número inexistente (`99999`) | Lançar exceção ou travar o programa | Isso é um fluxo normal da urna! Exiba `"NUMERO ERRADO / VOTO NULO"` no visor. |
| Senha de abertura/encerramento errada | Fechar a janela | Lançar `EleicaoException("Senha invalida!")` no Controller e mostrar `JOptionPane.showMessageDialog(...)` na View. |
| Foto `.png` não encontrada | `new ImageIcon(url)` direto (gera `NullPointerException`!) | Testar `if (urlImagem == null)` e exibir `"Sem foto"` no `JLabel`. |
| Eleição encerrada com `0` votos | Calcular `votos * 100 / total` sem verificar | Checar `if (totalCargo == 0) return 0.0;` para evitar divisão por zero. |
| Arquivo `.env` ou chave JSON ausente | Deixar o erro explodir só no console | Capturar `BancoDadosException` no `main` e mostrar um `JOptionPane` claro explicando o que conferir. |
| Queda de internet ao salvar no Firebase | Travar a janela Swing ou perder o voto | Salvar o voto em uma `Thread` separada, capturar `BancoDadosException`, avisar com `JOptionPane` e manter o voto na tela para tentar novamente! |

### Por que usar uma `Thread` separada ao gravar no Firebase dentro do Swing?

Lembra que o Swing desenha tudo na **Event Dispatch Thread (EDT)**? Se você chamar `repositorio.salvarVoto(voto)` diretamente dentro do `actionPerformed` do botão **CONFIRMA**, e o Firebase demorar 4 segundos para responder (ou a internet cair), **a janela inteira congela** nesse período!

No **Exemplo 05** (`TelaUrnaFirebase.java`), resolvemos isso de forma limpa e clássica em Java:

```java
botaoConfirmar.setEnabled(false);
rotuloMensagem.setText("Enviando voto para o Firebase...");

// Executa a operacao de rede fora da thread da tela
Thread threadEnvio = new Thread(new Runnable() {
    @Override
    public void run() {
        try {
            repositorio.salvarVoto(voto);

            // Volta para a thread do Swing (EDT) para atualizar a tela com seguranca
            SwingUtilities.invokeLater(new Runnable() {
                @Override
                public void run() {
                    rotuloMensagem.setText("Voto gravado com sucesso no Firebase!");
                }
            });
        } catch (final BancoDadosException erro) {
            SwingUtilities.invokeLater(new Runnable() {
                @Override
                public void run() {
                    botaoConfirmar.setEnabled(true);
                    JOptionPane.showMessageDialog(null, erro.getMessage(), "Erro", JOptionPane.ERROR_MESSAGE);
                }
            });
        }
    }
});
threadEnvio.start();
```

---

👉 **Próxima aula:** **[05. Banco de Dados, NoSQL e Firebase](05-Banco-de-Dados-e-Firebase)** — vamos aprender o que é um banco de dados NoSQL e criar juntos o projeto no Console do Firebase!
