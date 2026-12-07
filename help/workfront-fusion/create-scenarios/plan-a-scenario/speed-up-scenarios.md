---
title: Acelere os cenários
description: Saiba como os pools de trabalho, as configurações de cenário e o design de cenário afetam a rapidez de execução dos cenários e como acelerá-los, reduzi-los ou controlá-los.
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# Acelere os cenários

Os cenários compartilham um pool de trabalhadores. Cada configuração ou padrão neste artigo move um cenário ao longo de uma linha, do mais rápido ao mais controlado. A velocidade provém de quantos funcionários um cenário pode usar de uma só vez e quanto tempo cada execução contém um.

![Cinco maneiras de processar 20 mensagens, de trabalhadores paralelos a lotes agendados](assets/speed-options-overview.gif)

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Pacote do Adobe Workfront</td>
   <td>
   <p>Qualquer pacote de fluxo de trabalho do Adobe Workfront e qualquer pacote do Adobe Workfront Automation and Integration</p>
   <p>Workfront Ultimate</p>
   <p>Os pacotes Workfront Prime e Select, com uma compra adicional do Workfront Fusion.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Licenças do Adobe Workfront</td>
   <td>
   <p>Padrão</p>
   <p>Trabalho ou maior</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Produto</td>
   <td>
   <p>Se sua organização tiver um pacote Workfront Select ou Prime, ele não inclui o Workfront Automation and Integration. É necessário comprar o Adobe Workfront Fusion.</p>
   </td>
  </tr>
 </tbody>
</table>

Para obter mais detalhes sobre as informações contidas nesta tabela, consulte [Requisitos de acesso na documentação](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Como os cenários compartilham os trabalhadores

Os cenários são atribuídos a um pool de trabalhadores e seus webhooks colocam mensagens na fila única do pool. A piscina tem dezenas de trabalhadores, e cada trabalhador livre leva a próxima mensagem imediatamente. As mensagens são executadas em paralelo, o que é a maneira mais rápida de drenar uma fila.

![Três cenários colocam mensagens em uma fila compartilhada, enquanto os trabalhadores livres passam a próxima mensagem](assets/speed-shared-queue-and-workers.gif)

Para obter mais informações sobre pools de trabalhadores, consulte [Pools de trabalhadores](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md).

## Maneiras de agilizar

Você pode acelerar um cenário das seguintes maneiras:

* **Usar trabalhadores paralelos:** Este é o fluxo normal, descrito em [Como os cenários compartilham trabalhadores](#how-scenarios-share-workers). Todo trabalhador livre passa a próxima mensagem.
* **Deixe o processamento sequencial desativado:** Um cenário pode então usar quantos trabalhadores estiverem livres. Para obter mais informações, consulte [Processamento sequencial](#sequential-processing).
* **Obter lotes maiores:** processar mais mensagens por chamada ou por execução. Para obter mais informações, consulte [Lote de acordo com um agendamento](#batch-on-a-schedule).
* **Remover ou encurtar as suspensões:** cada suspensão mantém um trabalhador sem fazer nada. Para obter mais informações, consulte [Suspensões](#sleeps).

Para obter mais informações sobre como alterar configurações de cenário, consulte [Definir configurações de cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md).

### Lote de acordo com um agendamento

Quando uma API aceita arquivos em massa de 5, um cenário agendado a cada minuto importa 5 arquivos por execução. A taxa de transferência é o tamanho do lote por intervalo, independentemente do tamanho da pilha.

![Um cenário é executado a cada minuto e importa cinco arquivos por execução](assets/speed-scheduled-batching.gif)

Para obter mais informações sobre o agendamento, consulte [Agendar um cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

## Maneiras de retardar ou controlar um cenário

### Processamento sequencial

Normalmente, os trabalhadores livres recebem as mensagens em paralelo. Um cenário baseado em webhook pode ser executado sequencialmente. Com o [!UICONTROL Processamento sequencial] ativado, o cenário reserva no máximo um trabalhador, para que funcione em uma mensagem por vez, em ordem, mesmo quando muitos trabalhadores estiverem livres. Com 1.000 mensagens na fila, a última aguarda os 999 à frente.

![Uma grade de 1.000 pontos é preenchida um por um para mostrar o processamento sequencial](assets/speed-sequential-processing.gif)

Para obter informações sobre a configuração, consulte [Processamento sequencial](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing) no artigo Definir configurações de cenário.

### Lote sequencial

Um cenário de webhook paralelo pode ser muito rápido para o sistema de destino e um sequencial muito lento. Manter [!UICONTROL Processamento sequencial] ativado, mas permitir que cada execução retire um lote da fila definindo [!UICONTROL Número máximo de ciclos]. O cenário ainda reserva um worker e faz uma chamada de cada vez, e o tamanho do lote define a velocidade. O sistema de destino nunca vê mais de uma chamada de uma vez.

No exemplo a seguir, 20 mensagens levam 10 segundos quando processadas em paralelo com 4 chamadas de uma vez, 16 segundos com lote sequencial de 5 e 40 segundos quando processadas sequencialmente.

![20 mensagens processadas em paralelo, uma de cada vez, e em lotes sequenciais de cinco](assets/speed-sequential-batching.gif)

Para obter informações sobre a configuração, consulte [Número máximo de ciclos](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles) no artigo Definir configurações de cenário.

### Execuções agendadas

As execuções programadas nunca se sobrepõem. Se uma execução ainda estiver em andamento quando a próxima escala chegar, essa escala será ignorada. Nenhuma nova execução é iniciada até que a atual seja concluída e a próxima execução começa na seguinte marca de verificação. Um longo prazo custa intervalos inteiros.

![Uma escala de agendamento é retida enquanto uma execução longa ainda está em execução](assets/speed-scheduled-runs.gif)

Para obter mais informações sobre o agendamento, consulte [Agendar um cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Fila razoável em um armazenamento de dados

Quando o sistema de destino, como um DAM, aceita uma gravação de cada vez, a ordem das gravações é a única maneira de controlar a velocidade. Primeiro a entrar, primeiro a sair faz com que um pequeno projeto espere atrás de todos os ativos de um grande projeto que chegou primeiro. Numa ordem razoável, os dois projetos se revezam.

No exemplo a seguir, o projeto A tem 1.000 ativos e o projeto B tem 10 ativos, com 10 segundos por gravação. Com o primeiro a entrar, o primeiro a sair, o projeto B aguarda cerca de 2,8 horas. Com uma ordem razoável, o projeto B aguarda 3 minutos e 20 segundos e o projeto A é atrasado em 100 segundos.

![Duas barras mostram a ordem das gravações DAM, primeira a entrar primeiro a sair em comparação com ordem razoável](assets/speed-fair-order.gif)

Para criar uma ordem justa, coloque o trabalho em um armazenamento de dados e permita que um cenário sequencial grave o item com a classificação mais baixa a cada vez.

![Um cenário de entrada preenche um repositório de dados classificado, e um dispatcher grava a classificação mais baixa no DAM](assets/speed-fair-queue-pattern.gif)

O padrão usa dois cenários:

* **Cenário de entrada:** um cenário rápido e sequencial que começa com um webhook. Ele grava um registro por ativo no armazenamento de dados. Não faz chamadas DAM e não dorme.
* **Cenário do Dispatcher:** um cenário sequencial agendado e o único cenário que grava no DAM. Em cada ciclo, ele pesquisa registros pendentes classificados por classificação e, em seguida, por chegada, com um limite de 1. Ele marca o registro em andamento, grava-o e marca-o como concluído.

A rodada é a classificação do registro que o dispatcher obteve por último. Um novo projeto começa a partir da rodada atual, então ele se junta à rotação em vez de pular a linha inteira ou seguir atrás dela. Use a seguinte fórmula para calcular a classificação de cada registro:

`rank = max(round, project's last rank) + 1`

Para obter mais informações sobre como criar um armazenamento de dados, consulte [Criar e gerenciar armazenamentos de dados](/help/workfront-fusion/create-scenarios/map-data/data-stores.md). Para obter mais informações sobre como adicionar, pesquisar e atualizar registros em um armazenamento de dados, consulte [Módulos de armazenamento de dados](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md). Para obter mais informações sobre como agendar o cenário do dispatcher, consulte [Agendar um cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Esperas

Use o modo de suspensão somente como último recurso. Um sono é pago em cada mensagem e mantém um trabalhador sem fazer nada.

Em um cenário sequencial, há apenas um worker, então cada sleep atrasa toda a fila. No exemplo a seguir, cada mensagem leva 2 segundos de trabalho e uma suspensão adiciona 3 segundos. Com 1 funcionário, 1.000 mensagens levam 33 minutos sem dormir e 83 minutos com ele.

![Um cenário sequencial com e sem um módulo de suspensão](assets/speed-sleeps-sequential.gif)

Sem o processamento sequencial, os outros trabalhadores continuam. Com os mesmos 4 workers, a fila ainda limpa 2,5 vezes mais lenta, levando 20 minutos e 50 segundos em vez de 8 minutos e 20 segundos. Cada trabalhador dormindo também está indisponível para todos os outros cenários na piscina.

![Um cenário usando vários trabalhadores com e sem um módulo de suspensão](assets/speed-sleeps-not-sequential.gif)

Para obter informações sobre o módulo Hibernar, consulte [Hibernar](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep) no artigo Módulos de ferramentas.

## Maneiras de dividir trabalho ou chamar outros cenários

### Chamar um cenário filho com HTTP

Um cenário pai pode chamar um cenário filho com um módulo [!UICONTROL HTTP]. O cenário filho começa com um webhook personalizado. A espera do pai depende de o filho terminar com um módulo [!UICONTROL resposta do Webhook]:

* **O filho não tem um módulo de resposta do Webhook:** O webhook responde `200 Accepted` de uma vez. O cenário pai continua sem um resultado enquanto o cenário filho é executado por conta própria.
* **O filho termina com um módulo de resposta do Webhook:** O módulo [!UICONTROL HTTP] do pai aguarda e obtém o resultado do filho. O pai aguarda até 5 minutos. Depois disso, geralmente porque nenhum trabalhador estava livre, ele obtém `200 Accepted` e nenhum resultado.

A espera é a espera da fila da criança mais o tempo de execução da criança, até 5 minutos.

![Um cenário pai chama um cenário filho com e sem um módulo de resposta do Webhook](assets/speed-http-to-child-webhook.gif)

Para obter mais informações sobre como criar um webhook personalizado e adicionar um módulo de resposta do Webhook, consulte [Webhooks](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md). Para obter mais informações sobre como configurar o módulo HTTP, consulte [módulos HTTP](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md). Para obter mais informações sobre o tempo limite de resposta do webhook de 5 minutos, consulte [Medidas de proteção de desempenho do Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks).

### Corrente: esperar ou disparar e esquecer

O conector [!UICONTROL Cadeia] chama um cenário filho. Por padrão, o cenário pai aguarda e obtém a saída do filho, e a espera não conta para o tempo limite de 40 minutos do pai. Com [!UICONTROL Acionar e Ignorar], o pai continua de uma só vez, mas nunca sabe se o filho executou, teve êxito ou falhou. [!UICONTROL Disparar e Ignorar] está desativado por padrão.

O cenário filho deve alcançar a resposta [!UICONTROL Return para o módulo pai] em cada rota. Caso contrário, o pai espera para sempre.

No exemplo a seguir, a execução pai leva 30 segundos quando espera pelo filho e retorna a saída, e 10 segundos com [!UICONTROL Acionar e Ignorar] e nenhuma saída.

![Um cenário pai aguardando um cenário filho em comparação com disparar e esquecer](assets/speed-chain-connector.gif)

Para obter mais informações sobre como os cenários encadeados funcionam, consulte [Encadear vários cenários juntos](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md). Para obter mais informações sobre como configurar os módulos de Cadeia, consulte [módulos de Cadeia](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md). Para obter mais informações sobre tempos limite de cenário, consulte [Medidas de proteção de desempenho do Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios).

### Iterador e agregador

Um iterador transforma uma matriz em pacotes separados. Os módulos depois dele são executados uma vez por pacote, um após o outro, na mesma execução no mesmo worker. Um agregador reúne os pacotes de volta em um, de modo que 8 chamadas se tornem 1 chamada em massa ou 1 arquivo.

No exemplo a seguir, 8 itens levam 16 segundos com uma chamada por item e 5 segundos com uma chamada em massa.

![Oito itens tratados com uma chamada por item e com um agregador e uma chamada em massa](assets/speed-iterator-and-aggregator.gif)

Para obter mais informações, consulte [Módulo iterador](/help/workfront-fusion/references/modules/iterator-module.md) e [Módulo agregador](/help/workfront-fusion/references/modules/aggregator-module.md).

### Difundir para cenários secundários

Um iterador sozinho manipula itens um de cada vez. Em vez disso, envie cada item para um cenário filho, com [!UICONTROL Cadeia] definida como [!UICONTROL Acionar e Ignorar] ou com uma chamada HTTP para um webhook. Trabalhadores livres, em seguida, administrar as crianças em paralelo. Aguardar cada filho torna o processo sequencial novamente.

No exemplo a seguir, 20 itens levam 10 segundos cada. Um iterador em uma execução leva 3 minutos e 20 segundos. Disparar e esquecer com 4 trabalhadores livres leva 51 segundos. Aguardar cada criança leva 3 minutos e 25 segundos.

![20 itens tratados por um iterador em uma execução, expandidos para cenários filho e aguardando cada filho](assets/speed-fan-out.gif)

Para obter mais informações sobre como configurar os módulos Chain e HTTP, consulte [módulos Chain](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md) e [módulos HTTP](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md).

### Prioridade do Webhook

Todos os cenários em um pool compartilham uma fila. Quando muitas automações competem por funcionários, uma mensagem importante pode esperar atrás de outras. Dê uma prioridade mais alta ao webhook e os trabalhadores livres aceitem suas mensagens primeiro. Uma execução em andamento não é interrompida. Você definiu a prioridade na coluna [!UICONTROL Prioridade] na página [!UICONTROL Webhooks]. Administradores de equipe, administradores de organização e proprietários de organização podem alterá-lo.

No exemplo a seguir, um worker é gratuito e seis mensagens do webhook A são enfileiradas quando uma mensagem importante do webhook B chegar. Cada mensagem leva 4 segundos. Com a mesma prioridade, B aguarda 23 segundos. Com alta prioridade, B aguarda 3 segundos.

![Um trabalhador recebe mensagens de dois webhooks com a mesma prioridade e com o webhook B em alta prioridade](assets/speed-webhook-priority.gif)

Para obter mais informações sobre como definir a prioridade de um webhook, consulte [Definir a prioridade de um webhook](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority) no artigo Editar webhooks.

## Resumo do que define a velocidade

| Abordagem | O que faz | Velocidade |
| --- | --- | --- |
| Trabalhadores paralelos | Os cenários compartilham um pool de trabalhadores e uma fila, e cada trabalhador livre recebe a próxima mensagem. Uma suspensão mantém um trabalhador ocupado, por isso é contado como tempo por mensagem. | Mensagens por segundo ≈ trabalhadores livres ÷ tempo por mensagem |
| Processamento sequencial | Reserva no máximo um trabalhador para que as mensagens sejam executadas uma de cada vez, em ordem. | Mensagens por segundo = 1 ÷ (trabalho + suspensão) |
| Lote sequencial | Mantém um trabalhador e uma chamada por vez, mas pega um lote por execução. | Mensagens por segundo = tamanho do lote ÷ tempo por execução |
| Agendamento em lote | A pilha pode ser de qualquer tamanho. A velocidade é definida pela quantidade de itens necessários para uma execução e pela frequência com que ela começa. | Itens por minuto = tamanho do lote ÷ intervalo |
| Execuções agendadas | As execuções nunca se sobrepõem. Uma marca de verificação que chega durante uma execução é ignorada. | Somente uma execução por vez |
| Destino de thread único | A ordem é a única alavanca. Um armazenamento de dados e um dispatcher sequencial ocupam a classificação mais baixa primeiro. | classificação = max(rodada, última classificação do projeto) + 1 |
| HTTP para um webhook filho | O pai aguarda a resposta do filho, até 5 minutos, somente se o filho tiver um módulo de resposta do Webhook. | Espera pai = espera da fila filho + tempo de execução filho, até 5 minutos |
| Vincular | Aguardando retorna a saída do filho. Acionar e Ignorar libera o pai de uma só vez, mas oculta o resultado do filho. | Execução pai = próprio trabalho + execução filho (espera) ou próprio trabalho (disparar e esquecer) |
| Iterador e agregador | Um iterador executa os próximos módulos uma vez por item. Um agregador transforma muitos pacotes em uma chamada ou arquivo. | Chamadas = itens (iterador) ou 1 (com agregador) |
| Fan-out | Envia cada item a um cenário filho sem esperar. | Tempo ≈ itens × tempo por item ÷ trabalhadores livres |
| Prioridade do Webhook | Os webhooks de prioridade mais alta são manipulados primeiro. | Prioridade mais alta, tirada primeiro |
| Esperas | Pago em cada mensagem, e o trabalhador não faz nada. | Tempo por mensagem = trabalho + suspensão |
