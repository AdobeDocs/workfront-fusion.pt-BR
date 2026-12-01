---
title: Módulos do Jira
description: Em um cenário do Adobe Workfront Fusion, é possível automatizar workflows que usam o Software Jira, bem como conectá-lo a vários aplicativos e serviços de terceiros.
author: Becky
feature: Workfront Fusion
exl-id: b74a3618-c4a1-4965-a88d-1643bfab12db
TQID: 'https://experienceleague.adobe.com/fSi-9BIxl4qI-Vz7Yw9WJoqIX-GlmYDc5u-PGSh5mfc'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: d0ff8957e8fa6f1871debc7da17255f206918251
workflow-type: tm+mt
source-wordcount: '2703'
ht-degree: 22%
---
# Módulos do Jira

>[!NOTE]
>
>Essas instruções se aplicam à nova versão do conector Jira, que é simplesmente rotulada como Jira. Para obter instruções sobre os conectores herdados do Jira Cloud e do Jira Server, consulte [Módulos de software do Jira](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/jira-software-modules.md).

Em um cenário do Adobe Workfront Fusion, é possível automatizar workflows que usam o Jira, bem como conectá-lo a vários aplicativos e serviços de terceiros.

O conector Jira pode ser usado para o Jira Cloud e o Jira Data Server.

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
   <p>Se sua organização tiver um pacote Workfront Select ou Prime, ele não inclui o Workfront Automation and Integration. É necessário comprar o Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Para obter mais detalhes sobre as informações contidas nesta tabela, consulte [Requisitos de acesso na documentação](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Para obter informações sobre licenças do Adobe Workfront Fusion, consulte [Licenças do Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Pré-requisitos

* Para usar módulos Jira, você deve ter uma conta Jira.
* Você deve ter acesso ao Jira Developer Console para criar um aplicativo OAuth2 no Jira.

## Conectar o Jira ao Workfront Fusion

O procedimento para criar uma conexão com o Jira depende do tipo de conta e do método de autenticação que você está usando. Use uma conexão de conta pessoal quando uma conexão estiver associada a um usuário individual do Jira. Use uma conexão de conta de serviço quando a conexão precisar ser executada usando uma automação dedicada ou identidade de não usuário.

No campo **Tipo de conexão**, selecione o método de autenticação apropriado para sua conta Jira:

* [Criar uma conexão OAuth2 com Jira](#create-an-oauth2-connection-to-jira)
* [Criar uma conexão básica com o Jira](#create-a-basic-connection-to-jira)
* [Criar uma conexão de token de API de conta de serviço com o Jira](#create-a-service-account-api-token-connection-to-jira)
* [Criar uma conexão OAuth2 de conta de serviço com o Jira](#create-a-service-account-oauth2-connection-to-jira)

### Criar uma conexão OAuth2 com Jira

Para criar uma conexão OAuth2 com o Jira, você deve criar um aplicativo no Jira antes de configurar a conexão no Fusion.

* [Criar um aplicativo OAuth2 no Jira](#create-an-oauth2-application-in-jira)
* [Configurar a conexão OAuth2 no Fusion](#configure-the-oauth2-connection-in-fusion)

#### Criar um aplicativo OAuth2 no Jira

>[!IMPORTANT]
>
>Você deve ter acesso ao Jira Developer Console para criar e configurar um aplicativo OAuth2 para sua conexão com o Jira.

1. Vá para a [Jira Developer Console](https://developer.atlassian.com/console.myapps/).
1. Na área Meus aplicativos, clique em **Criar** e selecione **Integração com o OAuth 2.0**.
1. Insira um nome para a integração, aceite os termos do desenvolvedor e clique em **Criar**.

   O aplicativo é criado e você é levado para a área de configuração do aplicativo.
1. Clique em **Permissões** no painel de navegação esquerdo.
1. Na área Permissões, localize a linha **API Jira**.
1. Clique em **Adicionar** na linha da API Jira e em **Continuar** na mesma linha.
1. Habilite os seguintes escopos:

   * Exibir dados de problemas do Jira (`read:jira-work`)
   * Exibir perfis de usuário (`read:jira-user`)
   * Criar e gerenciar problemas (`write:jira-work`)

1. Na navegação à esquerda, clique em **Autorização**.
1. Clique em **Adicionar** na linha para a autorização OAuth 2.0.
1. No campo **URL de Retorno de Chamada**, insira uma das seguintes URLs, com base no seu data center do Workfront Fusion:

   | Data center Fusion | URL de retorno de chamada |
   |---|---|
   | EUA | `https://app.workfrontfusion.com/oauth/cb/workfront-jira2` |
   | UE | `https://app-eu.workfrontfusion.com/oauth/cb/workfront-jira2` |
   | Azure | `https://app-az.workfrontfusion.com/oauth/cb/workfront-jira2` |

1. Na navegação à esquerda, clique em **Configurações**.
1. (Opcional) Insira uma descrição no campo Descrição e clique em **Salvar alterações** nesse campo.
1. Copie a ID do cliente e o Segredo do cliente da área Configurações para um local seguro ou deixe esta página aberta ao configurar a conexão no Fusion.
1. Continue para [Configurar a conexão OAutt2 no Fusion](#configure-the-oauth2-connection-in-fusion)

#### Configurar a conexão OAuth2 no Fusion

1. Em qualquer módulo Jira, clique em **Adicionar** ao lado do campo Conexão.
1. Configure os seguintes campos:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"> <p>Tipo de conexão</p> </td> 
      <td> <p>Selecione <b>OAuth 2</b>.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"> <p>Nome da conexão</p> </td> 
      <td> <p>Insira um nome para a nova conexão.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">URL do serviço</td>
      <td>Insira o URL da instância do Jira. Este é o endereço que você usa para acessar o Jira.</td>
     </tr>
     <tr>
      <td role="rowheader">Tipo de conta Jira</td>
       <td>Selecione se você está se conectando ao Jira Cloud ou ao Jira Data Center.</td>
     </tr>
     <tr> 
      <td role="rowheader">ID do cliente</td> 
      <td> <p>Insira a ID do cliente do aplicativo Jira criado em <a href="#create-an-oauth2-application-in-jira" class="MCXref xref" data-mc-variable-override="">Criar um aplicativo OAuth2 no Jira</a>.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Segredo do cliente</td> 
      <td> <p>Insira o Segredo do cliente do aplicativo Jira que você criou em <a href="#create-an-oauth2-application-in-jira" class="MCXref xref" data-mc-variable-override="">Criar um aplicativo OAuth2 no Jira</a>.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Escopos adicionais</td> 
      <td>Insira os escopos adicionais que deseja adicionar a esta conexão.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Versão da API</td> 
      <td>Selecione a versão da API Jira à qual você deseja que essa conexão se conecte.</td> 
     </tr> 
    </tbody> 
   </table>

1. Clique em **[!UICONTROL Continuar]** para criar a conexão e voltar para o módulo.

### Criar uma conexão básica com o Jira

A criação de uma conexão básica com o Jira difere dependendo se você está criando uma conexão com o Jira Cloud ou o Data Center do Jira.

* [Criar uma conexão básica com a Jira Cloud](#create-a-basic-connection-to-jira-cloud)
* [Criar uma conexão básica com o data center Jira](#create-a-basic-connection-to-jira-data-center)

#### Criar uma conexão básica com a Jira Cloud

>[!IMPORTANT]
>
> Para criar uma conexão básica com a Jira Cloud, você deve ter um token de API Jira.
>O token Jira **deve** ter pelo menos o escopo `read:jira-user` para criar uma conexão.
>Para obter instruções sobre como adquirir um token de API Jira, consulte [Gerenciar tokens de API para sua conta Atlassian](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account) na documentação da Atlassian.


1. Em qualquer módulo Jira, clique em **Adicionar** ao lado do campo Conexão.
1. Configure os seguintes campos:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"> <p>Tipo de conexão</p> </td> 
      <td> <p>Selecione <b>Básico</b> para esta conexão.</p></td>
     </tr> 
     <tr> 
      <td role="rowheader"> <p>Nome da conexão</p> </td> 
      <td> <p>Insira um nome para a nova conexão.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">URL do serviço</td>
      <td>Insira o URL da instância do Jira. Este é o endereço que você usa para acessar o Jira.</td>
     </tr>
     <tr>
      <td role="rowheader">Tipo de conta Jira</td>
       <td>Selecione se você está se conectando ao Jira Cloud ou ao Jira Data Center.</td>
     </tr>
     <tr> 
      <td role="rowheader">Email</td> 
      <td>Insira seu endereço de email.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Token de API</td> 
      <td>Insira seu token de API.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Versão da API</td> 
      <td>Selecione a versão da API Jira à qual você deseja que essa conexão se conecte.</td> 
     </tr> 
    </tbody> 
   </table>

1. Clique em **[!UICONTROL Continuar]** para criar a conexão e voltar para o módulo.

#### Criar uma conexão básica com o data center Jira

>[!IMPORTANT]
>
> Para criar uma conexão básica com o Data Center Jira, você deve ter um token de acesso pessoal (PAT) Jira.
>Para obter instruções sobre como adquirir um token de acesso pessoal Jira, consulte [Gerenciar tokens de API para sua conta Atlassian](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html) na documentação da Atlassian.
>Para considerações sobre como criar o PAT, consulte [Configurar o PAT](#configure-your-pat) neste artigo.

1. Em qualquer módulo Jira, clique em **Adicionar** ao lado do campo Conexão.
1. Configure os seguintes campos:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"> <p>Tipo de conexão</p> </td> 
      <td> <p>Selecione <b>Básico</b> para esta conexão.</p></td>
     </tr> 
     <tr> 
      <td role="rowheader"> <p>Nome da conexão</p> </td> 
      <td> <p>Insira um nome para a nova conexão.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">URL do serviço</td>
      <td>Insira o URL da instância do Jira. Este é o endereço que você usa para acessar o Jira.</td>
     </tr>
     <tr>
      <td role="rowheader">Tipo de conta Jira</td>
       <td>Selecione se você está se conectando ao Jira Cloud ou ao Jira Data Center.</td>
     </tr>
     <tr> 
      <td role="rowheader">PAT (token de acesso pessoal)</td> 
      <td>Insira seu token de acesso pessoal do Jira.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Versão da API</td> 
      <td>Selecione a versão da API Jira à qual você deseja que essa conexão se conecte.</td> 
     </tr> 
    </tbody> 
   </table>

1. Clique em **[!UICONTROL Continuar]** para criar a conexão e voltar para o módulo.

##### Configurar o PAT

Para criar uma conexão básica com o Data Center Jira, você deve ter um token de acesso pessoal (PAT) Jira.

Para obter instruções sobre como adquirir um token de acesso pessoal Jira, consulte [Gerenciar tokens de API para sua conta Atlassian](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html) na documentação da Atlassian.

Talvez você precise das seguintes informações ao configurar seu PAT

* URLs de redirecionamento

  | Data center Fusion | Redirecionar URL |
  |---|---|
  | EUA | `https://app.workfrontfusion.com/oauth/cb/workfront-jira` |
  | UE | `https://app-eu.workfrontfusion.com/oauth/cb/workfront-jira` |
  | Azure | `https://app-az.workfrontfusion.com/oauth/cb/workfront-jira` |

* Configurações de arquivo

Para usar um PAT, você deve habilitar o seguinte nos arquivos `jira/bin/WEB-INF/classes`, no arquivo `jira-config.properties`:

* `jira.rest.auth.allow.basic = true`
* `jira.rest.csrf.disabled = true`

Se este arquivo não existir, você deve criá-lo.

### Criar uma conexão de token de API de conta de serviço com o Jira

Use esta opção para uma conta de serviço Jira autenticada com um token de API. No campo **Tipo de conexão**, selecione **Token de API de conta de serviço**.

>[!IMPORTANT]
>
>O token Jira **deve** ter pelo menos o escopo `read:jira-user` para criar uma conexão.


1. Em qualquer módulo Jira, clique em **Adicionar** ao lado do campo **Conexão**.
1. No campo **Tipo de conexão**, selecione **Token de API de conta de serviço**.
1. Insira um **Nome da conexão**.
1. Insira a **URL do serviço** para sua instância do Jira.
1. Selecione o **tipo de conta Jira** apropriado.
1. Insira o token da API para a conta de serviço Jira.
1. Selecione a **versão da API** que você deseja que esta conexão use.
1. Clique em **Continuar** para criar a conexão e retornar ao módulo.

### Criar uma conexão OAuth2 de conta de serviço com o Jira

Use esta opção para uma conta de serviço Jira autenticada com OAuth 2. No campo **Tipo de conexão**, selecione **OAuth 2** da conta de serviço.

1. Em qualquer módulo Jira, clique em **Adicionar** ao lado do campo **Conexão**.
1. No campo **Tipo de conexão**, selecione **OAuth 2** da conta de serviço.
1. Insira um **Nome da conexão**.
1. Insira a **URL do serviço** para sua instância do Jira.
1. Selecione o **tipo de conta Jira** apropriado.
1. Insira a **ID do cliente** e o **Segredo do cliente** para o aplicativo Jira OAuth 2 associado à conta de serviço.
1. Opcionalmente, insira os **escopos adicionais** necessários para a conexão.
1. Selecione a **versão da API** que você deseja que esta conexão use.
1. Clique em **Continuar** para criar a conexão e retornar ao módulo.

## Módulos Jira e seus campos

Ao configurar módulos Jira, o Workfront Fusion exibe os campos listados abaixo. Junto com esses, campos adicionais do Jira podem ser exibidos, dependendo de fatores como seu nível de acesso no aplicativo ou serviço. Um título em negrito em um módulo indica um campo obrigatório.

Se você vir o botão de mapa acima de um campo ou função, poderá usá-lo para definir variáveis e funções para esse campo. Para obter mais informações, consulte [Mapear informações de um módulo para outro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Botão de alternância Mapear](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Acionadores](#triggers)
* [Ações](#actions)
* [Pesquisas](#searches)

### Acionadores

#### Observar registros

Este módulo de acionamento inicia um cenário quando um registro é adicionado, atualizado ou excluído.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Webhook</td> 
   <td> <p>Selecione o webhook que deseja usar para assistir por registros ou crie um novo webhook. </p> <p>Para criar um novo webhook:</p> 
    <ol> 
     <li>Clique em <strong>Adicionar</strong></li> 
     <li>Insira um nome para o webhook.</li> 
     <li> Selecione a conexão que deseja usar com seu webhook. <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </li> 
     <li> <p>Selecione o tipo de registro que você deseja que o software assista:</p> 
      <ul> 
       <li>Problema</li> 
       <li>Comentário </li> 
       <li>Log de trabalho </li> 
       <li>Projeto </li> 
       <li>Sprint</li> 
       <li>Anexo </li> 
      </ul> </li> 
     <li>Selecione um ou mais tipos de evento que acionarão esse cenário.</li> 
     <li>Insira um filtro de Linguagem de consulta Jira para este módulo.<p>Para obter mais informações sobre JQL, consulte <a href="https://www.atlassian.com/blog/jira-software/jql-the-most-flexible-way-to-search-jira-14#:~:text=JQLstandsforJiraQuery,projectmanagers%2Candbusinessusers.">JQL</a> no site de ajuda da Atlassian. </p></li>
     <li>Clique em <b>Salvar</b> para salvar o webhook. 
    </ol> </td> 
  </tr> 
 </tbody> 
</table>

### Ações

* [Adicionar problema ao sprint](#add-issue-to-sprint)
* [Criar um registro](#create-a-record)
* [Chamada de API personalizada](#custom-api-call)
* [Excluir um registro](#delete-a-record)
* [Baixar um anexo](#download-an-attachment)
* [Ler um registro](#read-a-record)
* [Atualizar um registro](#update-a-record)

#### Adicionar problema ao sprint

Este módulo de ação adiciona um ou mais problemas a um sprint.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do Sprint</td> 
   <td>Insira ou mapeie a ID de velocidade da velocidade à qual você deseja adicionar um problema.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID ou chaves do problema</td> 
   <td>Para cada problema ou chave que você deseja adicionar ao sprint, clique em <b>Adicionar item</b> e insira a ID ou chave do problema. Você pode inserir até 50 em um módulo.</td> 
  </tr> 
 </tbody> 
</table>

#### Criar um registro

Este módulo de ação cria um novo registro no Jira.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione o tipo de registro que deseja que o módulo crie.</p> 
    <ul> 
     <li>Anexo</li> 
     <li>Comentário</li> 
     <li>Problema</li> 
     <li>Projeto</li> 
     <li>Sprint </li> 
     <li>Log de trabalho</li> 
     <li>Usuário</li> 
     <li>Quadro</li> 
     <li>Categoria</li> 
     <li>Filtro</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Outros campos</td> 
   <td> Preencha os outros campos. Os campos estão disponíveis dependendo do tipo de registro selecionado. </td> 
  </tr> 
 </tbody> 
</table>

#### Chamada de API personalizada

Esse módulo de ação permite fazer uma chamada autenticada personalizada para a API Jira.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td>Insira um caminho relativo a<code>&lt;Instance URL>/rest/api/2/ </code></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Método</td> 
   td&gt; <p>Selecione o método de solicitação HTTP necessário para configurar a chamada de API. Para obter mais informações, consulte <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref" data-mc-variable-override="">Métodos de solicitação HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Cabeçalhos</td> 
   <td> <p>Adicione os cabeçalhos da solicitação no formulário de um objeto JSON padrão.</p> <p>Por exemplo, <code>{"Content-type":"application/json"}</code></p> <p> O Workfront Fusion adiciona os cabeçalhos de autorização para você.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">String de consulta</td> 
   <td> <p>Adicione a consulta para a chamada de API na forma de um objeto JSON padrão.</p> <p>Por exemplo: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Corpo</td> 
   <td> <p>Adicione o conteúdo do corpo para a chamada de API na forma de um objeto JSON padrão.</p> <p>Observação:  <p>Ao usar instruções condicionais, como <code>if</code> em seu JSON, coloque as aspas fora da instrução condicional.</p> 
     <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png">  </td> 
  </tr> 
 </tbody> 
</table>

#### Excluir um registro

Este módulo de ação exclui o registro especificado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione o tipo de registro que deseja que o módulo exclua. </p> 
    <ul> 
     <li>Comentário</li> 
     <li>Problema</li> 
     <li>Projeto</li> 
     <li>Sprint </li> 
     <li>Log de trabalho</li> 
     <li>Anexo</li> 
     <li>Quadro</li> 
     <li>Categoria</li> 
     <li>Filtro</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">(Tipo de registro)ID</td> 
   <td>Insira ou mapeie a ID ou a chave do registro que deseja excluir.</td> 
  </tr> 
 </tbody> 
</table>

#### Baixar um anexo

Este módulo de ação baixa o anexo especificado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID</td> 
   <td>Insira ou mapeie a ID do anexo que deseja baixar.</td> 
  </tr> 
 </tbody> 
</table>

#### Ler um registro

Este módulo de ação lê os dados do registro especificado no Jira.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione o tipo de registro Jira que deseja que o módulo leia.</p> 
    <ul> 
     <li>Anexo</li> 
     <li>Comentário</li> 
     <li>Problema</li> 
     <li>Projeto</li> 
     <li>Sprint </li> 
     <li>Log de trabalho</li> 
     <li>Usuário</li> 
     <li>Quadro</li> 
     <li>Categoria</li> 
     <li>Filtro</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Saídas</td> 
   <td>Selecione as saídas que deseja receber. As opções de saída estão disponíveis com base no tipo de registro selecionado no campo "Tipo de registro".</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID (Tipo de registro)</td> 
   <td> <p>Insira ou mapeie a Jira ID exclusiva do registro que você deseja que o módulo leia.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Atualizar um registro

Este módulo de ação atualiza um registro existente, como um problema ou projeto.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione o tipo de registro que deseja que o módulo atualize. Quando você seleciona um tipo de registro, outros campos específicos desse tipo de registro aparecem no módulo.</p> 
    <ul> 
     <li>Comentário</li> 
     <li>Problema</li> 
     <li>Projeto</li> 
     <li>Sprint </li> 
     <li>Problema de transição</li> 
     <li>Categoria </li> 
     <li>Filtro </li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID ou chave</td> 
   <td>Insira ou mapeie a ID ou a chave do registro que deseja atualizar.</td> 
  <tr> 
   <td role="rowheader">Outros campos</td> 
   <td> Preencha os outros campos. Os campos estão disponíveis dependendo do tipo de registro selecionado. </td> 
  </tr> 
 </tbody> 
</table>

### Pesquisas

>[!IMPORTANT]
>
>O módulo de pesquisa usado pelo conector do Jira legado pode resultar no seguinte erro:
>
>`[410] The requested API has been removed. Please migrate to the /rest/api/3/search/jql API. A full migration guideline is available at https://developer.atlassian.com/changelog/#CHANGE-2046`
>
>Deve-se a uma descontinuação feita pelo Jira.
>
>Se você se deparar com esse erro, poderá substituir o módulo de pesquisa do conector do Jira legado pelo módulo de pesquisa do novo conector. Observe que o novo conector permite selecionar a versão da API usada. Certifique-se de selecionar V3 ao criar a conexão.
>
> ![Opção de versão da API no novo conector Jira](/help/workfront-fusion/references/apps-and-modules/assets/jira-version-option.png)
>
>Observe que:
>
>* Somente o módulo de pesquisa é afetado. No momento, outros pontos de acesso da API do Jira usados pelo conector do Fusion não são afetados por essa descontinuação.
>
>* A implantação geográfica pode causar inconsistências. A Atlassian está implantando essa alteração regionalmente, o que significa que algumas instâncias da Jira Cloud ainda podem ser compatíveis temporariamente com pontos de acesso mais antigos. Isso pode levar a um comportamento inconsistente entre ambientes.

#### Pesquisar registros

Este módulo de pesquisa procura registros em um objeto no Jira que correspondam à consulta de pesquisa especificada.

Você pode mapear essas informações em módulos subsequentes no cenário.

Ao configurar esse módulo, os campos a seguir são exibidos.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta Jira ao Workfront Fusion, consulte <a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">Conectar Jira ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione o tipo de registro que deseja que o módulo procure. Quando você seleciona um tipo de registro, outros campos específicos desse tipo de registro aparecem no módulo.</p> 
    <ul> 
     <li>Problema</li> 
     <li>Projeto</li> 
     <li>Usuário</li> 
     <li>Sprint</li> 
     <li>Quadro</li> 
     <li>Log de trabalho</li> 
     <li>Comentário</li> 
     <li>Problema de transição</li> 
     <li>Categoria</li> 
    </ul> </td> 
  <tr> 
   <td role="rowheader"> <p>Máximo de Resultados</p> </td> 
   <td> <p>Insira ou mapeie o número máximo de registros que você deseja que o módulo recupere durante cada ciclo de execução de cenário.</p> </td> 
  </tr> 
   <tr> 
    <td role="rowheader">Deslocamento</td> 
    <td> Insira ou mapeie a ID do primeiro item para o qual deseja recuperar detalhes. Essa é uma maneira de paginar os registros. Se você inserir o 5000º item como deslocamento, o módulo retornará os itens 5000-9999.</td> 
   </tr>
  <tr> 
   <td role="rowheader">Outros campos</td> 
   <td> Preencha os outros campos. Os campos estão disponíveis dependendo do tipo de registro selecionado. </td> 
  </tr> 
 </tbody> 
</table>
