# 03. Java Swing e a Interface Gráfica da Urna Eletrônica

[⬅️ Aula Anterior: Projeto Maven](02-Projeto-Maven-e-Migracao) · [🏠 Início](Home) · [Próxima Aula: Tratamento de Exceções ➡️](04-Tratamento-de-Excecoes)

> 📁 **Códigos desta aula:**
> - **Exemplo 01 (Primeira Janela e Layouts):** [Java Comum](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/01-swing-basico) · [Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/01-swing-basico)
> - **Exemplo 02 (Urna com Teclado e Foto Automática):** [Java Comum](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/java-comum/02-swing-urna-fotos) · [Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/tree/main/exemplos/maven/02-swing-urna-fotos)

---

## 📋 Sumário

1. [O que é uma Interface Gráfica (GUI) e o que é o Java Swing?](#1-o-que-é-uma-interface-gráfica-gui-e-o-que-é-o-java-swing)
2. [Os principais componentes do Swing](#2-os-principais-componentes-do-swing)
3. [Gerenciadores de Layout (como posicionar componentes)](#3-gerenciadores-de-layout-como-posicionar-componentes)
4. [Programação orientada a eventos: Fontes, Eventos e Listeners](#4-programação-orientada-a-eventos-fontes-eventos-e-listeners)
5. [Prática 1: Sua primeira janela clicável](#5-prática-1-sua-primeira-janela-clicável)
6. [Prática 2: Combinando layouts para montar a Urna](#6-prática-2-combinando-layouts-para-montar-a-urna)
7. [Como funciona o mecanismo da foto aparecer ao completar os dígitos](#7-como-funciona-o-mecanismo-da-foto-aparecer-ao-completar-os-dígitos)
8. [Usando o GUI Builder no NetBeans vs Código no IntelliJ](#8-usando-o-gui-builder-no-netbeans-vs-código-no-intellij)
9. [Componentes extras que você vai usar no trabalho final](#9-componentes-extras-que-você-vai-usar-no-trabalho-final)

---

## 1. O que é uma Interface Gráfica (GUI) e o que é o Java Swing?

Até agora, nossos programas em sala rodavam no **console** (usando `Scanner` e `System.out.println`). Em um programa de console, o código segue uma linha reta: pergunta algo, fica parado esperando o usuário digitar e pressionar Enter, e só então continua.

Em uma **GUI (*Graphical User Interface* — Interface Gráfica com o Usuário)**, a lógica muda: o programa **desenha uma janela com componentes visuais** (botões, textos, imagens, tabelas) e fica aguardando **eventos** do usuário — como um clique no mouse, uma tecla pressionada ou o fechamento da janela.

### AWT vs Swing
O Java possui duas bibliotecas clássicas integradas ao próprio JDK:
- **AWT (`java.awt.*`):** A primeira biblioteca gráfica do Java. Depende dos componentes nativos do sistema operacional (Windows, Linux, macOS). Hoje usamos dela principalmente **Layouts** (`BorderLayout`, `GridLayout`, `FlowLayout`), **Cores** (`Color`), **Fontes** (`Font`) e **Eventos** (`ActionListener`).
- **Swing (`javax.swing.*`):** Construída sobre a AWT, oferece componentes muito mais ricos, leves e consistentes em qualquer sistema operacional. Por convenção, quase todos os componentes Swing começam com a letra **`J`**: `JFrame`, `JPanel`, `JLabel`, `JButton`, `JTextField`, `JTable`, `JOptionPane`.

> 💡 **Por que ambos os enunciados pedem Swing?** Porque o Swing já vem instalado em qualquer JDK (não exige SDK externo para rodar), funciona perfeitamente tanto no **IntelliJ** quanto no editor visual do **NetBeans**, e aplica diretamente os conceitos de POO (herança, composição, interfaces e eventos).

---

## 2. Os principais componentes do Swing

Pense em uma tela Swing como uma **caixa dentro de caixas** (hierarquia de *Containers* e *Components*):

| Componente | O que é | Onde usamos na Urna Eletrônica |
| :--- | :--- | :--- |
| **`JFrame`** | A janela principal do programa (com barra de título e botão fechar). | Janela da Urna e janela separada do Relatório Final. |
| **`JPanel`** | Um painel interno usado para agrupar outros componentes. | Um `JPanel` para o visor branco, outro `JPanel` para o teclado escuro. |
| **`JLabel`** | Rótulo de texto fixo **ou exibidor de imagem (`ImageIcon`)**. | Nome do cargo, número digitado, nome do candidato, partido e **a foto do candidato**! |
| **`JButton`** | Botão clicável. | Teclas numéricas `0` a `9`, `BRANCO`, `CORRIGE`, `CONFIRMA`. |
| **`JPasswordField`** | Campo de texto que oculta os caracteres digitados (`*****`). | Solicitar a senha `99999` para iniciar e encerrar a eleição. |
| **`JOptionPane`** | Caixas de diálogo prontas (avisos, erros, confirmação, entrada). | Exibir `"FIM!"`, alertas de senha incorreta ou falha de conexão. |
| **`JTable` + `JScrollPane`** | Tabela com colunas e linhas (com barra de rolagem). | Exibir a **Zerésima** e o **Relatório de Apuração**. |
| **`JTabbedPane`** | Painel com abas clicáveis. | Separar o relatório final em uma aba para cada cargo (ex: `Vereador` e `Prefeito`). |

> ⚠️ **Regra importante de nomenclatura (Inspeção AV3):** Nos padrões de codificação do nosso trabalho, **não usamos notação húngara** (`lblFoto`, `btnConfirma`, `txtNome`). Use nomes completos e claros em *camelCase*: **`rotuloFoto`**, **`botaoConfirmar`**, **`campoSenha`**, **`painelVisor`**.

---

## 3. Gerenciadores de Layout (como posicionar componentes)

Em Swing, você não precisa calcular coordenadas `X, Y` na mão para cada botão. Para isso existem os **Layout Managers**, que organizam automaticamente os componentes dentro de um `JPanel`:

### 1. `FlowLayout`
Coloca os componentes **um ao lado do outro**, da esquerda para a direita (como palavras em uma linha de texto). Se não couber, quebra para a linha de baixo.
- *Uso:* barras de botões simples, janelas iniciais.

### 2. `BorderLayout`
Divide o painel em **5 regiões**: `NORTH` (topo), `SOUTH` (rodapé), `WEST` (esquerda), `EAST` (direita) e `CENTER` (centro — ocupa todo o espaço restante).
- *Uso:* estrutura principal da Urna! `NORTH` = barra do mesário, `CENTER` = visor branco, `EAST` = teclado, `SOUTH` = barra de mensagens.

### 3. `GridLayout(linhas, colunas, espacoH, espacoV)`
Divide o painel em uma **grade de células do mesmo tamanho** (como uma tabela).
- *Uso:* perfeito para o teclado numérico da urna (`GridLayout(4, 3, 8, 8)`) e para a fileira dos 3 botões de ação (`GridLayout(1, 3, 6, 6)`)!

### 4. Combinação de Layouts (o segredo das telas bonitas!)
O poder do Swing aparece quando colocamos **um `JPanel` dentro de outro `JPanel`**, cada um com seu próprio layout:

```mermaid
flowchart TD
    F["JFrame (Janela da Urna)"] --> R["painelPrincipal (BorderLayout)"]
    R -->|CENTER| V["painelVisor (BorderLayout)"]
    R -->|EAST| T["painelTeclado (BorderLayout)"]
    R -->|SOUTH| M["rotuloMensagem (JLabel)"]
    V -->|CENTER| D["painelDados (GridLayout 4x1)<br/>Cargo, Número, Nome, Partido"]
    V -->|EAST| FO["rotuloFoto (JLabel com ImageIcon)"]
    T -->|CENTER| N["painelNumeros (GridLayout 4x3)<br/>Teclas 1..9 e 0"]
    T -->|SOUTH| A["painelAcoes (GridLayout 1x3)<br/>BRANCO, CORRIGE, CONFIRMA"]
```

> ⚠️ **Evite `setLayout(null)` (posicionamento absoluto):** Quando você trava tudo em coordenadas fixas (`setBounds(x, y, w, h)`), a tela pode ficar cortada em notebooks com resolução ou escala de fonte diferente (como 125% no Windows). Usar `BorderLayout` + `GridLayout` evita esse problema!

---

## 4. Programação orientada a eventos: Fontes, Eventos e Listeners

Como um botão sabe qual código Java rodar quando alguém clica nele? Através do modelo de **Eventos e Ouvintes (*Listeners*)** (que usa **Interfaces**, vistas na nossa Aula 07!):

1. **Fonte do Evento (*Event Source*):** O componente onde a ação aconteceu (ex: `botaoSete`).
2. **Objeto de Evento (*Event Object*):** Contém os detalhes do que aconteceu (ex: `ActionEvent`).
3. **Ouvinte (*Listener*):** Um objeto que implementa a interface **`ActionListener`** e define o método **`actionPerformed(ActionEvent evento)`**.

Ligamos a fonte ao ouvinte usando o método `addActionListener(...)`:

```java
// Forma clássica de POO (Classe Anônima implementando a interface ActionListener):
botaoSete.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent evento) {
        // Este bloco SÓ executa no instante em que o usuário clicar no botão!
        rotuloVisor.setText("Visor: 7");
    }
});
```

> 💡 **E se você vir `->` em algum código da internet?** A partir do Java 8, como `ActionListener` tem apenas um método, é possível escrever a mesma coisa em forma reduzida (*expressão lambda*): `botaoSete.addActionListener(evento -> rotuloVisor.setText("Visor: 7"));`. **As duas formas fazem exatamente a mesma coisa!** Nos nossos exemplos usamos a forma clássica (`new ActionListener()`) para deixar bem claro qual interface e qual método estão sendo implementados.

---

## 5. Prática 1: Sua primeira janela clicável

Abra e execute **[PrimeiraJanela.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/01-swing-basico/src/br/edu/urna/swingbasico/PrimeiraJanela.java)** (na pasta `01-swing-basico`).

![Primeira janela Swing funcionando](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/swing-01-primeira-janela.png)

Observe os 5 passos que toda janela Swing repete:
1. Configurar o `JFrame`: `setTitle(...)`, `setSize(largura, altura)`, `setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE)` e `setLocationRelativeTo(null)` (centraliza na tela).
2. Criar um `JPanel` e escolher seu layout (`new FlowLayout(...)`).
3. Instanciar os componentes (`JLabel`, `JButton`).
4. Registrar o `ActionListener` em cada botão.
5. Adicionar os componentes no painel, o painel na janela, e exibir com `setVisible(true)` dentro de `SwingUtilities.invokeLater(...)`.

> 🧠 **Por que usamos `SwingUtilities.invokeLater(...)` no `main`?** O Swing possui uma *thread* própria chamada **EDT (*Event Dispatch Thread*)** responsável por desenhar componentes e responder cliques. Iniciar a janela dentro do `invokeLater` garante que tudo seja criado na thread certa sem erros visuais.

---

## 6. Prática 2: Combinando layouts para montar a Urna

Agora execute **[ExemploLayouts.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/01-swing-basico/src/br/edu/urna/swingbasico/ExemploLayouts.java)**. Ele mostra como um `BorderLayout` combinado com um `GridLayout(4, 3, 6, 6)` já cria o esqueleto visual da urna eletrônica!

![Demonstração de BorderLayout e GridLayout combinados](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/swing-02-layouts-combinados.png)

---

## 7. Como funciona o mecanismo da foto aparecer ao completar os dígitos

Essa é uma das partes mais importantes do projeto! Vamos analisar **[TelaUrnaSimples.java](https://github.com/NirtonAfonso/Tutorial-Firebase/blob/main/exemplos/java-comum/02-swing-urna-fotos/src/br/edu/urna/swingfotos/view/TelaUrnaSimples.java)** (no **Exemplo 02**).

### Por que guardar o número digitado como `String` (e não `int`)?
Porque se existir um candidato `07` ou `00123`, um `int` apagaria os zeros à esquerda (`07` viraria `7`!). Usando `String numeroDigitado = "";`, podemos concatenar cada clique (`numeroDigitado = numeroDigitado + digito;`) e verificar facilmente quantos dígitos já foram preenchidos com `numeroDigitado.length()`.

### Fluxo completo a cada clique no teclado:

```mermaid
flowchart TD
    A["Usuário clica em uma tecla numérica (0..9)"] --> B["Acrescenta dígito em numeroDigitado"]
    B --> C["Chama atualizarVisor()"]
    C --> D["Limpa nome, partido e foto antigos<br/>rotuloFoto.setIcon(null)"]
    D --> E{"numeroDigitado.length() == QUANTIDADE_DIGITOS?"}
    E -->|Ainda faltam dígitos| F["Mostra máscara ex: 910__<br/>Mantém foto vazia e CONFIRMA desabilitado"]
    E -->|Sim, completou todos!| G["Busca candidato na lista pelo número"]
    G -->|Encontrou candidato| H["Exibe Nome, Partido e carrega ImageIcon na rotuloFoto<br/>Habilita CONFIRMA"]
    G -->|Retornou null| I["Exibe 'NUMERO ERRADO / VOTO NULO'<br/>Habilita CONFIRMA"]
```

### Veja os 3 estados reais rodando no Exemplo 02:

**1. Enquanto ainda faltam dígitos (`910__`)** — nenhuma foto aparece e `CONFIRMA` fica bloqueado:

![Urna durante a digitação incompleta](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/swing-03-urna-digitando.png)

**2. No exato instante em que completa o 5º dígito (`91001`)** — busca o candidato na lista e carrega o PNG redimensionado:

![Urna exibindo nome, partido e foto automaticamente ao completar 91001](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/swing-04-urna-foto-completa.png)

**3. Quando completa os 5 dígitos mas o número não existe (`99998`)** — avisa que o voto será NULO se confirmar:

![Urna exibindo aviso de número errado e voto nulo](https://raw.githubusercontent.com/wiki/NirtonAfonso/Tutorial-Firebase/imagens/swing-05-urna-voto-nulo.png)

### O trecho-chave do código (`atualizarVisor` e `carregarFotoCandidato`):

```java
// 1. Sempre limpe o estado anterior primeiro! (essencial para o botão CORRIGE e troca de cargo)
rotuloNome.setText(" ");
rotuloPartido.setText(" ");
rotuloFoto.setIcon(null);
rotuloFoto.setText("");

// 2. Só busca o candidato quando TODOS os dígitos do cargo forem digitados
if (numeroDigitado.length() == QUANTIDADE_DIGITOS) {
    Candidato candidato = buscarCandidatoPorNumero(numeroDigitado);

    if (candidato != null) {
        rotuloNome.setText("Nome: " + candidato.getNome());
        rotuloPartido.setText("Partido: " + candidato.getPartido());
        carregarFotoCandidato(candidato);
    } else {
        rotuloNome.setText("NUMERO ERRADO");
        rotuloPartido.setText("VOTO NULO");
    }
    botaoConfirmar.setEnabled(true);
}
```

E o carregamento redimensionado da foto a partir do classpath:

```java
private void carregarFotoCandidato(Candidato candidato) {
    URL urlImagem = getClass().getResource(candidato.getCaminhoFoto());
    if (urlImagem == null) {
        rotuloFoto.setText("Foto nao encontrada");
        return;
    }
    ImageIcon iconeOriginal = new ImageIcon(urlImagem);
    // Redimensiona de forma suave para caber certinho no espaço da urna (140x170)
    Image imagemRedimensionada = iconeOriginal.getImage()
            .getScaledInstance(140, 170, Image.SCALE_SMOOTH);
    rotuloFoto.setIcon(new ImageIcon(imagemRedimensionada));
}
```

> 💡 **Dica de ouro para o botão `CORRIGE`:** Basta zerar `numeroDigitado = ""`, definir `votoEmBranco = false` e chamar `atualizarVisor(...)`. Como a primeira coisa que `atualizarVisor` faz é `rotuloFoto.setIcon(null)`, a foto desaparece na hora!

---

## 8. Usando o GUI Builder no NetBeans vs Código no IntelliJ

Vocês podem construir a tela de qualquer uma das duas formas:

| Abordagem | Como funciona | Cuidados importantes |
| :--- | :--- | :--- |
| **Código puro (IntelliJ ou NetBeans)** | Você instancia `JPanel`, `JButton`, `JLabel` em Java, exatamente como nos nossos Exemplos 01, 02 e 07. | Fica muito fácil usar um laço `for (int i = 1; i <= 9; i++)` para criar os 10 botões sem repetir código 10 vezes! |
| **GUI Builder / arrastar e soltar (NetBeans)** | Clique em **New → JFrame Form**, arraste os componentes na aba **Design**, renomeie clicando com botão direito → **Change Variable Name** (ex: `rotuloFoto`, `botaoConfirmar`) e dê clique duplo nos botões para gerar o evento `ActionPerformed`. | **1)** Nunca tente editar o bloco cinza travado `initComponents()` na mão.<br/>**2)** Sempre faça commit do `.java` **e** do `.form` juntos no Git.<br/>**3)** Coloque sua lógica em métodos separados (ou na classe Controller), nunca tudo amontoado dentro do evento de cada botão. |

---

## 9. Componentes extras que você vai usar no trabalho final

No **Exemplo 07 (`07-urna-base-trabalho`)**, você já encontra exemplos prontos e comentados de mais três componentes Swing exigidos pelo enunciado da AV3:

1. **Pedir a senha `99999` com `JPasswordField` + `JOptionPane`:**
   ```java
   JPasswordField campoSenha = new JPasswordField();
   int opcao = JOptionPane.showConfirmDialog(
           this, campoSenha, "Abrir Eleicao (Senha: 99999)",
           JOptionPane.OK_CANCEL_OPTION, JOptionPane.PLAIN_MESSAGE
   );
   if (opcao == JOptionPane.OK_OPTION) {
       String senhaDigitada = new String(campoSenha.getPassword());
   }
   ```
2. **Abrir uma nova janela para Zerésima e Relatório Final:**
   Use `setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE)` na janela secundária! Se você colocar `EXIT_ON_CLOSE`, fechar a janela do relatório vai fechar a urna inteira!
3. **Separar o relatório por cargo com `JTabbedPane` + `JTable`:**
   Cada cargo (ex: `Vereador` e `Prefeito`) ganha uma aba própria em `TelaRelatorioEleicao.java` com tabela (`DefaultTableModel`) e o texto formatado exatamente como pede o enunciado.

---

👉 **Próxima aula:** **[04. Tratamento de Exceções em Java](04-Tratamento-de-Excecoes)** — agora que já temos telas funcionando, vamos aprender a proteger o código contra erros sem deixar a urna quebrar!
