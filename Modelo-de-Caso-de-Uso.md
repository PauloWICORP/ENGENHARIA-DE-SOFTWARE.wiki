# Modelo de Caso de Uso – ConectaSuporte

**Grupo:** Paulo 10780379, Pedro

**Sistema proposto:** o ConectaSuporte é um sistema web de gestão de chamados técnicos para um provedor de internet. Ele centraliza a abertura de chamados (pelo cliente ou automaticamente, quando o monitoramento detecta uma queda de link), a triagem e atribuição a técnicos, o registro dos atendimentos em campo e o acompanhamento dos prazos de SLA.

## 1. Diagrama de Caso de Uso


### Atores
<img width="1055" height="807" alt="diagrama-caso-de-uso" src="https://github.com/user-attachments/assets/25915317-1bdf-48fc-8d45-02aedf735c25" />

| Ator | Descrição |
|---|---|
| **Cliente** | Empresa ou pessoa que contrata o link de internet e abre chamados quando tem problemas. |
| **Atendente** | Funcionário da central de suporte que analisa os chamados e define prioridade e técnico. |
| **Técnico de Campo** | Profissional que executa o atendimento (remoto ou presencial) e registra a solução. |
| **Administrador** | Gestor responsável pelos usuários do sistema e pelo acompanhamento dos indicadores de SLA. |
| **Sistema de Monitoramento** | Sistema externo que monitora os links e abre chamados automaticamente quando detecta falhas. |

---

## 2. Especificações de Caso de Uso

### UC01 – Abrir chamado
**Responsável:** Paulo

| Campo | Descrição |
|---|---|
| **Ator principal** | Cliente |
| **Ator secundário** | Sistema de Monitoramento |
| **Descrição** | Permite ao cliente registrar um problema no seu serviço de internet, gerando um chamado com número de protocolo. |
| **Pré-condições** | O cliente possui contrato ativo e está autenticado no sistema. |
| **Pós-condições** | O chamado é registrado com status "Aberto", recebe um número de protocolo e entra na fila de triagem. |

**Fluxo principal**
1. O cliente seleciona a opção "Abrir chamado".
2. O sistema exibe a lista de serviços (links) ativos do cliente.
3. O cliente seleciona o serviço com problema.
4. O sistema exibe as categorias de problema (sem conexão, lentidão, instabilidade, outros).
5. O cliente escolhe a categoria e descreve o problema.
6. O cliente confirma a abertura.
7. O sistema valida os dados, registra o chamado com status "Aberto" e gera o número de protocolo.
8. O sistema exibe o protocolo na tela e envia uma cópia por e-mail ao cliente.

**Fluxos alternativos**
- **3a. Cliente possui apenas um serviço:** o sistema já seleciona o serviço automaticamente e segue para o passo 4.
- **5a. Cliente anexa arquivo:** o cliente anexa um print ou foto do problema (até 5 MB) e o fluxo continua no passo 6.
- **1a. Abertura automática:** o Sistema de Monitoramento detecta a queda de um link por mais de 5 minutos e envia os dados do serviço afetado. O sistema cria o chamado com categoria "Sem conexão" e prioridade "Alta", e segue para o passo 7.

**Fluxos de exceção**
- **5b. Descrição não informada:** o sistema exibe "Descreva o problema para continuar" e volta ao passo 5.
- **7a. Já existe chamado aberto para o mesmo serviço:** o sistema informa o número do chamado existente e pergunta se o cliente deseja apenas acompanhá-lo. Se sim, o caso de uso termina e o cliente é direcionado para "Acompanhar chamado".

**Regras de negócio**
- **RN01:** só é possível abrir chamado para serviços com contrato ativo.
- **RN02:** o protocolo segue o formato AAAAMMDD-NNNNN.

---

### UC02 – Triar e atribuir chamado
**Responsável:** Pedro

| Campo | Descrição |
|---|---|
| **Ator principal** | Atendente |
| **Descrição** | Permite ao atendente analisar um chamado aberto, definir sua prioridade e atribuí-lo a um técnico. |
| **Pré-condições** | O atendente está autenticado e existe ao menos um chamado com status "Aberto". |
| **Pós-condições** | O chamado passa para o status "Em atendimento", com prioridade e técnico definidos, e o cliente é notificado. |

**Fluxo principal**
1. O atendente acessa a fila de chamados abertos.
2. O sistema lista os chamados ordenados por data de abertura, destacando os próximos do limite de SLA.
3. O atendente seleciona um chamado.
4. O sistema exibe os detalhes do chamado e o histórico do cliente.
5. O atendente define a prioridade (Baixa, Média, Alta ou Crítica).
6. O sistema exibe os técnicos disponíveis e a quantidade de chamados de cada um.
7. O atendente seleciona um técnico e confirma.
8. O sistema altera o status para "Em atendimento", calcula o prazo de SLA conforme a prioridade e registra a ação no histórico.
9. O sistema notifica o técnico e o cliente (inclui UC "Notificar cliente").

**Fluxos alternativos**
- **7a. Problema exige visita presencial:** o atendente aciona "Agendar visita técnica" (extensão), escolhe data e horário com o cliente e o fluxo continua no passo 8.
- **5a. Problema resolvido na triagem:** o atendente orienta o cliente remotamente, registra a solução e encerra o chamado. O caso de uso termina.

**Fluxos de exceção**
- **6a. Nenhum técnico disponível:** o sistema informa que não há técnicos livres. O chamado permanece na fila com a prioridade definida e o atendente é alertado.
- **7b. Chamado já atribuído por outro atendente:** o sistema informa o conflito e recarrega a fila (volta ao passo 2).

**Regras de negócio**
- **RN03:** prazos de SLA: Crítica 4 h, Alta 8 h, Média 24 h, Baixa 48 h.
- **RN04:** um técnico pode ter no máximo 5 chamados em andamento ao mesmo tempo.