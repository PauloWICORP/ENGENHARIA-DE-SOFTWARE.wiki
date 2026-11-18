# TG2 - Modelo de Negócio (Modelo de Domínio) - Biblioteca Digital

Grupo: Paulo 10780379 e Pedro 10440155

O modelo de domínio mostra os principais conceitos do negócio da Biblioteca Digital, os atributos de cada um e como eles se relacionam. Ele foi feito no draw.io a partir dos casos de uso do TG1 (não mostra métodos nem detalhes de implementação).

## Diagrama

<img width="2082" height="1726" alt="TG2-Biblioteca-modelo-de-dominio" src="https://github.com/user-attachments/assets/e54056f8-5d81-406e-a984-285feec62fda" />


## Conceitos (classes)

| Conceito | O que representa |
|---|---|
| Usuário | Pessoa que acessa as obras: estudante, pesquisador ou público geral. |
| Bibliotecário | Funcionário responsável por gerenciar o acervo. |
| Obra | Livro ou documento digitalizado do acervo. |
| Autor | Quem escreveu a obra. |
| Categoria | Assunto/gênero usado para organizar e buscar as obras. |
| ArquivoDigital | O arquivo da obra digitalizada (PDF/EPUB). |
| LivroSalvo | Obra que o usuário salvou na lista dele. |
| Leitura | Progresso de leitura do usuário em uma obra (página atual e último acesso). |
| Comentário | Comentário que o usuário escreveu sobre uma obra. |
| Resumo | Resumo de uma obra gerado por IA a pedido do usuário. |
| Questionário | Questionário gerado por IA a partir de uma ou mais obras. |
| Questão | Pergunta do questionário, com alternativas e resposta correta. |

## Associações e regras de negócio

- Um Bibliotecário gerencia (inclui, atualiza e remove) 0..* obras.
- Uma Obra é escrita por 1..* autores e pertence a 1 categoria.
- Uma Obra possui 1 ArquivoDigital.
- Um Usuário pode ter 0..* livros salvos, leituras, comentários, resumos e questionários; cada um desses se refere a 1 obra.
- Um Questionário é baseado em 1..* obras (um livro ou um conjunto de livros) e é composto por 1..* questões (composição: se o questionário for excluído, as questões também são).
