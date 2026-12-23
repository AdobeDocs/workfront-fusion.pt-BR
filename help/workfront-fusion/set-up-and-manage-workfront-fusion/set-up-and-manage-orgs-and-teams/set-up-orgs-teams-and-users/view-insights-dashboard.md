---
title: Exibir o painel de Insights de uma organização
description: Os administradores do Fusion podem visualizar um painel que mostra as métricas de execução de uma organização.
author: Becky
feature: Workfront Fusion
exl-id: 8f80f86a-69e5-48a1-9812-87322a4959a6
TQID: 'https://experienceleague.adobe.com/tBZCbpImQxY42gOE8e04aQwCJC8EKgrDTIAt6Sw1KaU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: b0a524e2094c407d6696011564ca1cba77f871ad
workflow-type: tm+mt
source-wordcount: '2127'
ht-degree: 2%
---
# Exibir o painel de Insights de uma organização

O Painel do Fusion Insights permite ver rapidamente quais cenários estão sendo mais executados, onde os atrasos estão ocorrendo e com que eficiência seus pools de trabalhadores estão operando. Isso proporciona visibilidade em tempo real dos volumes de execução, profundidade da fila, utilização do pool e desempenho em nível de cenário.

Insights é a página de aterrissagem padrão do Workfront Fusion. Ao abrir o Workfront Fusion, você obtém Insights. Você ainda pode alcançar todas as outras áreas na navegação à esquerda.

<!-- BECKY CHECK ME: The request says Insights is the landing page for all Fusion users. The Access requirements table below says you must be a Workfront Fusion administrator for your organization. Confirm what access requirements should say now, and confirm that the widgets and the Performance widget access rules in this article are unchanged for users who are not administrators. -->

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront</td> 
   <td> <p>Adobe Workfront Workflow Ultimate e Adobe Workfront Automation and Integration Ultimate</p><p>Workfront Ultimate</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Licenças do Adobe Workfront</td> 
   <td> <p>Padrão</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Configurações de nível de acesso</td> 
   <td> 
     <p>Você deve ser um administrador do Workfront Fusion para sua organização.</p>
   </td> 
  </tr> 
 </tbody> 
</table>

Para obter mais detalhes sobre as informações desta tabela, consulte [Requisitos de acesso na documentação](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Componentes do painel do Insights

>[!NOTE]
>
>As métricas são mostradas pelo pool de trabalhadores. Para exibir um pool de trabalhadores diferente, clique no campo Pool próximo ao canto superior esquerdo do painel e selecione o pool para o qual deseja exibir métricas.

<!--

>[!NOTE]
>
>Organizations can request provisioning for one additional worker pool (for a total of 2).

-->

No painel do Fusion Insights, é possível ver as métricas nas seguintes áreas.

### Logs de execuções com falha

* **Logs de Execuções com Falha**
Essa tabela lista cada execução de cenário de falha ou aviso em sua organização para que você possa encontrar e solucionar problemas sem sair do painel.

### Operações

* **Operações da Organização**
Este gráfico permite exibir o número de operações usadas em sua organização. Você pode selecionar equipes ou cenários específicos e exibir operações na última semana, mês ou ano.
* **Operações por Conector**
Este gráfico de rosca mostra quais conectores executam a maioria das operações de sua organização na última semana, mês ou ano. Os oito principais conectores são listados individualmente, e o restante é agrupado como **Outros**.

  Para ver os detalhes de um conector, passe o mouse sobre a seção do gráfico. Uma janela mostra o nome do conector, o número de operações e sua participação no total de operações.
* **Operações por equipe**
Esta lista classificada mostra as equipes que executaram mais operações na última semana, mês ou ano, com a parte de cada equipe do total. Para filtrar os outros widgets por uma equipe, incluindo o widget **Filas de webhook**, clique na equipe.
* **Principais cenários por operações**
Este gráfico permite exibir quais cenários estão usando mais operações. Você pode selecionar equipes específicas ou exibir dados do último dia, semana ou mês.
* **Armazenamento de dados**
Este widget mostra o quão cheios os armazenamentos de dados de sua equipe estão, para que você possa detectar uma loja que está prestes a ficar sem espaço.

  * O widget lista os armazenamentos de dados da equipe selecionada, o maior primeiro, com os vazios por último. Cada linha mostra o nome do armazenamento. Para abrir a loja, clique no nome.
  * Cada barra mostra quanto da própria capacidade do armazenamento é usada, rotulada `size / max size`. A cor da barra mostra o quão cheia está a loja:

    * Azul: A loja está em um nível normal.
    * Laranja, com uma medalha **[!UICONTROL Alta]**: o armazenamento está em 50% ou mais de sua capacidade.
    * Vermelho, com um selo **[!UICONTROL Limite próximo]**: o armazenamento está em 80% ou mais de sua capacidade.

  * O canto superior direito do widget mostra quanto armazenamento a equipe alocou em todos os seus armazenamentos de dados, em comparação com o limite de armazenamento da equipe. Por exemplo, &quot;70 MB de 500 MB alocados&quot;. Se a equipe não tiver limite, o widget mostrará apenas a quantidade alocada, por exemplo &quot;70 MB alocados&quot;.
  * O widget mostra os armazenamentos de dados de uma equipe por vez. Para escolher a equipe, use o seletor de equipes no cabeçalho Recursos. Quando você clica em uma equipe no widget **Operações por equipe**, essa equipe também é selecionada neste widget.
  * A lista carrega mais armazenamentos de dados à medida que você rola a tela. Se a equipe não tiver armazenamentos de dados, o widget exibirá &quot;Ainda não há armazenamentos de dados&quot;. Se não for possível carregar o widget, ele exibirá &quot;Não foi possível carregar o armazenamento do armazenamento de dados&quot;. Para atualizar o widget, clique em **[!UICONTROL Atualizar]**.

  <!-- BECKY CHECK ME: The request refers to "the team picker in the Resources header", but this article does not describe a Resources section or header. Confirm the exact name and location of that header and picker in the live UI. Also confirm whether the Refresh button in the request is the widget's own Refresh button or the page-level Refresh button described under "Refresh the Insights dashboard", and whether "the top-right corner" is the top-right corner of the widget. -->

>[!NOTE]
>
>O período selecionado na parte superior das seções Operações se aplica a todas as métricas dessa seção.

### Recursos

>[!NOTE]
>
>O widget mostra os webhooks de uma equipe por vez. Para escolher a equipe, use o seletor de equipes no cabeçalho Recursos. Quando você clica em uma equipe no widget **Operações por equipe**, essa equipe também é selecionada neste widget.

* **Filas de Webhook**
Este widget mostra quais dos seus webhooks têm eventos aguardando para serem processados, para que você possa detectar uma lista de pendências antes que os eventos sejam atrasados ou perdidos.

  * O widget lista somente os webhooks que têm uma fila, maior primeiro. Cada linha mostra o nome do cenário, com o nome do webhook abaixo. Para abrir o cenário ou webhook, clique no nome.
  * Cada barra mostra o compartilhamento da fila do limite da sua organização, rotulado como `queued / limit – percent`. A cor da barra mostra o quão cheia está a fila:

    * Azul: a fila está em um nível normal.
    * Laranja, com um emblema **[!UICONTROL Alto]**: a fila está em 50% ou mais do limite.
    * Vermelho, com um selo **[!UICONTROL Limite próximo]**: a fila está em 80% ou mais do limite.

  * Um símbolo **[!UICONTROL Desabilitado]** significa que os eventos estão aguardando, mas nada os está processando.
  * A lista carrega mais webhooks à medida que você rolar. Se nenhum evento estiver aguardando, o widget exibirá &quot;Nenhum evento na fila&quot;. Se o widget não puder ser carregado, ele exibirá &quot;Não foi possível carregar as filas de webhook&quot;.

<!--

* **Executions waiting to be processed**
   This chart shows the number of executions waiting to be processed (also known as the execution backlog) at a given point in time. 

   A high number of executions waiting to be processed may affect performance in your Fusion instance. You will receive a notification if your execution backlog reaches 5000 executions. We recommend identifying responsible scenarios and modifying or disabling them. If the high execution backlog persists, the Fusion team will protect the performance of your Fusion instance by disabling the responsible scenarios.
* **Pool Utilization**
   This chart shows worker pool utilization over time. If this chart routinely shows worker pool utilization, you may want to assign some scenarios to another pool.

   If a pool is nearing 100% utilization, other resources that use the same pool may be delayed or disrupted. If this occurs, we recommend reassigning a high-usage scenario to another worker pool, or modifying existing scenarios to be less resource intensive.
* **Executions per scenario**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify which scenarios may be causing an execution backlog or high worker pool utilization. 
* **Duration of executions**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify scenarios that are taking longer than usual, including those affected by issues with a connected app or service.

-->

## Exibir o Painel do Fusion Insights

Você pode abrir o Painel do Fusion Insights a partir da navegação à esquerda para exibir as métricas de execução de toda a organização ou abri-lo a partir de um cenário para ver o widget **[!UICONTROL Operações da Organização]** já filtrado para esse cenário e sua equipe.

### Exibir o Painel do Fusion Insights para toda a organização

1. No Fusion, clique em **Insights** na navegação à esquerda.

   O Painel é aberto. O Insights também é aberto automaticamente ao abrir o Workfront Fusion.

1. Para visualizar dados de um momento específico, passe o mouse sobre um painel e ajuste o cursor para estar sobre o momento que deseja visualizar.

   Uma linha aparece sobre esse ponto no tempo em todos os gráficos, e uma janela mostrando dados para esse tempo aparece em cada gráfico.
1. Para exibir dados de um cenário específico no gráfico Execuções por cenário ou no gráfico Duração de execuções, clique em uma barra da cor do cenário para o qual deseja exibir dados. Para retornar à visualização que mostra todos os cenários, clique no gráfico novamente.
1. Para ir para um cenário específico mostrado no gráfico Execuções por cenário ou no gráfico Duração de execuções, clique com o botão direito do mouse em uma barra da cor do cenário e selecione **Abrir cenário em nova guia**.
1. Para expandir um gráfico, clique no ícone **Expandir** ![Ícone Expandir](assets/expand-icon.png) no canto superior direito desse gráfico.
1. Para alterar o intervalo de tempo do painel, abra o campo Intervalo de tempo no canto superior direito do painel e selecione um novo intervalo de tempo. O período mais longo disponível é de 24 horas e o mais curto é de 15 minutos.
1. Para atualizar os gráficos, clique no ícone Atualizar próximo ao canto superior direito do painel.
1. Para exibir um pool de trabalhadores diferente, clique no campo Pool próximo ao canto superior esquerdo do painel e selecione o pool que deseja exibir.

### Abrir o painel de Insights em um cenário

Você pode abrir o painel de Insights com o widget **[!UICONTROL Operações da Organização]** filtrado para um cenário e uma equipe específicos.

Para acessar a página de Insights a partir de um cenário:

1. Abra a página de detalhes do cenário:

   1. Clique na guia **[!UICONTROL Cenário]** no painel esquerdo e, em seguida, clique no cenário sobre o qual deseja obter detalhes.

      Ou

      Se você estiver trabalhando no cenário no editor de cenários, clique na seta para a esquerda ![Sair da seta de edição](assets/exit-editing-arrow.png) próximo ao canto superior esquerdo da janela.
1. Clique na guia **Relatórios** próxima à parte superior da página.

   O widget **[!UICONTROL Operações da Organização]** abre filtrado para esse cenário e equipe, e a página rola até o widget.
   Se você tiver removido o widget da página, será exibido um aviso com o botão **[!UICONTROL Adicionar widget]**.

## Personalizar o painel de Insights

Você pode escolher quais widgets serão exibidos no painel Insights e em que ordem.

### Adicionar, remover ou reordenar widgets

1. Na navegação à esquerda, clique em **Insights** ![Ícone de Insights](assets/insights-icon.png).
1. Clique em **[!UICONTROL Personalizar]** no cabeçalho do Insights.

   Um painel lateral se abre. Ele lista cada widget como um cartão que mostra uma visualização, o nome do widget e uma descrição.

1. Para mostrar ou ocultar um widget, clique no respectivo cartão ou clique no botão **[!UICONTROL Adicionar widget]** ou **[!UICONTROL Remover widget]** no cartão.

   Os widgets exibidos têm uma marca de seleção.
1. Para reordenar widgets, arraste um cartão de widget para uma nova posição no painel.

   Um espaço reservado tracejado e uma barra suspensa mostram onde o cartão será direcionado.

Os widgets adicionados em versões posteriores aparecem automaticamente no painel.

Se você remover todos os widgets, a página exibirá a mensagem &quot;Nenhum widget nesta página&quot;.

### Alterar o plano de fundo

A parte superior do painel Insights, que mostra &quot;Bem-vindo ao Adobe Workfront Fusion&quot; seguido do seu nome, pode usar um dos oito planos de fundo de gradiente.

1. Na navegação à esquerda, clique em **Insights** ![Ícone de Insights](assets/insights-icon.png).
1. Clique em **[!UICONTROL Personalizar]** no canto superior direito da tela.
1. Na seção **[!UICONTROL Plano de Fundo]**, selecione o bloco do plano de fundo desejado.

   O histórico muda imediatamente.

Seu plano de fundo é salvo no perfil, para que ele o siga pelas sessões e dispositivos. Cada usuário define seu próprio plano de fundo, e sua escolha não altera o plano de fundo que outros usuários veem.

## Atualizar o painel de Insights

Para recarregar os dados de cada widget, clique no ícone **[!UICONTROL Atualizar]** ![Atualizar ícone](assets/refresh-icon.png) ao lado de **[!UICONTROL Personalizar]**.

* Cada widget mantém seus filtros.
* O botão **[!UICONTROL Atualizar]** mostra um estado pendente até que todos os widgets terminem de ser carregados.
* Os gráficos mantêm o gráfico anterior sob um controle giratório de carregamento, e o Log de execuções esmaece sua tabela sob um controle giratório enquanto os dados são recarregados.
* Se uma atualização falhar, os widgets manterão seus últimos dados bons.

## Faça o tour do Insights

Na primeira vez que você abrir o painel Insights, uma caixa de diálogo de boas-vindas oferecerá a opção de iniciar um tour ou ignorá-lo. Como o Insights agora é a primeira página que é aberta no Workfront Fusion, essa geralmente é a primeira página que você vê.

O tour destaca cada widget, em sua ordem salva, bem como o botão e o painel **[!UICONTROL Personalizar]**, incluindo os blocos de plano de fundo, o botão **[!UICONTROL Atualizar]** e o botão **[!UICONTROL Reproduzir tour]** na barra de título.

Para reiniciar o tour a qualquer momento, clique no ícone de informações do tour ![ícone de informações](assets/insights-tour-information.png) na barra de título.

O tour não começa quando você abre o painel de Insights a partir de um link em um cenário. Para obter mais informações, consulte [Abrir o painel de Insights de um cenário](#open-the-insights-dashboard-from-a-scenario) neste artigo.

## Pesquisar cenários e equipes por ID

Nos widgets **[!UICONTROL Operações da Organização]** e **[!UICONTROL Principais Cenários por Operações]**, os campos **[!UICONTROL Cenário]** e **[!UICONTROL Equipe]** correspondem na ID e no nome. Cada opção mostra sua ID sob o nome, por exemplo &quot;ID 123&quot;.

* As listas carregam os primeiros 500 cenários e as primeiras 200 equipes. Se você inserir uma ID que não esteja na lista carregada, o Fusion a pesquisará automaticamente após um pequeno atraso.
* Se você limpar um cenário, a equipe que foi preenchida automaticamente para esse cenário também é limpa.

>[!NOTE]
>
>O filtro de cenário no Log de Execuções não corresponde na ID.

## Usar modo escuro

O painel Insights e seus widgets seguem automaticamente sua configuração de modo escuro. Quando você altera a configuração, a página é atualizada imediatamente, sem recarregar, e mantém seu estado atual. O modo de luz não é alterado.

## Acesso ao widget de desempenho

O widget **[!UICONTROL Desempenho]** é mostrado apenas para usuários que têm uma das seguintes permissões:

* Organização Editar na organização ativa
* Exibição da organização na página de administração

O widget está oculto na página e no painel **[!UICONTROL Personalizar]** para outros usuários. Se um usuário receber acesso posteriormente, o widget retornará em sua posição salva. Abrir o URL do Insights diretamente não ignora essa verificação.

## Filtrar e filtrar execuções no Log de execução

Use o Log de execução para localizar execuções de cenário que falharam ou retornaram um aviso em sua organização e reativar todos os cenários que foram desativados automaticamente após falhas repetidas.

1. No Log de execução, filtre as execuções por qualquer um dos seguintes itens:

   * [!UICONTROL Equipe]
   * [!UICONTROL Cenário]
   * [!UICONTROL Tipo de execução]
   * [!UICONTROL Intervalo de datas]
   * [!UICONTROL Estado de desativação]
   * [!UICONTROL Mensagem de erro]

   Para a maioria dos filtros, é possível optar por corresponder apenas aos valores selecionados ou a tudo, exceto eles.

1. Clique em uma execução para exibir mais detalhes sobre o erro.
1. Para obter uma explicação em linguagem simples de um erro, passe o mouse sobre a execução com falha e clique em **[!UICONTROL Explicar]**. Para obter mais informações, consulte [Explicar um erro de cenário com IA](/help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md).
1. Para reativar um ou mais cenários que foram desativados automaticamente após falhas repetidas, selecione as execuções e clique em **Ativar**.

   >[!NOTE]
   >
   >Antes de reativar um cenário, investigue a causa das falhas, como credenciais expiradas ou um problema de conector, para que o cenário não falhe imediatamente novamente.
