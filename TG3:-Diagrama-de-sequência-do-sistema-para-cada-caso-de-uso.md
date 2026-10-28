TG3 - Diagrama de Sequência do Sistema (DSS) - ConectaSuporte

Grupo: Paulo 10780379 e Pedro 10440155

Para cada especificação de caso de uso do TG1 foi feito um diagrama de sequência do sistema. O DSS mostra só o ator e a fronteira do sistema (:Sistema, visto como caixa-preta): as mensagens que o ator envia para o sistema (eventos do sistema) e as respostas que o sistema devolve, incluindo os fluxos alternativos e de exceção da especificação.

UC01 - Abrir chamado (Paulo)

<img width="511" height="498" alt="TG3-ConectaSuporte-DSS-UC01-abrir-chamado" src="https://github.com/user-attachments/assets/b566355c-b000-442c-b416-b59084d7e335" />


Eventos do sistema:

solicitarAberturaChamado(): o cliente clica em "Abrir chamado" e o sistema mostra os serviços dele.
selecionarServico(servico): o cliente escolhe o serviço com problema (se ele só tem um serviço, o sistema já escolhe - fluxo 3a).
informarProblema(tipoProblema, descricao): informa o tipo do problema e a descrição.
enviarChamado(): o sistema devolve o protocolo e manda o e-mail, ou mostra erro se a descrição estiver vazia (4a) ou se já existir chamado aberto para o serviço (6a).

Obs.: no fluxo alternativo 1a quem abre o chamado é o Sistema de Monitoramento, de forma automática, sem interação do cliente.

UC02 - Triar e atribuir chamado (Pedro)

<img width="610" height="675" alt="TG3-ConectaSuporte-DSS-UC02-triar-chamado" src="https://github.com/user-attachments/assets/e3b00aca-5967-47a2-a6bb-e85b82048f52" />


Eventos do sistema:

listarChamadosAbertos(): o sistema mostra os chamados abertos, do mais antigo para o mais novo.
selecionarChamado(protocolo): o atendente vê os detalhes do chamado.
encerrarChamado(protocolo, solucao): se o problema foi resolvido por telefone (3a).
definirPrioridade(prioridade): define baixa, média ou alta; o sistema mostra os técnicos disponíveis ou avisa que não tem nenhum (5a).
atribuirTecnico(tecnico): escolhe o técnico.
agendarVisita(data, periodo): opcional, quando precisa ir até o local (6a - Agendar visita técnica).
confirmarAtribuicao(): o sistema muda o status para "Em atendimento" e avisa o técnico e o cliente.