---
product-previous: workfront-fusion
product-area: workfront-integrations
navigation-topic: connections-annd-webhooks
title: Gerenciar conexões
description: Para a maioria dos aplicativos, é necessário criar uma conexão, por meio da qual o Adobe Workfront Fusion possa se comunicar com o serviço de terceiros fornecido, de acordo com as configurações do cenário específico.
author: Becky
feature: Workfront Fusion
exl-id: 26d7caad-8e12-4f04-ac7c-f71686c90ee6
TQID: 'https://experienceleague.adobe.com/P-zEd2tJCk9-uzE1xW6COpTCdFJiIq4NwGRLDdpCSVU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '1351'
ht-degree: 12%
---
# Gerenciar conexões

Uma conexão representa a autorização e as permissões que o Fusion usa para acessar o aplicativo. É possível criar uma ou mais conexões para cada aplicativo e usar a mesma conexão em vários módulos ou cenários.

Você pode gerenciar essas conexões na área Conexões.

Para obter mais informações sobre conexões, consulte [Visão geral da conexão](/help/workfront-fusion/get-started-with-fusion/understand-fusion/connection-overview.md).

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
   <p>Baseado em conector (herdado): para se conectar a aplicativos fora da família de produtos Workfront, é necessário ter a Automação e Integração do Workfront Fusion for Work </p>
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

## Exibir e gerenciar conexões

Você pode gerenciar todas as conexões na área Conexões.

>[!NOTE]
>
>As conexões pertencem às equipes. Se não conseguir encontrar a conexão que você está procurando, verifique se você está vendo o grupo correto.
>
>Para selecionar um novo grupo, clique no nome do grupo no menu de navegação esquerdo e selecione um novo grupo.

1. Para abrir a área Conexões, clique no ícone **Conexões** ![Conexões](assets/connections-icon.png) no painel de navegação esquerdo.
1. Localize a conexão que você deseja gerenciar e execute uma ou mais das etapas a seguir na linha dessa conexão.
1. (Opcional) Atribua um ambiente e um tipo de conexão clicando nos menus suspensos **Ambiente** e **Tipo** e selecionando uma opção.
1. (Opcional) Para exibir quais permissões foram fornecidas ao Workfront Fusion para a conexão, clique no ícone Exibir ![Exibir permissões de conexão](assets/view-connection-permissions.png) para essa conexão.
1. (Opcional) Para renomear uma conexão, realce o nome da conexão e digite o novo nome.
1. (Opcional) Para alterar as configurações de uma conexão, como uma senha, segredo do cliente ou DNS do Vault, marque a caixa de seleção ao lado da conexão e clique em **Editar** próximo à parte inferior da tela. Para obter mais informações, consulte [Editar uma conexão](#edit-a-connection).
1. (Opcional) Para reautorizar uma conexão, marque a caixa de seleção ao lado da conexão e clique em **Reautorizar** próximo à parte inferior da tela.
1. (Opcional) Para excluir uma conexão, marque a caixa de seleção ao lado da conexão, clique em **Excluir** próximo à parte inferior da tela e clique em **Deseja realmente?**.
1. (Opcional) Para verificar se a conexão com o serviço foi estabelecida com êxito, marque a caixa de seleção ao lado da conexão e clique em **Verificar** próximo à parte inferior da tela.
1. (Opcional) Para exibir cenários ativos que usam essa conexão, marque a caixa de seleção ao lado da conexão e clique em **Buscar cenários ativos**. Você pode clicar em um cenário na lista Cenários ativos para ir para esse cenário.

## Editar uma conexão

* [Editar uma conexão](#edit-a-connection-1)
* [Editar, Reautorizar ou Verificar](#edit-reauthorize-or-verify)
* [Solução de problemas](#troubleshooting)

A ação **Editar** permite alterar as configurações de uma conexão existente do Veeva Vault, Adobe Workfront ou Workfront Planning, como uma senha, segredo do cliente, DNS do Vault ou instância do Workfront, sem criar uma nova conexão. Os cenários continuam usando a mesma conexão, de modo que não é necessário remapear nada.

Suas alterações são salvas somente após o Workfront Fusion confirmar que elas estão funcionando. Se os novos valores forem rejeitados, nada será salvo e a conexão continuará funcionando com as configurações anteriores.

A opção Editar está disponível no momento somente para conexões com os seguintes aplicativos. As conexões de outros aplicativos não têm uma ação Editar. Para os campos que você pode editar para cada tipo de conexão, consulte:

* [Editar uma conexão do Veeva Vault](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/veeva-vault-modules.md#edit-a-veeva-vault-connection)
* [Editar uma conexão do Workfront](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#edit-a-workfront-connection)
* [Editar uma conexão do Workfront Planning](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-planning-modules.md#edit-a-workfront-planning-connection)

### Editar uma conexão

>[!IMPORTANT]
>
>* Você precisa de permissão para visualizar e editar conexões na equipe. Se você não tiver essa permissão, a opção Editar não estará visível.
>* Recomendamos ter os novos valores de campo prontos antes de iniciar esse processo. Os campos do tipo senha nunca são exibidos. Eles estão sempre vazios no formulário e devem ser inseridos novamente, mesmo se você estiver alterando algo diferente.
>* Para tipos de conexão que abrem uma janela de logon, permita pop-ups para Fusion no navegador.

1. Abra a página **Conexões** da equipe.
1. Select a caixa de seleção da conexão que você deseja alterar.

   Uma barra de ações aparece na parte inferior da tela com as opções **Editar**, **Verificar**, **Reautorizar**, **Buscar Cenários Ativos** e **Excluir**.
1. Clique em **Edit**.

   Um formulário é aberto com o nome da conexão como seu título e os campos que você pode alterar, preenchidos com os valores atuais. Os campos Senha e Segredo estão vazios.
1. (Opcional) Para alterar campos avançados, selecione **Mostrar configurações avançadas**.
1. Altere os valores e insira novamente qualquer segredo necessário em branco.
1. Clique em **Salvar**.

   O Fusion testa a conexão com os novos valores. Isso leva alguns segundos.
1. (Condicional) Se uma janela de logon for exibida, conecte-se e aprove o acesso. A janela é fechada e o Fusion testa a conexão.

   Se a verificação for bem-sucedida, o formulário será fechado, uma marca de seleção verde aparecerá ao lado de **Editar** e a lista será atualizada. As novas configurações são salvas e usadas por todos os cenários a partir da próxima execução.

   Se a verificação falhar, o formulário permanecerá aberto e mostrará o motivo, por exemplo &quot;Falha na verificação de contas&quot; ou um erro do Veeva ou do Adobe. Nada foi salvo. Corrija os valores e clique em **Salvar** novamente ou em **Fechar** para manter as configurações anteriores.

>[!TIP]
>
>Antes de editar uma conexão, clique em **Buscar Cenários Ativos** para ver quais cenários a utilizam. A edição não altera esses cenários, mas usa as novas configurações da próxima execução.

### Editar, Reautorizar ou Verificar

| Ação | Use-o quando | O que faz |
| --- | --- | --- |
| Editar | Uma configuração foi alterada: uma nova senha ou segredo do cliente, um DNS ou perfil do Vault diferente, outra instância ou faixa do Workfront, ou escopos diferentes. | Permite alterar as configurações, verifica os novos valores e os salva somente se a verificação for bem-sucedida. |
| Reautorizar | As configurações ainda estão corretas, mas a autorização expirou ou foi revogada. | Faz logon novamente com as configurações atuais. Nada pode ser alterado. |
| Verificar | Você só quer saber se a conexão funciona. | Testa a conexão com suas configurações atuais. Nada mudou. |

### Solução de problemas para edição de conexão

| Sintoma | Causa e solução |
| --- | --- |
| A opção Editar não está visível | A conexão não é para o Veeva Vault, Adobe Workfront ou Workfront Planning, ou você não tem permissão para editar conexões nesta equipe. |
| O formulário mostra &quot;Não há nada a ser configurado nesta conexão&quot;. | O tipo de conexão não tem campos editáveis. |
| O formulário mostra &quot;Falha na verificação das contas&quot; ou um erro do Veeva ou do Adobe | Os novos valores foram rejeitados, por exemplo, uma senha ou segredo incorreto, Vault DNS, perfil, nome da instância ou faixa. Nada foi salvo. Corrija os valores e salve novamente. |
| Nada acontece depois que você clica em Salvar para uma conexão de entrada | O navegador bloqueou a janela de entrada. Permita pop-ups para o Fusion e salve novamente. |
| Você fechou a janela de entrada sem concluir | Nada foi salvo, e a conexão mantém suas configurações anteriores. O formulário ainda pode relatar que a conexão foi verificada, porque o Fusion testa a conexão inalterada. Abra Editar novamente para aplicar a alteração. |
| Salvar leva vários segundos | Isso é esperado. O Fusion testa a conexão com os novos valores antes de salvar. |

## Renovar uma conexão

O Workfront Fusion geralmente obtém direitos de acesso a um determinado serviço por um período ilimitado. Alguns aplicativos exigem que a permissão de acesso seja renovada após um determinado período. Nesses casos, o Workfront Fusion notifica você por email pouco antes da expiração dos direitos de acesso.

Para renovar uma conexão:

1. Para abrir a área Conexões, clique no ícone **Conexões** ![Conexões](assets/connections-icon.png) no painel de navegação esquerdo.
1. Localize a conexão que deseja renovar.
1. Na linha dessa conexão, marque a caixa de seleção ao lado da conexão e clique em **Reautorizar** próximo à parte inferior da tela.

## Recursos

* Para obter mais informações sobre metadados de conexão, como ambiente e tipo, consulte [Metadados de conexão](/help/workfront-fusion/references/connections/connection-metadata.md).
