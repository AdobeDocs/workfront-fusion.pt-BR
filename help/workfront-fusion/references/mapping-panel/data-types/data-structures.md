---
title: Estruturas de dados
description: Uma estrutura de dados é um documento que descreve em detalhes o formato dos dados que estão sendo transferidos para o Adobe Workfront Fusion. Com base nesse documento, o editor de cenários pode descobrir qual módulo retorna ou recebe qual tipo de dados. Os documentos de estrutura de dados são usados com mais frequência para serializar/analisar formatos de dados, como JSON, XML, CSV e outros.
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 13%
---
# Estruturas de dados

Uma estrutura de dados é um documento ou padrão que descreve em detalhes o formato dos dados que estão sendo processados no Adobe Workfront Fusion. Com base nesse documento, o editor de cenários pode descobrir qual módulo retorna ou recebe qual tipo de dados. Os documentos de estrutura de dados são usados com mais frequência para serializar/analisar formatos de dados, como JSON, XML, CSV e outros.

Você pode criar uma estrutura de dados na página Estruturas de dados ou nas configurações do módulo que exigem especificação de estrutura de dados.

Os tipos de dados suportados estão descritos no artigo [Tipos de dados](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md).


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
   <p>Se sua organização tiver um pacote Workfront Select ou Prime, ele não inclui o Workfront Automation and Integration. É necessário comprar o Adobe Workfront Fusion.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Para obter mais detalhes sobre as informações contidas nesta tabela, consulte [Requisitos de acesso na documentação](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Exibir e gerenciar estruturas de dados

A página Estruturas de dados lista as estruturas de dados pertencentes à sua equipe. Para cada estrutura, a lista mostra o nome da estrutura, sua ID e se o modo Strict está ativado.

Para exibir e gerenciar estruturas de dados:

1. Clique em **[!UICONTROL Estruturas de dados]** no painel esquerdo.
1. (Opcional) Para criar uma estrutura de dados, clique em **Criar estrutura de dados**.

   Para obter instruções sobre como criar uma estrutura de dados, consulte [Configurar a estrutura de dados](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) no artigo Criar e gerenciar armazenamentos de dados.
1. (Opcional) Para localizar uma estrutura de dados na lista, digite seu nome ou ID no campo **[!UICONTROL Pesquisa]**.
1. (Opcional) Para mostrar apenas as estruturas que têm o modo Estrito habilitado ou desabilitado, filtre a lista clicando na lista suspensa no cabeçalho da coluna **Estrito** e selecionando o status Estrito que deseja filtrar.
1. (Opcional) Para exibir os campos de uma estrutura e o conteúdo aninhado, clique em **[!UICONTROL Exibir estrutura]** para essa estrutura.
1. (Opcional) Para exibir onde uma estrutura é usada, clique em **[!UICONTROL Exibir dependentes]** para essa estrutura.

   Os armazenamentos de dados e cenários que fazem referência à estrutura são listados. Clique em um armazenamento de dados ou cenário para abri-lo.

1. (Opcional) Para alterar os campos de uma estrutura ou a configuração Restrita, clique na marca de seleção ao lado dessa estrutura de dados e, em seguida, clique em **Editar** na barra na parte inferior da tela.

   Se os armazenamentos de dados ou cenários existentes puderem ser afetados pela alteração, um aviso será exibido antes de você salvá-lo.

1. (Opcional) Para excluir uma estrutura, clique na marca de seleção ao lado dessa estrutura de dados e em **Excluir** na barra na parte inferior da tela.

   * Não é possível excluir uma estrutura usada por um armazenamento de dados.
   * Se os cenários usarem a estrutura, um aviso será exibido. Para continuar, selecione **[!UICONTROL Excluir mesmo assim]**.
   * Se o Fusion não puder verificar se a estrutura está em uso, ela não excluirá a estrutura.

1. (Opcional) Para excluir várias estruturas ao mesmo tempo, clique na marca de seleção ao lado das estruturas de dados que deseja excluir e em **Excluir** na barra na parte inferior da tela.

   O Fusion ignora as estruturas que não podem ser excluídas. Ao concluir, um resumo lista o que foi excluído, o que foi ignorado e o que falhou.

## Gerador de estrutura de dados

Nem sempre é necessário criar estruturas de dados. O Workfront Fusion pode gerar estruturas de dados a partir de dados existentes. Você fornece uma amostra de dados e o gerador cria automaticamente uma estrutura de dados com base nessa amostra de dados. Você pode modificar manualmente a estrutura de dados criada, se necessário.

Para gerar uma estrutura de dados, consulte [Configurar a estrutura de dados](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) no artigo Armazenamento de dados.

![Gerador de estrutura de dados](assets/data-structure-generator-350x341.jpg)
