---
title: Adicionar um módulo Roteador e configurar rotas
description: O módulo de Roteador permite ramificar seu fluxo em várias rotas e processar os dados em cada rota de forma diferente. Depois que um módulo de roteador recebe um pacote, ele o encaminha para cada rota conectada na ordem em que as rotas foram anexadas ao módulo de roteador.
author: Becky
feature: Workfront Fusion
exl-id: 8344cde4-df3e-4b72-9d10-46ff4b186400
TQID: 'https://experienceleague.adobe.com/ZKrvE8zGuVmfPCTMx7LZHw979aPLo89lARWejMCSETs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 4b14a6cb125a94f7ba571202caf3004cd28b32f0
workflow-type: tm+mt
source-wordcount: '1882'
ht-degree: 6%
---
# Adicionar um módulo Roteador e configurar rotas

O módulo de Roteador permite ramificar seu cenário em várias rotas e processar os dados em cada rota de forma diferente. Quando um módulo de roteador recebe um pacote, ele o encaminha para cada rota conectada na ordem em que as rotas foram anexadas ao módulo de roteador.

As rotas são processadas sequencialmente, não em paralelo. Um pacote não é enviado para a próxima rota até que tenha sido completamente processado pela rota anterior.

>[!NOTE]
>
>O Workfront Fusion está fazendo a transição do editor de cenários para uma nova experiência. Durante essa transição, as experiências clássicas e novas estão disponíveis e você pode alternar entre elas a qualquer momento. Recomendamos usar a nova experiência. Para obter mais informações, consulte [Experiências novas e clássicas](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#new-and-classic-experiences) no artigo Editor de cenários.

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront</td> 
   <td> <p>Qualquer pacote de fluxo de trabalho do Adobe Workfront e qualquer pacote do Adobe Workfront Automation and Integration</p><p>Workfront Ultimate</p><p>Os pacotes Workfront Prime e Select, com uma compra adicional do Workfront Fusion.</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Licenças do Adobe Workfront</td> 
   <td> <p>Padrão</p><p>Trabalho ou maior</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Produto</td> 
   <td>
   <p>Se sua organização tiver um pacote Workfront Select ou Prime, ele não inclui o Workfront Automation and Integration. É necessário comprar o Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Para obter mais detalhes sobre as informações contidas nesta tabela, consulte [Requisitos de acesso na documentação](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Adicionar um módulo de Roteador a um cenário

Você deve adicionar um módulo de roteador antes de configurar rotas.

* [Adicionar um módulo de roteador a um cenário na nova experiência (Recomendado)](#add-a-router-module-to-a-scenario-in-the-new-experience-recommended)
* [Adicione um módulo de Roteador a um cenário na experiência clássica](#add-a-router-module-to-a-scenario-in-the-classic-experience)

### Adicionar um módulo de roteador a um cenário na nova experiência (Recomendado)

1. Clique na guia **[!UICONTROL Cenários]** no painel esquerdo.
1. Select o cenário em que você deseja adicionar um roteador.
1. Clique em qualquer lugar no cenário para entrar no editor de cenários.
1. Passe o mouse sobre a borda direita do módulo após o qual deseja adicionar o roteador, em seguida, clique em **[!UICONTROL Adicionar outro módulo]** quando ele aparecer. Na lista que abre, selecione a categoria **[!UICONTROL Integrada]** e selecione **[!UICONTROL Controle de Fluxo]** > **[!UICONTROL Roteador]**.

   Ou

   Para inserir o módulo Roteador entre dois módulos, clique com o botão direito do mouse no caminho que conecta os dois módulos e selecione **[!UICONTROL Adicionar um roteador]**.

   ![Adicionar um roteador entre dois módulos](assets/add-a-module-between-modules.png)

1. Adicione a primeira rota ao roteador, passando o cursor do mouse sobre a borda direita do roteador e adicionando um módulo, semelhante à adição de qualquer módulo.
1. Para adicionar outra rota, clique no módulo do roteador. Uma rota é exibida. Adicione módulos a essa rota conforme desejado.

   Você pode adicionar quantas rotas desejar.

1. Para verificar a ordem das rotas, verifique o rótulo de cada rota. A Rota 1 é executada primeiro, depois a Rota 2 e assim por diante.

   Ou

   Clique no ícone **Alinhamento automático** ![Ícone de alinhamento automático](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/auto-align-icon-new.png) na área Controles.

   As rotas são organizadas na ordem em que são executadas. A rota superior é executada primeiro.

1. (Opcional) Para alterar a ordem da rota, clique com o botão direito do mouse no módulo Roteador e selecione **Order route**. Arraste e solte as rotas na ordem em que deseja que elas sejam executadas. As rotas são marcadas pelo primeiro módulo que segue o roteador (o primeiro módulo da rota).
1. (Opcional) Para desativar uma rota, clique com o botão direito do mouse no caminho que leva do roteador a essa rota e selecione **Desativar rota**.

   Rotas desabilitadas exibem pontos cinzas levando do roteador para o primeiro módulo na rota e mostram o ícone de rota desabilitado ![Ícone de rota desabilitado](assets/disabled-route-icon.png) no rótulo.

1. (Opcional e condicional) Para habilitar uma rota desabilitada, clique no ícone de rota desabilitada ![Ícone de rota desabilitada](assets/disabled-route-icon.png) no rótulo da rota.
1. Continue em [Adicionar um filtro a uma rota na nova experiência](#add-a-filter-to-a-route-in-the-new-experience-recommended).

### Adicione um módulo de Roteador a um cenário na experiência clássica

1. Clique na guia **[!UICONTROL Cenários]** no painel esquerdo.
1. Select o cenário em que você deseja adicionar um roteador.
1. Clique em qualquer lugar no cenário para entrar no editor de cenários.
1. No editor de cenários, clique na alça direita do módulo após o qual deseja adicionar o roteador e selecione **[!UICONTROL Controle de Fluxo]** > **Roteador** na lista de módulos a serem exibidos.

   ![Conectar a rota](assets/connect-the-router-350x108.png)

   Ou

   Para inserir o módulo Roteador entre dois módulos, clique no ícone de chave inglesa abaixo da rota que conecta os dois módulos e selecione **[!UICONTROL Adicionar um roteador]** no menu.

   ![Inserir roteador](assets/insert-router-350x191.png)
1. Adicione a primeira rota ao roteador clicando na alça direita do roteador e adicionando um módulo, semelhante à adição de qualquer módulo.
1. Para adicionar outra rota, clique no módulo do roteador. Uma rota é exibida. Adicione módulos a essa rota conforme desejado.

   Você pode adicionar quantas rotas desejar.

1. Para verificar a ordem das rotas, verifique o rótulo de cada rota. A Rota 1 é executada primeiro, depois a Rota 2 e assim por diante.

   Ou

   Clique no ícone Alinhamento automático ![Ícone de Alinhamento automático](assets/auto-align.png).

   As rotas são organizadas na ordem em que são executadas. A rota superior é executada primeiro.

1. (Opcional) Para alterar a ordem da rota, clique com o botão direito do mouse no módulo Roteador e selecione **Ordenar rotas**. Arraste e solte as rotas na ordem em que deseja executá-las. As rotas são marcadas pelo primeiro módulo que segue o roteador (o primeiro módulo da rota).

   ![Rota da ordem](assets/order-routes.png)

1. (Opcional) Para desabilitar uma rota, clique com o botão direito do mouse nos pontos que levam do roteador a essa rota e selecione **Desabilitar rota**.

   Rotas desabilitadas exibem pontos cinzas levando do roteador para o primeiro módulo na rota e mostram o ícone de rota desabilitado ![Ícone de rota desabilitado](assets/disabled-route-icon.png) no rótulo.

1. (Opcional e condicional) Para habilitar uma rota desabilitada, clique no ícone de rota desabilitada ![Ícone de rota desabilitada](assets/disabled-route-icon.png) no rótulo da rota.
1. Continue em [Adicionar um filtro a uma rota na experiência clássica](#add-a-filter-to-a-route-in-the-classic-experience).

## Adicionar um filtro a uma rota

Você pode colocar um filtro em uma rota após o módulo de roteador para filtrar pacotes. Somente os pacotes que passarem pelo filtro serão manipulados pelos módulos na rota.

Se os dados passarem pelo filtro de mais de uma rota, os dados serão tratados por ambas as rotas. A rota superior manipula os dados primeiro.

Roteadores com filtros exibem o ícone de filtro ![Ícone de filtro](assets/fusion-scenario-filter-icon.png) no rótulo da rota.

* [Adicionar um filtro a uma rota na nova experiência (Recomendado)](#add-a-filter-to-a-route-in-the-new-experience-recommended)
* [Adicionar um filtro a uma rota na experiência clássica](#add-a-filter-to-a-route-in-the-classic-experience)

### Adicionar um filtro a uma rota na nova experiência (Recomendado)

1. Clique na guia **[!UICONTROL Cenários]** no painel esquerdo.
1. Select o cenário em que deseja adicionar um filtro.
1. Clique em qualquer lugar no cenário para entrar no editor de cenários.
1. Clique com o botão esquerdo do mouse no caminho em que deseja definir um filtro. Esse é o caminho entre o módulo do roteador e o primeiro módulo da rota.

   A janela **[!UICONTROL Configurar um filtro]** é aberta diretamente.

1. No campo de rótulo do painel que é exibido, adicione um rótulo. Esse rótulo é exibido no cenário.
1. Configurar condições de filtro.

   Para obter mais informações, consulte [Adicionar filtro a um cenário](/help/workfront-fusion/create-scenarios/add-modules/add-a-filter-to-a-scenario.md).

   ![Configurar um filtro em uma rota](assets/new-filter-specific-user.png)

1. Clique em **[!UICONTROL OK]** para salvar a configuração do filtro.
1. (Condicional) Se o nome do filtro for muito longo para caber no rótulo, passe o mouse sobre o rótulo para exibir o nome inteiro.

1. Continue para [Configurar uma rota de fallback na nova experiência](#configure-a-fallback-route-in-the-new-experience-recommended).

### Adicionar um filtro a uma rota na experiência clássica

1. Clique na guia **[!UICONTROL Cenários]** no painel esquerdo.
1. Select o cenário em que deseja adicionar um filtro.
1. Clique em qualquer lugar no cenário para entrar no editor de cenários.
1. Clique na chave inglesa ![Wrench](assets/wrench-icon.png) no caminho em que deseja definir um filtro. Esse é o caminho entre o módulo do roteador e o primeiro módulo da rota.
1. Select **Configurar um filtro.**
1. No campo de rótulo do painel que é exibido, adicione um rótulo. Esse rótulo é exibido no cenário.
1. Configurar condições de filtro.

   Para obter mais informações, consulte [Adicionar filtro a um cenário](/help/workfront-fusion/create-scenarios/add-modules/add-a-filter-to-a-scenario.md).

1. Clique em **[!UICONTROL OK]** para salvar a configuração do filtro.
1. (Condicional) Se o nome do filtro for muito longo para caber no rótulo, passe o mouse sobre o rótulo para exibir o nome inteiro.

1. Continue em [Configurar uma rota de fallback na experiência clássica](#configure-a-fallback-route-in-the-classic-experience).

## Configurar uma rota de fallback

A rota de fallback é a rota que é executada em qualquer conjunto que não passa nenhum filtro para outra rota.

As rotas de fallback exibem &quot;Fallback&quot; no rótulo.

Você pode ativar uma rota de fallback no painel de filtro.

* [Configurar uma rota de fallback na nova experiência (recomendado)](#configure-a-fallback-route-in-the-new-experience-recommended)
* [Configurar uma rota de fallback na experiência clássica](#configure-a-fallback-route-in-the-classic-experience)

### Configurar uma rota de fallback na nova experiência (recomendado)

1. Clique na guia **[!UICONTROL Cenários]** no painel esquerdo.
1. Select o cenário em que você deseja adicionar uma rota de fallback.
1. Clique em qualquer lugar no cenário para entrar no editor de cenários.
1. Clique com o botão esquerdo do mouse no caminho em que deseja definir um filtro. Esse é o caminho entre o módulo do roteador e o primeiro módulo da rota.

   A janela **[!UICONTROL Configurar um filtro]** é aberta diretamente.

1. No campo de rótulo do painel que é exibido, adicione um rótulo. Esse rótulo é exibido no cenário.
1. Ative a caixa de seleção de rota de fallback.

   ![Rota de fallback](assets/fallback-route-new.png)

1. Clique em **[!UICONTROL OK]** para salvar a configuração do filtro.

O rótulo da rota de fallback exibe **Fallback** em verde.

### Configurar uma rota de fallback na experiência clássica

1. Clique na guia **[!UICONTROL Cenários]** no painel esquerdo.
1. Select o cenário em que você deseja adicionar uma rota de fallback.
1. Clique em qualquer lugar no cenário para entrar no editor de cenários.
1. Clique na chave inglesa ![Wrench](assets/wrench-icon.png) no caminho em que deseja definir um filtro. Esse é o caminho entre o módulo do roteador e o primeiro módulo da rota.
1. Select **Configurar um filtro.**
1. No campo de rótulo do painel que é exibido, adicione um rótulo. Esse rótulo é exibido no cenário.
1. Ative a caixa de seleção de rota de fallback.

   ![Rota de fallback](assets/fallback-route-350x260.png)

1. Clique em **[!UICONTROL OK]** para salvar a configuração do filtro.

A rota de Fallback está marcada com uma seta diferente no módulo do Roteador:

![Seta de entrada no roteador](assets/arrow-sign-in-router-module-350x361.png)

## Dobrar um roteador

>[!NOTE]
>
>Esse recurso só está disponível na nova experiência do editor de cenários.

Na nova experiência, é possível dobrar um roteador para ocultar temporariamente suas rotas. Isso é útil em grandes cenários.

1. Abra o cenário no editor de cenários, no modo de edição.
1. Clique com o botão direito do mouse no roteador que você deseja dobrar e selecione **Dobrar rotas**

O roteador dobrado mostra quantas rotas e módulos estão ocultos, incluindo a severidade de quaisquer avisos ou erros ocultos.

![Roteador dobrado](assets/fold-router.png)

Dobrar um roteador não remove nem desativa nada. A pesquisa, a validação, o Live Trail e o histórico de execução expandem automaticamente um roteador dobrado quando precisam mostrar um módulo que está dentro dele.

O estado dobrado é salvo apenas para você, de modo que não altera o cenário para outros usuários. Para obter mais informações, consulte [Seu próprio layout de um cenário](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#your-own-layout-of-a-scenario).<!-- BECKY CHECK ME: The previous text said the folded state is saved with the scenario and works with undo and redo. The new handoff says folding is now saved only for the user and undo/redo do not apply to layout changes. Confirm the undo/redo part for folding. --> Quando você revisa uma execução de cenário, o cenário completo sempre é exibido.

## Exemplo: caso de uso `if/else`

>[!BEGINSHADEBOX]

Um caso de uso típico da rota de fallback é continuar o fluxo com uma rota se a condição for atendida e com outra rota se não for. como nas seguintes etapas:

Neste exemplo, a primeira rota é configurada com um filtro. Isso representa o componente `if`.

![Configurar um filtro no roteiro](assets/new-filter-specific-user-unmarked.png)

A segunda rota é configurada como uma rota de fallback. Isso representa o componente `else`.

![Habilitar opção de fallback](assets/new-not-specific-user-unmarked.png)

>[!ENDSHADEBOX]
