---
title: Módulos JWT
description: O aplicativo Adobe Workfront Fusion [!UICONTROL JWT] fornece um módulo que cria tokens JWT com base no algoritmo fornecido.
author: Becky
feature: Workfront Fusion
exl-id: 380f60db-b2ec-411a-86ee-0d5699f19b41
TQID: 'https://experienceleague.adobe.com/90zhDiLzi34ES2MPE-hg26mmSHZ-XQIgZJIFeW4vwy4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 01689332f97c15b317e686d11a27cb4dc7e2e8bd
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 18%
---
# Módulo [!UICONTROL JWT]

O aplicativo Adobe Workfront Fusion [!UICONTROL JWT] fornece um módulo que cria tokens JWT com base no algoritmo fornecido.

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



## Informações da API JWT

O conector JWT usa o seguinte:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
   <tr> 
   <td role="rowheader">Tag da API</td> 
   <td>v1.1.5</td> 
  </tr>
 </tbody> 
 </table>

## Módulo JWT e seus campos

### Gerar JWT

Esse módulo gera um JWT com base no algoritmo selecionado.

<table style="table-layout:auto"> 
 <col data-mc-conditions=""> 
 <col data-mc-conditions=""> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Algoritmo]</td> 
   <td> <p>O algoritmo do Select com o qual você deseja gerar o JWT.</p> <ul>
   <li><b>HS256</b>: HMAC usando algoritmo de hash SHA-256</li>
   <li><b>HS384</b>: HMAC usando algoritmo de hash SHA-384</li>
   <li><b>HS512</b>: HMAC usando algoritmo de hash SHA-512</li>
   <li><b>RS256</b>: RSASSA-PKCS1-v1_5 usando algoritmo de hash SHA-256</li>
   <li><b>RS384</b>: RSASSA-PKCS1-v1_5 usando algoritmo de hash SHA-384</li>
   <li><b>RS512</b>: RSASSA-PKCS1-v1_5 usando algoritmo de hash SHA-512</li>
   <li><b>PS256</b>: RSASSA-PSS usando o algoritmo de hash SHA-256 (somente Nó ^6.12.0 OU &gt;=8.0.0)</li>
   <li><b>PS384</b>: RSASSA-PSS usando o algoritmo de hash SHA-384 (somente Nó ^6.12.0 OU &gt;=8.0.0)</li>
   <li><b>PS512</b>: RSASSA-PSS usando o algoritmo de hash SHA-512 (somente Nó ^6.12.0 OU &gt;=8.0.0)</li>
   <li><b>ES256</b>: ECDSA usando curva P-256 e algoritmo de hash SHA-256</li>
   <li><b>ES384</b>: ECDSA usando curva P-384 e algoritmo de hash SHA-384</li>
   <li><b>ES512</b>: ECDSA usando curva P-521 e algoritmo de hash SHA-512</li>
   </ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Carga] </td> 
   <td> <p>Para cada item de carga que você deseja adicionar, clique em <b>Adicionar item</b> e insira a chave e o valor do item.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Options] </td> 
   <td> <p>Para cada item de opção que você deseja adicionar, clique em <b>Adicionar item</b> e insira a chave e o valor do item.</p> <p>As seguintes chaves estão disponíveis:
   <ul>
   <li><b>algoritmo</b>: (padrão: RS256)</li>
   <li><b>expiresIn</b>: expresso em segundos ou em uma cadeia de caracteres que descreve um período (por exemplo, 2 dias, 10h, 7d). Um valor numérico é interpretado como uma contagem de segundos. Se você usar uma sequência de caracteres, forneça as unidades de tempo (dias, horas etc.); caso contrário, a unidade de milissegundos será usada por padrão (120 é igual a 120 ms).</li>
   <li><b>notBefore</b>: expresso em segundos ou em uma sequência que descreve um período (por exemplo, 2 dias, 10h, 7d). Um valor numérico é interpretado como uma contagem de segundos. Se você usar uma sequência de caracteres, forneça as unidades de tempo (dias, horas etc.); caso contrário, a unidade de milissegundos será usada por padrão (120 é igual a 120 ms).
</li>
   <li><b>público-alvo</b></li>
   <li><b>emissor</b></li>
   <li><b>jwtid</b></li>
   <li><b>assunto</b></li>
   <li><b>noTimestamp</b></li>
   <li><b>cabeçalho</b></li>
   <li><b>keyid</b></li>
   <li><b>mutatePayload</b>: se <code>true</code>, a função sign modificará diretamente o objeto de carga. Isso é útil se você precisar de uma referência bruta à carga após a aplicação das declarações a ela, mas antes de ela ser codificada em um token.</li>
   <li><b>allowInsecureKeySizes</b>: Se <code>true</code>, permite que chaves privadas com um módulo abaixo de 2048 sejam usadas para RSA.</li>
   <li><b>allowInvalidAsymmetricKeyTypes</b>: se <code>true</code>, permite chaves assimétricas que não correspondem ao algoritmo especificado. Essa opção destina-se apenas à compatibilidade com versões anteriores e deve ser evitada.</li>
   </ul>
   </td> 
  </tr> 
 </tbody> 
</table>
