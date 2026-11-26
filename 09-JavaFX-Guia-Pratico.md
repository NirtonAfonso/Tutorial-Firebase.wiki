# 09. JavaFX: Guia Prático (Aula Complementar)

[⬅️ Aula Anterior: Firebase com Maven](08-Conectando-Java-ao-Firebase-Com-Maven) · [🏠 Início](Home) · [Próxima Aula: Roteiro Final do Trabalho ➡️](10-Roteiro-do-Trabalho-AV3-e-Extensao)

> 📁 **Códigos desta aula:**
> - **Exemplo 06 (Urna em JavaFX):** [Java Comum](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/06-javafx-urna) · [Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/06-javafx-urna)

---

## 📋 Sumário

1. [O que é o JavaFX e quando usar?](#1-o-que-é-o-javafx-e-quando-usar)
2. [Comparação direta: Swing vs JavaFX](#2-comparação-direta-swing-vs-javafx)
3. [Ciclo de vida e o conceito de Stage, Scene e Scene Graph](#3-ciclo-de-vida-e-o-conceito-de-stage-scene-e-scene-graph)
4. [Analisando o código da Urna em JavaFX (`UrnaJavaFxApp.java`)](#4-analisando-o-código-da-urna-em-javafx-urnajavafxappjava)
5. [Estilização com CSS e introdução ao FXML / Scene Builder](#5-estilização-com-css-e-introdução-ao-fxml--scene-builder)
6. [Como executar no Projeto Maven](#6-como-executar-no-projeto-maven)
7. [Como executar no Projeto Java Comum (sem Maven)](#7-como-executar-no-projeto-java-comum-sem-maven)
8. [Conectando JavaFX ao Firebase sem travar a tela](#8-conectando-javafx-ao-firebase-sem-travar-a-tela)
9. [Problemas comuns e soluções](#9-problemas-comuns-e-soluções)

---

## 1. O que é o JavaFX e quando usar?

O **JavaFX** é o sucessor moderno do Java Swing para a criação de aplicações desktop ricas em Java. Ele permite estilizar componentes usando **CSS** (parecido com desenvolvimento web), suporta layouts flexíveis, animações nativas e separação visual por arquivos XML (**FXML**, editáveis no aplicativo gratuito *Scene Builder*).

> ⚠️ **Atenção aos enunciados do trabalho:** Tanto a **AV3 (noite)** quanto o **Projeto de Extensão (manhã)** especificam **Java Swing** como interface obrigatória para a entrega. Esta aula existe para cumprir o conteúdo que não deu tempo de ver em sala e para mostrar como a nossa arquitetura em camadas permite trocar a interface gráfica reaproveitando as mesmas classes de modelo! *(Caso algum grupo queira entregar em JavaFX, lembre-se da regra 2 da AV3: qualquer alteração de escopo precisa ser autorizada pelo professor.)*

---

## 2. Comparação direta: Swing vs JavaFX

Se você já entendeu a **[Aula 03 — Java Swing](03-Java-Swing-e-Interface-da-Urna)**, aprender JavaFX fica muito fácil porque quase tudo tem um equivalente direto:

| Conceito | No Java Swing | No JavaFX |
| :--- | :--- | :--- |
| **Janela principal** | `JFrame` | **`Stage`** (Palco) |
| **Conteúdo da janela** | `ContentPane` (`JPanel`) | **`Scene`** (Cena) contendo um nó raiz |
| **Texto simples** | `JLabel` | **`Label`** (`javafx.scene.control.Label`) |
| **Botão** | `JButton` | **`Button`** (`javafx.scene.control.Button`) |
| **Exibir imagem / foto** | `JLabel` + `ImageIcon` | **`ImageView`** + `Image` |
| **Layout em linha / coluna** | `BoxLayout` / `FlowLayout` | **`HBox`** (horizontal) / **`VBox`** (vertical) |
| **Layout em grade (teclado)** | `GridLayout` | **`GridPane`** |
| **Layout em 5 regiões** | `BorderLayout` | **`BorderPane`** |
| **Evento de clique** | `botao.addActionListener(...)` | **`botao.setOnAction(...)`** |
| **Estilização visual** | `setBackground(Color)`, `setFont(...)` | **CSS** (`setStyle("-fx-background-color: ...")`) |
| **Atualizar tela a partir de outra Thread** | `SwingUtilities.invokeLater(...)` | **`Platform.runLater(...)`** |
| **Vem embutido no JDK 17/21?** | ✅ Sim | ❌ Não (vem via Maven ou JavaFX SDK separado) |

---

## 3. Ciclo de vida e o conceito de Stage, Scene e Scene Graph

Pense em um **teatro** para nunca mais esquecer a arquitetura do JavaFX:
1. **`Application`**: Sua classe principal herda de `javafx.application.Application`. No `main()`, você chama `launch(args)`.
2. **Ciclo de vida:**
   - `init()` → roda antes de abrir a janela (ótimo para carregar a lista de candidatos).
   - `start(Stage palcoPrincipal)` → método obrigatório onde você monta a interface e chama `palcoPrincipal.show()`.
   - `stop()` → roda quando a aplicação é encerrada.
3. **`Stage` (Palco):** É a janela do sistema operacional.
4. **`Scene` (Cena):** É o cenário montado dentro da janela. Você pode até trocar de `Scene` dentro do mesmo `Stage`!
5. **Scene Graph (Árvore de Nós):** Todos os painéis e controles dentro da `Scene` formam uma árvore hierárquica:

```mermaid
flowchart TD
    S["Stage (Janela)"] --> C["Scene (720 x 340)"]
    C --> R["VBox raiz"]
    R --> H["HBox corpo"]
    R --> M["Label rotuloMensagem"]
    H --> V["HBox painelVisor (branco)"]
    H --> T["VBox painelTeclado (escuro)"]
    V --> D["VBox caixaDados<br/>(Cargo, Numero, Nome, Partido)"]
    V --> F["ImageView visualizadorFoto"]
    T --> G["GridPane gradeNumeros (0..9)"]
    T --> A["HBox linhaAcoes (BRANCO, CORRIGE, CONFIRMA)"]
```

![Diagrama oficial da hierarquia de nós (Scene Graph) do JavaFX](https://docs.oracle.com/javafx/2/scenegraph/img/figure2.png)
*(Diagrama oficial da [documentação Oracle JavaFX Scene Graph](https://docs.oracle.com/javafx/2/scenegraph/jfxpub-scenegraph.htm) mostrando nós containers e nós folha.)*

---

## 4. Analisando o código da Urna em JavaFX (`UrnaJavaFxApp.java`)

Abra **[UrnaJavaFxApp.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/06-javafx-urna/src/br/edu/urna/javafx/UrnaJavaFxApp.java)** no Exemplo 06.

### Montando o teclado no `GridPane`
No `GridPane`, a ordem dos parâmetros do método `add` é **`(componente, coluna, linha)`**, começando em `0`:

```java
GridPane gradeNumeros = new GridPane();
gradeNumeros.setHgap(8);
gradeNumeros.setVgap(8);

for (int i = 1; i <= 9; i++) {
    int coluna = (i - 1) % 3;
    int linha = (i - 1) / 3;
    gradeNumeros.add(criarBotaoNumero(i), coluna, linha);
}
gradeNumeros.add(criarBotaoNumero(0), 1, 3);
```

### Exibindo a foto automaticamente com `ImageView`
A lógica é idêntica à aula de Swing! Sempre limpamos a foto anterior (`visualizadorFoto.setImage(null)`), e quando `numeroDigitado.length() == QUANTIDADE_DIGITOS` e o candidato existe:

```java
URL url = getClass().getResource(candidato.getCaminhoFoto());
if (url != null) {
    visualizadorFoto.setImage(new Image(url.toExternalForm()));
}
```

> ⚠️ **Cuidado clássico no JavaFX:** Sempre importe `javafx.scene.control.Button` e `javafx.scene.control.Label` — **NUNCA** confunda no autocomplete com `java.awt.Button` ou `java.awt.Label`!

---

## 5. Estilização com CSS e introdução ao FXML / Scene Builder

No JavaFX você pode estilizar qualquer componente usando propriedades CSS com o prefixo `-fx-`:

```java
botaoConfirmar.setStyle("-fx-background-color: #27ae60; -fx-font-weight: bold; -fx-text-fill: black;");
```

Além de montar a tela via código Java (como fizemos no Exemplo 06), projetos maiores costumam usar **FXML** — um arquivo XML que descreve a tela separado do código Java, que pode ser desenhado arrastando e soltando no aplicativo gratuito **Gluon Scene Builder** (parecido com o GUI Builder do NetBeans!).

---

## 6. Como executar no Projeto Maven

No **[exemplos/maven/06-javafx-urna/pom.xml](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/maven/06-javafx-urna/pom.xml)**, já deixamos configurados a dependência `javafx-controls` e o plugin `javafx-maven-plugin`.

- **Pelo terminal** (dentro de `exemplos/maven/06-javafx-urna`):
  ```bash
  mvn clean javafx:run
  ```
- **Pelo IntelliJ IDEA:**
  1. Abra a pasta `exemplos/maven/06-javafx-urna` como projeto Maven.
  2. Abra a aba lateral **Maven → Plugins → javafx → clique duas vezes em `javafx:run`**.
  *(Se você clicar no botão verde ▶ direto no `main()`, o Java pode reclamar `JavaFX runtime components are missing`. Rodar pelo `javafx:run` evita esse erro automaticamente!)*

---

## 7. Como executar no Projeto Java Comum (sem Maven)

Como o JavaFX não vem dentro do JDK padrão desde o Java 11, em um projeto Java comum precisamos baixar o **JavaFX SDK**:

1. Acesse **[https://gluonhq.com/products/javafx/](https://gluonhq.com/products/javafx/)**.
2. Baixe o **JavaFX SDK 21 LTS** para o seu sistema operacional (ex: *Windows x64 — Type: SDK*).
3. Extraia o ZIP em uma pasta simples, por exemplo: `C:\ferramentas\javafx-sdk-21\`. Confira se existe a subpasta `lib` cheia de arquivos `.jar` e `.dll`.

### Rodando pelo Terminal (PowerShell)
Dentro de `exemplos/java-comum/06-javafx-urna`:

```powershell
$fx = "C:\ferramentas\javafx-sdk-21\lib"
javac --release 17 -encoding UTF-8 --module-path $fx --add-modules javafx.controls -d out -sourcepath src src/br/edu/urna/javafx/UrnaJavaFxApp.java
java --module-path $fx --add-modules javafx.controls -cp "out;recursos" br.edu.urna.javafx.UrnaJavaFxApp
```

### Rodando no IntelliJ IDEA (Java Comum)
1. Vá em **File → Project Structure → Libraries → `+` → Java** e selecione a pasta `C:\ferramentas\javafx-sdk-21\lib`.
2. Vá em **Run → Edit Configurations...** → clique em **Modify options → Add VM options**.
3. No campo **VM options** (não confunda com *Program arguments*!), cole:
   ```text
   --module-path "C:\ferramentas\javafx-sdk-21\lib" --add-modules javafx.controls
   ```
4. Clique em **Apply → OK** e rode `UrnaJavaFxApp`.

### Rodando no NetBeans (Java with Ant)
1. Botão direito no projeto → **Properties → Libraries → Compile → Add JAR/Folder** e adicione todos os `.jar` de `C:\ferramentas\javafx-sdk-21\lib`.
2. Em **Properties → Run → VM Options**, cole a mesma linha `--module-path ... --add-modules javafx.controls`.

---

## 8. Conectando JavaFX ao Firebase sem travar a tela

Assim como no Swing, nunca faça chamadas de rede diretamente dentro do `setOnAction`! Em JavaFX, rode o `repositorio.salvarVoto(voto)` em uma `Thread` separada (ou `javafx.concurrent.Task`) e use **`Platform.runLater(...)`** para voltar à thread da interface e atualizar a tela:

```java
new Thread(new Runnable() {
    @Override
    public void run() {
        try {
            repositorio.salvarVoto(voto);
            Platform.runLater(new Runnable() {
                @Override
                public void run() {
                    rotuloMensagem.setText("Voto salvo no Firebase!");
                }
            });
        } catch (final BancoDadosException erro) {
            Platform.runLater(new Runnable() {
                @Override
                public void run() {
                    rotuloMensagem.setText("Erro: " + erro.getMessage());
                }
            });
        }
    }
}).start();
```

---

## 9. Problemas comuns e soluções

| Erro | Causa provável | Como resolver |
| :--- | :--- | :--- |
| `Error: JavaFX runtime components are missing` | Executou o `main()` direto sem o `--module-path` ou sem `mvn javafx:run` | No Maven use `mvn javafx:run`; no Java comum configure **VM options** corretamente |
| `package javafx.application does not exist` | Dependência JavaFX ausente | Recarregue o Maven ou adicione a pasta `lib` do JavaFX SDK nas bibliotecas da IDE |
| `Incompatible types: java.awt.Button` | Import errado feito pelo autocomplete | Troque o `import` para `javafx.scene.control.Button` (e `Label`) |

---

👉 **Última aula:** **[10. Roteiro Final: Do Exemplo Base à Entrega da AV3 e Extensão](10-Roteiro-do-Trabalho-AV3-e-Extensao)**!
