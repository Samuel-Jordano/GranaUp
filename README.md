# Granaup 💸

Um gerenciador de finanças pessoais simples e moderno, focado no registro manual para maior controle dos seus gastos diários.

[![Status do Projeto](https://img.shields.io/badge/Status-Em%20Modelagem%20(UML)-blue)](README.md)

---

## 📝 Sobre o Projeto

**Granaup** é um projeto acadêmico de modelagem de software que propõe um sistema para gerenciamento de finanças pessoais.

O objetivo principal é permitir que o usuário registre, categorize e visualize suas receitas e despesas de forma rápida. Em um mundo de transações rápidas (como PIX e cartão por aproximação), é fácil perder o controle dos "pequenos gastos". O Granaup resolve a necessidade de um registro imediato e centralizado, ajudando o usuário a entender seus hábitos de consumo e a visualizar seu balanço financeiro real.

Este repositório contém os artefatos de Engenharia de Requisitos e Modelagem UML para a disciplina de **Projeto e Modelagem de Sistemas de Software**.

## ✨ Funcionalidades Planejadas (Requisitos Funcionais)

O sistema, quando implementado, deverá permitir ao usuário:

* 👤 **Autenticação:** Criar conta e fazer login de forma segura.
* 💳 **Gerenciamento de Contas:** Cadastrar uma ou mais contas (ex: "Carteira", "Conta Corrente") e definir um saldo inicial.
* 🏷️ **Gestão de Categorias:** Criar, editar e excluir categorias personalizadas (ex: "Alimentação", "Transporte", "Lazer").
* 📊 **Registro de Lançamentos:** Registrar novas "Receitas" (ganhos) e "Despesas" (gastos), associando-os a uma conta e (no caso de despesas) a uma categoria.
* 💰 **Dashboard e Saldos:** Visualizar o saldo atualizado de cada conta e um "Saldo Total" consolidado.
* 📈 **Relatórios Visuais:** Ver um relatório simples (como um gráfico de pizza) que mostra o total de despesas por categoria no mês atual.

##  UML: Modelagem do Sistema

Esta seção apresenta os principais diagramas UML que descrevem a arquitetura e o comportamento do sistema Granaup.

*(Nota: Adicione as imagens dos seus diagramas (exportadas do draw.io, Lucidchart, etc.) nesta seção quando estiverem prontas)*

### 1. Diagrama de Casos de Uso

Este diagrama ilustra as principais interações entre o `Usuário` e o sistema, mostrando as funcionalidades de alto nível.

`[Diagrama de Casos de Uso aqui]`

**Principais Casos de Uso:**
* `Gerenciar Contas`
* `Gerenciar Categorias`
* `Registrar Lançamento` (com especializações `Registrar Receita` e `Registrar Despesa`)
* `Visualizar Relatório de Gastos`

### 2. Diagrama de Classes

O Diagrama de Classes representa a estrutura lógica e estática do sistema, mostrando as principais entidades, seus atributos, métodos e relacionamentos.

`[Diagrama de Classes aqui]`

**Classes Principais:**
* `Usuario`
* `Conta`
* `Categoria`
* `Lancamento` (Classe abstrata)
* `Receita` (Herda de Lançamento)
* `Despesa` (Herda de Lançamento)

### 3. Diagrama de Atividades (Fluxo "Registrar Despesa")

Este diagrama detalha o fluxo passo a passo do processo mais comum do sistema: o registro de uma nova despesa.

`[Diagrama de Atividades aqui]`

## 🛠️ Tecnologias (Planejamento)

Embora a implementação não seja o foco deste trabalho, o sistema foi pensado para ser construído com uma stack de tecnologia moderna:

* **Frontend:** 
* **Backend:** 
* **Banco de Dados:** 

---
*Projeto desenvolvido para a disciplina de Projeto e Modelagem de Sistemas de Software.*
