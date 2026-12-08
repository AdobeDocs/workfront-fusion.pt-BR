---
title: Mapear informações de um módulo para outro
description: Mapeamento é o processo de atribuir as saídas de um módulo, estruturadas em itens, aos campos de entrada de outro módulo.
author: Becky
feature: Workfront Fusion
exl-id: 1e3f7729-f48e-451e-a90b-d680c9e3bcbc
TQID: 'https://experienceleague.adobe.com/wKSHupk1Gx2g7ydAOilpbfRnqu-TMY5W8zKEyKd8Slk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: cc160f0e8c2465b4f102b6d1755088335b2a9fe5
workflow-type: tm+mt
source-wordcount: '777'
ht-degree: 17%
---
# Mapear informações de um módulo para outro

Mapeamento é o processo de atribuir as saídas de um módulo aos campos de entrada de outro módulo.

O painel de mapeamento é exibido ao clicar em um campo, onde é possível inserir um valor emitido de um módulo anterior em um cenário.

Também é possível criar uma fórmula usando qualquer combinação de funções e itens mapeados do painel de mapeamento com texto estático digitado. Esses elementos podem ser aninhados um dentro do outro.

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

## Mapear um item

Depois de criar uma sequência de módulos vinculando dois ou mais deles, cada módulo pode processar valores de itens gerados pelos módulos que o precedem.

Para atribuir itens de saída aos campos de entrada de um módulo:

1. Clique na guia **[!UICONTROL Cenários]** no painel esquerdo.
1. Select o cenário em que você deseja mapear dados.
1. Clique em qualquer lugar no cenário para entrar no editor de cenários.
1. Clique no módulo que deve processar a saída dos módulos anteriores.
1. No painel Configurações do módulo que é exibido, clique em um campo onde você deseja usar o valor de um item emitido de um módulo anterior.

   O painel de mapeamento é aberto.

1. (Opcional) Para pesquisar um campo específico no painel de mapeamento, clique na barra de pesquisa do painel de mapeamento e digite o termo que deseja pesquisar. Clique no campo quando ele aparecer na lista.

   Os resultados da pesquisa contêm o termo de pesquisa e não diferenciam maiúsculas de minúsculas.
1. Para selecionar um valor que seja um elemento de uma coleção, clique na seta ao lado dessa coleção e selecione o elemento quando ele for exibido.

   ![Elemento de coleção](/help/workfront-fusion/get-started-with-fusion/understand-fusion/assets/new-collection-dropdown.png)

1. Clique em um item no painel de mapeamento para inseri-lo no campo.

Para obter mais informações, consulte [Configurar um módulo](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).


## Solução de problemas

### Problema: itens ausentes no painel de mapeamento

O painel de mapeamento exibe itens de saída de módulos anteriores. Ocasionalmente, alguns itens podem estar ausentes nesse painel. Você pode executar o módulo cuja saída está ausente no editor de cenários, e o painel de mapeamento pode então incluir esses itens em módulos posteriores. O procedimento exato difere dependendo do tipo do módulo.

* [Acionador instantâneo](#instant-trigger)
* [Acionador de sondagem](#polling-trigger)
* [Outros módulos](#other-modules)

#### Acionador instantâneo

1. Clique com o botão direito do mouse no módulo e clique em **[!UICONTROL Executar este módulo somente]** no menu exibido.

   Como esse é um acionador instantâneo, ele começa a observar eventos.

1. Crie o evento que o módulo está assistindo.

   Por exemplo, se o módulo for um módulo Workfront > Eventos de observação que esteja observando atribuições de tarefas, faça logon no Workfront (como um usuário diferente daquele que a conexão do Fusion está usando) e atribua uma tarefa.

1. Quando o módulo terminar de ser executado, clique no balão acima do módulo para explorar sua saída completa.

   O painel de mapeamento para módulos posteriores agora contém todos os itens na saída do módulo.

#### Acionador de sondagem

1. Clique com o botão direito do mouse no módulo e clique em **[!UICONTROL Executar este módulo somente]** no menu exibido.
1. Se não houver saída, clique em **[!UICONTROL Escolher onde começar]** e ajuste as configurações.
1. (Condicional) Se não houver um evento a ser processado, crie o evento que o módulo observará e repita a etapa 2.

   Por exemplo, se o módulo for um módulo Workfront > Observar registros que esteja observando atribuições de tarefas, faça logon no Workfront (como um usuário que não é o usuário que a conexão Fusion está usando) e atribua uma tarefa, em seguida, execute o módulo novamente.

1. Quando o módulo terminar de ser executado, clique no balão acima do módulo para explorar sua saída completa.

   O painel de mapeamento para módulos posteriores agora contém todos os itens na saída do módulo.

#### Outros módulos

Você pode optar por executar:

* O cenário inteiro (ou apenas a parte que contém o módulo)
* O módulo único

Para executar o módulo único:

1. Clique com o botão direito do mouse no módulo e clique em **[!UICONTROL Executar este módulo somente]** no menu exibido.
1. Forneça valores de exemplo para os itens de entrada e clique em **[!UICONTROL OK]**.
1. Quando o módulo terminar de ser executado, clique no balão acima do módulo para explorar sua saída completa.

   O painel de mapeamento para módulos posteriores agora contém todos os itens na saída do módulo.
