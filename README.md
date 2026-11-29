# Desenvolvimento Orientado a Testes (TDD) — Money

![Java](https://img.shields.io/badge/Java-21-orange)
![Maven](https://img.shields.io/badge/Maven-3.6.3-red)
![JUnit](https://img.shields.io/badge/JUnit-4.13.2-green)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

## Sobre o projeto

Este projeto foi desenvolvido como parte de uma atividade prática da disciplina de Engenharia de Software II (BCC323), do curso de Ciência da Computação da Universidade Federal de Ouro Preto (UFOP), durante o semestre letivo de 2026/2.

A atividade consiste na implementação incremental de um modelo simplificado de representação de valores monetários, utilizando a metodologia Test-Driven Development (TDD), com foco na criação de testes automatizados, na evolução do código e na refatoração contínua.

O projeto permite representar valores em dólares americanos (USD) e francos suíços (CHF), realizar operações de multiplicação e comparar valores considerando tanto a quantidade quanto a moeda utilizada.

## Objetivos

- Aplicar os conceitos de desenvolvimento orientado a testes (TDD).
- Compreender e praticar o ciclo Red-Green-Refactor.
- Desenvolver testes unitários automatizados com JUnit.
- Aplicar conceitos de programação orientada a objetos.
- Identificar e eliminar duplicações de código por meio de refatorações.
- Utilizar métodos fábrica para a criação de objetos.
- Registrar a evolução da implementação utilizando Git e GitHub.

## Metodologia de desenvolvimento

O desenvolvimento foi conduzido de forma incremental, seguindo o ciclo do TDD:

| Etapa | Descrição |
|---|---|
| Red | Criar um teste para uma funcionalidade ainda não implementada e verificar sua falha. |
| Green | Implementar o código necessário para que o teste seja aprovado. |
| Refactor | Melhorar a estrutura do código, preservando o comportamento validado pelos testes. |

Os testes foram executados ao longo das etapas de implementação e refatoração, permitindo identificar falhas e verificar a preservação das funcionalidades existentes.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Java 21 | Linguagem de programação |
| JUnit 4.13.2 | Desenvolvimento e execução de testes unitários |
| Apache Maven | Gerenciamento de dependências, compilação e execução dos testes |
| Git | Controle de versão |
| GitHub | Hospedagem do código-fonte |
| Visual Studio Code | Ambiente de desenvolvimento |
| WSL / Ubuntu | Ambiente de execução |

## Evolução da implementação

O desenvolvimento foi organizado em cinco etapas principais, registradas no histórico de commits do repositório.

### 1. Implementação inicial

Criação da classe `Dollar` e do primeiro teste unitário de multiplicação, utilizando inicialmente uma implementação mínima para satisfazer o teste.

### 2. Igualdade, imutabilidade e herança

Implementação da multiplicação sem modificar o objeto original, comparação entre objetos, criação da classe `Franc` e extração dos comportamentos comuns para a superclasse `Money`.

### 3. Diferenciação de moedas e métodos fábrica

Adequação da comparação entre diferentes moedas e introdução dos métodos fábrica `Money.dollar()` e `Money.franc()`, reduzindo a dependência direta das subclasses.

### 4. Centralização de atributos e construtores

Introdução do atributo `currency` e centralização dos atributos, construtores e comportamentos compartilhados na superclasse `Money`.

### 5. Refatoração final

Transformação de `Money` em uma classe concreta, unificação dos comportamentos de multiplicação e igualdade e eliminação das subclasses `Dollar` e `Franc`.

Ao final do desenvolvimento, diferentes moedas passaram a ser representadas por uma única classe, reduzindo a duplicação e simplificando a estrutura do projeto.

## Funcionalidades

- Criação de valores monetários em dólares americanos (USD).
- Criação de valores monetários em francos suíços (CHF).
- Multiplicação de valores monetários por números inteiros.
- Comparação de igualdade considerando valor e moeda.
- Identificação da moeda associada a um objeto.
- Preservação do objeto original durante operações de multiplicação.

O projeto possui finalidade educacional e não contempla conversão cambial ou operações financeiras completas.

## Estrutura do projeto

```text
AulaPratica_TDD-ESII/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── Money.java
│   └── test/
│       └── java/
│           └── MoneyTest.java
├── .gitignore
├── pom.xml
└── README.md
```

- `Money.java`: implementação das funcionalidades relacionadas à representação e manipulação de valores monetários.
- `MoneyTest.java`: conjunto de testes unitários responsáveis pela validação das funcionalidades.
- `pom.xml`: configuração do Maven, dependências e plugins utilizados no projeto.

## Testes unitários

A versão final do projeto possui três métodos de teste automatizados:

| Teste | Descrição |
|---|---|
| `testMultiplication()` | Valida a multiplicação de valores monetários e a preservação do valor original. |
| `testEquality()` | Verifica a igualdade entre valores e a diferenciação entre moedas. |
| `testCurrency()` | Valida a identificação das moedas USD e CHF. |

### Resultado da execução final

```text
Tests run: 3
Failures: 0
Errors: 0
Skipped: 0

BUILD SUCCESS
```

Todos os testes da implementação final foram executados com sucesso.

## Como executar o projeto

### Pré-requisitos

- Java Development Kit (JDK) 21
- Apache Maven
- Git

### 1. Clonar o repositório

```bash
git clone https://github.com/julianaapborges/AulaPratica_TDD-ESII.git
```

### 2. Acessar o diretório do projeto

```bash
cd AulaPratica_TDD-ESII
```

### 3. Executar os testes unitários

```bash
mvn test
```

Para realizar uma compilação limpa e executar novamente todos os testes:

```bash
mvn clean test
```

## Conhecimentos aplicados

Durante o desenvolvimento deste projeto, foram praticados conceitos de:

- Test-Driven Development (TDD).
- Testes unitários e testes de regressão.
- Encapsulamento, herança e abstração.
- Imutabilidade de objetos.
- Métodos fábrica (Factory Methods).
- Refatoração e redução de duplicação de código.
- Desenvolvimento incremental.
- Controle de versão e rastreabilidade de alterações.

A atividade evidencia como os testes automatizados auxiliam na evolução do software, permitindo modificar sua estrutura interna enquanto os comportamentos previamente validados são preservados.

## Referência

O desenvolvimento seguiu o roteiro disponibilizado pela professora da disciplina de Engenharia de Software II:

- [Aula Prática de TDD — Repositório original](https://github.com/alinebrito/AulaPraticaTDD-ESII)

## Autora

**Juliana Aparecida Borges**

Graduanda em Ciência da Computação — Universidade Federal de Ouro Preto (UFOP).

[GitHub](https://github.com/julianaapborges)

---

Projeto desenvolvido para fins acadêmicos — Engenharia de Software II | UFOP | 2026/2.