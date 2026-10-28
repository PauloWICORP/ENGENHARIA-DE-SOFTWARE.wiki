# TG2 - Modelo de Negócio (Modelo de Domínio) - ConectaSuporte

Grupo: Paulo 10780379 e Pedro 10440155

O modelo de domínio mostra os principais conceitos do negócio do ConectaSuporte, os atributos de cada um e como eles se relacionam. Ele foi feito no draw.io a partir dos casos de uso do TG1 (não mostra métodos nem detalhes de implementação).

## Diagrama

<img width="2114" height="1650" alt="TG2-ConectaSuporte-modelo-de-dominio" src="https://github.com/user-attachments/assets/11c6c619-5c71-48a9-88f6-b1827a8817f5" />



## Conceitos (classes)

| Conceito | O que representa |
|---|---|
| Usuário | Qualquer pessoa com acesso ao sistema (nome, e-mail, senha, telefone). |
| Cliente | Quem contrata a internet e abre chamados. |
| Atendente | Pessoa do suporte que faz a triagem dos chamados e escolhe o técnico. |
| TécnicoDeCampo | Técnico que resolve o problema e registra o atendimento. |
| Administrador | Cuida dos usuários e gera os relatórios de SLA. |
| ServiçoDeInternet | Link/plano de internet contratado pelo cliente em um endereço. |
| Chamado | Pedido de suporte aberto pelo cliente ou automaticamente pelo monitoramento. |
| AlertaDeMonitoramento | Aviso do Sistema de Monitoramento quando um link cai ou fica lento. |
| OrdemDeServiço | Trabalho passado para o técnico a partir de um chamado. |
| VisitaTécnica | Visita agendada no endereço do cliente. |
| RegistroDeAtendimento | O que o técnico fez para resolver o problema. |
| Avaliação | Nota e comentário do cliente sobre o atendimento. |
| Notificação | Aviso enviado ao cliente (e-mail/SMS) sobre o chamado. |
| RelatórioSLA | Relatório com os indicadores de atendimento de um período. |

## Associações e regras de negócio

- Cliente, Atendente, TécnicoDeCampo e Administrador são tipos de Usuário (generalização).
- Um Cliente contrata 1..* serviços de internet e abre 0..* chamados.
- Cada Chamado se refere a 1 serviço do cliente; um serviço pode ter 0..* chamados.
- Um AlertaDeMonitoramento é detectado em 1 serviço e pode originar 0..1 chamado automático.
- Um Atendente faz a triagem e atribuição de 0..* chamados.
- Um Chamado gera 0..1 ordem de serviço, que é executada por 1 técnico de campo.
- Uma OrdemDeServiço pode ter 0..1 visita técnica agendada e possui 1..* registros de atendimento (composição: sem a ordem, os registros não existem).
- Um Chamado recebe 0..1 avaliação e dispara 0..* notificações para o cliente.
- Um Administrador gera 0..* relatórios de SLA, e cada relatório consolida 0..* chamados.