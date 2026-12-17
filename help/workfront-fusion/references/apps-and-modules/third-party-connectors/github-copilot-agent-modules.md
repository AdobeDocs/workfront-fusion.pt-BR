---
title: Módulos do Agente Copilot do GitHub
description: Em um cenário do Adobe Workfront Fusion, você pode enviar um prompt de texto para o GitHub Copilot e usar sua resposta no cenário, bem como conectá-lo a vários aplicativos e serviços de terceiros.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 10%
---
# Módulos do [!DNL GitHub Copilot Agent]

Use o [!DNL GitHub Copilot Agent] no Adobe Workfront Fusion para enviar um prompt de texto para [!DNL GitHub Copilot] e use sua resposta no seu cenário. O aplicativo se conecta por meio da sua conta [!DNL GitHub], e os modelos e acessos disponíveis dependem da qualificação [!DNL Copilot] e das políticas [!DNL GitHub] dessa conta.

Para obter instruções sobre como criar um cenário, consulte os artigos em [Criar cenários: índice do artigo](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Para obter informações sobre módulos, consulte os artigos em [Módulos: índice do artigo](/help/workfront-fusion/references/modules/modules-toc.md).

>[!NOTE]
>
>O conector [!DNL GitHub Copilot Agent] está atualmente na versão beta.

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

* Você deve ter acesso ao Workfront Fusion e permissão para configurar o cenário e a conexão que deseja usar.
* A conta [!DNL GitHub] que a conexão usa deve ter acesso qualificado de [!DNL GitHub Copilot].
* Para usar o modo de execução **Iniciar no GitHub**, a conta [!DNL GitHub] também deve ter acesso ao repositório selecionado e permissão para usar a execução do agente hospedado no GitHub.
* [!DNL GitHub] regras de empresa ou organização, aprovação de aplicativos, logon único (SSO), permissões de token e limites de uso podem afetar seu acesso.
* O uso de [!DNL Copilot] pode incorrer em encargos de acordo com o plano e as regras de uso de [!DNL GitHub].

>[!NOTE]
>
>Um teste de conexão bem-sucedido verifica sua identidade [!DNL GitHub]. Ele não verifica se você tem [!DNL Copilot] direitos ou permissão para criar uma tarefa em nuvem. A lista de modelos disponíveis para sua conexão não comprova que cada modo de execução está autorizado para sua conta.

## Conectar o [!DNL GitHub Copilot Agent] ao Workfront Fusion {#connect-github-copilot-agent-to-workfront-fusion}

Você pode conectar [!DNL GitHub Copilot Agent] ao Workfront Fusion com uma conexão OAuth [!DNL GitHub] ou com um token refinado [!DNL GitHub].

* [Conectar o GitHub Copilot Agent ao Workfront Fusion usando o GitHub OAuth](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [Conectar o GitHub Copilot Agent ao Workfront Fusion usando um token refinado](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### Conectar o GitHub Copilot Agent ao Workfront Fusion usando o GitHub OAuth

1. Adicione um módulo [!DNL GitHub Copilot Agent] ao seu cenário.
1. No campo **[!UICONTROL Autenticação]**, selecione **[!UICONTROL GitHub OAuth]**.
1. Clique em **[!UICONTROL Adicionar]** ao lado do campo **[!UICONTROL Conexão]**.
1. Preencha os seguintes campos conforme necessário:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Insira um nome para a conexão.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Permitir acesso ao repositório privado]</td>
      <td>
       <p>Opcional. Essa opção está desativada por padrão. Deixe-a desativada se você usar somente o modo de execução <b>Wait in Fusion</b>.</p>
       <p>Para um aplicativo OAuth [!DNL GitHub], habilitar essa opção solicita o escopo <code>repo</code> amplo. Ele não concede acesso somente ao repositório nomeado no módulo.</p>
       <p>Se você alterar essa opção, reconecte e aprove a alteração em [!DNL GitHub] para que ela entre em vigor. A desativação da opção não revoga uma concessão existente. Para remover a concessão, revogue a autorização do aplicativo em [!DNL GitHub].</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Campo avançado opcional. Para usar um cliente OAuth [!DNL GitHub] personalizado, digite a ID do cliente aqui, juntamente com o segredo do cliente. Para usar o cliente OAuth do Workfront Fusion, deixe esse campo e o segredo do cliente em branco.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Segredo do cliente]</td>
      <td>Campo avançado opcional. Se você inseriu uma ID de cliente, insira a senha do cliente para seu cliente OAuth [!DNL GitHub] personalizado. Nunca inclua um segredo do cliente em prompts, exemplos, capturas de tela ou mensagens de suporte.</td>
     </tr>
    </tbody>
   </table>

1. Clique em **[!UICONTROL Continuar]**, entre no [!DNL GitHub] e autorize o aplicativo.
1. Select a conexão que você criou. O módulo carrega seus campos restantes.

Por padrão, a conexão solicita a <code>leitura:user</code> que não concede, por si só, acesso a repositórios privados. Se você usar um token de usuário de aplicativo [!DNL GitHub], configure as permissões do repositório e o acesso à instalação no [!DNL GitHub]. A seleção de um escopo OAuth não concede essas permissões.

O Workfront Fusion tenta atualizar uma credencial OAuth com expiração quando [!DNL GitHub] tiver emitido um token de atualização utilizável. Se a credencial de atualização estiver ausente, expirada ou revogada, você deverá se reconectar.

### Conectar o GitHub Copilot Agent ao Workfront Fusion usando um token refinado

1. No [!DNL GitHub], crie um token de acesso pessoal refinado com acesso ao repositório e permissões apropriadas para a operação que deseja executar e que a organização permite.
1. Adicione um módulo [!DNL GitHub Copilot Agent] ao seu cenário.
1. No campo **[!UICONTROL Autenticação]**, selecione **[!UICONTROL token refinado do GitHub]**.
1. Clique em **[!UICONTROL Adicionar]** ao lado do campo **[!UICONTROL Conexão]**.
1. Insira um nome de conexão e seu token no campo **[!UICONTROL token refinado do GitHub]**.
1. Clique em **[!UICONTROL Continuar]** e selecione a conexão criada.

A conexão aceita tokens refinados (que começam com <code>github_pat_</code>). Ele rejeita tokens de acesso pessoal clássicos (que começam com <code>ghp_</code>).

Você é responsável pela substituição de um token refinado quando ele expirar. O Workfront Fusion não atualiza os tokens fornecidos.

Um token refinado aceito pela conexão pode ainda não ter permissão para executar cada operação [!DNL Copilot]. Não conceda permissões mais amplas apenas para suprimir um erro de autorização.

## Módulos do [!DNL GitHub Copilot Agent] e seus campos

Ao configurar módulos do [!DNL GitHub Copilot Agent], o Workfront Fusion exibe os campos listados abaixo. Junto com eles, outros campos podem ser exibidos, dependendo de fatores como seu nível de acesso no aplicativo ou serviço. Um título em negrito em um módulo indica um campo obrigatório.

Se você vir o botão de mapa acima de um campo ou função, poderá usá-lo para definir variáveis e funções para esse campo. Para obter mais informações, consulte [Mapear informações de um módulo para outro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Botão de alternância Mapear](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Processar um prompt](#process-a-prompt)
* [Obter status de execução](#get-execution-status)

### Processar um prompt

Este módulo envia um prompt para [!DNL GitHub Copilot]. Dependendo do modo de execução selecionado, o módulo aguardará uma resposta de texto ou enviará uma tarefa a [!DNL GitHub].

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Autenticação]</td>
   <td>Select o tipo de conexão que deseja usar: <b>[!UICONTROL GitHub OAuth]</b> (padrão) ou <b>[!UICONTROL GitHub fine-grined token]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Select uma conexão [!DNL GitHub] do tipo selecionado. Para obter instruções sobre como conectar [!DNL GitHub Copilot Agent] ao Workfront Fusion, consulte <a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">Conectar o Agente Copilot do GitHub ao Workfront Fusion</a> neste artigo.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Prompt]</td>
   <td>
    <p>Insira ou mapeie o texto que deseja enviar. O prompt não pode estar em branco nem ter mais de 32 KiB de dados UTF-8. O limite é baseado em bytes, não em caracteres.</p>
    <p>O prompt é enviado para [!DNL GitHub] e [!DNL Copilot].</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Modelo]</td>
   <td>Select um modelo. A lista de modelos depende da sua conta do [!DNL GitHub]. O padrão é <b>[!UICONTROL Automático]</b>. Se você selecionar <b>[!UICONTROL Automático]</b>, o módulo não relatará qual modelo foi usado.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Modo de execução]</td>
   <td>
    <p>O Select mostra como você deseja que o módulo seja executado:</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b> (padrão): o módulo aguarda uma resposta de texto e a disponibiliza para módulos posteriores.</p>
      <p>Para obter mais informações, consulte <a href="#wait-in-fusion" class="MCXref xref">Aguardar no Fusion</a>.</p></li>
     <li><p><b>[!UICONTROL Iniciar no GitHub]</b>: o módulo envia uma tarefa para um repositório [!DNL GitHub] e retorna depois que [!DNL GitHub] reconhece o prompt. O módulo não aguarda a conclusão da tarefa.</p>
      <p>Para obter mais informações, consulte <a href="#start-on-github" class="MCXref xref">Iniciar no GitHub</a>.</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL repositório GitHub]</td>
   <td>Se você selecionou <b>[!UICONTROL Iniciar no GitHub]</b>, insira o repositório no formulário <code>owner/repository</code>. Não insira um URL ou um repositório do GitLab.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ramificação]</td>
   <td>Se você selecionou <b>[!UICONTROL Iniciar no GitHub]</b>, digite o nome de uma ramificação [!DNL GitHub] para associar à tarefa. Se você deixar esse campo em branco, a ramificação padrão será usada. Este campo não cria uma ramificação.</td>
  </tr>
 </tbody>
</table>

#### Aguardar no Fusion

O módulo aguarda uma resposta de texto e a disponibiliza para módulos posteriores em seu cenário.

* A resposta é somente texto. O módulo não pode acessar arquivos do repositório, executar ferramentas, criar ramificações ou fazer confirmações.
* Cada chamada é independente. Você não pode retomar uma sessão de Espera ou pesquisá-la posteriormente com o módulo **[!UICONTROL Obter status de execução]**.
* Uma ID de execução que o módulo retorna para esse modo não significa que existe uma tarefa na nuvem [!DNL GitHub].

Para obter um exemplo de uso desse modo, consulte [Exemplo: Usar uma resposta de texto em um cenário](#example-use-a-text-response-in-a-scenario).

#### Iniciar no GitHub

O módulo envia um prompt para o repositório selecionado e retorna quando [!DNL GitHub] reconhece o envio.

* Um resultado com o status <code>enviado</code> não significa que a tarefa está concluída. Também não significa que uma ramificação, confirmação ou solicitação de pull foi criada.
* O agente remoto do [!DNL GitHub] pode usar ferramentas e alterar o repositório, em suas permissões e políticas do [!DNL GitHub]. Os limites somente texto de **[!UICONTROL Wait in Fusion]** não se aplicam a este modo.
* [!DNL GitHub] gerencia o tempo de execução e a retenção da tarefa após o envio. Interromper o cenário do Workfront Fusion não cancela a tarefa remota.
* Não há módulo para cancelar uma tarefa remota. O Workfront Fusion não repete automaticamente um envio de Início.

>[!IMPORTANT]
>
>Se um envio falhar ambiguamente, uma tarefa [!DNL GitHub] pode já existir. Antes de tentar novamente, verifique seu histórico de tarefas do [!DNL GitHub] e qualquer ID de execução ou URL de tarefa que o módulo tenha retornado. Não configure tentativas automáticas para este modo. Não configure o tratamento de erros de cenário para reenviar uma operação Start sem verificar primeiro.

Para exibir a conversa e os resultados da tarefa, use [!DNL GitHub].

#### Saída

O módulo retorna seus resultados na coleção **[!UICONTROL Data]**. Os campos retornados dependem do modo de execução.

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>Campo</b></td>
   <td><b>Aguardar no Fusion</b></td>
   <td><b>Iniciar no GitHub</b></td>
   <td><b>Descrição</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ID de Execução]</td>
   <td>Sim</td>
   <td>Sim</td>
   <td>Para Wait in Fusion, a ID da sessão local. Para Iniciar no GitHub, a ID da tarefa [!DNL GitHub] enviada.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Status do conector]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>O resultado do módulo. Este não é o estado final de uma tarefa [!DNL GitHub].</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Texto de resposta (Aguardar)]</td>
   <td>Sim</td>
   <td>Não</td>
   <td>O texto que [!DNL Copilot] gerou.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Modelo solicitado (Espera)]</td>
   <td>Sim</td>
   <td>Não</td>
   <td>A ID do modelo solicitado. Pode ser <code>auto</code>. Não é necessariamente o modelo que [!DNL GitHub] usou.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL repositório GitHub]</td>
   <td>Não</td>
   <td>Sim</td>
   <td>O repositório inserido.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL URL da tarefa do GitHub (quando fornecido)]</td>
   <td>Não</td>
   <td>Às vezes</td>
   <td>A URL da tarefa, quando [!DNL GitHub] fornece uma. Não crie um URL de tarefa a partir da ID de execução.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Iniciado em]</td>
   <td>Sim</td>
   <td>Não</td>
   <td>Quando a operação foi iniciada.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Concluído em (Espera)]</td>
   <td>Sim</td>
   <td>Não</td>
   <td>Quando a resposta foi concluída.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Enviado em (Início)]</td>
   <td>Não</td>
   <td>Sim</td>
   <td>Quando a tarefa foi enviada. Esta não é a hora em que a tarefa foi concluída.</td>
  </tr>
 </tbody>
</table>

O resultado serializado, incluindo seus metadados, não pode exceder 1 MiB. Um resultado maior causa falha no módulo. Não está truncado.

### Obter status de execução

Este módulo lê o status de uma tarefa que você iniciou em [!DNL GitHub]. Ele é somente leitura. Use-a para uma tarefa que **[!UICONTROL Iniciar no GitHub]** enviou, não para uma sessão **[!UICONTROL Wait in Fusion]**.

O módulo lê o catálogo de sessão remota de [!DNL GitHub]. Ele não retoma a tarefa, envia um prompt, cancela a tarefa ou retorna o texto de resposta da tarefa na nuvem. As tarefas que o módulo pode ver dependem da identidade [!DNL GitHub] da conexão. Eles não estão limitados às tarefas que foram criadas por essa conexão.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Autenticação]</td>
   <td>Select o tipo de conexão que deseja usar: <b>[!UICONTROL GitHub OAuth]</b> ou <b>[!UICONTROL GitHub fine-grined token]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Select uma conexão [!DNL GitHub]. A identidade [!DNL GitHub] deve ser capaz de ver a tarefa e o repositório.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL repositório GitHub]</td>
   <td>Insira o repositório no qual a tarefa está, no formato <code>owner/repository</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ID de Execução]</td>
   <td>Insira ou mapeie a ID de execução que o módulo <b>[!UICONTROL Process a prompt]</b> retornou quando você iniciou a tarefa.</td>
  </tr>
 </tbody>
</table>

O módulo retorna o seguinte na coleção **[!UICONTROL Data]**:

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL ID de Execução]</td>
   <td>A ID de execução que você solicitou.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL repositório GitHub]</td>
   <td>O repositório selecionado.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Estado do provedor disponível]</td>
   <td><code>true</code> se [!DNL GitHub] forneceu um estado de tarefa. Caso contrário, <code>false</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Estado da tarefa do GitHub]</td>
   <td>O estado da tarefa, exatamente como [!DNL GitHub] relata. Esse campo não será retornado se nenhum estado estiver disponível. Um estado ausente ou ocioso não significa que a tarefa foi concluída.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Iniciado em]</td>
   <td>A hora em que [!DNL GitHub] relata que a tarefa foi iniciada.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Atualizado às]</td>
   <td>O horário em que [!DNL GitHub] relata que a tarefa foi modificada pela última vez.</td>
  </tr>
 </tbody>
</table>

Se a tarefa não estiver visível, o módulo retornará um <code>NOT_FOUND</code> erro. A tarefa pode ainda não estar indexada, pode estar inacessível à sua conexão ou pode não estar mais retida. O erro não prova que a tarefa nunca existiu. Para exibir a conversa e os resultados, use a URL da tarefa que **[!UICONTROL Processar um prompt]** retornou, ou seu histórico de tarefas [!DNL GitHub].

## Exemplo: usar uma resposta de texto em um cenário

1. Adicione o **[!UICONTROL Agente Copilot do GitHub]** > **[!UICONTROL Processe um módulo de prompt]** ao seu cenário.
1. Select o tipo de autenticação e a conexão.
1. Deixe **[!UICONTROL Modelo]** definido como **[!UICONTROL Automático]** e selecione **[!UICONTROL Aguardar no Fusion]** no campo **[!UICONTROL Modo de execução]**.
1. No campo **[!UICONTROL Prompt]**, digite um prompt que não contenha informações confidenciais. Por exemplo: `Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. Execute o módulo.
1. No próximo módulo, mapeie **[!UICONTROL Dados]** > **[!UICONTROL Texto de resposta (Aguardar)]**.

A redação da resposta varia. Não use o **[!UICONTROL Wait in Fusion]** para solicitações que precisam inspecionar um repositório ou criar uma confirmação.

## Tempos limite

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

O tempo limite de um módulo é de 15 minutos. O tempo limite inclui validação e inicialização de conexão. Não limita por quanto tempo uma tarefa [!DNL GitHub] é executada.

Aumentar o tempo limite não corrige um erro de permissões e não dá acesso de **[!UICONTROL Espera no Fusion]** às ferramentas do repositório.

## Solução de problemas

Erros desses módulos são nomeados como <code>CopilotAgentError</code>. Alguns erros incluem o estágio em que ocorreram, como a criação da sessão ou o envio do prompt. Use o estágio para informar uma falha de acesso de um tempo limite.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">A conexão expirou ou ocorreu um erro de autenticação</td>
   <td>Reconecte sua conexão OAuth do [!DNL GitHub] ou substitua um token refinado expirado. A atualização não pode restaurar o acesso revogado.</td>
  </tr>
  <tr>
   <td role="rowheader">Ocorre um erro proibido, de política ou de direito</td>
   <td>Revise a qualificação da sua conta [!DNL Copilot], a aprovação do aplicativo, as permissões de token e repositório e as políticas de [!DNL GitHub]. Um erro 403 por si só não identifica a causa.</td>
  </tr>
  <tr>
   <td role="rowheader">Ocorre um tempo limite</td>
   <td>Peça ao administrador para verificar o tempo limite do módulo. O tempo limite inclui inicialização e validação. Se uma Inicialização no envio do GitHub atingir o tempo limite, verifique seu histórico de tarefas [!DNL GitHub] antes de reenviar.</td>
  </tr>
  <tr>
   <td role="rowheader">A lista de modelos não carrega</td>
   <td>Verifique a conexão e o acesso ao serviço.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> de Obter status de execução</td>
   <td>Verifique o repositório, a ID de execução e a visibilidade do [!DNL GitHub]. A tarefa ainda não pode ser indexada ou não pode mais ser retida.</td>
  </tr>
  <tr>
   <td role="rowheader">Ocorre um erro de limite de taxa</td>
   <td>Verifique o uso e a cota do [!DNL GitHub]. Não reenvie automaticamente uma tarefa ambígua do Start on GitHub.</td>
  </tr>
  <tr>
   <td role="rowheader">Ocorre um erro de rede ou TLS</td>
   <td>Peça ao administrador para verificar os requisitos de certificados, DNS, conectividade e proxy. Não desabilitar a verificação TLS.</td>
  </tr>
  <tr>
   <td role="rowheader">O prompt ou o resultado é muito grande</td>
   <td>Reduza o conteúdo do prompt ou o tamanho da resposta que você solicitou. Os limites são baseados em bytes, não em caracteres.</td>
  </tr>
 </tbody>
</table>

## Manuseio de dados

* Os prompts são enviados para [!DNL GitHub] e [!DNL Copilot], e os resultados podem fluir para módulos posteriores em seu cenário.
* As tarefas remotas podem reter o contexto do repositório e o histórico de tarefas, sob as políticas de [!DNL GitHub]. A exclusão de uma sessão local não exclui o histórico remoto.
* Armazene credenciais em conexões do Workfront Fusion. Nunca os coloque em prompts, código-fonte, exemplos de saída ou capturas de tela.
