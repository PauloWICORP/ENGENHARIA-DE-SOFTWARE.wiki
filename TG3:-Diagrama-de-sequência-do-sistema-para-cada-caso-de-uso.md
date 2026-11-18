# TG3 - Diagrama de Sequência do Sistema (DSS) - Biblioteca Digital

Grupo: Paulo 10780379 e Pedro 10440155

Para cada especificação de caso de uso do TG1 foi feito um diagrama de sequência do sistema. O DSS mostra só o ator e a fronteira do sistema (:Sistema, visto como caixa-preta): as mensagens que o ator envia para o sistema (eventos do sistema) e as respostas que o sistema devolve, incluindo os fluxos alternativos e de exceção da especificação.

## UC01 - Incluir obra (digitalização) (Paulo)

```mermaid
sequenceDiagram
    actor B as Bibliotecário
    participant S as :Sistema
    B->>S: solicitarInclusaoObra()
    S-->>B: formulário de cadastro da obra
    B->>S: informarDadosObra(título, autores, categoria, ano, editora, ISBN, idioma, sinopse)
    B->>S: enviarArquivoDigital(arquivo)
    B->>S: confirmarInclusao()
    alt campos obrigatórios não preenchidos (6b)
        S-->>B: mensagem "Preencha os campos obrigatórios"
    else arquivo não é PDF ou EPUB (6c)
        S-->>B: mensagem "Formato não suportado"
    else ISBN já cadastrado (6a)
        S-->>B: aviso de obra existente e opção de atualizar
    else dados válidos
        S-->>B: "Obra incluída com sucesso" e código da obra
    end
```

Eventos do sistema:
- solicitarInclusaoObra(): o bibliotecário abre o cadastro de obra.
- informarDadosObra(...): informa os dados da obra.
- enviarArquivoDigital(arquivo): envia o arquivo digitalizado (PDF ou EPUB).
- confirmarInclusao(): o sistema valida e responde com sucesso, aviso de ISBN repetido ou erro.

## UC02 - Gerar questionário com IA (Pedro)

```mermaid
sequenceDiagram
    actor U as Usuário
    participant S as :Sistema
    U->>S: solicitarGeracaoQuestionario()
    S-->>U: lista de obras salvas / lidas pelo usuário
    U->>S: selecionarObras(listaObras)
    S-->>U: opções do questionário
    U->>S: definirOpcoes(quantidadeQuestoes, nivelDificuldade)
    U->>S: confirmarGeracao()
    alt nenhuma obra selecionada (6a)
        S-->>U: mensagem "Selecione pelo menos uma obra"
    else mais de 5 obras (3a)
        S-->>U: mensagem "Limite de 5 obras por questionário"
    else falha ao gerar (7a)
        S-->>U: mensagem "Não foi possível gerar agora, tente mais tarde"
    else geração concluída
        S-->>U: questionário gerado (questões e alternativas)
        opt salvar questionário (8a)
            U->>S: salvarQuestionario()
            S-->>U: confirmação "Questionário salvo"
        end
    end
```

Eventos do sistema:
- solicitarGeracaoQuestionario(): o usuário inicia a geração e o sistema mostra as obras dele.
- selecionarObras(listaObras): escolhe um livro ou um conjunto de livros (até 5).
- definirOpcoes(quantidadeQuestoes, nivelDificuldade): define as opções.
- confirmarGeracao(): o sistema devolve o questionário ou uma mensagem de erro.
- salvarQuestionario(): opcional, guarda o questionário na conta do usuário.
