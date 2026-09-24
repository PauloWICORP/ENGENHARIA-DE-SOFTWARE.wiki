# Modelo de Caso de Uso - ConectaSuporte

Grupo: Paulo 10780379 e Pedro 10440155

O ConectaSuporte é um sistema para um provedor de internet controlar os chamados de suporte. O cliente abre um chamado quando a internet dele tem algum problema, o atendente vê o chamado e passa para um técnico, e o técnico resolve e registra o que fez. O sistema de monitoramento também pode abrir chamado sozinho quando um link cai.

## Diagrama de Caso de Uso
<img width="1055" height="807" alt="diagrama-caso-de-uso" src="https://github.com/user-attachments/assets/e86c84ae-dbac-42bd-b2d6-7083d49e54a0" />



Atores:
- Cliente: quem contrata a internet e abre os chamados
- Atendente: pessoa do suporte que analisa o chamado e escolhe o técnico
- Técnico de Campo: resolve o problema e registra o atendimento
- Administrador: cuida dos usuários e vê os relatórios
- Sistema de Monitoramento: sistema externo que avisa quando um link cai

## Especificações

### UC01 - Abrir chamado (Paulo)

**Ator principal:** Cliente

**Ator secundário:** Sistema de Monitoramento

**Descrição:** O cliente abre um chamado para informar um problema na internet dele.

**Pré-condição:** O cliente precisa estar logado no sistema.

**Pós-condição:** O chamado fica salvo com status "Aberto" e o cliente recebe um número de protocolo.

**Fluxo principal:**
1. O cliente clica em "Abrir chamado".
2. O sistema mostra os serviços de internet do cliente.
3. O cliente escolhe o serviço que está com problema.
4. O cliente escolhe o tipo de problema (sem internet, lentidão ou outro) e escreve o que está acontecendo.
5. O cliente clica em "Enviar".
6. O sistema salva o chamado e mostra o número do protocolo.
7. O sistema manda um e-mail para o cliente com o protocolo.

**Fluxos alternativos:**
- 1a. O Sistema de Monitoramento percebe que o link do cliente caiu e o chamado é aberto automaticamente, já com o tipo "sem internet".
- 3a. Se o cliente só tem um serviço, o sistema já escolhe ele e vai para o passo 4.

**Fluxos de exceção:**
- 4a. Se o cliente não escrever a descrição, o sistema mostra uma mensagem pedindo para preencher.
- 6a. Se já tiver um chamado aberto para o mesmo serviço, o sistema avisa e mostra o chamado que já existe.

### UC02 - Triar e atribuir chamado (Pedro)

**Ator principal:** Atendente

**Descrição:** O atendente olha os chamados abertos, define a prioridade e escolhe um técnico para resolver.

**Pré-condição:** O atendente precisa estar logado e ter pelo menos um chamado aberto.

**Pós-condição:** O chamado fica com status "Em atendimento" e com um técnico responsável.

**Fluxo principal:**
1. O atendente entra na lista de chamados abertos.
2. O sistema mostra os chamados, do mais antigo para o mais novo.
3. O atendente escolhe um chamado e vê os detalhes.
4. O atendente define a prioridade (baixa, média ou alta).
5. O sistema mostra os técnicos disponíveis.
6. O atendente escolhe o técnico e confirma.
7. O sistema muda o status para "Em atendimento".
8. O sistema avisa o técnico e o cliente.

**Fluxos alternativos:**
- 3a. Se o problema for simples, o atendente resolve com o cliente por telefone e já encerra o chamado.
- 6a. Se precisar ir até o local, o atendente agenda uma visita técnica com o cliente (Agendar visita técnica).

**Fluxos de exceção:**
- 5a. Se não tiver nenhum técnico disponível, o chamado continua na fila e o sistema avisa o atendente.