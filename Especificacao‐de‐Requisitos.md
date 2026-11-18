# TG4 - Especificação de Requisitos de Software - Biblioteca Digital

Grupo: Paulo (10780379) e Pedro (10440155)

## Histórico de Revisões

| Versão | Data | Descrição | Autor |
|---|---|---|---|
| 1.0 | 18/11/2026 | Primeira versão do documento de requisitos da Biblioteca Digital. | Paulo e Pedro |

## 1. Introdução

### 1.1 Propósito e escopo do produto

A Biblioteca Digital é um sistema para gerenciar as obras digitalizadas de uma biblioteca. A digitalização de acervos está crescendo, mas além de digitalizar é preciso um sistema para organizar essas obras e deixar elas disponíveis. Com o sistema, leitores de qualquer lugar do mundo conseguem acessar as obras pela internet, de forma democrática e com baixo custo.

O sistema permite que os bibliotecários incluam (digitalizem), atualizem, removam e consultem obras, e que os usuários consultem, leiam, salvem livros, façam comentários, peçam resumos das obras feitos por IA e gerem questionários de um livro ou de um conjunto de livros usando IA.

## 2. Descrição Geral

### 2.1 Perspectiva do produto

É um sistema novo, feito sob medida para a biblioteca (não é um produto de prateleira). Ele usa um serviço de inteligência artificial para gerar os resumos e os questionários.

### 2.2 Funções do produto

- Cadastrar-se e autenticar-se
- Consultar obras
- Ler obra
- Salvar livro
- Adicionar comentário
- Resumir obra com IA
- Gerar questionário com IA
- Incluir obra (digitalização)
- Atualizar obra
- Remover obra

### 2.3 Usuários e características de uso

- **Usuário:** estudantes, pesquisadores e público em geral que querem acessar o conteúdo das obras. Podem consultar, ler, salvar, comentar, resumir e gerar questionários. Só veem os próprios livros salvos, comentários e questionários.
- **Bibliotecário:** funcionário da biblioteca responsável pelo acervo. Pode incluir, atualizar, remover e consultar obras.

### 2.4 Ambiente Operacional

Sistema web, que funciona no navegador (Chrome, Edge ou Firefox) no computador e também no celular. Vai ficar hospedado em um servidor na nuvem com banco de dados e armazenamento para os arquivos das obras.

## 3. Requisitos de interface externa

### 3.1 Interface de usuário

Telas simples e rápidas de usar, que é o principal critério de qualidade do sistema. O usuário tem uma busca de obras na tela inicial, uma tela de leitura e uma área com os livros salvos e questionários. O bibliotecário tem uma tela para cadastrar e editar as obras.

### 3.2 Interface de hardware

Não precisa de nenhum hardware especial, só computador ou celular com internet. A digitalização das obras é feita antes, com scanner, e o bibliotecário só envia o arquivo pronto.

### 3.3 Interface de software

Integração com um serviço de inteligência artificial para gerar os resumos e os questionários.

### 3.4 Interface de comunicação

Acesso pela internet usando HTTPS.

## 4. Recursos do sistema

### 4.1 Incluir obra (digitalização)

**Descrição e prioridade**

O bibliotecário cadastra uma obra nova e envia o arquivo digitalizado. Prioridade: alta.

**Sequência de Estímulo/Resposta**

1. O bibliotecário clica em "Incluir obra" e o sistema mostra o formulário.
2. O bibliotecário informa os dados da obra e envia o arquivo (PDF ou EPUB).
3. O sistema valida e salva a obra, que já aparece na consulta.

**Requisitos funcionais**

- REQ-1: O sistema deve permitir cadastrar título, autor(es), categoria, ano, editora, ISBN, idioma e sinopse da obra.
- REQ-2: O sistema deve aceitar arquivos nos formatos PDF e EPUB.
- REQ-3: O sistema deve obrigar o preenchimento de título, autor, categoria e arquivo.
- REQ-4: O sistema não deve deixar cadastrar duas obras com o mesmo ISBN.
- REQ-5: O sistema deve permitir que o bibliotecário atualize e remova obras.

### 4.2 Consultar e ler obra

**Descrição e prioridade**

O usuário procura uma obra e lê online. Prioridade: alta.

**Sequência de Estímulo/Resposta**

1. O usuário digita o que procura e o sistema mostra as obras encontradas.
2. O usuário escolhe uma obra e clica em "Ler".
3. O sistema abre a obra na página onde ele parou da última vez.

**Requisitos funcionais**

- REQ-6: O sistema deve permitir buscar obras por título, autor ou categoria.
- REQ-7: O sistema deve mostrar a obra para leitura no navegador.
- REQ-8: O sistema deve guardar a página onde o usuário parou.
- REQ-9: O sistema deve permitir salvar o livro e adicionar comentários na obra.

### 4.3 Gerar questionário com IA

**Descrição e prioridade**

O usuário escolhe um livro ou um conjunto de livros e o sistema gera um questionário usando IA. Prioridade: média.

**Sequência de Estímulo/Resposta**

1. O usuário clica em "Gerar questionário" e escolhe as obras.
2. O usuário escolhe a quantidade de questões e o nível de dificuldade.
3. O sistema gera e mostra o questionário.

**Requisitos funcionais**

- REQ-10: O sistema deve permitir escolher de 1 a 5 obras para o questionário.
- REQ-11: O sistema deve gerar questões com alternativas e resposta certa usando IA.
- REQ-12: O sistema deve permitir salvar o questionário na conta do usuário.
- REQ-13: O sistema também deve gerar resumos das obras usando IA.

## 5. Requisitos não-funcionais

- RNF-1: O sistema deve ser simples e fácil de usar (principal critério de qualidade).
- RNF-2: As telas devem carregar em até 3 segundos.
- RNF-3: O sistema deve ficar disponível 24 horas por dia, porque os leitores podem estar em qualquer lugar do mundo.
- RNF-4: As senhas devem ser guardadas criptografadas e só o bibliotecário pode alterar o acervo.
- RNF-5: Deve ser feito backup das obras e dos dados todos os dias.
- RNF-6: O sistema deve funcionar no computador e no celular.

## 6. Modelos de análise

Os modelos foram feitos nas entregas anteriores e estão nas outras páginas desta Wiki:

- Modelo de caso de uso (TG1): [[Modelo de Caso de Uso|Modelo-de-Caso-de-Uso]]
- Modelo de domínio (TG2): [[Modelo de Negócio|Modelo‐de‐Negocio]]
- Diagramas de sequência do sistema (TG3): [[Diagrama de Sequência do Sistema|TG3:-Diagrama-de-sequência-do-sistema-para-cada-caso-de-uso]]
