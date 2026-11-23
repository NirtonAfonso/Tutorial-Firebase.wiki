# Roteiro da urna eletrônica em Java

Pessoal, deixei este roteiro para vocês conseguirem fazer os testes no próprio computador e aproveitar o que já montaram no projeto. Comecem com a tela em memória, confiram a digitação e a foto e deixem a conexão com o banco para depois. Em cada aula tem um resultado para comparar com o de vocês.

O material serve à **extensão da manhã (Urna Cidadã)** e à **AV3 da noite**. A interface pedida para a entrega é **Swing**. JavaFX ficou como prática complementar.

## Qual caminho eu sigo?

- **Já tenho um projeto Java comum.** Podem manter o projeto e aproveitar as telas. Para o banco, vamos adicionar o Gson e usar o Firestore pela API REST. [Projeto Java comum](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Projeto-Java-comum) → [Swing e fotos](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Swing-e-fotos) → [Tratamento de erros](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Tratamento-de-erros) → [Banco no Firebase](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Banco-no-Firebase) → [Firestore sem Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Firestore-sem-Maven)
- **Já uso Maven ou quero migrar.** Abram o projeto pelo `pom.xml`. A aula ensina também como levar as classes, os JARs e as fotos de um projeto iniciado. [Projeto Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Projeto-Maven) → [Swing e fotos](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Swing-e-fotos) → [Tratamento de erros](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Tratamento-de-erros) → [Banco no Firebase](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Banco-no-Firebase) → [Firestore com Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Firestore-com-Maven)

Depois de conectar ao banco, sigam para [Roteiro da entrega](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Roteiro-da-entrega). Quem quiser montar uma versão de treino em JavaFX encontra na aula de [JavaFX](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/JavaFX) os passos para os dois caminhos.

## Índice das aulas

| Aula | O que vocês vão fazer |
| --- | --- |
| [Projeto Java comum](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Projeto-Java-comum) | Criar ou aproveitar um projeto no IntelliJ e no NetBeans, rodar a urna e adicionar JARs. |
| [Projeto Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Projeto-Maven) | Criar, abrir, compilar ou migrar o projeto. Entender o POM, as bibliotecas e os recursos. |
| [Swing e fotos](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Swing-e-fotos) | Montar o teclado, conferir os controles e exibir nome, partido e foto no momento certo. |
| [Tratamento de erros](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Tratamento-de-erros) | Tratar dados inválidos, foto ausente e falhas de rede sem travar a janela. |
| [Banco no Firebase](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Banco-no-Firebase) | Criar o banco e cadastrar os dois candidatos que serão usados para treinar. |
| [Firestore sem Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Firestore-sem-Maven) | Configurar Authentication, publicar regras, usar o Gson e rodar a tela conectada pelo proxy REST. |
| [Firestore com Maven](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Firestore-com-Maven) | Usar o Admin SDK, testar leitura e gravação e ligar a tela ao repositório Firestore. |
| [JavaFX](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/JavaFX) | Instalar o SDK à parte ou usar o plugin do Maven e comparar a segunda interface. |
| [Roteiro da entrega](https://github.com/NirtonAfonso/Tutorial-Firebase/wiki/Roteiro-da-entrega) | Adaptar o treino aos dois cargos, testar a apuração e conferir a entrega de cada turma. |

## Primeiro teste

Baixem o [código de exemplo](https://github.com/NirtonAfonso/Tutorial-Firebase) em **Code → Download ZIP**. Abram um terminal na pasta do projeto e confiram `java -version` e `javac -version`. Os dois devem indicar **JDK 21**. Para abrir a primeira janela em Java comum, rodem:

```text
java exemplos/primeiro-botao/TeclaSwing.java
```

O visor começa como `_` e mostra `7` ao clicar na tecla. A urna de treino completa mostra a foto de Júlia só depois de vocês digitarem **07**. Esse é o primeiro teste da tela nos dois caminhos.

**Nirton Afonso** · Programação Orientada a Objetos
