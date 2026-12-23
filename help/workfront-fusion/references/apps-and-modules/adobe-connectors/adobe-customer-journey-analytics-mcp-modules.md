---
title: Módulos MCP do Adobe Customer Journey Analytics
description: Com os módulos MCP do Adobe Customer Journey Analytics, você pode consultar dados de análise usando prompts em linguagem natural e usar os resultados em seus cenários do Adobe Workfront Fusion.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '2183'
ht-degree: 11%
---
# Módulos MCP do Adobe Customer Journey Analytics

Use o Adobe Customer Journey Analytics MCP no Adobe Workfront Fusion para consultar o Customer Journey Analytics (CJA) usando prompts em linguagem natural e use os resultados em seus cenários. Você pode descobrir visualizações de dados, métricas, dimensões e outros componentes disponíveis, executar relatórios e, opcionalmente, criar ou atualizar componentes compatíveis por meio de ferramentas selecionadas explicitamente.

O aplicativo se conecta ao CJA usando as credenciais de servidor para servidor do Adobe IMS OAuth. Os dados e as operações disponíveis dependem das permissões do CJA da conta técnica e das ferramentas selecionadas no módulo.

Um provedor de IA processa o prompt e seleciona entre as ferramentas permitidas. As credenciais do CJA e do provedor de IA são separadas.

Para obter instruções sobre como criar um cenário, consulte os artigos em [Criar cenários: índice do artigo](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Para obter informações sobre módulos, consulte os artigos em [Módulos: índice do artigo](/help/workfront-fusion/references/modules/modules-toc.md).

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

* Acesso à organização da Customer Journey Analytics e às visualizações de dados que você deseja usar.
* Um projeto do Adobe Developer Console com credenciais OAuth de servidor para servidor e a API do Customer Journey Analytics.
* A conta técnica atribuída a um perfil de produto apropriado da API do CJA.
* **Acesso Somente Leitura do MCP** para descobrir componentes e executar relatórios ou **Acesso Completo do MCP** para operações de criação e atualização com suporte. A conta técnica também precisa das permissões subjacentes do CJA para cada ação solicitada.
* Um provedor de IA, configurado por meio da chave LLM do módulo ou pela configuração de IA gerenciada do Adobe do administrador do Fusion.

Para obter informações sobre como configurar perfis de produto, consulte [Permissões de MCP](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) na documentação do Adobe Analytics MCP.

## Conectar o Adobe Customer Journey Analytics MCP ao Workfront Fusion {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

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
      <td>Selecione se você está se conectando a um ambiente de produção ou não produção.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Type]</td>
      <td>Selecione se você está se conectando a uma conta de serviço ou a uma conta pessoal.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Insira a ID do cliente da credencial do servidor para servidor do Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Insira o segredo do cliente da credencial do Adobe Developer Console Server para servidor.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL IMS organization ID]</td>
      <td>Insira a ID da organização IMS associada à credencial e à organização da CJA que você deseja usar.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td><p>Insira a lista exata de escopos mostrada para a credencial Servidor para Servidor no Adobe Developer Console. Copie os escopos da credencial. Não use escopos de uma integração antiga usuário-OAuth.</p><p>A conta técnica precisa de um perfil de produto da API do CJA com Acesso somente leitura de MCP, ou Acesso completo de MCP para criação e atualização, além das permissões subjacentes do CJA.</p></td>
     </tr>
    </tbody>
   </table>

1. Clique em **[!UICONTROL Continuar]** para criar a conexão e retornar ao módulo.

Esta conexão não usa uma entrada do navegador. Você não precisa configurar um URI de redirecionamento ou fornecer um token de atualização. O Workfront Fusion obtém um token de acesso do Adobe IMS usando a credencial e o renova quando necessário.

A criação de uma conexão verifica a autenticação e inicializa a conexão com o servidor MCP. Ele não executa um relatório do Analytics nem chama um provedor de IA. Uma conexão bem-sucedida não prova que uma ferramenta ou visualização de dados específica está autorizada para a conta técnica.

Nunca coloque segredos do cliente, tokens de acesso ou chaves do provedor de IA em prompts, texto de entrada de cenário ou capturas de tela.

## Módulo MCP do Adobe Customer Journey Analytics e seus campos

Ao configurar o módulo MCP do Adobe Customer Journey Analytics, o Workfront Fusion exibe os campos listados abaixo. Junto com eles, outros campos podem ser exibidos, dependendo de fatores como seu nível de acesso no aplicativo ou serviço. Um título em negrito em um módulo indica um campo obrigatório.

Se você vir o botão de mapa acima de um campo ou função, poderá usá-lo para definir variáveis e funções para esse campo. Para obter mais informações, consulte [Mapear informações de um módulo para outro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Botão de alternância Mapear](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

No momento, há apenas um módulo no conector MCP do Adobe Customer Journey Analytics. Os relatórios e as operações de componentes são ferramentas que esse módulo usa. Eles não são módulos separados.

### Processar um prompt de usuário

Esse módulo envia um prompt de linguagem natural para o Customer Journey Analytics e retorna a resposta. Um modelo de IA usa as ferramentas selecionadas para executar a solicitação.

Este módulo não é interativo. Ele não funciona como uma sessão de bate-papo que solicita a aprovação de uma operação de gravação antes de ser executado. Se o processo de negócios exigir aprovação, inclua a aprovação no cenário antes de uma etapa que possa gravar ou modificar seus dados.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Chave LLM] <i>(Opcional, avançado)</i></td>
   <td>
    <p>Select é a chave do seu provedor de IA. Deixe esse campo em branco somente se o administrador do Fusion tiver configurado o Adobe Managed AI.</p>
    <ul>
     <li><p><b>OpenAI ou Anthropic</b>: o Select é uma chave que contém o provedor e a chave da API. As configurações de modelo e token dependem da configuração da chave.</p></li>
     <li><p><b>Amazon Bedrock</b>: Select uma chave que contém a região, a ID da chave de acesso e a chave de acesso secreta.</p></li>
    </ul>
    <p>As credenciais do CJA não são autenticadas com o provedor de IA. Se nenhum provedor estiver configurado, o módulo retornará um erro. O processamento de um prompt pode incorrer em cobranças do seu provedor de IA.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td><p>Para obter instruções sobre como conectar sua conta do Customer Journey Analytics ao Workfront Fusion, consulte <a href="#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Customer Journey Analytics MCP ao Workfront Fusion</a> neste artigo.</p><p>Quando você seleciona uma conexão, o módulo carrega os campos da ferramenta.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ferramentas somente leitura (dica de servidor)]</td>
   <td><p>Select as ferramentas somente leitura que o prompt pode usar. O número de ferramentas disponíveis aparece no rótulo do campo. Para selecionar todas, selecione **[!UICONTROL Select all]**.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Gravar ferramentas (dica de servidor)]</td>
   <td><p>Select as ferramentas que o prompt pode usar para alterar algo, como criar ou atualizar um componente. Select somente as ferramentas necessárias. O número de ferramentas disponíveis aparece no rótulo do campo. Para selecionar todas, selecione **[!UICONTROL Select all]**.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ferramentas com permissões desconhecidas]</td>
   <td><p>Este campo aparece somente quando algumas ferramentas não têm uma anotação somente leitura reconhecida. Revise essas ferramentas antes de ativá-las.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Inserir seu prompt]</td>
   <td><p>Insira ou mapeie a pergunta ou operação que você deseja que a IA faça. O prompt pode ter até 10.000 unidades de sequência de caracteres do JavaScript. Alguns personagens, incluindo alguns emojis, contam como dois.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ID de exibição de dados]</td>
   <td><p>Opcional. Insira ou mapeie a ID de uma visualização de dados. O módulo informa ao modelo de IA para usar essa ID nas ferramentas que precisam. Isso não restringe quais dados a conexão pode acessar. O acesso é controlado pela CJA.</p></td>
  </tr>
 </tbody>
</table>

#### Seleção da ferramenta

* O modelo de IA pode usar somente as ferramentas selecionadas. Se você selecionar nenhuma ferramenta, o modelo não terá ferramentas. Isso não significa que todas as ferramentas são permitidas.
* Mencionar uma ferramenta no prompt não a habilita.
* A lista de ferramentas é proveniente do servidor conectado. Se uma ferramenta selecionada não estiver mais disponível ou alterar grupos, abra novamente o módulo e atualize a seleção.
* Os grupos refletem anotações do servidor. Eles não garantem que uma ferramenta seja inofensiva ou autorizada. Por exemplo, uma ferramenta como o `setDefaultSessionDataViewId` pode alterar o estado persistente do servidor, mesmo que o servidor o classifique como somente leitura. Não o selecione para emissão de relatórios comuns, a menos que você deseje essa alteração.
* Para gravar, solicite a operação explicitamente no prompt e selecione apenas as ferramentas necessárias. As permissões do CJA ainda se aplicam. A lista de ferramentas selecionada é aplicada. As instruções no prompt não são um limite de segurança equivalente.

#### Visualizações de dados

O campo **[!UICONTROL ID de visualização de dados]** orienta o modelo de IA. Ela não restringe quais ferramentas podem acessar quais visualizações de dados.

* Para trabalhar com uma visualização de dados, insira a ID no campo e identifique a visualização de dados no prompt. Verifique a trilha de auditoria para verificar a ID que foi realmente usada.
* Para trabalhar com várias visualizações de dados, identifique-as no prompt e indique se cada uma deve ser processada, apenas as primeiras ou uma específica. Deixe o campo **[!UICONTROL ID da visualização de dados]** em branco. Uma lista de IDs por si só não informa de maneira confiável o modelo para analisar todas elas.
* Não adicione totais de visualizações de dados diferentes, a menos que tenha confirmado que eles são comparáveis e não se sobrepõem.

#### Saída

O módulo retorna seus resultados na coleção **[!UICONTROL Data]**:

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>A resposta final do modelo de IA, em linguagem natural. Não é um esquema de relatório garantido.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>Detalhes sobre a execução, incluindo o prompt, o identificador da sessão, o tempo e as chamadas de ferramenta quando o tempo de execução as relata.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls[]</code></td>
   <td>As ferramentas que foram chamadas, com seus argumentos, saída, se tiveram êxito, sequência e tempo. Os nomes das ferramentas na trilha de auditoria podem incluir um prefixo de servidor. Por exemplo, <code>cja__runReport</code> corresponde a <code>runReport</code> no campo de ferramenta.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>Contagens de resumo, o status e o tempo de processamento.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Opcional. O número de solicitações e tokens de IA relatados pelo tempo de execução. Esta não é uma métrica comercial do CJA ou um demonstrativo de faturamento. As contagens podem estar ausentes ou parciais.</td>
  </tr>
 </tbody>
</table>

Para verificar os resultados de um relatório, observe as chamadas de ferramenta e sua saída na trilha de auditoria, não apenas a resposta final. Uma resposta pode ser bem-sucedida sem chamar qualquer ferramenta do CJA.

Um zero que a API de relatórios retorna é um resultado válido para essa visualização de dados, métrica, filtros e período. Isso não significa que sua organização não tenha dados de análise. Linhas ausentes, dados indisponíveis e erros da ferramenta não são zeros.

Trate os resultados da análise e as trilhas de auditoria como dados confidenciais e aplique seus controles normais de acesso, retenção e compartilhamento.

## Exemplos

Estes são exemplos de prompts. Os resultados dependem das suas permissões e dos seus dados. Substitua os espaços reservados por valores que você está autorizado a usar. O Select seleciona as ferramentas listadas para cada exemplo nos campos de ferramenta e deixa as ferramentas de gravação e as ferramentas de permissão desconhecidas desmarcadas.

### Exemplo: descobrir visualizações de dados acessíveis

Select a ferramenta `findDataViews` e use o seguinte prompt:

```text
List the CJA data views accessible to this connection.
Return their actual names and IDs.
Report errors or empty results honestly.
Do not create or modify anything.
```

### Exemplo: descobrir métricas e dimensões

Select as ferramentas `findMetrics` e `findDimensions` e use o seguinte prompt:

```text
For data view <DATA_VIEW_ID>, retrieve up to five metrics and five
dimensions. Return the actual names and IDs, grouped by type.
Use only retrieved results. Do not create or modify anything.
```

### Exemplo: executar um relatório diário

Select as ferramentas `describeCja`, `findMetrics`, `findDimensions` e `runReport` e use o seguinte prompt:

```text
For data view <DATA_VIEW_ID>, discover an available count metric
and daily time dimension. Run a daily report from <START_DATE>
through <END_DATE>, inclusive, using the tool's supported date format.

Return the actual data-view ID, metric and dimension names and IDs,
the exact date range, and the daily values.
Do not invent values or substitute missing data with zero.
Report any error or missing required component.
Do not create or modify anything.
```

Use datas explícitas e um período que você saiba que contém dados.

## Solução de problemas

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">A conexão não pode obter um token Adobe IMS</td>
   <td>Verifique a ID do cliente, o segredo do cliente, os escopos e a organização. Copie os escopos da credencial na Adobe Developer Console. Não cole credenciais nos threads de suporte.</td>
  </tr>
  <tr>
   <td role="rowheader">Erro de autorização ou permissão</td>
   <td>Verifique o perfil de produto da conta técnica, o acesso MCP e a permissão subjacente do CJA para a ação solicitada. Depois de alterar as permissões, reconecte-se como o guia de permissões do Adobe MCP direciona.</td>
  </tr>
  <tr>
   <td role="rowheader">Os campos da ferramenta não são carregados ou uma ferramenta selecionada não está mais disponível</td>
   <td>Verifique a conexão, reabra o módulo e atualize a seleção de ferramenta.</td>
  </tr>
  <tr>
   <td role="rowheader">O módulo retorna um erro em que a IA gerenciada pela Adobe requer um URL de gateway e uma chave de API</td>
   <td>Peça ao administrador do Fusion para configurar a IA gerenciada pelo Adobe ou selecione uma chave de LLM compatível no módulo. Essas não são credenciais do CJA.</td>
  </tr>
  <tr>
   <td role="rowheader">A resposta é amigável, mas não tem resultados do CJA</td>
   <td>Verifique a trilha de auditoria. Select somente as ferramentas de que sua solicitação precisa. Uma saudação não precisa do CJA.</td>
  </tr>
  <tr>
   <td role="rowheader">Um relatório tem êxito, mas mostra zeros</td>
   <td>Compare as mesmas visualizações de dados, métricas, filtros e datas no CJA Workspace. Não presuma que todos os seus dados estão vazios.</td>
  </tr>
  <tr>
   <td role="rowheader">Somente uma visualização de dados é consultada, embora você tenha listado várias</td>
   <td>Instrua o prompt a percorrer cada visualização de dados e limitar o escopo. Verifique o <code>dataViewId</code> de cada chamada de ferramenta na trilha de auditoria.</td>
  </tr>
  <tr>
   <td role="rowheader">O token expira enquanto o prompt é executado</td>
   <td>Verifique a trilha de auditoria e valide a conexão antes de tentar novamente. O módulo não reproduz automaticamente o prompt após um erro 401, e chamadas anteriores podem já ter dados gravados.</td>
  </tr>
 </tbody>
</table>

## Limitações

* O módulo lê uma página da lista de ferramentas do servidor. Se o catálogo do servidor tiver mais de uma página, as ferramentas nas páginas posteriores talvez não sejam exibidas.
* A execução da ferramenta depende do provedor e do modelo de IA, dos esquemas da ferramenta, das suas permissões e dos seus dados. O número de chamadas de ferramenta, o tempo e o custo do token variam.
* Workflows de gravação são executados automaticamente. O Workfront Fusion não fornece uma etapa de aprovação geral ou uma reversão.

