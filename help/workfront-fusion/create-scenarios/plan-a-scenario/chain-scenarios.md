---
title: Encadear vários cenários em conjunto
description: É possível encadear cenários, permitindo que um cenário acione outro e retornando a saída de dados pelo segundo cenário para o primeiro.
author: Becky
feature: Workfront Fusion
exl-id: def8d4c1-fc20-4b93-b1fd-be2f60300464
TQID: 'https://experienceleague.adobe.com/ypbKUSaT72N2r75oYX9tZsJaj6H39cUCumApjMw69j0'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '1780'
ht-degree: 8%
---
# Encadear vários cenários juntos

>[!IMPORTANT]
>
>Esse recurso está no Beta e não é recomendado para fluxos de trabalho de produção de missão crítica. Como um recurso do Beta, o comportamento pode mudar e os casos de borda podem não ser totalmente tratados.
>
>Para integrações estáveis, considere acionar um segundo cenário por meio de um webhook usando um módulo de Solicitação HTTP — esse padrão usa primitivos totalmente compatíveis e fornece a cada cenário um controle de execução independente.
>
>Se você optar por usar cenários encadeados, revise cuidadosamente as orientações e restrições de design neste artigo, especialmente a seção [Práticas recomendadas](#best-practices).

É possível encadear cenários, permitindo que um cenário acione outro e retornando a saída de dados pelo segundo cenário para o primeiro. Isso permite a criação de cenários mais modulares, em que você não precisa duplicar seções de cenário em vários cenários.

Você pode chamar vários cenários filho de um cenário pai e chamar um cenário filho de vários cenários pai. Você também pode aninhar cenários filhos, chamando um do outro.

Quando um cenário pai está aguardando que um cenário filho retorne dados, esse tempo não é contabilizado em relação ao tempo limite do cenário pai. Por exemplo, um cenário pai chama cinco cenários filhos, cada um leva 10 minutos para ser executado, para um total de 50 minutos. Os módulos no próprio cenário pai levam 15 minutos para serem executados. O cenário principal não atinge o tempo limite, mesmo que um total de 65 minutos tenha passado, o que está acima do tempo limite de 40 minutos.

Para obter mais informações sobre as medidas de proteção de desempenho do Fusion, incluindo tempos limite, consulte [Medidas de proteção de desempenho do Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md).

Para obter informações sobre como usar cenários encadeados para acelerar o processamento, incluindo disparar e esquecer e fan-out, consulte [Cadeia: aguardar ou disparar e esquecer](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#chain-wait-or-fire-and-forget) e [Dividir para cenários filhos](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#fan-out-to-child-scenarios) no artigo Acelerar cenários.

Para obter instruções sobre como configurar módulos de Cadeia, consulte [Módulos de Cadeia](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md).

Para obter instruções sobre como selecionar módulos existentes em um cenário e movê-los para um novo cenário filho, consulte [Mover módulos para uma cadeia](/help/workfront-fusion/manage-scenarios/move-modules-to-a-chain.md).

## Cenários pai e filho

* O cenário **pai** chama outro cenário, usando o módulo **Cadeia** > **Chamar um cenário filho**. Ele recebe a saída do cenário filho, que pode ser processada em módulos de cenário posteriores.
* O cenário **filho** é chamado pelo cenário pai. Seu módulo de acionamento recebe dados do cenário principal e retorna a saída para o cenário principal.

O cenário pai requer uma resposta do cenário filho. No momento, não há suporte para cenários secundários que não retornam dados.

## Estruturas de dados em cenários encadeados

O Workfront Fusion usa estruturas de dados para transferir informações do cenário principal para o cenário secundário. A estrutura de dados é configurada no cenário filho. Quando o cenário filho é selecionado no cenário pai, os campos da estrutura de dados usada como entrada do cenário filho aparecem no cenário pai. Você pode mapear valores para esses campos, que são passados para o cenário filho quando ele é acionado.

Para obter informações sobre os módulos a serem configurados nos cenários pai e filho, consulte [Módulos de cadeia](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md).

Para obter informações sobre estruturas de dados, consulte [Estruturas de dados](/help/workfront-fusion/references/mapping-panel/data-types/data-structures.md).

## Fluxo de dados

1. Os dados fluem pelo cenário principal.
1. Os dados atingem o módulo Chamar um cenário filho. Os dados são mapeados para os campos no módulo Chamar um cenário filho, que correspondem aos campos na estrutura de dados usada no módulo de acionador do cenário filho.
1. Os dados do cenário Chamar um filho são passados para o cenário filho.
1. O cenário filho processa dados e executa ações.
1. O cenário filho termina com a resposta de Retorno ao módulo pai.
1. A saída da resposta de Retorno para o módulo pai é passada para o cenário pai.
1. A saída do cenário Chamar um filho é a saída do cenário filho. Essa saída pode ser processada posteriormente no cenário principal.

## Casos de uso

Considere os seguintes exemplos de casos de uso para cenários de encadeamento:

* **Lógica reutilizável**: você pode encadear cenários para ações repetidas usadas em vários cenários. Por exemplo, se houver vários cenários que arquivam conteúdo, você poderá criar um único cenário filho chamado &quot;Arquivar conteúdo&quot;, que poderá ser usado como um cenário filho para qualquer fluxo de trabalho que arquive conteúdo.

* **Tratamento de erros**: é comum que as organizações tenham as mesmas ações de tratamento de erros em vários cenários, como uma rota de tratamento de erros que envia um log de erros para um armazenamento de dados e cria uma notificação do Slack. Você pode criar um cenário filho com essas ações e encadear esse cenário nas rotas de tratamento de erros em vários cenários.

* **Tempo de extensão**: você pode usar o encadeamento para operações em lotes grandes em que o tempo total de processamento excederia o limite de execução de 40 minutos de um único cenário. No entanto, trate esse padrão com cuidado: um cenário principal que é vinculado a vários cenários secundários de longa duração não tem limite de tempo limite geral. Se qualquer cenário filho travar ou ocorrer um problema de plataforma, o pai aguardará indefinidamente sem encontrar um erro.

  Antes de usar encadeamento para estender o tempo de execução, considere se o tamanho do lote pode ser reduzido, a frequência aumentada ou o design reestruturado para evitar longas cadeias sequenciais. Consulte [Práticas recomendadas](#best-practices) abaixo.

* **Substituir iteradores** Substituir iteradores por cenários filho pode reduzir o uso de memória, como em operações complexas em uma iteração que causa erro de falta de memória. Você pode criar um cenário separado para a operação complexa e substituir o iterador por um módulo de cenário Chamar um filho

* **Procurar e criar um registro**: por exemplo, você pode criar um cenário que procure um usuário. Se existirem, o cenário os adicionará como aprovador com acesso que eles precisam revisar e aprovar. Se não existirem, o cenário criará uma solicitação para o administrador integrar um novo usuário.

## Exibição do histórico de execução para cenários encadeados

Você pode exibir o histórico de execução de cenários encadeados ao exibir o histórico de cada cenário incluído na cadeia. Por exemplo, o histórico de execução do cenário principal incluiria informações sobre módulos e dados processados diretamente no cenário principal. Para exibir o histórico de execução de módulos e dados processados em um cenário filho, abra o cenário filho e exiba o histórico de execução.

Recomendamos usar o botão **Ir para o cenário filho** no módulo Chamar um cenário filho para ir rapidamente para o cenário filho, onde você pode visualizar seu histórico de execução. O cenário filho é aberto em outra janela do navegador, permitindo que você veja cenários pai e filho ao mesmo tempo.

![Ir para o botão de cenário filho](assets/go-to-the-child-button.png)

## Erros e execuções incompletas

### Tratamento de erros

Se ocorrer um erro no cenário filho, isso poderá afetar a transferência de dados de volta para o pai.

Recomendamos configurar o tratamento de erros no cenário filho para garantir que, se algo der errado, o cenário pai não fique parado aguardando a resposta do cenário filho.

## Práticas recomendadas

Considere as práticas recomendadas a seguir ao encadear um cenário.

### Evitar recursão ao encadear cenários

A recursão ocorre quando um cenário aciona uma nova execução de si mesmo, que aciona uma nova execução, e assim por diante em um loop infinito.

A recursão pode causar problemas de desempenho tanto para a organização responsável pelo cenário recursivo quanto para outras organizações.

Ao encadear cenários, siga estas práticas para evitar recursão:

* Verifique se **os cenários filho não podem disparar o cenário pai**. Por exemplo, se um cenário principal for acionado quando uma solicitação for criada, verifique se os cenários secundários não criam solicitações.
* Certifique-se de que **os cenários filho não façam chamadas entre si**. Por exemplo, se o cenário-filho A chamar o cenário-filho B, certifique-se de que o cenário-filho B não chame o cenário-filho A.
* Verifique se **um cenário não pode chamar a si mesmo**. Por exemplo, um cenário é acionado quando uma tarefa é criada e esse cenário cria duas tarefas. As tarefas recém-criadas acionam o cenário novamente, criando quatro novas tarefas. Toda vez que uma tarefa é criada, o cenário é acionado, e toda vez que o cenário é executado, o número de tarefas dobra. O número de tarefas aumenta exponencialmente.

>[!IMPORTANT]
>
>* **Quando um cenário está causando recursão, ele é desativado pela equipe de engenharia do Fusion para evitar mais problemas de desempenho.**
>* Como a recursão é resultado do próprio design do cenário, é preciso projetar os cenários de forma que eles não incluam ações que acionem o próprio cenário.
>* Você pode exibir um diagrama dos relacionamentos entre cenários pai e filho.
>   Para obter instruções, consulte [Exibir relações de cenário encadeadas](/help/workfront-fusion/manage-scenarios/view-chained-scenario-relationships.md).

### Use o tratamento de erros para garantir uma resposta

Como o cenário pai está aguardando uma resposta do cenário filho antes de poder continuar, você deve garantir que o cenário filho seja criado para que ele forneça uma resposta mesmo se encontrar um erro.

### Não use a configuração &quot;Confirmar Acionador Último (CTL)&quot;

Não recomendamos usar a configuração de cenário &quot;Confirmar acionador por último (CTL)&quot; com cenários encadeados. Se você precisar de comportamento de repetição em um cenário que usa encadeamento, implemente-o explicitamente usando uma rota de tratamento de erros com uma contagem máxima de repetição definida.

### Limitar profundidade de aninhamento

Limitar redes de cenário encadeadas a dois níveis de profundidade (pai → filho). Cenários aninhados com três ou mais níveis de profundidade (pai → filho → neto) aumentam significativamente a complexidade, reduzem a observabilidade e dificultam o diagnóstico de falhas sem suporte de engenharia.

Se o design exigir um aninhamento mais profundo, documente o mapa de cadeia completo e certifique-se de que o monitoramento esteja em vigor antes de implantar na produção.

### Use Fogo e esqueça com cuidado

Quando **Acionar e Ignorar** está habilitado no módulo Chamar um cenário filho, o cenário pai despacha o filho e continua imediatamente sem esperar uma resposta. O pai não tem visibilidade sobre se o cenário filho foi executado, bem-sucedido ou falhou.

Use Acionar e esquecer somente quando:

* O cenário filho executa registros, notificações ou gravações de auditoria que não afetam a lógica do cenário pai
* Você tem um monitoramento independente em vigor para detectar falhas secundárias silenciosas

Não use Acionar e esquecer quando:

* O cenário filho executa gravações das quais o pai depende
* Você precisa saber se o cenário filho teve êxito antes que o pai continue
* O workflow é transacional ou requer garantias de processamento de exatamente uma vez

### Evite chamar cenários filho dentro de iteradores em alto volume

Colocar um módulo Chamar cenário filho em um BasicFeeder ou outro iterador despacha um cenário filho para cada item processado. No alto número de itens (centenas ou mais por execução), isso gera uma sobrecarga significativa de despacho e aumenta a exposição a problemas de confiabilidade da plataforma.

Antes de usar este padrão:

* Considere se a lógica do cenário filho pode ser embutida diretamente no cenário pai como módulos
* Pré-calcular quaisquer pesquisas que retornam o mesmo valor para cada iteração fora do iterador, em vez de despachar uma chamada em cadeia por item
* Confirme a contagem máxima de itens realista e analise com o administrador antes de implantar na produção

