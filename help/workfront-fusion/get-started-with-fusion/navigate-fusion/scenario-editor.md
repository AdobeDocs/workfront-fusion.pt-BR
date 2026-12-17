---
title: O editor de cenários
description: O editor de cenários permite criar e editar cenários em uma interface visual.
author: Becky
feature: Workfront Fusion
exl-id: 47ccecf0-751c-4026-96a9-329c33cb6801
TQID: 'https://experienceleague.adobe.com/0NhWgeBcqYtVJ7XKqZ30O1lg3fKSs7YijEhhYBQ-jfg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 4b14a6cb125a94f7ba571202caf3004cd28b32f0
workflow-type: tm+mt
source-wordcount: '3658'
ht-degree: 3%
---
# O editor de cenários

O editor de cenários permite criar e editar cenários em uma interface visual.

A nova experiência do editor de cenários:

![Novo editor de cenário](assets/scenario-editor-new.png)

A experiência clássica do editor de cenários

![Editor de cenários](assets/scenario-editor.jpg)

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

## Experiências novas e clássicas

O Workfront Fusion está fazendo a transição do editor de cenários para uma nova experiência. Durante essa transição, as experiências clássicas e novas estão disponíveis e você pode alternar entre elas a qualquer momento. Recomendamos usar a nova experiência.

A nova experiência inclui:

* Uma tela redesenhada, com módulos de estilo de placa, um minimapa e controles de zoom.
* Novos controles do editor de cenários, incluindo Localizar e substituir, Trechos e Desfazer/Refazer.
* Um botão Perguntar à IA.
* Um seletor de conector atualizado com navegação de categoria e a capacidade de marcar favoritos em linha.
* Um modo escuro que segue sua configuração de aparência.
* Configurações do Designer, que permitem personalizar o plano de fundo da tela de desenho, o estilo do link, o tamanho do texto e muito mais.
* Seu próprio layout de um cenário, que pode ser organizado sem alterar o cenário para outros usuários.
* Favoritos que você pode iniciar no navegador do módulo.
* Observações que podem ser adicionadas em qualquer lugar na tela.
* A capacidade de dobrar um roteador para ocultar suas rotas.
* [Trilha em tempo real](/help/workfront-fusion/manage-scenarios/live-trail.md), um painel que mostra um cenário a ser executado à medida que ocorre.
* Várias Ferramentas de desenvolvedor que agora estão integradas ao editor de cenários.
* Logs de depuração temporários, que podem ser ativados nas configurações do cenário.
* Uma Pesquisa que encontra nomes de módulo, valores mapeados, configurações de módulo e condições de filtro, além de atalhos de teclado para ações comuns do painel.

Para alternar entre as experiências clássica e nova:

1. No editor de cenários, localize o botão **[!UICONTROL Tentar o novo design]** no canto superior direito.
1. Clique no botão de alternância para alternar para a nova experiência.
1. Para retornar à experiência clássica, clique no botão de alternância novamente.

O cenário é recarregado quando você alterna. Sua escolha é salva para o usuário, de modo que não altera a experiência que seus colegas de equipe veem. A alternância não altera o cenário em si.

Se você não vir o botão de alternância, a nova experiência pode ainda não estar disponível para a sua organização. Entre em contato com o administrador do Workfront Fusion.

## Usar o editor de cenários na nova experiência (recomendado)

* [Abra o editor de cenários e adicione um módulo:](#open-the-scenario-editor-and-add-a-module)
* [Ações disponíveis do editor de cenário](#available-scenario-editor-actions)

### Abra o editor de cenários e adicione um módulo:

1. Clique em **[!UICONTROL Cenários]** ![Ícone de cenários](assets/scenarios-icon.png) no painel esquerdo.
1. Clique no módulo de espaço reservado para abrir a lista de aplicativos e serviços.
1. Select o aplicativo ou serviço com o qual você deseja começar:

   * Navegue por categoria usando o painel à esquerda ([!UICONTROL Favoritos], [!UICONTROL Todos os aplicativos], [!UICONTROL Adobe Workfront], [!UICONTROL Adobe Firefly Services], [!UICONTROL Adobe Creative e Conteúdo], [!UICONTROL Adobe Cloud Services], [!UICONTROL IA Gerativa] ou [!UICONTROL Interno]).
   * Insira um termo na caixa de pesquisa para filtrar a lista.
   * Para adicionar um conector aos favoritos, passe o mouse sobre o conector e clique no ícone de estrela ao lado do conector.

   Para obter informações detalhadas sobre como configurar um módulo, consulte [Configurar um módulo](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Ações disponíveis do editor de cenário

* [Edição de ações](#editing-actions)
* [Agendamento](#scheduling)
* [Controles](#controls)
* [Ferramentas](#tools)
* [Favoritos](#favorites)
* [Solicitar IA](#ask-ai)
* [Navegação da tela de desenho](#canvas-navigation)
* [Exibição da tela](#canvas-display)
* [Configurações do Designer](#designer-settings)
* [Seu próprio layout de um cenário](#your-own-layout-of-a-scenario)
* [Atalhos de teclado](#keyboard-shortcuts)

#### Edição de ações

Essas ações estão disponíveis na parte superior da tela, em vez de na barra de ferramentas inferior.

![Parte superior da tela](assets/top-bar-new.png)

| Ação | Detalhes |
| ---------- | ---------- |
| Nome do cenário | O nome do cenário é mostrado no canto superior esquerdo da tela. Para renomear o cenário, clique no nome e insira um novo. |
| Exibição compacta | Alternar uma exibição em que os módulos na tela de desenho são reduzidos para blocos pequenos, a grade é apertada e os nomes de módulo longos são quebrados em vez de cortados. A alternância de exibições não recarregará o cenário. Sua opção de Visualização compacta é salva somente para você. Para obter mais informações, consulte [Seu próprio layout de um cenário](#your-own-layout-of-a-scenario). |
| Configurações do Designer | Abra o painel Configurações do Designer para personalizar a aparência da tela e o layout dos cenários. Para obter mais informações, consulte [configurações do Designer](#designer-settings). O ícone de engrenagem está ao lado da opção **[!UICONTROL Exibição compacta]**. |
| Feedback | Envie comentários sobre a nova experiência. Esse botão está no canto superior direito do editor de cenários, ao lado do botão de exibição Compacto. |
| Desfazer </br>![Ícone Desfazer](assets/undo-icon.png) | Desfazer as ações mais recentes, mais recentes primeiro. Você pode desfazer ações somente da sessão atual. |
| Refazer </br>![Ícone Refazer](assets/redo-icon.png) | Refazer ações recentes. Você pode refazer ações somente da sessão atual. |
| Histórico </br>![Ícone Editar histórico](assets/edit-history-icon.png) | Exibir um histórico de alterações feitas nesta sessão. Você também pode desfazer todas as alterações da sessão. |

#### Agendamento

![painel de agendamento](assets/new-scheduling-area.png)

| Ação | Detalhes |
| ---------- | ---------- |
| Executar uma vez | Executar uma vez é somente para ícones no novo design. Passe o mouse sobre o ícone para ver a dica de ferramenta **[!UICONTROL Executar uma vez]**. Aqui, você pode testar a execução do cenário e verificar se ele é executado como esperado antes de ativá-lo |
| Alternância de ativação | Ative ou desative seu cenário. Após ativá-lo, o cenário será executado de acordo com seu cronograma. |
| Agendar o cenário | Por padrão, um cenário com um acionador de sondagem é executado a cada 15 minutos. Você pode alterar isso definindo quando e com que frequência um cenário ativado é executado. Os cenários de fusão agrupados podem ser agendados para execução com a mesma frequência a cada 5 minutos. Para obter mais informações, consulte [Agendar um cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Controles

Talvez seja necessário clicar no ícone de três pontos na área Controles para exibir alguns desses controles.

![painel de controles](assets/controls-new.png)

| Ação | Detalhes |
| ---------- | ---------- |
| Salvar <p>![Ícone Salvar](assets/save-icon-new.png)</p> | <p>Depois de salvar o cenário, uma nova versão estará disponível no menu de três pontos, caso você precise acessá-lo no futuro. As versões de cenários salvas anteriormente estão disponíveis por 60 dias após a criação da próxima versão de cenário. </p><p>Para manter o histórico de versão do cenário além de 60 dias para fins de auditoria, recomendamos salvar e arquivar um blueprint do cenário em outro local.</p> |
| Configurações de cenário <p>![Ícone de configurações do cenário](assets/scenario-settings-icon-new.png)</p> | O painel Configurações de cenário contém configurações avançadas para o cenário. Para obter mais informações sobre as configurações disponíveis, consulte [Definir configurações de cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). Os detalhes da solicitação e da resposta não são mantidos para cada execução. Para coletá-los para as execuções regulares do cenário, ative os Logs de depuração temporários. Para obter mais informações, consulte [Logs de depuração temporários](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#temporary-debug-logs). |
| Notas <p>![Ícone de Notas](assets/notes-icon-new.png)</p> | Faça observações sobre o cenário. Outros usuários podem exibir essas notas quando estão no cenário. Na nova experiência do, você pode colocar uma nota em qualquer lugar na tela e usar esse botão para mostrar ou ocultar todas as notas. Para obter mais informações, consulte [Adicionar observações a um cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/add-notes-to-scenario.md). |
| Alinhamento automático <p>![Ícone de alinhamento automático](assets/auto-align-icon-new.png)</p> | Alinhe automaticamente os módulos no seu cenário. O espaçamento é definido pela configuração **[!UICONTROL Espaçamento para alinhamento automático]** em [configurações do Designer](#designer-settings). O alinhamento automático altera somente seu próprio layout, não o layout que outros usuários veem. Para obter mais informações, consulte [Seu próprio layout de um cenário](#your-own-layout-of-a-scenario). |
| Pesquisar <p>![Ícone de pesquisa](assets/search-modules-icon-new.png)</p> | Abra a Pesquisa (pressione **Ctrl + K** no Windows ou **⌘K** no Mac). A pesquisa encontra módulos por nome ou ID. Ele também encontra cada valor mapeado, cada configuração de módulo e cada condição de filtro no cenário. Cada resultado mostra onde a correspondência foi encontrada, por exemplo _Mapeador · ID de Aprovação_, com o texto correspondente destacado. Os filtros são listados em sua própria seção. Para localizar todos os locais que usam um valor, cole uma referência como `{{1.name}}`. A pesquisa encontra exatamente essa referência, mas não `{{21.name}}` ou `{{1.names}}`. Clique em um resultado para abrir o módulo ou filtro. O campo correspondente é brevemente destacado e rolado para a exibição. À medida que você percorre os resultados do filtro com as teclas de seta, a tela de desenho mostra o filtro e os dois módulos conectados. <!-- BECKY CHECK ME: Search row rewritten from the 11/2/26 release note (fusion-2026-11-2.md) (renamed from 'Search modules' to 'Search'). The old text also said you can search by module type or application; the release note does not mention that, so I removed it. Confirm, and confirm the icon and the tool tip label. --> |
| Localizar e substituir <p>![Ícone Localizar e substituir](assets/find-and-replace-icon-new.png)</p> | <p>Procure e substitua variáveis, fontes de valor mapeadas ou conexões nos módulos do cenário. Use as guias para:</p><ul><li>Substitua uma variável mapeada em todo o cenário ou em um módulo.</li><li>Remapeie as referências de um módulo de origem para outro.</li><li>Copie uma conexão para um ou todos os módulos compatíveis do mesmo aplicativo.</li></ul><p>O painel pré-visualiza os módulos que serão afetados antes que você faça a alteração. Select uma linha na visualização para ir para o módulo na tela.</p> <p>Para obter mais informações, consulte [Localizar e substituir variáveis, fontes e conexões em um cenário](/help/workfront-fusion/manage-scenarios/find-and-replace.md).</p> |
| Trechos <p>![Ícone de trechos](assets/snippets-icon-new.png)</p> | <p>Os trechos são seções de cenário salvas como uma unidade. Para criar um, selecione os módulos e salve-os como um snippet. No painel Snippets, você pode pesquisar, marcar, visualizar, fixar, classificar e arrastar e soltar trechos, importá-los e exportá-los. Você pode compartilhar trechos com equipes ou organizações ou enviar uma cópia diretamente para outro usuário. Os trechos compartilhados são exibidos em sua própria guia.</p> <p>Para obter mais informações, consulte [Salvar e reutilizar seções de cenário com trechos](/help/workfront-fusion/create-scenarios/add-modules/use-snippets.md).</p> |
| Explicar fluxo <p>![Ícone de fluxo de explicação](assets/explain-flow-icon-new.png)</p> | Exibir uma animação em que os pontos móveis mostram como os dados fluem pelo cenário. |
| Exportar blueprint <p>![Ícone Exportar Blueprint](assets/export-blueprint-icon-new.png)</p> | Exportar um blueprint do cenário atual. Para obter mais informações, consulte [Copiar módulos ou cenários](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| Exportar como modelo headless <p>![Exportar como ícone de modelo headless](assets/export-as-headless-template-icon-new.png)</p> | Exporte o cenário como um modelo headless. |
| Importar blueprint <p>![Ícone Importar Blueprint](assets/import-blueprint-icon-new.png)</p> | Importe um blueprint de cenário exportado anteriormente. Para obter mais informações, consulte [Copiar módulos ou cenários](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| DevTool <p>![Ícone DevTool](assets/devtool-icon-new.png)</p> | Usando a DevTool, você pode verificar todas as execuções manuais do seu cenário, revisar todas as operações realizadas e ver os detalhes de cada chamada de API realizada. Você pode ver qual módulo, operação ou única resposta causou o erro e usar esse conhecimento para refinar seu cenário. Para obter mais informações, consulte [Depurar um cenário](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Versões anteriores <p>![Ícone da versão anterior](assets/previous-version-icon-new.png)</p> | Exibir versões anteriores deste cenário. Para obter mais informações, consulte [Exibir e gerenciar versões de cenário](/help/workfront-fusion/manage-scenarios/restore-a-scenario-version.md). |

#### Ferramentas

![painel de ferramentas](assets/tools-new.png)

| Ação | Detalhes |
| ---------- | ---------- |
| Controle de fluxo | Defina as configurações para controlar como os dados fluem pelo cenário. Para obter mais informações, consulte [Controle de fluxo](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Ferramentas | A seção de ferramentas contém vários módulos úteis que podem aprimorar seus cenários. Para obter mais informações, consulte [Ferramentas](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Analisador de texto | Use a ferramenta Analisador de texto para analisar o texto para uso em outros módulos de cenário. Para obter mais informações, consulte [Analisador de texto](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Favoritos

![Painel Favoritos](assets/favorites-new.png)

Você pode usar os Favoritos para acessar rapidamente os aplicativos que usa com frequência.

Para iniciar um aplicativo:

1. Clique com o botão direito do mouse em um ponto vazio na tela e selecione **[!UICONTROL Adicionar um módulo]** para abrir o navegador de módulo.
1. Select exibe a estrela ao lado do nome do aplicativo.

   Os aplicativos iniciados aparecem na lista **[!UICONTROL Favoritos]**, na parte superior do navegador do módulo e na seção **[!UICONTROL Favoritos]** da barra de ferramentas inferior.

Para remover um aplicativo dos favoritos, selecione a estrela novamente.

| Ação | Detalhes |
| ---------- | ---------- |
| Seus aplicativos favoritos | Os aplicativos que você estrelou são mostrados aqui. |
| Adicionar ícone favorito | Clique neste ícone para selecionar outro aplicativo para adicionar à seção favoritos. |
| Ícone de Estouro | Se você tiver mais favoritos do que podem caber na barra de ferramentas, um ícone de estouro (três pontos) será exibido para que você possa acessar o restante. |

Lembre-se do seguinte:

* Você tem uma lista de favoritos para todas as suas organizações. Ela o segue em navegadores e dispositivos.
* Você pode iniciar ferramentas incorporadas, como Controle de fluxo e Ferramentas. Eles aparecem na lista **[!UICONTROL Favoritos]** do navegador de módulo. A barra de ferramentas já tem botões para eles.
* Um aplicativo personalizado que existe em apenas uma organização aparece nos favoritos somente nessa organização.
* Seus favoritos começam vazios. Os favoritos marcados antes desta alteração não foram transferidos.

#### Solicitar IA

![Botão Perguntar sobre IA](assets/ask-ai-new.png)

Clique em **Solicitar IA** para abrir o Assistente de IA do Adobe. Essa opção pode não estar disponível com base nas configurações de IA da sua organização.

#### Navegação da tela de desenho

![Controles de navegação da tela](assets/canvas-navigation-new.png)

| Ação | Detalhes |
| ---------- | ---------- |
| Aumentar/diminuir o zoom | Aumenta ou diminui o zoom da visualização da tela de desenho. |
| Focus | Retorne a uma exibição que se ajuste a todo o cenário na tela. |
| Minimap | Exibir uma visão geral em miniatura de todo o cenário. O minimapa mostra o visor atual. Clique dentro dela ou clique e arraste para mover pela tela. |

#### Exibição da tela

A nova tela também altera a aparência dos cenários à medida que você trabalha.

| Recurso | Detalhes |
| ---------- | ---------- |
| Placas de módulo | Cada módulo é um cartão horizontal que mostra o ícone do aplicativo, nome do módulo, descrição e ID do módulo. Os roteadores são exibidos como um bloco de ramificação compacto e as diretivas são exibidas como cartões de ênfase pequenos. |
| Links | Os links entre módulos são curvos e terminam em pontas de seta que mostram a direção. Os links do manipulador de erros estão tracejados. |
| Status do módulo | Os indicadores verde, amarelo e vermelho mostram o status de cada módulo. |
| Detalhes do zoom | Os detalhes do cartão são exibidos à medida que você amplia. Ao reduzir o zoom, os módulos são simplificados para ícones, para que você ainda possa ver todo o cenário. |
| Dobrar um roteador | No modo de edição, é possível dobrar um roteador para ocultar suas rotas. Para obter mais informações, consulte [Dobrar um roteador](/help/workfront-fusion/create-scenarios/add-modules/router-module.md#fold-a-router). |
| Modo escuro | A tela de desenho segue sua configuração de aparência escura em suas preferências do Adobe, incluindo cartões de módulo, links, painéis, controles e informações de status. |
| Abrir módulo ou filtro | Ao abrir um módulo, a tela de desenho não se move mais. Em vez disso, o módulo obtém um contorno tracejado em movimento. Quando você abre um filtro, seu rótulo na conexão recebe o mesmo outline. A cor do contorno corresponde à cor do módulo e se ajusta automaticamente para que permaneça visível no modo claro e escuro. |
| Painel direito | Configuração do módulo, inspeção do módulo, navegador do módulo, Localizar e substituir, Trechos, [Trilha em tempo real](/help/workfront-fusion/manage-scenarios/live-trail.md) e detalhes de solicitação e resposta abertos no mesmo painel do lado direito da tela. </br>Para redimensionar o painel, arraste sua borda esquerda para aumentá-lo ou estreitá-lo, ou clique duas vezes na borda para retornar à largura padrão. Sua largura é lembrada, inclusive quando você entra de outro navegador. Em uma tela menor, o painel se ajusta automaticamente à janela. Embora um painel seja maximizado, não é possível alterar sua largura. |

#### Configurações do Designer

As configurações do Designer alteram a aparência e o comportamento do novo editor de cenários. Suas configurações são salvas para o usuário e se aplicam a todos os cenários. Eles seguem você em navegadores e dispositivos. Eles nunca mudam um cenário ou o que seus colegas veem. As configurações também estão disponíveis quando você exibe uma execução no Histórico e em Execuções incompletas.

Para abrir as configurações do Designer, clique no botão de engrenagem ao lado de **[!UICONTROL Exibição compacta]**.

![ícone de configurações do Designer](assets/designer-settings-icon-new.png)

>[!NOTE]
>
>Caso não veja esse botão, sua organização não ativou esse recurso.

Configurações da tela de desenho:

| Configuração | Detalhes |
| ---------- | ---------- |
| [!UICONTROL Padrão de plano de fundo] | Select dots, uma grade ou nenhum padrão. |
| [!UICONTROL Cor do plano de fundo] | Select o cinza padrão, uma das sete cores exibidas como círculos ou **[!UICONTROL Cor personalizada]**. O Workfront Fusion usa uma sombra clara ou escura da cor para facilitar a leitura. |
| [!UICONTROL Tom do plano de fundo] | Select **[!UICONTROL Sutil]**, **[!UICONTROL Normal]** ou **[!UICONTROL Forte]**. |
| [!UICONTROL Alto contraste] | Ative para aumentar o contraste da tela de desenho. |
| [!UICONTROL Minimapa] | Mostrar ou ocultar o minimapa no canto inferior direito da tela de desenho. |
| [!UICONTROL Ajustar à grade ao arrastar] | Encaixar módulos na grade ao arrastá-los. Isso requer um padrão de pontos ou plano de fundo de grade. |
| [!UICONTROL Mostrar IDs do módulo] | Mostrar a ID de cada módulo na tela. |

Configurações de layout:

| Configuração | Detalhes |
| ---------- | ---------- |
| [!UICONTROL Espaçamento para alinhamento automático] | Select **[!UICONTROL Apertado]**, **[!UICONTROL Normal]** ou **[!UICONTROL Solto]**. Enquanto você está editando, a tela é reorganizada imediatamente. Caso contrário, o espaçamento será aplicado na próxima vez que você alinhar automaticamente. |
| [!UICONTROL Estilo do link] | <p>Select **[!UICONTROL Curvo]** ou **[!UICONTROL Reta]**. Os links retos têm cantos arredondados.</p><p>Essa configuração não é mostrada na experiência da marca EMS, em que os links são mostrados como uma linha de pontos.</p> |
| [!UICONTROL Tamanho do texto] | Select **[!UICONTROL Small]**, **[!UICONTROL Regular]** ou **[!UICONTROL Large]**. |

Para retornar todas as configurações aos seus valores originais, clique em **[!UICONTROL Redefinir para padrões]** na parte inferior das configurações do Designer.

#### Seu próprio layout de um cenário

Na nova experiência do, a maneira como você organiza um cenário é salva somente para você. As seguintes ações alteram somente seu próprio layout:

* Movendo módulos
* Alinhamento automático
* Ativando ou desativando o modo de exibição Compacto
* Roteadores dobráveis ou desdobráveis

Essas alterações são salvas automaticamente. Elas não contam como uma alteração no cenário, não mostram um aviso de alterações não salvas e não criam uma nova versão do cenário. Adicionar, remover e configurar módulos ainda altera o cenário para todos.

Lembre-se do seguinte:

* Desfazer e Refazer aplicam-se às alterações no cenário, não aos módulos de movimentação.
* Se você tiver acesso somente para visualização a um cenário, ainda poderá ativar ou desativar a Visualização compacta e dobrar os roteadores para si mesmo. Você precisa de acesso de edição para mover módulos.
* O Histórico e as execuções Incompletas mostram a organização do cenário.
* Um cenário é reaberto no nível de zoom e na posição em que você o deixou, no mesmo navegador.

##### Compartilhar seu layout

A seção **[!UICONTROL Meu layout]** das configurações do Designer tem as seguintes opções:

| Opção | Detalhes |
| ---------- | ---------- |
| [!UICONTROL Tornar este o layout padrão] | Salva sua organização como o layout padrão do cenário, que os usuários veem até que eles mesmos organizem o cenário. Isso também salva o cenário. Você precisa de acesso de edição ao cenário. |
| [!UICONTROL Redefinir para o layout compartilhado] | Descarta sua organização e mostra o layout padrão do cenário. Essa opção aparece somente após você ter organizado o cenário por conta própria. |

##### Proprietário do layout padrão

O usuário que selecionou mais recentemente **[!UICONTROL Tornar este o layout padrão]** possui o layout padrão. Normalmente, esse é o usuário que criou o cenário. Quando o proprietário move módulos, o layout padrão é alterado para todos. A seção **[!UICONTROL Meu layout]** informa ao proprietário: &quot;Você define o layout padrão deste cenário, portanto, suas alterações o atualizam para todos.&quot;

A experiência clássica sempre mostra o layout padrão.

#### Atalhos de teclado

Esses atalhos ajudam você a trabalhar em painéis sem mover o mouse.

| Atalho (Mac / Windows) | O que faz |
| ---------- | ---------- |
| **⌘Enter** / **Ctrl + Enter** | Confirma o painel aberto (igual a **OK**). Funciona enquanto você digita. Sem nenhum painel aberto, o executa o cenário uma vez. |
| **Esc** | Fecha o painel aberto sem salvar. Se o painel de mapeamento estiver aberto, fecha somente esse painel. |
| **⌥←** / **⌥→** (Mac), **Alt + ←** / **Alt + →** (Windows) | Confirma o painel e abre o módulo anterior ou seguinte. Também disponível como os botões **›** no cabeçalho do painel. Funciona quando o cursor não está em um campo de texto. |
| **⌘Shift + Enter** / **Ctrl + Shift + Enter** | Confirma o painel aberto e executa o cenário uma vez. Nada é executado se o painel tiver erros. |
| **⌘K** / **Ctrl + K** | Abre a Pesquisa. |
| **?** | Mostra a lista de todos os atalhos do designer de cenário. Também disponível no menu de três pontos, em **Atalhos de teclado**. |

* Painéis largos mostram um lembrete dos atalhos confirmar e cancelar na parte inferior.
* Os botões **Executar uma vez** e **Salvar** mostram os atalhos nas dicas de ferramentas.
* Quando você move para o módulo seguinte ou anterior e ele está oculto atrás do painel ou fora da tela, a tela se move o suficiente para mostrá-lo.

## Usar o editor de cenários na experiência clássica

* [Abra o editor de cenários e adicione um módulo: (Clássico)](#open-the-scenario-editor-and-add-a-module-classic)
* [Ações disponíveis do editor de cenários (Clássico)](#available-scenario-editor-actions-classic)

### Abra o editor de cenários e adicione um módulo: (Clássico)

1. Clique em **[!UICONTROL Cenários]** ![Ícone de cenários](assets/scenarios-icon.png) no painel esquerdo.
1. Clique no ícone de ponto de interrogação ![ícone de pergunta](assets/question-mark-full-size.png), localize e clique no aplicativo ou serviço com o qual deseja começar. Para obter informações detalhadas sobre como configurar um módulo, consulte [Configurar um módulo](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Ações disponíveis do editor de cenários (Clássico)

* [Executar seu cenário (Clássico)](#run-your-scenario-classic)
* [Agendamento (Clássico)](#scheduling-classic)
* [Controles (Clássico)](#controls-classic)
* [Ferramentas (Clássico)](#tools-classic)
* [Favoritos (Clássico)](#favorites-classic)

#### Executar seu cenário (Clássico)

![botão executar cenário](assets/run-your-scenario.png)

| Ação | Detalhes |
|----------|----------|
| Testar o cenário | Verifique se o cenário é executado como esperado antes de ativá-lo. Uma vez ativado, o cenário será executado de acordo com seu cronograma. Se tudo não funcionar conforme o esperado, consulte [Adicionar tratamento de erros](/help/workfront-fusion/create-scenarios/config-error-handling/error-handling.md) para saber como lidar com erros. |

#### Agendamento (Clássico)

![painel de agendamento](assets/scheduling-scenario-editor.png)

| Ação | Detalhes |
| ---------- | ---------- |
| Agendar o cenário | Por padrão, um cenário é executado a cada 15 minutos. Você pode alterar isso definindo quando e com que frequência um cenário ativado é executado. Os cenários de fusão podem ser agendados para execução com uma frequência de até 5 minutos. Para obter mais informações, consulte [Agendar um cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Controles (Clássico)

Talvez seja necessário clicar no ícone de três pontos na área Controles para exibir alguns desses controles.

![painel de controles](assets/controls-editor-scenario.png)

| Ação | Detalhes |
| ---------- | ---------- |
| Salvar <p>![Ícone Salvar](assets/save-icon.png)</p> | <p>Depois de salvar o cenário, uma nova versão estará disponível no menu de três pontos, caso você precise acessá-lo no futuro. As versões de cenários salvas anteriormente estão disponíveis por 60 dias após a criação da próxima versão de cenário. </p><p>Para manter o histórico de versão do cenário além de 60 dias para fins de auditoria, recomendamos salvar e arquivar um blueprint do cenário em outro local.</p> |
| Configurações de cenário <p>![Ícone de configurações do cenário](assets/scenario-settings-icon.png)</p> | O painel Configurações de cenário contém configurações avançadas para o cenário. Para obter mais informações sobre as configurações disponíveis, consulte [Definir configurações de cenário](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). |
| Notas  <p>![Ícone de Notas](assets/notes-icon.png)</p> | Faça observações sobre o cenário. Outros usuários podem exibir essas notas quando estão no cenário. |
| Alinhamento automático <p>![Ícone de alinhamento automático](assets/auto-align-icon.png)</p> | Alinhe automaticamente os módulos no seu cenário. |
| Módulos de pesquisa <p>![Pesquisar módulos](assets/search-modules-icon.png)  </p> | Insira um termo de pesquisa para localizar um módulo e, em seguida, clique nos resultados da pesquisa a serem levados para esse módulo. Você pode pesquisar por nome do módulo, ID, tipo ou aplicativo. |
| Explicar fluxo  <p>![Ícone Explicar Fluxo](assets/explain-flow-icon.png) </p> | Exibir uma animação em que os pontos móveis mostram como os dados fluem pelo cenário. |
| DevTool <p>![Ícone DevTool](assets/devtool-icon.png)</p> | Usando a DevTool, você pode verificar todas as execuções manuais do seu cenário, revisar todas as operações realizadas e ver os detalhes de cada chamada de API realizada. Você pode ver qual módulo, operação ou única resposta causou o erro e usar esse conhecimento para refinar seu cenário. Para obter mais informações, consulte [Depurar um cenário](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Exportar blueprint  <p>![Ícone Exportar Blueprint](assets/export-blueprint-icon.png) </p> | Exportar um blueprint do cenário atual. |
| Exportar como modelo headless  <p>![Exportar como ícone de modelo headless](assets/export-as-headless-template-icon.png) </p> | Exporte o cenário como um modelo headless. |
| Importar blueprint  <p>![Ícone Importar Blueprint](assets/import-blueprint-icon.png) </p> | Importe um blueprint de cenário exportado anteriormente. |
| Versão anterior  <p>![Ícone da versão anterior](assets//previous-version-icon.png) </p> | Exibir versões anteriores deste cenário. |

#### Ferramentas (Clássico)

![painel de ferramentas](assets/tools-scenario-editor.png)

| Ação | Detalhes |
| ---------- | ---------- |
| Controle de fluxo | Defina as configurações para controlar como os dados fluem através dele. Para obter mais informações, consulte [Controle de fluxo](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Ferramentas | A seção de ferramentas contém vários módulos úteis que podem aprimorar seus cenários. Para obter mais informações, consulte [Ferramentas](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Analisador de texto | Use a ferramenta Analisador de texto para analisar o texto para uso em outros módulos de cenário. O analisador de Texto não requer uma conexão. Para obter mais informações, consulte [Analisador de texto](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Favoritos (Clássico)

![Painel Favoritos](assets/favorites-scenario-editor.png)

Você pode usar o ícone Favoritos para adicionar módulos usados com frequência.

