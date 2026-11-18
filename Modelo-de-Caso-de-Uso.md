# Modelo de Caso de Uso - Biblioteca Digital

Grupo: Paulo 10780379 e Pedro 10440155

A Biblioteca Digital é um sistema para gerenciar as obras digitalizadas de uma biblioteca, para que pessoas de qualquer lugar consigam acessar o acervo pela internet. O bibliotecário inclui (digitaliza), atualiza, remove e consulta as obras. O usuário (estudantes, pesquisadores e público em geral) consulta e lê as obras, salva livros, comenta, pede resumos das obras feitos por IA e gera questionários de um livro ou de um conjunto de livros usando IA.

## Diagrama de Caso de Uso

<img width="1797" height="1146" alt="TG1-Biblioteca-diagrama-caso-de-uso" src="https://github.com/user-attachments/assets/238adf37-869e-4a1b-84cc-3ae6a1c5ddbc" />


Atores:
- Usuário: estudante, pesquisador ou pessoa do público que acessa e lê as obras da biblioteca
- Bibliotecário: funcionário da biblioteca que cuida do acervo (incluir, atualizar, remover e consultar obras)

## Especificações

### UC01 - Incluir obra (digitalização) (Paulo)

**Ator principal:** Bibliotecário

**Descrição:** O bibliotecário cadastra uma obra nova no acervo, informando os dados dela e enviando o arquivo digitalizado.

**Pré-condição:** O bibliotecário precisa estar logado no sistema.

**Pós-condição:** A obra fica salva com situação "Disponível" e já aparece na consulta de obras.

**Fluxo principal:**
1. O bibliotecário clica em "Incluir obra".
2. O sistema mostra o formulário de cadastro da obra.
3. O bibliotecário informa título, autor(es), categoria, ano, editora, ISBN, idioma e sinopse.
4. O bibliotecário envia o arquivo digitalizado da obra (PDF ou EPUB).
5. O bibliotecário clica em "Salvar".
6. O sistema valida os dados e o arquivo.
7. O sistema salva a obra e mostra a mensagem "Obra incluída com sucesso" com o código da obra.

**Fluxos alternativos:**
- 3a. Se o autor ou a categoria ainda não existem, o bibliotecário cadastra um novo na hora e volta para o passo 3.
- 6a. Se já existir uma obra com o mesmo ISBN, o sistema avisa e pergunta se o bibliotecário quer atualizar a obra que já existe.

**Fluxos de exceção:**
- 6b. Se algum campo obrigatório (título, autor, categoria ou arquivo) não for preenchido, o sistema mostra "Preencha os campos obrigatórios" e volta para o passo 3.
- 6c. Se o arquivo não for PDF ou EPUB, o sistema mostra "Formato não suportado" e volta para o passo 4.

### UC02 - Gerar questionário com IA (Pedro)

**Ator principal:** Usuário

**Descrição:** O usuário escolhe um livro ou um conjunto de livros e o sistema gera um questionário com perguntas sobre o conteúdo usando IA.

**Pré-condição:** O usuário precisa estar logado e as obras escolhidas precisam estar disponíveis no acervo.

**Pós-condição:** O questionário é mostrado para o usuário e, se ele quiser, fica salvo na conta dele.

**Fluxo principal:**
1. O usuário clica em "Gerar questionário".
2. O sistema mostra a lista de obras salvas e lidas pelo usuário.
3. O usuário seleciona uma ou mais obras (até 5).
4. O sistema mostra as opções do questionário.
5. O usuário escolhe a quantidade de questões e o nível de dificuldade (fácil, médio ou difícil).
6. O usuário clica em "Gerar".
7. O sistema gera as questões usando IA.
8. O sistema mostra o questionário com as questões e alternativas.

**Fluxos alternativos:**
- 8a. O usuário clica em "Salvar questionário" e o sistema guarda o questionário na conta dele.
- 8b. O usuário responde o questionário e o sistema mostra quantas ele acertou.

**Fluxos de exceção:**
- 3a. Se o usuário selecionar mais de 5 obras, o sistema mostra "Limite de 5 obras por questionário".
- 6a. Se nenhuma obra for selecionada, o sistema mostra "Selecione pelo menos uma obra" e volta para o passo 3.
- 7a. Se não for possível gerar o questionário (falha na IA), o sistema mostra "Não foi possível gerar agora, tente mais tarde".
