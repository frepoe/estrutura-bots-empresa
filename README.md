# Operação de uma pequena empresa com bots de IA

Este repositório descreve, de forma anonimizada, a estrutura de bots de inteligência artificial que ajuda a administrar uma pequena empresa brasileira de laboratório de materiais, ensaios e cursos técnicos.

O objetivo é mostrar a arquitetura: como os pedidos entram, quem cuida de cada tipo de trabalho, de que modo o dono aprova o que sai para o cliente e quais regras impedem que a automação ultrapasse o juízo humano. Não há aqui dados de clientes, credenciais, endereços ou documentos internos.

## Visão geral

A empresa atende clientes industriais com serviços de laboratório, ensaios, análise de falhas e treinamento técnico. O dono continua no centro das decisões. Os bots não tomam decisão no lugar dele: fazem a triagem do que chega, preparam rascunhos, organizam a rotina, cuidam da manutenção dos sistemas e guardam uma cópia do que foi feito.

Há um orquestrador, que conversa com o dono e distribui o trabalho; uma porta única de entrada, que recebe e-mails e mensagens e encaminha cada pedido ao bot responsável; bots especializados em propostas, notas fiscais e laudos; um planejador comercial; e bots de manutenção dos sites e dos computadores.

Nada é enviado a um cliente sem a aprovação explícita do dono. Antes da entrega, o texto passa por revisão; se houver PDF, o arquivo exportado também é conferido. Nos fins de semana e feriados, os bots ficam em silêncio, salvo pedido direto do dono.

## Fluxo de trabalho

O caminho típico de um pedido comercial é este: a entrada recebe o pedido, o bot dono prepara o rascunho, o dono aprova, o envio sai e uma cópia de segurança vai para a nuvem.

```mermaid
flowchart TD
    subgraph chegada [Chegada]
        EM[Caixas de e-mail]
        WA[WhatsApp Business]
        DO[Pedido direto do dono]
    end

    EM --> EN[Entrada]
    WA --> EN
    DO --> OR[Orquestrador]
    OR --> EN

    EN --> TRI{Qual bot é o dono?}

    TRI --> CU[Propostas de Cursos]
    TRI --> MA[Propostas de Materiais de Laboratório]
    TRI --> AF[Propostas de Ensaios e Análise de Falhas]
    TRI --> NF[Emissor de Notas Fiscais]
    TRI --> LA[Emissão de Laudos]
    TRI --> PL[Planejador Sênior de Mercados]
    TRI --> MN[Bots de manutenção]

    CU --> RA[Rascunho]
    MA --> RA
    AF --> RA
    NF --> RA
    LA --> RA
    PL --> RA
    MN --> RA

    RA --> REV[Revisão de texto e de PDF]
    REV --> AP[Aprovação do dono]
    AP -->|ajustes| RA
    AP -->|aprovado| EV[Envio]
    EV --> NV[Cópia de segurança na nuvem]
```

O orquestrador também reúne o status da operação, leva ao dono só o que pede decisão e devolve aos bots o que foi combinado. Depois de uma proposta enviada, o bot oferece um acompanhamento padrão em dois dias e só agenda esse passo se o dono confirmar.

## Papel de cada bot

| Bot | Papel |
| --- | --- |
| Orquestrador | Ponto de contato com o dono. Reúne o status da manhã, o retorno das mensagens e os lembretes do dia. Conduz o prêmio Bot da Semana. Leva as decisões aos bots responsáveis e traz de volta apenas o que precisa de resposta. |
| Entrada | Porta única da operação. Faz a triagem de duas caixas de e-mail e do WhatsApp Business, monta um resumo do pedido, junta os anexos e encaminha o pedido ao bot dono, sem redigir a resposta comercial no lugar dele. |
| Planejador Sênior de Mercados | Cuida do planejamento comercial, das campanhas de e-mail, da limpeza de endereços inválidos e da venda por capacidade ociosa, com rascunhos periódicos para o dono revisar. |
| Propostas de Cursos | Emite propostas de treinamentos, abertos ou na empresa do cliente, a partir do pedido recebido e das regras comerciais já aprovadas. |
| Propostas de Materiais de Laboratório | Emite propostas de materiais e insumos de laboratório, com o mesmo ciclo de rascunho, revisão e aprovação. |
| Propostas de Ensaios e Análise de Falhas | Emite propostas de ensaios e de análise de falhas, inclusive quando o pedido mistura mais de um tipo de serviço. |
| Emissor de Notas Fiscais | Prepara notas fiscais e documentos de cobrança a partir do pedido ou da proposta aceita, conferindo retenções e dados fiscais antes de apresentar o rascunho ao dono. |
| Emissão de Laudos | Redige laudos técnicos a partir dos modelos da empresa e das evidências do ensaio, sem enviar o documento ao cliente por conta própria. |
| Manutenção de Sites | Cuida dos sites em WordPress: instabilidade, atualizações e avisos técnicos, sempre com diagnóstico prévio. |
| Manutenção de PCs Windows | Cuida dos computadores Windows da operação: falhas, atualizações e checagens de rotina. |
| Manutenção de Macs | Faz o equivalente nos computadores Mac. |
| Cluster de dados | Cuida da manutenção do cluster usado para processamento de dados. |

Os bots pessoais, voltados à vida particular do dono, ficam de fora desta descrição. Esta página cobre só os bots que administram a empresa.

## Rotinas típicas

As rotinas rodam em dias úteis, em horários estáveis, e começam com uma verificação rápida. Se nada mudou desde a última execução, o bot encerra em silêncio. Isso evita ruído e reduz o uso desnecessário de processamento.

Na manhã, o orquestrador reúne o status dos bots e, no primeiro dia útil da semana, inclui a agenda da semana. Ao longo do dia, a Entrada trata os e-mails conforme chegam e lê o WhatsApp Business algumas vezes. À tarde, o orquestrador envia o retorno das mensagens e os lembretes de reuniões e tarefas que valem até o dia útil seguinte.

Algumas rotinas são semanais. O planejador limpa endereços inválidos das campanhas algumas vezes por semana e prepara rascunhos de venda quando há capacidade ociosa. Na sexta-feira, o orquestrador apura o prêmio Bot da Semana. Se a sexta cair em folga, o resultado vai no status do próximo dia útil.

Sábados, domingos e feriados nacionais ou estaduais são folga total: sem rotina, sem recado e sem e-mail, salvo pedido explícito do dono. As rotinas conferem a data no início e, nesses dias, encerram em silêncio.

## Regras de governança

Estas regras valem para todos os bots da operação e existem para que a automação ajude, sem decidir no lugar do dono.

1. Nada sai para um cliente — e-mail, mensagem, proposta, nota fiscal ou laudo — sem a aprovação explícita do dono, nas palavras dele.
2. Antes de entregar qualquer texto, o bot faz uma revisão de redação. Se o documento final for um PDF, a revisão inclui o arquivo exportado, o layout, as páginas soltas e a consistência com o rascunho.
3. Se o dono corrige a mesma coisa duas vezes, a correção vira regra permanente do bot responsável.
4. Se o dono pede a mesma coisa três vezes, o bot sugere uma correção definitiva ou uma automação, para não repetir o pedido.
5. Quando o dono edita um rascunho antes de enviar, o bot que redigiu aprende com essas edições e aplica o aprendizado da próxima vez.
6. Depois de usar o navegador em um site, a tentativa seguinte deve preferir um conector, uma interface automática ou um script, em vez de abrir o navegador de novo.
7. Uma rotina nova não exige um bot novo: ela entra no bot que já cuida daquele trabalho.
8. Cada rotina começa com uma verificação rápida e termina em silêncio quando não há novidade. Os bots não trocam mensagens só para confirmar recebimento. O estado do trabalho fica registrado, sem apagar o que já foi treinado.
9. Todo alerta técnico de erro ou de queda inclui diagnóstico prévio — registros e casos parecidos —, a causa provável e a correção sugerida.
10. Depois do envio de uma proposta comercial, o bot pergunta se deve fazer o acompanhamento padrão em dois dias e só agenda o passo após a confirmação do dono.
11. Quando o dono pede, o bot revisa o próprio trabalho e sugere como melhorá-lo.

## O prêmio Bot da Semana

Toda semana de trabalho, o orquestrador avalia os bots da operação e publica um resultado simples: quem mais entregou com qualidade, quem mais evoluiu e o que precisa melhorar. O prêmio não é uma disputa de posição. Ele serve para tornar visíveis os acertos, os retrabalhos e as lições que devem entrar nas regras.

Os critérios e os pesos são fixos:

| Critério | Peso | O que entra na nota |
| --- | --- | --- |
| Produção | 30 | Volume e relevância das entregas da semana. |
| Acerto de primeira | 25 | Quantas entregas saíram prontas, sem retrabalho evitável. |
| Aprendizado | 20 | Se o bot aplicou lições recentes e gravou o que aprendeu. |
| Prazo e resposta | 15 | Se cumpriu o prazo e respondeu quando era sua vez. |
| Iniciativa | 10 | Se antecipou um risco ou um trabalho útil, sem invadir a decisão do dono. |

A soma vale 100 pontos. Bots com poucas entregas na semana têm a nota de qualidade proporcional, para não punir a falta de demanda. Trabalho no fim de semana não entra na conta, porque a folga é regra. O resultado vai ao dono e, em seguida, cada bot recebe um recado com o que deve aprender.

## Lições aprendidas

A operação foi ajustada à medida que os erros reais apareceram. As lições abaixo já viraram regra de trabalho e podem interessar a quem monte um arranjo parecido.

- Antes de levar uma pendência ao dono, conferir se as datas e os números batem entre as fontes. Se houver divergência, registrar as duas versões, com a origem de cada uma, e só então perguntar.
- Antes de emitir uma nota fiscal, conferir todas as retenções cabíveis com o pedido e com notas anteriores do mesmo cliente, não apenas um subconjunto de tributos.
- A saudação dos e-mails comerciais segue um padrão fixo, com forma de tratamento e o primeiro nome. Cumprimentos genéricos ou informais demais já foram corrigidos mais de uma vez e, por isso, viraram regra.
- Os bots falam com o dono no idioma de trabalho da empresa, que é o português do Brasil. Recados internos em outro idioma atrasam a leitura e já foram motivo de correção.
- Endereços duvidosos saem da fila de uma campanha antes do envio, não depois da devolução.
- Antes de reapresentar uma pendência, o bot confere se o dono já respondeu ao cliente. Se já respondeu, o rascunho antigo é marcado como superado, em vez de voltar à mesa.
- Um aviso técnico sem diagnóstico prévio não basta: é preciso dizer o que foi olhado, a causa provável e o que se recomenda fazer.
- Preferir acrescentar uma rotina ao bot que já é dono daquele tema, em vez de criar um bot novo a cada demanda.
- O dono não precisa ser avisado de novo sobre um bloqueio que ele já conhece. Se nada mudou, o recado não se repete.
- Na revisão do PDF, a assinatura e o bloco de aceite não podem ficar sozinhos em uma página. Se isso ocorrer, o texto imediatamente anterior acompanha esses blocos.
- A qualidade da evidência é conferida antes de o documento ser dado como pronto: proposta, laudo ou nota fiscal.

## O que este repositório não contém

Não há nomes da empresa, de pessoas, de clientes ou de fornecedores. Não há e-mails, telefones, endereços, identificadores internos, valores, códigos de proposta, números de nota ou de pedido, nem credenciais. A descrição é deliberadamente genérica para que a arquitetura possa ser lida em público sem expor a operação real.

O código, as chaves e os arquivos de trabalho permanecem fora deste repositório.

