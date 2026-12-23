---
title: Módulos MCP do Adobe Journey Optimizer
description: O módulo MCP do Adobe Journey Optimizer envia um prompt em linguagem natural para o Adobe Journey Optimizer, usando um modelo de IA e as ferramentas selecionadas.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 17e9a8162746f231b1751b34a50e705846812b36
workflow-type: tm+mt
source-wordcount: '3131'
ht-degree: 7%
---
# Módulos MCP do Adobe Journey Optimizer

<!-- BECKY CHECK ME: The request says customer production availability, approved beta labeling, and a successful customer-facing example still need owner confirmation. The manifest marks the app as beta (version 1.2.0). Do not publish this article, announce availability, or add a release date until the owner confirms. Also confirm whether this article must identify the connector as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

Em um cenário do Adobe Workfront Fusion, é possível usar o módulo MCP do Adobe Journey Optimizer para enviar um prompt em linguagem natural para o Adobe Journey Optimizer. Um modelo de IA executa a solicitação usando somente as ferramentas do Adobe Journey Optimizer que você seleciona explicitamente. Em seguida, você pode mapear a resposta e os detalhes da execução nas etapas posteriores do seu cenário.

O conector fornece um módulo, **Process a user prompt**. Ele não fornece um módulo separado para cada operação do Adobe Journey Optimizer. As operações disponíveis dependem das ferramentas que o serviço conectado oferece, das ferramentas que você seleciona e das permissões da conta técnica em sua conexão.

Para obter informações sobre como se conectar a servidores MCP para outros aplicativos, consulte [Adicionar um prompt de IA ao seu cenário](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md).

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
   <td role="rowheader">Licença do Adobe Workfront Fusion</td> 
   <td>
   <p>Baseado em operação: disponível para organizações com licenças baseadas em operação</p>
   <p>Baseado em conector (legado): Workfront Fusion for Work Automation and Integration </p>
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

Para obter informações sobre licenças do Adobe Workfront Fusion, consulte [Licenças do Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Pré-requisitos

Para usar o módulo MCP do Adobe Journey Optimizer, é necessário:

* Uma credencial OAuth de servidor para servidor do Adobe Journey Optimizer da Adobe Developer Console. Um administrador que pode fornecer com segurança a ID do Cliente, o Segredo do Cliente e os escopos da credencial deve aprovar a credencial.
* Uma conta técnica para essa credencial com o acesso ao perfil de produto, função, sandbox e operação do Adobe Journey Optimizer que as ferramentas que você planeja usar exigem. <!-- BECKY CHECK ME: The handoff says the exact credential, product-profile, role, and sandbox grants need confirmation from the AJO owner. There is no universal scope list or role recipe. Add the confirmed requirements and any support links. -->
* O nome exato da sandbox onde uma ferramenta selecionada requer um.
* Uma configuração de provedor de IA separada. Seu administrador do Fusion configura o Adobe Managed AI ou você seleciona uma chave do LLM para um provedor de IA. Para obter mais informações, consulte [Provedor de IA](#ai-provider).
* Aprovação da organização para enviar o prompt, as informações da ferramenta e os resultados ao provedor de IA usado, bem como para executar as operações que as ferramentas selecionadas executam.

Para obter informações sobre como criar credenciais, consulte:

* [Chamada da primeira API do Adobe Journey Optimizer](https://experienceleague.adobe.com/pt-br/docs/journey-optimizer/using/connect-systems/apis/first-api-call)
* [Referência de autenticação do Adobe Journey Optimizer](https://developer.adobe.com/journey-optimizer-apis/references/authentication)

## Conectar o Adobe Journey Optimizer MCP ao Workfront Fusion {#connect-adobe-journey-optimizer-mcp-to-workfront-fusion}

Você pode criar uma conexão com o Adobe Journey Optimizer diretamente de dentro do módulo MCP do Adobe Journey Optimizer.

1. No módulo **[!UICONTROL Processar um prompt de usuário]**, clique em **[!UICONTROL Adicionar]** ao lado do campo **[!UICONTROL Conexão]**.
1. Preencha os seguintes campos:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Insira um nome para a nova conexão.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Environment]</td>
      <td>O Select especifica se você está se conectando a um ambiente de produção ou não.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Type]</td>
      <td>Selecione se você está se conectando a uma conta de serviço ou a uma conta pessoal.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Insira a ID do cliente da credencial do servidor para servidor do Adobe Journey Optimizer OAuth no Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Insira o Segredo do cliente da credencial do servidor para servidor do Adobe Journey Optimizer OAuth na Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Insira os escopos exatos que o Adobe Developer Console lista para a credencial servidor para servidor do Adobe Journey Optimizer OAuth. Mantenha as vírgulas ou espaços que as separam. Não insira escopos que você criou, escopos de outro produto, como o Customer Journey Analytics, ou escopos OAuth de usuário, como <code>openid</code> e <code>AdobeID</code>.</td>
     </tr>
    </tbody>
   </table>

1. Clique em **[!UICONTROL Continuar]** para criar a conexão e retornar ao módulo.

<!-- BECKY CHECK ME: The handoff lists the S2S connection fields as Connection name (platform), Client ID, Client Secret, and Scopes. It does not mention Environment and Type, which Fusion adds to other connections. I included them using the standard wording. Confirm against the connection dialog, and confirm whether the connection selector also needs a connection type step. -->

Esta conexão não usa uma entrada do navegador. Você não insere um token de acesso ou token de atualização, um URI de redirecionamento, uma ID de organização, um endereço de servidor personalizado ou uma sandbox na conexão. O Workfront Fusion usa a credencial para obter um token de acesso do Adobe IMS e o renova quando necessário.

Ao criar a conexão, o Workfront Fusion verifica se ele pode obter um token e iniciar uma sessão com o serviço MCP do Adobe Journey Optimizer. Ele não executa uma ferramenta do Adobe Journey Optimizer nem chama um provedor de IA. Uma conexão bem-sucedida não prova que a conta técnica tem permissão para usar uma ferramenta ou sandbox específica.

>[!IMPORTANT]
>
>Nunca coloque segredos do cliente, tokens de acesso ou chaves do provedor de IA em prompts, no campo de nome da sandbox, no texto de entrada do cenário ou em capturas de tela.

Somente a conexão servidor a servidor é oferecida no campo **[!UICONTROL Conexão]** do módulo. O OAuth do usuário não é oferecido.

<!-- BECKY CHECK ME: The handoff says saved OAuth connections are not converted or deleted, but it has not been established that every existing scenario that uses an OAuth connection still opens and saves in the deployed editor. Get approved wording from the product owner about existing OAuth scenarios before publishing. Do not promise migration. -->

## Módulo MCP do Adobe Journey Optimizer e seus campos

Ao configurar o módulo MCP do Adobe Journey Optimizer, o Workfront Fusion exibe os campos listados abaixo. Junto com eles, outros campos podem ser exibidos, dependendo de fatores como seu nível de acesso no aplicativo ou serviço. Um título em negrito em um módulo indica um campo obrigatório.

Se você vir o botão de mapa acima de um campo ou função, poderá usá-lo para definir variáveis e funções para esse campo. Para obter mais informações, consulte [Mapear informações de um módulo para outro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Botão de alternância Mapear](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

No momento, há apenas um módulo no conector MCP do Adobe Journey Optimizer. As operações que o Adobe Journey Optimizer oferece são ferramentas que esse módulo usa. Eles não são módulos separados.

### Processar um prompt de usuário

Esse módulo envia um prompt de linguagem natural para o Adobe Journey Optimizer e retorna a resposta. Um modelo de IA usa as ferramentas selecionadas para executar a solicitação.

Este módulo não é interativo. Ele não funciona como um chat que solicita a aprovação de uma ação antes de ser executado. Se o processo de negócios exigir aprovação, inclua a aprovação no cenário antes do módulo Processar um prompt de usuário.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td><p>Para obter instruções sobre como conectar sua conta do Adobe Journey Optimizer ao Workfront Fusion, consulte <a href="#connect-adobe-journey-optimizer-mcp-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Journey Optimizer MCP ao Workfront Fusion</a> neste artigo.</p><p>Quando você seleciona uma conexão, o módulo carrega os campos da ferramenta.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Nome da sandbox]</td>
   <td><p>Opcional. Insira ou mapeie o nome exato da sandbox Adobe Journey Optimizer na qual você deseja que o prompt funcione. Este é um campo de texto, não uma lista. Para obter mais informações, consulte <a href="#sandbox-name" class="MCXref xref">Nome da sandbox</a> neste artigo.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ferramentas somente leitura (dica de servidor)]</td>
   <td><p>Select as ferramentas que o serviço Adobe Journey Optimizer MCP rotula como somente leitura e que o prompt pode usar. O número de ferramentas disponíveis aparece no rótulo do campo. Para selecionar todas, selecione <b>[!UICONTROL Select all]</b>. Select somente as ferramentas de que o prompt precisa. O rótulo somente leitura do serviço é uma dica, não uma garantia de que uma ferramenta não pode alterar os dados.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Gravar ferramentas (dica de servidor)]</td>
   <td><p>Select as ferramentas que o prompt pode usar para alterar algo, como criar ou atualizar um item. O número de ferramentas disponíveis aparece no rótulo do campo. O Select utiliza uma ferramenta de gravação somente quando a ação desejada exigir e o processo de negócios autorizá-la.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ferramentas com permissões desconhecidas]</td>
   <td><p>Esse campo aparece somente quando o serviço MCP do Adobe Journey Optimizer oferece ferramentas que não foram rotuladas como somente leitura ou como ferramentas de gravação. Analise cada ferramenta individualmente antes de selecioná-la. Não presuma que essas ferramentas sejam somente leitura.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Inserir seu prompt]</td>
   <td><p>Insira ou mapeie a tarefa que a IA executará. O prompt não pode ficar em branco. Pode chegar a 10.000 unidades de sequência de caracteres do JavaScript, contadas antes da remoção de espaços no início e no fim. Alguns caracteres, incluindo alguns emojis, contam como duas unidades. Indique a tarefa exata, o contexto de que a tarefa precisa e a ação pretendida.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Chave LLM] <i>(Opcional, avançado)</i></td>
   <td>
    <p>Select é a chave do seu provedor de IA. Se você deixar esse campo em branco, o módulo usará a IA gerenciada do Adobe, que o administrador do Fusion deve ter configurado. Para obter mais informações, consulte <a href="#ai-provider" class="MCXref xref">Provedor de IA</a> neste artigo.</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: Field order and labels come from the writer handoff, not from a screenshot. Confirm the exact labels (including Sandbox name and the (server hint) suffixes), the order of the fields, and whether LLM key appears first in the dialog as it does in the Customer Journey Analytics MCP module. Screenshots of the deployed module are still needed. -->

### Seleção da ferramenta {#tool-selection}

* O modelo de IA pode usar somente as ferramentas selecionadas. Se você selecionar nenhuma ferramenta, o modelo não terá ferramentas. Isso não significa que todas as ferramentas são permitidas.
* Mencionar uma ferramenta no prompt não a habilita.
* O módulo lê a lista de ferramentas do serviço conectado quando você seleciona a conexão. As ferramentas exibidas podem mudar. Se uma ferramenta que você selecionou não estiver mais disponível, ou se mover para outro grupo, abra novamente o módulo e selecione as ferramentas novamente.
* Os grupos somente leitura, gravação e desconhecidos refletem os rótulos do serviço. Eles não são uma decisão de autorização. Uma ferramenta no grupo somente leitura não é comprovadamente inofensiva.
* O prompt pode solicitar uma ação, como criar, atualizar, publicar, ativar, executar ou excluir algo, somente se você tiver selecionado uma ferramenta que possa fazer isso. O módulo não solicita confirmação antes da ação. Uma ferramenta permitida pode ser executada durante o cenário sem outra etapa de aprovação.
* Não selecione todas as ferramentas. Select o menor conjunto de que o prompt precisa.
* Mesmo se você não selecionar nenhuma ferramenta, o módulo ainda validará a conexão e chamará o provedor de IA. Não é um teste gratuito da sua conexão, e um provedor de IA pode cobrar por isso.

### Nome da sandbox {#sandbox-name}

O campo **[!UICONTROL Nome da sandbox]** fornece ao prompt uma única sandbox para trabalhar.

| Situação | O que o módulo faz |
| --- | --- |
| Insira um nome de sandbox | O Workfront Fusion envia o nome da sandbox com cada solicitação para o serviço MCP do Adobe Journey Optimizer e instrui o modelo de IA a usar esse nome para os argumentos da sandbox de ferramentas que precisam de um. |
| Deixe o campo em branco | O Workfront Fusion não envia nenhum nome de sandbox. O modelo de IA usa os nomes exatos da sandbox que seu prompt fornece quando uma ferramenta requer um. |
| Uma ferramenta requer uma sandbox, e nenhuma é fornecida ou o nome não está claro | O modelo de IA não chama essa ferramenta e a resposta solicita o nome exato da sandbox. O módulo não aguarda uma resposta. Adicione o nome da sandbox ao campo ou prompt e execute o cenário novamente. |
| O campo e o prompt nomeiam sandboxes diferentes | O modelo de IA é instruído a manter o nome da sandbox do campo. Evite conflitos como este. |

Lembre-se do seguinte:

* Insira o nome exato da sandbox, não o título ou a ID. O nome pode ter até 256 caracteres antes que espaços no início e no fim sejam removidos. Ele pode conter somente caracteres ASCII imprimíveis. Tabulações, quebras de linha e outros caracteres de controle não são permitidos.
* Não insira mais de um nome de sandbox no campo. Para trabalhar com mais de uma sandbox, deixe o campo em branco e nomeie cada sandbox no prompt, se a ferramenta selecionada permitir.
* Depois de alterar o nome da sandbox, verifique as seleções da ferramenta.
* Inserir um nome de sandbox não dá permissão à conta técnica para usar essa sandbox e não garante que o modelo de IA use o nome corretamente em cada chamada de ferramenta. Verifique os argumentos que as chamadas de ferramenta usaram nos detalhes da resposta.
* Os nomes de sandbox inseridos em versões anteriores da conexão ou do módulo são ignorados.

### Provedor de IA {#ai-provider}

O provedor de IA que o módulo usa é separado das credenciais do Adobe Journey Optimizer. A ID do cliente, o segredo do cliente e os escopos não são autenticados com o provedor de IA, e uma chave LLM não dá permissões à conta técnica. Se o provedor de IA não estiver configurado, o módulo retornará um erro. O processamento de um prompt pode incorrer em cobranças do seu provedor de IA.

* **IA gerenciada pela Adobe:** o módulo usa esse provedor se você deixar o campo **[!UICONTROL Chave do LLM]** em branco. Seu administrador do Fusion o configura. Se o administrador não tiver configurado o Adobe Managed AI, uma chave LLM em branco não funcionará.
* **OpenAI ou Anthropic:** Select uma chave LLM que contém o provedor e sua chave de API.
* **Amazon Bedrock:** Select uma chave LLM que contém a região, a ID da chave de acesso e a chave de acesso secreta.

<!-- BECKY CHECK ME: Confirm the LLM key dialog and the approved models and data handling with the owner, and confirm what to tell users about the administrator's Adobe Managed AI settings. The handoff says not to publish model names, regional availability, pricing, or entitlement claims without owner confirmation. -->

### Saída do módulo

O módulo retorna seus resultados na coleção **[!UICONTROL Data]**:

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>O texto da resposta do modelo de IA. Uma resposta de texto não prova que a operação descrita foi bem-sucedida.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>O registro da execução: ID da sessão, prompt original, hora de início, hora de término, duração total, status, resposta final, as chamadas de ferramenta e contagens do total, bem-sucedido e falha de chamadas de ferramenta.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls</code></td>
   <td>Uma entrada para cada chamada de ferramenta: ID, nome da ferramenta, nome do cliente, argumentos, hora inicial, hora final, duração, se teve êxito, sua ordem na sequência e sua saída. Use essas entradas para verificar qual ferramenta foi executada e quais argumentos ela usou.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>A execução foi condensada para o total de chamadas da ferramenta, chamadas bem-sucedidas, chamadas com falha, tempo de processamento e status.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Opcional. O uso do modelo de IA que o Workfront Fusion observou: status, número de solicitações do modelo, solicitações com informações de uso, tokens de entrada, tokens de saída, total de tokens e tokens de entrada de leitura e gravação em cache. Isso não é uma fatura e não inclui o uso pelo Adobe Journey Optimizer. A ausência de valores significa que o uso não foi relatado. Um valor de zero é um valor reportado.</td>
  </tr>
 </tbody>
</table>

Se a execução falhar, o módulo poderá retornar um erro em vez da saída acima. Verifique as saídas individuais da ferramenta, as mensagens de erro e o status antes de depender da resposta.

Prompts, valores mapeados, argumentos de ferramenta e resultados podem incluir informações confidenciais. Não inclua registros ou credenciais de clientes reais em prompts ou exemplos.

## Exemplos

Os prompts a seguir são apenas exemplos. Substitua cada espaço reservado por um valor real que você esteja autorizado a usar. Antes de usar um exemplo, abra o módulo e verifique o nome e os argumentos reais de cada ferramenta selecionada. Não confie no exemplo para escolher uma ferramenta.

<!-- BECKY CHECK ME: The handoff says these examples are writing examples, not executed or certified tool recipes, and that no successful customer-facing example has been verified. Recorded business-read attempts returned HTTP 403. Replace or confirm these examples after the owner provides an approved, bounded, non-mutating run. Do not name specific tools or add argument JSON until the live schema is checked. -->

### Recuperar um número limitado de itens

1. Select o nome da sandbox no campo **[!UICONTROL Nome da sandbox]**. Por exemplo, digite `<EXACT_SANDBOX_NAME>`.
1. O Select tem apenas uma ferramenta, uma ferramenta revisada do Adobe Journey Optimizer que lista jornadas.
1. No campo **[!UICONTROL Inserir seu prompt]**, digite:

   > Use apenas a ferramenta de listagem selecionada para recuperar no máximo cinco registros de jornada e resumir os identificadores e campos que ela realmente retorna. Não crie, atualize, publique, ative, execute ou exclua nada. Se a ferramenta não puder fazer isso ou se a entrada necessária estiver ausente, não chame e explique a limitação. Relatar erros de acesso em vez de inventar registros.

O limite de cinco registros e a instrução para não alterar nada são instruções para o modelo de IA. Elas não são aplicadas pelo Workfront Fusion. O que a ferramenta pode fazer depende da ferramenta e das permissões da conta técnica.

### Fornecer a sandbox no prompt

Deixe o campo **[!UICONTROL Nome da sandbox]** em branco e forneça o nome da sandbox no prompt:

> Na sandbox `<EXACT_SANDBOX_NAME>`, use apenas a ferramenta de listagem selecionada para recuperar no máximo cinco registros de jornada e resumir os identificadores e campos que ela realmente retorna. Não mude nada.

Sem um nome de sandbox no campo, o Workfront Fusion não envia nenhum nome de sandbox. Algumas ferramentas podem exigir mais contexto de solicitação, portanto, essa abordagem não funciona para todas as ferramentas.

### Explicar texto sem usar dados do Adobe Journey Optimizer

Select sem ferramentas e insira:

> Explique esta nota de planejamento de jornada em três pontos: `<NON-SENSITIVE_TEXT>`. Use somente o texto fornecido aqui. Não recupere nem modifique dados do Adobe Journey Optimizer.

O módulo ainda usa seu provedor de IA, o que pode gerar cobranças. Este exemplo não mostra acesso ao Adobe Journey Optimizer.

## Solução de problemas

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">O módulo ou a conexão servidor a servidor não está disponível</td>
   <td>O conector pode não estar disponível em seu ambiente ainda. Entre em contato com o administrador do Fusion. Reabra o módulo e selecione a conexão novamente para recarregar os campos.</td>
  </tr>
  <tr>
   <td role="rowheader">Não é possível criar a conexão porque a solicitação de token falhou</td>
   <td>Peça ao administrador para verificar a ID do cliente, o segredo do cliente e os escopos exatos que o Adobe Developer Console lista para a credencial do Adobe Journey Optimizer.</td>
  </tr>
  <tr>
   <td role="rowheader">A solicitação de token funciona, mas a verificação de conexão falha</td>
   <td>Um token sozinho não é suficiente. Verifique com o administrador o acesso à rede para o serviço Adobe Journey Optimizer MCP e as permissões de Adobe Journey Optimizer da conta técnica.</td>
  </tr>
  <tr>
   <td role="rowheader">Os campos da ferramenta não carregam</td>
   <td>Os campos de ferramenta são carregados somente após a validação da conexão e o módulo encontrar as ferramentas disponíveis. Verifique a conexão e a mensagem de erro exibida.</td>
  </tr>
  <tr>
   <td role="rowheader">Um erro informa que o nome da sandbox não é válido</td>
   <td>Insira o nome exato da sandbox, não o título ou a ID. Use somente caracteres ASCII imprimíveis, sem tabulações ou quebras de linha e com até 256 caracteres. Insira apenas um nome e mapeie um valor que seja texto.</td>
  </tr>
  <tr>
   <td role="rowheader">A resposta solicita uma sandbox ou outra entrada ausente</td>
   <td>Adicione o nome exato da sandbox ou outra entrada ausente ao campo ou prompt e execute o cenário novamente. O módulo não pode aguardar uma resposta durante uma execução.</td>
  </tr>
  <tr>
   <td role="rowheader">Um erro informa que uma ferramenta selecionada não está mais disponível</td>
   <td>Reabra o módulo, verifique a lista atual de ferramentas e selecione a ferramenta desejada novamente. O módulo não seleciona outra ferramenta para você.</td>
  </tr>
  <tr>
   <td role="rowheader">O serviço retorna HTTP 401 ou 403</td>
   <td>Verifique com o administrador do Adobe Journey Optimizer a autorização da conta técnica e o contexto da solicitação. Esses erros por si só não mostram qual função está ausente, se a sandbox existe ou se um escopo ou nome de sandbox diferente corrigiria o problema.</td>
  </tr>
  <tr>
   <td role="rowheader">Um erro informa que a configuração de IA está ausente</td>
   <td>Configure uma chave LLM para seu provedor de IA ou peça ao administrador do Fusion para configurar a IA gerenciada pela Adobe. Suas credenciais do Adobe Journey Optimizer não são credenciais do provedor de IA.</td>
  </tr>
  <tr>
   <td role="rowheader">A saída não tem chamadas de ferramenta</td>
   <td>Verifique se você selecionou ferramentas. Se você selecionou nenhum, o modelo não tem ferramentas. O modelo também pode ter decidido não chamar uma ferramenta, por exemplo, porque o contexto necessário estava ausente. Uma resposta sem chamadas de ferramenta não contém dados em tempo real do Adobe Journey Optimizer.</td>
  </tr>
  <tr>
   <td role="rowheader">A execução relata uma falha de processamento</td>
   <td>Revise o status e as saídas da ferramenta antes de executar o cenário novamente. O módulo não é repetido por conta própria e uma operação pode já ter sido executada antes do erro. Não execute um cenário novamente sem verificar se as ferramentas selecionadas podem alterar os dados.</td>
  </tr>
 </tbody>
</table>

## Limitações

* O módulo lê apenas uma página da lista de ferramentas do serviço conectado. Se o serviço dividir sua lista de ferramentas em várias páginas, algumas ferramentas poderão não ser exibidas.
* Os resultados são gerados por um modelo de IA. O módulo não garante que o modelo use ferramentas ou argumentos corretamente ou que permaneça dentro dos limites descritos em um prompt.
* O módulo não garante o comportamento somente leitura, impõe os argumentos da sandbox de cada chamada de ferramenta ou ignora permissões.
