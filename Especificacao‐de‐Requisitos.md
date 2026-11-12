# TG4 - Especificação de Requisitos de Software - ConectaSuporte

Grupo: Paulo (10780379) e Pedro (10440155)

## Histórico de Revisões

| Versão | Data | Descrição | Autor |
|---|---|---|---|
| 1.0 | 24/09/2026 | Casos de uso (TG1). | Paulo e Pedro |
| 1.1 | 29/10/2026 | Modelo de domínio e DSS (TG2 e TG3). | Paulo e Pedro |
| 2.0 | 12/11/2026 | Documento de requisitos (TG4). | Paulo e Pedro |

## 1. Introdução

### 1.1 Propósito e escopo do produto

O ConectaSuporte é um sistema para um provedor de internet controlar os chamados de suporte. Quando a internet do cliente tem algum problema ele abre um chamado, o atendente vê o chamado e passa para um técnico, e o técnico resolve e registra o que fez. O sistema de monitoramento também pode abrir chamado sozinho quando um link cai.

O objetivo é organizar o suporte, diminuir o tempo para resolver os problemas e deixar o cliente sabendo o que está acontecendo com o chamado dele. Com os relatórios de SLA a empresa consegue ver se está cumprindo os prazos, o que ajuda a deixar os clientes mais satisfeitos.

O sistema não vai cuidar de cobrança, venda de planos nem do monitoramento da rede em si (isso é feito por outro sistema).

## 2. Descrição Geral

### 2.1 Perspectiva do produto

É um sistema feito sob medida para o provedor (não é um produto de prateleira). Ele se comunica com o Sistema de Monitoramento, que avisa quando um link cai, e usa e-mail para mandar avisos para o cliente.

### 2.2 Funções do produto

- Abrir chamado
- Acompanhar chamado
- Triar e atribuir chamado
- Agendar visita técnica
- Consultar ordens de serviço
- Registrar atendimento técnico
- Notificar cliente
- Avaliar atendimento
- Gerenciar usuários
- Gerar relatório de SLA
- Autenticar-se

### 2.3 Usuários e características de uso

- **Cliente:** quem contrata a internet. Abre chamados, acompanha e avalia o atendimento. Só vê os chamados dele.
- **Atendente:** pessoa do suporte que analisa os chamados, define a prioridade e escolhe o técnico.
- **Técnico de Campo:** resolve o problema e registra o atendimento. Só vê as ordens de serviço dele.
- **Administrador:** cuida dos usuários e vê os relatórios. Tem acesso a tudo.
- **Sistema de Monitoramento:** sistema externo que avisa quando um link cai e abre chamado automático.

### 2.4 Ambiente Operacional

Sistema web, que funciona no navegador (Chrome, Edge ou Firefox) no computador e também no celular. Vai ficar hospedado em um servidor na nuvem com banco de dados.

## 3. Requisitos de interface externa

### 3.1 Interface de usuário

Telas simples e em português. O cliente vê os serviços dele e um botão para abrir chamado, e uma lista dos chamados com o status. O atendente vê uma lista de chamados abertos (do mais antigo para o mais novo). O técnico vê as ordens de serviço dele, com uma tela que funcione bem no celular.

### 3.2 Interface de hardware

Não precisa de nenhum hardware especial, só computador ou celular com internet.

### 3.3 Interface de software

Integração com o Sistema de Monitoramento (recebe os alertas de queda do link) e com um serviço de e-mail para mandar os avisos.

### 3.4 Interface de comunicação

Acesso pela internet usando HTTPS. Os avisos para o cliente são enviados por e-mail.

## 4. Recursos do sistema

### 4.1 Abrir chamado

**Descrição e prioridade**

O cliente abre um chamado para informar um problema na internet. Prioridade: alta.

**Sequência de Estímulo/Resposta**

1. O cliente clica em "Abrir chamado" e o sistema mostra os serviços dele.
2. O cliente escolhe o serviço, o tipo de problema e escreve a descrição.
3. O cliente clica em "Enviar" e o sistema salva e mostra o número do protocolo.
4. O sistema manda um e-mail com o protocolo.

**Requisitos funcionais**

- REQ-1: O sistema deve mostrar os serviços de internet do cliente.
- REQ-2: O sistema deve obrigar o cliente a preencher o tipo de problema e a descrição.
- REQ-3: O sistema deve gerar um número de protocolo para cada chamado.
- REQ-4: O sistema deve mandar um e-mail com o protocolo para o cliente.
- REQ-5: O sistema não deve deixar abrir dois chamados para o mesmo serviço ao mesmo tempo.
- REQ-6: O sistema deve abrir chamado automático quando o Sistema de Monitoramento avisar que o link caiu.

### 4.2 Triar e atribuir chamado

**Descrição e prioridade**

O atendente olha os chamados abertos, define a prioridade e escolhe um técnico. Prioridade: alta.

**Sequência de Estímulo/Resposta**

1. O atendente entra na lista de chamados abertos.
2. O atendente escolhe um chamado e define a prioridade.
3. O sistema mostra os técnicos disponíveis e o atendente escolhe um.
4. O sistema muda o status para "Em atendimento" e avisa o técnico e o cliente.

**Requisitos funcionais**

- REQ-7: O sistema deve listar os chamados abertos do mais antigo para o mais novo.
- REQ-8: O sistema deve permitir definir a prioridade (baixa, média ou alta).
- REQ-9: O sistema deve mostrar só os técnicos disponíveis.
- REQ-10: O sistema deve mudar o status do chamado para "Em atendimento" quando o técnico for escolhido.
- REQ-11: O sistema deve permitir que o atendente encerre o chamado se resolver por telefone.

### 4.3 Agendar visita técnica

**Descrição e prioridade**

Quando o técnico precisa ir até o local, o atendente agenda a visita com o cliente. Prioridade: média.

**Sequência de Estímulo/Resposta**

1. O atendente escolhe a data e o período (manhã ou tarde).
2. O sistema salva a visita e avisa o cliente e o técnico.

**Requisitos funcionais**

- REQ-12: O sistema deve permitir agendar data e período da visita.
- REQ-13: O sistema não deve deixar marcar duas visitas no mesmo horário para o mesmo técnico.

### 4.4 Consultar ordens de serviço e registrar atendimento

**Descrição e prioridade**

O técnico vê as ordens de serviço dele e registra o que fez para resolver o problema. Prioridade: alta.

**Sequência de Estímulo/Resposta**

1. O técnico abre a lista das ordens de serviço dele.
2. O técnico escolhe uma ordem e vê os dados do cliente e do problema.
3. Depois de resolver, ele escreve o que foi feito e encerra.

**Requisitos funcionais**

- REQ-14: O sistema deve mostrar para o técnico só as ordens de serviço dele.
- REQ-15: O sistema deve permitir registrar o que foi feito e a solução.
- REQ-16: O sistema deve encerrar o chamado depois do registro do atendimento.

### 4.5 Acompanhar chamado e avaliar atendimento

**Descrição e prioridade**

O cliente vê como está o chamado e, depois de encerrado, avalia o atendimento. Prioridade: média.

**Sequência de Estímulo/Resposta**

1. O cliente entra em "Meus chamados" e vê o status.
2. Quando o chamado é encerrado o sistema pede uma avaliação.
3. O cliente dá uma nota de 1 a 5 e pode deixar um comentário.

**Requisitos funcionais**

- REQ-17: O sistema deve mostrar o status de cada chamado do cliente.
- REQ-18: O sistema deve avisar o cliente por e-mail quando o status do chamado mudar.
- REQ-19: O sistema deve permitir avaliar o atendimento com nota de 1 a 5.

### 4.6 Gerenciar usuários e autenticar-se

**Descrição e prioridade**

Todos precisam fazer login. O administrador cadastra e altera os usuários. Prioridade: alta.

**Sequência de Estímulo/Resposta**

1. O usuário digita e-mail e senha e o sistema mostra as opções do perfil dele.
2. O administrador cadastra, edita ou bloqueia um usuário.

**Requisitos funcionais**

- REQ-20: O sistema deve pedir e-mail e senha para entrar.
- REQ-21: O sistema deve mostrar as funções de acordo com o perfil do usuário.
- REQ-22: O administrador deve poder cadastrar, editar e bloquear usuários.

### 4.7 Gerar relatório de SLA

**Descrição e prioridade**

O administrador gera um relatório para ver se os chamados estão sendo resolvidos no prazo. Prioridade: média.

**Sequência de Estímulo/Resposta**

1. O administrador escolhe o período e o sistema mostra o relatório.

**Requisitos funcionais**

- REQ-23: O sistema deve mostrar a quantidade de chamados e quantos foram resolvidos dentro do prazo.
- REQ-24: O sistema deve mostrar o tempo médio de atendimento.

## 5. Requisitos não-funcionais

- RNF-1: O sistema deve ser fácil de usar, o cliente tem que conseguir abrir um chamado rápido.
- RNF-2: As telas devem carregar em até 3 segundos.
- RNF-3: O sistema deve funcionar 24 horas por dia, porque a internet pode cair a qualquer hora.
- RNF-4: As senhas devem ser guardadas criptografadas.
- RNF-5: Cada usuário só pode ver o que o perfil dele permite.
- RNF-6: O sistema deve funcionar no computador e no celular.

## 6. Modelos de análise

Os modelos foram feitos nas entregas anteriores e também estão nas outras páginas desta Wiki.

### 6.1 Diagrama de caso de uso (TG1)

<img width="1055" height="807" alt="diagrama-caso-de-uso" src="https://github.com/user-attachments/assets/e86c84ae-dbac-42bd-b2d6-7083d49e54a0" />

### 6.2 Modelo de domínio (TG2)

<img width="2114" height="1650" alt="modelo-de-dominio" src="https://github.com/user-attachments/assets/11c6c619-5c71-48a9-88f6-b1827a8817f5" />

### 6.3 Diagramas de sequência do sistema (TG3)

<img width="511" height="498" alt="DSS UC01 Abrir chamado" src="https://github.com/user-attachments/assets/b566355c-b000-442c-b416-b59084d7e335" />

<img width="610" height="675" alt="DSS UC02 Triar e atribuir chamado" src="https://github.com/user-attachments/assets/e3b00aca-5967-47a2-a6bb-e85b82048f52" />
