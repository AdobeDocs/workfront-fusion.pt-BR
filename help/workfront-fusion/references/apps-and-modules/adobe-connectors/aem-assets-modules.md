---
title: Módulos do Adobe Experience Manager Assets
description: Com o conector do Adobe Experience Manager Assets para Adobe Workfront Fusion, é possível criar, fazer upload e atualizar ativos, além de copiar ou mover pastas e ativos.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
exl-id: 361e6c9c-1497-4f47-85bb-503619744968
TQID: 'https://experienceleague.adobe.com/x0Sf-4GkVLQ2JkOXOPQdmwcVWVrM8b9JF3P6LV6BE6U'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: b58ad82f-df6b-4b01-81a3-3a02ab9567a0
    internal-label: APIs
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 21dd35cc2e766e508763ad8cc784803d9b6a4f8f
workflow-type: tm+mt
source-wordcount: '4406'
ht-degree: 87%
---
# Módulos do Adobe Experience Manager Assets

Com o conector do Adobe Experience Manager Assets para Adobe Workfront Fusion, é possível criar, fazer upload e atualizar ativos, além de copiar ou mover pastas e ativos.

Para obter um vídeo de introdução ao conector do Adobe Experience Manager Assets, consulte:

* [Adobe Experience Manager Assets](https://video.tv.adobe.com/v/3427034/){target=_blank}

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

* Você deve ter uma conta do Adobe Experience Manager Assets para usar esses módulos.
* Você deve configurar o fluxo de servidor para servidor no Adobe Developer Console.

  Para obter instruções sobre como configurar o fluxo de servidor para servidor no Adobe Developer Console, consulte [Geração de tokens de acesso para APIs do lado do servidor](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/implementing/developing/generating-access-tokens-for-server-side-apis#the-server-to-server-flow).
* Sua conta técnica do Adobe Experience Manager deve ter permissões de gravação.

  Para obter instruções sobre como adicionar permissões de gravação à sua conta técnica do Adobe Experience Manager, consulte [Credenciais de serviço](https://experienceleague.adobe.com/pt-br/docs/experience-manager-learn/getting-started-with-aem-headless/authentication/service-credentials) na documentação do Adobe Experience Manager.

## Informações sobre API do Adobe Experience Manager Assets

O conector do Adobe Experience Manager Assets usa o seguinte:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Tag da API</td> 
   <td>v1.8.61</td> 
  </tr>
 </tbody> 
 </table>

## Conectar o Adobe Experience Manager Assets ao Workfront Fusion {#connect-adobe-experience-manager-assets-to-workfront-fusion}

Para criar uma conexão para os módulos do Adobe Experience Manager Assets:

1. Clique em Adicionar ao lado da caixa Conexão.

2. Selecione o tipo de conexão que você está criando:

   * **AEM Assets as a Cloud Service**

     Esta configuração requer informações do Adobe Admin Console.

   * **AEM Assets Basic**

     Essa configuração é para o Adobe Managed Services e requer um nome de usuário e senha.

   * **AEM Assets de servidor para servidor**

     Essa configuração exige credenciais de servidor para servidor do OAuth do AEM Developer Console.

3. Preencha os campos para o tipo de conexão que você está criando.

   Para o AEM Assets as a Cloud Service, consulte [Configurar a conexão do AEM Assets as a Cloud Service](#configure-the-connection-for-aem-assets-as-a-cloud-service).

   Para AEM Assets Basic, consulte [Configurar a conexão para AEM Assets Basic](#configure-the-connection-for-aemassets-basic-adobe-managed-services).

   Para AEM Assets Server-to-Server, consulte [Configurar a conexão do AEM Assets Server-to-Server](#configure-the-connection-for-aem-assets-server-to-server).

4. Clique em **Continuar** para salvar a conexão e retornar ao módulo.


### Configurar a conexão do AEM Assets as a Cloud Service

>[!NOTE]
>
>* As informações destes campos são geradas como parte da configuração do fluxo de servidor para servidor no Adobe Developer Console. Você pode encontrar esses valores no arquivo JSON de credenciais de serviço gerado como parte dessa configuração.
>
>   Para obter instruções sobre como configurar o fluxo de servidor para servidor no Adobe Developer Console, consulte [Geração de tokens de acesso para APIs do lado do servidor](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/implementing/developing/generating-access-tokens-for-server-side-apis#the-server-to-server-flow).
>
>* Sua conta técnica do Adobe Experience Manager deve ter permissões de gravação.
>
>   Para obter instruções sobre como adicionar permissões de gravação à sua conta técnica do Adobe Experience Manager, consulte [Credenciais de serviço](https://experienceleague.adobe.com/pt-br/docs/experience-manager-learn/getting-started-with-aem-headless/authentication/service-credentials) na documentação do Adobe Experience Manager.


<table style="table-layout:auto"> 
          <col/>
          <col/>
          <tbody>
              <tr>
                  <td role="rowheader">Nome da conexão</td>
                  <td>
                      <p>Insira um nome para essa conexão.</p>
                  </td>
              </tr>
              <tr>
                  <td role="rowheader">URL da instância sem uma barra final</td>
                  <td>Insira o URL para a instância do Adobe Experience Manager. Não inclua uma barra <code>/</code> no final do URL.</td>
              </tr>
              <tr>
                  <td role="rowheader">Opções de preenchimento dos detalhes da conta</td>
                  <td>Selecione se deseja fornecer JSON descrevendo os detalhes da conta ou se deseja inserir os detalhes manualmente.</td>
              </tr>
              <tr>
                  <td role="rowheader">Detalhes técnicos da conta no formato JSON</td>
                  <td>Se estiver fornecendo JSON, insira ou cole o JSON que descreve os detalhes da sua conta.</td>
              </tr>
              <tr>
                  <td role="rowheader">ID do cliente</td>
                  <td>Se estiver inserindo detalhes manualmente, insira a ID do cliente gerada na configuração de servidor para servidor.</td>
              </tr>
              <tr>
                  <td role="rowheader">Segredo do cliente</td>
                  <td>Se estiver inserindo detalhes manualmente, insira o segredo do cliente gerado na configuração de servidor para servidor.</td>
              </tr>
              <tr>
                  <td role="rowheader">ID da conta técnica</td>
                  <td>Se inserir detalhes manualmente, insira a ID da conta técnica. Este é o campo "id" no arquivo JSON de credenciais do cliente.</td>
              </tr>
              <tr>
                  <td role="rowheader">ID da organização</td>
                  <td class="">Se inserir detalhes manualmente, insira a ID da sua organização. Este é o campo “org” no arquivo JSON de credenciais do cliente.</td>
              </tr>
              <tr>
                  <td role="rowheader">Metaescopos</td>
                  <td>Insira os metaescopos gerados na configuração de servidor para servidor.</td>
              </tr>
              <tr>
                  <td role="rowheader">Chave privada</td>
                  <td>Insira a chave privada gerada na configuração de servidor para servidor. Para extrair a chave privada, clique em Extrair e insira o arquivo a ser extraído e a senha do arquivo.</td>
              </tr>
              <tr>
                  <td role="rowheader">URL de autenticação</td>
                  <td>Insira o URL de autenticação desta conta.</td>
              </tr>
              <tr>
                  <td role="rowheader">Certificado de Autoridade de Certificação Confiável (PEM)</td>
                  <td>Opcional. Clique em <b>Mostrar configurações avançadas</b> para exibir este campo. Use-a se o servidor do Adobe Experience Manager usar um certificado de uma autoridade de certificação privada ou um certificado autoassinado. Para obter instruções, consulte <a href="#trusted-ca-certificate-pem">Certificado de autoridade de certificação confiável (PEM)</a>.</td>
              </tr>
          </tbody>
      </table>


### Configurar a conexão do AEM Assets Basic (Adobe Managed Services)

<table style="table-layout:auto"> 
        <col/>
        <col />
        <tbody>
            <tr>
                <td role="rowheader">Nome da conexão</td>
                <td>
                    <p>Insira um nome para essa conexão.</p>
                </td>
            </tr>
            <tr>
                <td role="rowheader">URL da instância sem uma barra final</td>
                <td>Insira o URL para a instância do Adobe Experience Manager. Não inclua uma barra <code>/</code> no final do URL.</td>
            </tr>
            <tr>
                <td role="rowheader">Nome de usuário</td>
                <td>Insira o nome de usuário da conta do AEM Assets que essa conexão usa.</td>
            </tr>
            <tr>
                <td role="rowheader">Senha</td>
                <td>Insira a senha da conta do AEM Assets que essa conexão usa.</td>
            </tr>
            <tr>
                <td role="rowheader">Certificado de Autoridade de Certificação Confiável (PEM)</td>
                <td>Opcional. Clique em <b>Mostrar configurações avançadas</b> para exibir este campo. Use-a se o servidor do Adobe Experience Manager usar um certificado de uma autoridade de certificação privada ou um certificado autoassinado. Para obter instruções, consulte <a href="#trusted-ca-certificate-pem">Certificado de autoridade de certificação confiável (PEM)</a>.</td>
            </tr>
        </tbody>
    </table>

### Configurar a conexão do servidor para o servidor do AEM Assets {#configure-the-connection-for-aem-assets-server-to-server}

Você pode usar a conexão Servidor a Servidor nos seguintes módulos:

* Concluir upload
* Copiar uma pasta ou um ativo
* Criar um registro
* Excluir uma pasta, um ativo ou uma representação
* Obter uma lista de pastas
* Obter armazenamento pré-assinado
* Iniciar upload
* Mover uma pasta ou um ativo
* Atualizar um registro
* Fazer upload de um ativo

>[!NOTE]
>
>A seleção da conexão Servidor a Servidor em um módulo não concede permissões adicionais do AEM. A conta técnica ainda precisa de acesso ao ambiente, às pastas e às operações relevantes.

<table style="table-layout:auto"> 
        <col/>
        <col/>
        <tbody>
            <tr>
                <td role="rowheader">Nome da conexão</td>
                <td>Insira um nome para essa conexão.</td>
            </tr>
            <tr>
                <td role="rowheader">URL da instância sem uma barra final</td>
                <td>Insira o URL para a instância do Adobe Experience Manager. Não inclua uma barra <code>/</code> no final do URL.</td>
            </tr>
            <tr>
                <td role="rowheader">Opções de preenchimento dos detalhes da conta</td>
                <td>
                    <p>A Select explica como você deseja fornecer suas credenciais:</p>
                    <ul>
                        <li><p><b>Fornecer JSON</b>: cole as credenciais como JSON.</p></li>
                        <li><p><b>Inserir manualmente</b>: insira cada valor em seu próprio campo.</p></li>
                    </ul>
                    <p>As conexões existentes que você configurou manualmente continuam a funcionar.</p>
                </td>
            </tr>
            <tr>
                <td role="rowheader">Detalhes técnicos da conta no formato JSON</td>
                <td>
                    <p>Se estiver fornecendo o JSON, cole as credenciais OAuth de servidor para servidor baixadas do AEM Developer Console quando você criou o segredo do cliente. O Workfront Fusion aceita o JSON bruto ou o JSON encapsulado em um objeto <code>integration</code>.</p>
                    <p>O JSON deve conter o seguinte:</p>
                    <ul>
                        <li><p>O nome de host do ponto de extremidade IMS</p></li>
                        <li><p>Os escopos OAuth</p></li>
                        <li><p>A ID de cliente da conta técnica</p></li>
                        <li><p>O valor do segredo do cliente. Use o valor, não a ID do segredo.</p></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <td role="rowheader">ID do cliente</td>
                <td>Se estiver inserindo detalhes manualmente, insira a ID do cliente da conta técnica no AEM Developer Console.</td>
            </tr>
            <tr>
                <td role="rowheader">Segredo do cliente</td>
                <td>Se estiver inserindo detalhes manualmente, insira o valor do segredo do cliente no AEM Developer Console. Insira o valor, não a ID do segredo.</td>
            </tr>
            <tr>
                <td role="rowheader">Escopos</td>
                <td>Se estiver inserindo detalhes manualmente, insira os escopos OAuth para a conexão.</td>
            </tr>
            <tr>
                <td role="rowheader">Certificado de Autoridade de Certificação Confiável (PEM)</td>
                <td>Opcional. Clique em <b>Mostrar configurações avançadas</b> para exibir este campo. Use-a se o servidor do Adobe Experience Manager usar um certificado de uma autoridade de certificação privada ou um certificado autoassinado. Para obter instruções, consulte <a href="#trusted-ca-certificate-pem">Certificado de autoridade de certificação confiável (PEM)</a>.</td>
            </tr>
        </tbody>
    </table>

### Certificado de Autoridade de Certificação Confiável (PEM) {#trusted-ca-certificate-pem}

As conexões servidor a servidor do AEM Assets as a Cloud Service, AEM Assets Basic e AEM Assets têm um campo avançado opcional, **Certificado de autoridade de certificação (PEM)**. Ele permite que você confie em uma autoridade de certificação privada ou em um certificado de servidor do AEM autoassinado. Isso é útil principalmente se você usar um servidor Adobe Experience Manager local.

Para usar este campo:

* Cole o certificado PEM público completo, incluindo suas `BEGIN CERTIFICATE` e `END CERTIFICATE` linhas.
* Para confiar em mais de um certificado, como uma CA raiz e uma CA intermediária, cole-as no mesmo campo.
* Nunca forneça uma chave privada.
* Se o servidor usar um certificado normalmente confiável para o público, deixe o campo vazio.

>[!NOTE]
>
>A verificação de certificado permanece habilitada. O certificado do servidor deve ser válido, não expirado e corresponder ao nome do host no URL da instância. Fornecer um certificado não ignora o incluir na lista de permissões, a autenticação ou as permissões do AEM da rede.


## Módulos do Adobe Experience Manager Assets e seus campos

Ao configurar módulos do Adobe Experience Manager Assets, o Workfront Fusion exibe os campos listados abaixo. Junto deles, podem ser exibidos campos adicionais do Adobe Experience Manager Assets, dependendo de fatores como nível de acesso no aplicativo ou serviço. Um título em negrito em um módulo indica um campo obrigatório.

Se você vir o botão de mapa acima de um campo ou função, poderá usá-lo para definir variáveis e funções para esse campo. Para obter mais informações, consulte [Mapear informações de um módulo para outro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Botão de alternância Mapear](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Operações de arquivos](#files-operations)
* [Outras](#other)
* [Assets (API de criação)](#assets-author-api)
* [Eventos (API de criação)](#events-author-api)
* [Metadados (API de criação)](#metadata-author-api)
* [Importar (API de criação)](#import-author-api)
* [Relações (API de criação)](#relations-author-api)
* [Pastas (API de pastas)](#folders-folders-api)

### Operações de arquivos

* [Concluir upload](#complete-upload)
* [Obter armazenamento pré-assinado](#get-presigned-storage)
* [Iniciar upload](#initiate-upload)
* [Fazer upload de um ativo](#upload-an-asset)

#### Concluir upload

Este módulo de ação conclui um upload iniciado depois que todas as partes do arquivo são enviadas.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nome do arquivo</td> 
   <td> <p>Insira ou mapeie um nome para o arquivo enviado.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Token para upload</td> 
   <td>Insira ou mapeie o token de upload para o binário, conforme fornecido pela iniciação.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo MIME</td> 
   <td>Insira ou mapeie o tipo MIME do arquivo concluído.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">URI completo</td> 
   <td>Insira ou mapeie o URI completo do arquivo.</td> 
  </tr> 
 </tbody> 
</table>


#### Obter armazenamento pré-assinado

Este módulo de ação cria um URL pré-assinado temporário para fazer upload ou baixar arquivos do AEM com segurança, sem exigir credenciais diretas.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de pesquisa</td> 
   <td> <p>Selecione se deseja pesquisar o ativo pelo caminho ou pela ID.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Ativo</td> 
   <td>Selecione o caminho para o ativo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">UDID</td> 
   <td>Insira ou mapeie o UDID do ativo.</td> 
  </tr> 
 </tbody> 
</table>

#### Iniciar upload

Este módulo de ação inicia um upload.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Destino</td> 
   <td> <p>Selecione a pasta na qual deseja fazer upload de um arquivo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nome do arquivo</td> 
   <td> <p>Insira ou mapeie um nome para o arquivo enviado</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tamanho máximo do arquivo</td> 
   <td>Insira ou mapeie o tamanho, em bytes, do arquivo enviado.</td> 
  </tr> 
 </tbody> 
</table>


#### Fazer upload de um ativo

Este módulo de ação faz upload de um ativo para sua conta do Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Destino</td> 
   <td> <p>Selecione a pasta na qual deseja fazer upload de um ativo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Arquivo de origem</td> 
   <td>Insira ou mapeie o nome e os dados do arquivo de origem.</td> 
  </tr> 
 </tbody> 
</table>

### Outras


* [Copiar uma pasta ou um ativo](#copy-a-folder-or-asset)
* [Criar um registro](#create-a-record)
* [Excluir uma pasta, um ativo ou uma representação](#delete-a-folder-asset-or-rendition)
* [Obter uma lista de pastas](#get-a-folder-listing)
* [Fazer uma chamada de API personalizada](#make-a-custom-api-call)
* [Mover uma pasta ou um ativo](#move-a-folder-or-asset)
* [Atualizar um registro](#update-a-record)



#### Copiar uma pasta ou um ativo

Este módulo de ação copia uma pasta ou um ativo para outro local em sua conta do Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione se deseja copiar uma pasta ou um ativo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Pasta/Ativo</td> 
   <td>Selecione ou mapeie a pasta ou o ativo que deseja copiar.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Caminho de destino</td> 
   <td>Selecione ou mapeie o caminho para o local da nova pasta ou do novo ativo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nome da pasta/ativo copiado</td> 
   <td>Insira um nome para a nova pasta ou para o novo ativo. O nome da pasta exibido no Adobe Experience Manager Assets é igual ao nome original. O nome inserido aqui aparece no URL da nova pasta ou do novo ativo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Copiar filhos</td> 
   <td>Se estiver copiando uma pasta, habilite essa opção para copiar quaisquer ativos contidos ou subpastas.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Substituir</td> 
   <td>Habilite essa opção para substituir qualquer pasta ou ativo no local de destino que tenha o mesmo nome da pasta ou do ativo que está sendo copiado.</td> 
  </tr> 
 </tbody> 
</table>



#### Criar um registro

Este módulo de ação cria uma pasta ou um comentário de ativo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de objeto</td> 
   <td> <p>Selecione se deseja criar uma pasta ou um comentário em um ativo.</p> 
    <ul> 
     <li> <p>Pasta</p> <p>Preencha os seguintes campos:</p> 
      <ul> 
       <li> <p>Nome</p> <p>Insira um nome para a pasta. Esse nome aparecerá no caminho do arquivo, portanto, não deve incluir espaços ou outros caracteres. </p> </li> 
       <li> <p>Título</p> <p>Insira um título para a pasta, que pode ser exibido em vez do nome.</p> </li> 
      </ul> </li> 
     <li> <p>Comentário do ativo</p> <p>Preencha os seguintes campos:</p> 
      <ul> 
       <li> <p>Seleção de ativos</p> <p>Selecione ou mapeie a ID do ativo ao qual deseja adicionar um comentário.</p> </li> 
       <li> <p>Comentário</p> <p>Insira o texto do comentário.</p> </li> 
      </ul> </li> 
    </ul> </td> 
  </tr> 
 </tbody> 
</table>

#### Excluir uma pasta, um ativo ou uma representação

Este módulo de ação exclui uma pasta, um ativo ou uma representação.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione se deseja excluir uma pasta, um ativo ou uma representação.</p> 
    <ul> 
     <li> <p>Pasta</p> <p>Selecione a pasta a ser excluída selecionando as pastas em seu caminho.</p> </li> 
     <li> <p>Ativo</p> <p>Selecione o ativo, selecionando as pastas no respectivo caminho e, em seguida, o ativo que deseja excluir.</p> </li> 
     <li> <p>Representação</p> <p>Selecione a representação, selecionando as pastas no respectivo caminho.</p> <p>Insira ou mapeie o nome da representação.</p> </li> 
    </ul> </td> 
  </tr> 
 </tbody> 
</table>

#### Obter uma lista de pastas

Este módulo de ação recupera a representação de uma pasta e de suas entidades filhas (pastas ou ativos).

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Pasta</td> 
   <td>Selecione ou mapeie a pasta que deseja recuperar. Para adicionar subpastas ao caminho, clique no ícone de sinal de mais e selecione a subpasta.</td> 
  </tr> 
 </tbody> 
</table>

#### Fazer uma chamada de API personalizada

Este módulo de ação faz uma chamada de API personalizada para a API do Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>URL</p> </td> 
   <td> <p>Insira um caminho relativo ao URL de base do Adobe Experience Manager.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Método</p> </td> 
   <td> <p>Selecione o método de solicitação HTTP necessário para configurar a chamada de API. Para obter mais informações, consulte <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Métodos de solicitação HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Cabeçalhos</td> 
   <td> <p>Adicione os cabeçalhos da solicitação no formulário de um objeto JSON padrão.</p> <p>Por exemplo, <code>{"Content-type":"application/json"}</code></p> <p> O Workfront Fusion adiciona cabeçalhos de autorização automaticamente.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">String de consulta</td> 
   <td> <p>Insira a string de consulta da solicitação. Para cada par Chave/Valor, clique em <b>Adicionar item</b> e insira a Chave e o Valor.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Corpo</td> 
   <td> <p>Adicione o conteúdo do corpo para a chamada de API na forma de um objeto JSON padrão.</p> <p>Observação:  <p>Ao usar instruções condicionais, como <code>if</code> em seu JSON, coloque as aspas fora da instrução condicional.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

#### Mover uma pasta ou um ativo

Este módulo de ação move o ativo ou a pasta no caminho fornecido para um novo local.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione se deseja mover uma pasta ou um ativo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Pasta/Ativo</td> 
   <td>Selecione ou mapeie a pasta ou o ativo que deseja mover.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Caminho de destino</td> 
   <td>Selecione ou mapeie o caminho para o local que você deseja mover a pasta ou o ativo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nome da pasta/ativo movido</td> 
   <td>Insira um novo nome para a pasta ou o ativo movido. O nome da pasta exibido no Adobe Experience Manager Assets é igual ao nome original. O nome inserido aqui aparece no URL da pasta ou do ativo movido.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Substituir</td> 
   <td>Habilite essa opção para substituir qualquer pasta ou ativo no local de destino que tenha o mesmo nome da pasta ou do ativo que está sendo movido.</td> 
  </tr> 
 </tbody> 
</table>

#### Atualizar um registro

Este módulo de ação atualiza um registro existente.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de registro</td> 
   <td> <p>Selecione se deseja excluir metadados de ativos ou uma representação de ativos.</p> 
    <ul> 
     <li> <p>Metadados de ativos</p> 
      <ul> 
       <li> <p>Selecione o ativo para o qual você deseja atualizar os metadados.</p> </li> 
       <li> <p>Insira o novo título do ativo.</p> </li> 
      </ul> </li> 
     <li> <p>Representação do ativo</p> 
      <ul> 
       <li> <p>Selecione o ativo para o qual deseja atualizar a representação.</p> </li> 
       <li> <p>Selecione um arquivo de origem de um módulo anterior ou mapeie o nome e os dados do arquivo de origem.</p> </li> 
      </ul> </li> 
    </ul> </td> 
  </tr> 
 </tbody> 
</table>

### Assets (API de criação)

* [Excluir ativo](#delete-asset)
* [Obter status do trabalho](#get-job-status)

#### Excluir ativo

Este módulo de ação exclui um único ativo por sua ID.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do ativo</td> 
   <td> <p>Insira ou mapeie a ID do ativo que deseja excluir.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Forçar</td> 
   <td>Habilite essa opção para forçar a exclusão do ativo, mesmo que ele seja referenciado.</td> 
  </tr> 
 </tbody> 
</table>

#### Obter status do trabalho

Este módulo de ação obtém o status atual de um trabalho assíncrono.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do trabalho</td> 
   <td> <p>Insira ou mapeie a ID do trabalho para o qual você deseja obter o status.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Eventos (API de criação)

#### Monitorar eventos

Este módulo de acionador inicia um cenário quando um evento ocorre no AEM Assets.

O módulo contém um único campo: Webhook. Selecione um webhook para ser usado nesses eventos ou crie um novo.

Para criar um novo webhook:

1. Clique em **Adicionar** ao lado do campo Webhook.
1. Preencha os seguintes campos:

   <table>
     <col/>
     <col/>
     <tbody>
       <tr>
         <td role="rowheader">Nome do webhook</td>
        <td>Insira um nome para o webhook.</td>
       </tr>
       <tr>
         <td role="rowheader">Conexão</td>
        <td>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</td>
       </tr>
     </tbody>
   </table>

1. Clique em Salvar para salvar o webhook e retornar ao módulo.


### Metadados (API de criação)

* [Obter metadados de ativos](#get-asset-metadata)
* [Atualizar metadados de ativos](#update-asset-metadata)

#### Obter metadados de ativos

Este módulo de ação recupera metadados sobre o ativo especificado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do ativo</td> 
   <td> <p>Insira ou mapeie a ID do ativo para o qual deseja obter os metadados.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Atualizar metadados de ativos

Este módulo de ação atualiza os metadados do ativo especificado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do ativo</td> 
   <td> <p>Insira ou mapeie a ID do ativo para o qual deseja atualizar os metadados.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Atualizações</td> 
   <td> <p>Para cada item de metadados que você deseja atualizar, clique em <b>Adicionar item</b> e selecione a operação. Outros campos na caixa Adicionar item dependem da operação selecionada.</p> </td> 
  </tr> 
 </tbody> 
</table>


### Importar (API de criação)

* [Obter resultados do trabalho de importação](#get-import-job-results)
* [Obter status do trabalho de importação](#get-import-job-status)
* [Fazer upload de um ativo de um URL](#upload-an-asset-from-a-url)

#### Obter resultados do trabalho de importação

Este módulo de ação recupera resultados para o trabalho de importação especificado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Importar ID do trabalho</td> 
   <td> <p>Insira ou mapeie a ID do trabalho para o qual deseja recuperar os resultados.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Obter status do trabalho de importação

Este módulo de ação recupera o status do trabalho de importação especificado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Importar ID do trabalho</td> 
   <td> <p>Insira ou mapeie a ID do trabalho do qual deseja recuperar o status.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Fazer upload de um ativo de um URL

Este módulo de ação faz upload de um novo ativo, importando arquivos dos URLs especificados.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Título</td> 
   <td> <p>Insira ou mapeie um título para o ativo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Descrição</td> 
   <td> <p>Insira ou mapeie uma descrição para o ativo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Assunto</td> 
   <td> <p>Insira ou mapeie um assunto para o ativo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Criador</td> 
   <td> <p>Insira ou mapeie o criador do ativo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Data de expiração</td> 
   <td> <p>Insira ou mapeie a data de expiração do ativo.</p><p>Para obter uma lista de formatos de data e hora compatíveis, consulte <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">Coerção de tipo</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Metadados personalizados</td> 
   <td> <p>Para cada item de metadados personalizados que você deseja adicionar ao ativo, clique em <b>Adicionar item</b> e insira o nome e o valor dos metadados.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Caminho ou ID da pasta</td> 
   <td> <p>Selecione se deseja especificar a pasta de destino por seu caminho ou ID e, em seguida, selecione o caminho ou insira a ID.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Arquivos a serem importados</td> 
   <td> <p>Para cada arquivo que você deseja importar, clique em <b>Adicionar item&lt;/&gt; e preencha os detalhes do arquivo. <code>Title</code> </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"></td> 
   <td> <p></p> </td> 
  </tr> 
 </tbody> 
</table>

### Relações (API de criação)

* [Criar relações de ativos](#create-asset-relations)
* [Excluir relação de ativo](#create-asset-relations)
* [Obter tipos de relação de ativos](#get-asset-relation-types)
* [Obter relações de ativos](#get-asset-relations)

#### Criar relações de ativos

Este módulo de ação cria novas relações de ativos para o ativo selecionado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do ativo</td> 
   <td> <p>Insira ou mapeie o ativo de ID ao qual você deseja relacionar outros ativos.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Ativos relacionados</td> 
   <td> <p>Para cada ativo que você deseja relacionar ao ativo selecionado, clique em <b>Adicionar item</b> e insira ou mapeie a ID do ativo e o tipo de relação.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Excluir relação de ativo

Este módulo de ação exclui uma relação de ativo para um ativo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do ativo</td> 
   <td> <p>Insira ou mapeie o ativo de ID do qual você deseja excluir uma relação.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Ativos relacionados</td> 
   <td> <p>Insira ou mapeie o tipo de relação que você deseja excluir.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Fornecer a ID específica do ativo relacionado que será excluído</td> 
   <td> <p>Marque essa caixa se desejar excluir uma relação específica. Se essa caixa não estiver marcada, todas as relações do tipo selecionado serão excluídas.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do ativo relacionado</td> 
   <td> <p>Se você estiver excluindo uma relação específica, insira ou mapeie a ID da relação que deseja excluir.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### Obter tipos de relação de ativos

Este módulo lista os tipos de relação do ativo que existem para o ativo especificado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do ativo</td> 
   <td> <p>Insira ou mapeie o ativo de ID para o qual você deseja listar os tipos de relação.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Obter relações de ativos

Este módulo lista as relações de ativos para o ativo especificado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do ativo</td> 
   <td> <p>Insira ou mapeie o ativo de ID para o qual você deseja listar relações.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipos de relação</td> 
   <td> <p>Insira ou mapeie uma lista separada por vírgulas dos tipos de relação para os quais você deseja listar as relações.</p> </td> 
  </tr> 
 </tbody> 
</table>



### Pastas (API de pastas)

* [Criar pastas](#create-folders)
* [Excluir uma pasta por ID](#delete-a-folder-by-id)
* [Excluir pastas por caminho](#delete-folders-by-path)
* [Obter resultados do trabalho de pastas](#get-folders-job-results)
* [Obter status do trabalho de pastas](#get-folders-job-status)
* [Listar pastas](#list-folders)

#### Criar pastas

Este módulo de ação cria uma nova pasta no Adobe Experience Manager Assets.



<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Pastas a serem criadas</td> 
   <td> <p>Para cada pasta que você deseja criar, clique em <b>Adicionar item</b> e insira as seguintes informações:</p>
   <ul>
   <li><b>Novo local da pasta</b><p>Selecione o caminho para o local onde você deseja criar a nova pasta.</p></li>
       <li> <b>Nome</b> <p>Insira um nome para a pasta. Esse nome aparecerá no caminho do arquivo, portanto, não deve incluir espaços ou outros caracteres. </p> </li> 
       <li> <b>Title</b> <p>Insira um título para a pasta, que pode ser exibido em vez do nome.</p> </li> 
   </ul> </td> 
  </tr> 
 </tbody> 
</table>

#### Excluir uma pasta por ID

Este módulo de ação exclui a pasta do Adobe Experience Manager Assets com a ID especificada.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID da Pasta</td> 
   <td> Insira ou mapeie a ID da pasta que deseja excluir.</td>
  </tr> 
 <tr> 
   <td role="rowheader">Excluir subpastas</td> 
   <td> Habilite essa opção para excluir a pasta e todas as suas subpastas.</td>
  </tr> 
 <tr> 
   <td role="rowheader">Forçar</td> 
   <td> Habilite essa opção para forçar a exclusão de pastas, mesmo que ela seja referenciada.</td>
  </tr> 
 </tbody> 
</table>

#### Excluir pastas por caminho

Este módulo de ação exclui as pastas do Adobe Experience Manager Assets nos caminhos especificados.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Caminhos de pasta</td> 
   <td>Para cada pasta que você deseja excluir, clique em <b>Adicionar item</b> e selecione o caminho da pasta.</td>
  </tr> 
 <tr> 
   <td role="rowheader">Excluir subpastas</td> 
   <td> Habilite essa opção para excluir a pasta e todas as suas subpastas.</td>
  </tr> 
 <tr> 
   <td role="rowheader">Forçar</td> 
   <td> Habilite essa opção para forçar a exclusão do ativo, mesmo que ele seja referenciado.</td>
  </tr> 
 </tbody> 
</table>

#### Obter resultados do trabalho de pastas

Este módulo recupera os resultados de um trabalho assíncrono criado pela API da pasta do Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do trabalho</td> 
   <td> Insira ou mapeie a ID do trabalho para o qual deseja recuperar os resultados.</td>
  </tr> 
 </tbody> 
</table>

#### Obter status do trabalho de pastas

Este módulo recupera o status de um trabalho assíncrono criado pela API da pasta do Adobe Experience Manager Assets.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID do trabalho</td> 
   <td> Insira ou mapeie a ID do trabalho do qual deseja recuperar o status.</td>
  </tr> 
 </tbody> 
</table>


#### Listar pastas

Este módulo lista as subpastas da pasta especificada.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexão</td> 
   <td> <p>Para obter instruções sobre como conectar sua conta do Adobe Experience Manager Assets ao Workfront Fusion, consulte <a href="#connect-adobe-experience-manager-assets-to-workfront-fusion" class="MCXref xref">Conectar o Adobe Experience Manager Assets ao Workfront Fusion</a> neste artigo.</p> </td> 
   </tr> 
   <tr> 
   <td role="rowheader">Caminho ou ID da pasta</td> 
   <td> <p>Selecione se deseja especificar a pasta de destino por seu caminho ou ID e, em seguida, selecione o caminho ou insira a ID.</p> </td> 
  </tr> 
 </tbody> 
</table>

<!--
i! I added a lot of modules to the AEM Assets connector and we need new documentation for them. The connector is available in the QA environment. Heres the added modules and a brief description of them, more info about them can be found in the Assets Author Api docs and the Folders Api docs. Im not fully confident that i kept all the best practices for naming things :sweat_smile:, i hope you can take a look at that as well. Let me know if theres anything i can tell about the modules and thanks again in advance!
Author API
Assets
Delete Asset
Deletes an asset when provided an Asset ID, There is a force parameter that when toggled will delete the folder regardless if it's referenced.
Return either nothing if the deletion takes less than a few seconds or a job ID which can be used in another module to track the job of deleting the folder.
Get assets job status
Given an assets job ID will return the state that the job is currently in (PROCESSING, COMPLETED, etc.)
Events
AEM Assets events
The costumer can create a web hook in this module and register it in the Adobe admin console
Metadata
Get asset metadata
Given asset ID returns assets metadata.
Update asset metadata
Given asset ID, there are 6 patch operations that can be done with the metadata. The operations are visible in the module as well as the documentation.
Import
Get import job results
Given Job ID returns it's result.
Get import job status
Given Job ID returns its status.
Upload an asset from url
Takes global metadata which applies to all the assets and local ones which apply individually.In both it is also possible to specify custom metadata.
Also takes the folder path or folder ID to place the assets there and url-s of the assets.
Relations
Create asset relation
Given asset ID and a list of related asset ID as well as the relation types creates those relationships.
Delete asset relations
Given asset ID and relation type deletes all relations of that type. Can also specify a related asset to target only that.
 there is a checkbox that is checked by default and when unchecked reveals a field where the user can specify the related user ID.
Get asset relation types
Given asset ID returns all the relation types that the asset has.
Get asset relations
Given asset ID returns all relations. Can also specify a specific type of relation.
Folders API
Create folders
Given a list of folders with their path, name, title, creates them.
Delete a folder by ID
Given Folder ID deletes the folder. There is also a way to specify if it should delete folders recursively and if it should be forced.
Return either nothing if the deletion takes less than a few seconds or a job ID which can be used in another module to track the job of deleting the folder.
Delete folders by path
Given a list of paths, deletes everything in them. There is also a way to specify if it should delete folders recursively and if it should be forced.
Return either nothing if the deletion takes less than a few seconds or a job ID which can be used in another module to track the job of deleting the folder.
Get folders job results
Given job ID returns its result.
Get folders job status
Given job ID returns its status.
List Folders
List folders under the given folder. In the module you can choose the root folder either by ID or by Path.
-->

