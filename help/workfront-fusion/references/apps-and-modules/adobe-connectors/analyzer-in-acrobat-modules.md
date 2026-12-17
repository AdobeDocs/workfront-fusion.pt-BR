---
title: Analisador em módulos do Acrobat
description: Em um cenário do Adobe Workfront Fusion, é possível fazer upload de documentos no Analyzer no Acrobat, pesquisar documentos processados e recuperar os insights estruturados extraídos deles.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 30%
---
# Módulos do [!DNL Analyzer in Acrobat]

Em um cenário do Adobe Workfront Fusion, é possível carregar documentos para [!DNL Analyzer in Acrobat], pesquisar documentos processados e recuperar os insights estruturados extraídos deles.

O [!DNL Analyzer in Acrobat] processa documentos (PDF, DOC e DOCX) e extrai deles insights estruturados e auditáveis. Você pode usar os valores extraídos para automatizar workflows. Por exemplo, você pode preencher um formulário de um contrato anexado a uma solicitação.

Para obter instruções sobre como criar um cenário, consulte os artigos em [Criar cenários: índice do artigo](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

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

Para usar os módulos do [!DNL Analyzer in Acrobat], você deve ter uma Conta Técnica na Adobe Developer Console. Uma conta técnica usa autenticação de servidor para servidor OAuth, de modo que a conexão não depende do logon de um usuário individual.

Para criar uma Conta Técnica, é necessário ter acesso de Desenvolvedor ou ser Administrador do Sistema da organização.

Para obter instruções sobre como criar uma conta técnica, consulte a [Visão geral da API REST do Adobe Acrobat Analyzer](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer) na documentação para desenvolvedores do Adobe Acrobat Sign.

Para carregar documentos, a conexão deve agir em nome de um usuário. Esse usuário deve estar na mesma conta da Conta técnica e deve ser para ela. Para obter informações sobre o Adobe Acrobat de um usuário, consulte &quot;Habilitar acesso X em nome de&quot; na [Visão geral da API REST do incluir na lista de permissões Analyzer](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer).

## Conectar o [!DNL Analyzer in Acrobat] ao Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

Para criar uma conexão com [!DNL Analyzer in Acrobat], você precisa da ID do cliente, do segredo do cliente e dos escopos da credencial OAuth Server para servidor no seu projeto do Adobe Developer Console. Para obter informações, consulte [Pré-requisitos](#prerequisites).

1. Em qualquer módulo [!DNL Analyzer in Acrobat], clique em **[!UICONTROL Adicionar]** ao lado do campo **[!UICONTROL Conexão]**.
1. Preencha os seguintes campos:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Insira um nome para a conexão.</td>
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
      <td role="rowheader">[!UICONTROL Ambiente do Adobe IMS] (Avançado)</td>
      <td>O Select é o ambiente do Adobe IMS que emite o token de acesso para suas credenciais. O padrão é <b>[!UICONTROL Produção]</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Usuário em nome]</td>
      <td>
       <p>Insira o usuário para o qual esta conexão atua, no formato <code>email:{email}</code> ou <code>userid:{userGuid}</code>.</p>
       <p>Este campo é necessário para carregar documentos. É opcional para outras operações. O usuário deve estar na mesma conta da Conta técnica da e deve ser. Se você deixar esse campo vazio, o chamador será retirado do token de acesso.</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Insira a ID do cliente da sua credencial do Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Segredo do cliente]</td>
      <td>Insira o segredo do cliente da sua credencial do Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Insira os escopos separados por vírgula da credencial do Adobe Developer Console. O padrão é <code>openid,AdobeID,additional_info.projectedProductContext</code>.</td>
     </tr>
    </tbody>
   </table>

1. Clique em **[!UICONTROL Continuar]** para criar a conexão e retornar ao módulo.

## Módulos do [!DNL Analyzer in Acrobat] e seus campos

Ao configurar módulos do [!DNL Analyzer in Acrobat], o Workfront Fusion exibe os campos listados abaixo. Junto com eles, outros campos do [!DNL Analyzer in Acrobat] podem ser exibidos, dependendo de fatores como seu nível de acesso no aplicativo ou serviço. Um título em negrito em um módulo indica um campo obrigatório.

Se você vir o botão de mapa acima de um campo ou função, poderá usá-lo para definir variáveis e funções para esse campo. Para obter mais informações, consulte [Mapear informações de um módulo para outro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Botão de alternância Mapear](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Documentos](#documents)
* [Atributos](#attributes)
* [Outras](#other)

### Documentos

* [Localizar documentos](#find-documents)
* [Obter valores extraídos](#get-extracted-values)
* [Fazer upload de um documento](#upload-a-document)

#### [!UICONTROL Localizar documentos]

Este módulo pesquisa documentos ou recupera o status de processamento.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obter instruções sobre como conectar sua conta do [!DNL Analyzer in Acrobat] ao Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer no Acrobat para Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expressão de filtro]</td>
   <td>Insira ou mapeie uma expressão de filtro, como um objeto [!DNL Analyzer in Acrobat] <code>FilterExpression</code>. O objeto dá suporte a <code>andExpressions</code> ou <code>filter</code> aninhados.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Limit]</td>
   <td>Insira ou mapeie o número máximo de documentos que você deseja que o módulo retorne durante cada ciclo de execução do cenário. O padrão é <code>10</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL IDs de Documento]</td>
   <td>Para cada documento que você deseja localizar, clique em <b>Adicionar item</b> e insira ou mapeie a ID do documento.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID da Coleção]</td>
   <td>Insira ou mapeie a ID da coleção que contém os documentos que você deseja localizar.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID do Conector]</td>
   <td>Insira ou mapeie a ID do conector de onde os documentos vieram.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL IDs de Atributo]</td>
   <td>Para cada atributo pelo qual você deseja filtrar os documentos, clique em <b>Adicionar item</b> e insira ou mapeie a ID do atributo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Statuses]</td>
   <td>Para cada status de processamento pelo qual você deseja filtrar os documentos, clique em <b>Adicionar item</b> e selecione o status.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Obter valores extraídos]

Esse módulo recupera detalhes do documento e valores de atributo extraídos.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obter instruções sobre como conectar sua conta do [!DNL Analyzer in Acrobat] ao Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer no Acrobat para Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Document ID]</td>
   <td>Insira ou mapeie a ID do documento do qual deseja recuperar os detalhes e os valores extraídos.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID da Coleção]</td>
   <td>Insira ou mapeie a ID da coleção que contém o documento.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Carregar um documento]

Este módulo carrega um documento para [!DNL Analyzer in Acrobat] para processamento.

>[!NOTE]
>
>Para carregar documentos, é necessário o campo **[!UICONTROL Usuário em nome]** em sua conexão.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obter instruções sobre como conectar sua conta do [!DNL Analyzer in Acrobat] ao Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer no Acrobat para Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Source file]</td>
   <td>Selecione um arquivo de origem de um módulo anterior ou mapeie o nome e os dados do arquivo de origem.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL IDs de Coleção]</td>
   <td>Para cada coleção à qual você deseja adicionar o documento, clique em <b>Adicionar item</b> e insira ou mapeie a ID da coleção.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Atributos

* [Localizar atributos relevantes](#find-relevant-attributes)

#### [!UICONTROL Localizar atributos relevantes]

Este módulo recupera os grupos de atributos disponíveis para pesquisa.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obter instruções sobre como conectar sua conta do [!DNL Analyzer in Acrobat] ao Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer no Acrobat para Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Inclui]</td>
   <td>Para cada fonte de atributo que você deseja incluir na resposta, clique em <b>Adicionar item</b> e insira ou mapeie a fonte. Se você não adicionar nenhum, o padrão do módulo será <code>user</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expandir]</td>
   <td>Para cada campo adicional que você deseja incluir na resposta, clique em <b>Adicionar item</b> e insira ou mapeie o campo. Se você não adicionar nenhum, a resposta não será expandida.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Excluir]</td>
   <td>Para cada estado de atributo que você deseja excluir da resposta, clique em <b>Adicionar item</b> e insira ou mapeie o estado. Se você não adicionar nenhum, nenhum atributo será excluído.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID da Coleção]</td>
   <td>Insira ou mapeie a ID (UUID) de uma coleção para filtrar os atributos.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Outras

* [Fazer uma chamada de API personalizada](#make-a-custom-api-call)

#### [!UICONTROL Fazer uma chamada de API personalizada]

Este módulo faz uma chamada de API personalizada para a API [!DNL Analyzer in Acrobat] da sua organização.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obter instruções sobre como conectar sua conta do [!DNL Analyzer in Acrobat] ao Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer no Acrobat para Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>Insira um caminho relativo para sua URL de base [!DNL Analyzer in Acrobat].</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL Method]</p> </td> 
   <td> <p>Selecione o método de solicitação HTTP necessário para configurar a chamada de API. Para obter mais informações, consulte <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Métodos de solicitação HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Headers]</td> 
   <td> <p>Adicione os cabeçalhos da solicitação no formulário de um objeto JSON padrão.</p> <p>Por exemplo, <code>{"Content-type":"application/json"}</code></p> <p> O Workfront Fusion adiciona cabeçalhos de autorização automaticamente.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Query String]</td> 
   <td> <p>Insira a string de consulta da solicitação. Para cada par chave/valor, clique em <b>Adicionar item</b> e insira a chave e o valor.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Body]</td> 
   <td> <p>Adicione o conteúdo do corpo para a chamada de API na forma de um objeto JSON padrão.</p> <p>Observação:  <p>Ao usar instruções condicionais, como <code>if</code> em seu JSON, coloque as aspas fora da instrução condicional.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

