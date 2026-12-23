---
name: fusion-doc-request
description: Lidar com uma solicitação de documentação do Fusion do #fusion-documentation Slack template - update the relevant Fusion docs article(s) in this repo, then create a matching task in the Product Documentation Workfront project with the feature description and a formatted release note filled in on the custom form. Use when the user shares a Slack documentation-request thread/message for a Fusion feature, or says something like "please update and create a task" for one.
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '1992'
ht-degree: 0%
---

# Solicitação de documentação do Fusion

Este é um comando (`.claude/commands/fusion-doc-request.md`), não uma habilidade. Quando o usuário apontar para ele, leia este arquivo e siga-o diretamente.

Lida com a &quot;Nova solicitação de documentação do padrão {person}&quot; recorrente postada no canal do Slack `#fusion-documentation`: leia a solicitação, atualize os documentos e crie uma tarefa de rastreamento no mesmo formulário personalizado do Workfront usado para cada solicitação anterior desse tipo.

Este fluxo de trabalho é diferente da habilidade `fusion-release-notes`. Essa habilidade atualiza um artigo de referência e cria uma tarefa do Workfront; ela não cria ou atualiza uma página de nota de versão semanal do Fusion neste repositório, mesmo se a solicitação disser &quot;Precisa de anúncio: Sim&quot;. Use o `fusion-release-notes` somente se o usuário solicitar separadamente uma nota de versão semanal.

## Etapa 1: obter os detalhes da solicitação

Se receber um link do Slack, analise `channel_id` e `message_ts` da URL e busque o thread (`slack_get_thread_replies` ou `slack_read_thread`, dependendo da ferramenta MCP do Slack conectada - tente ambos se um falhar). Mantenha o link/URL permanente do thread - ele é necessário na Etapa 4.

As conexões do Slack neste ambiente são irregulares (tokens expirados, desconexões no meio da sessão). Se uma busca falhar:
- Tente novamente uma vez.
- Se ainda falhar, informe ao usuário claramente que a busca falhou e peça para ele colar o conteúdo da solicitação diretamente. Não adivinhe o conteúdo, e não desista silenciosamente sem dizer isso.

O modelo de solicitação tem estes campos - extraia cada um:

* **Título do recurso**
* **Descrição**
* **Pontos a serem adicionados à documentação** *(às vezes presente - seções/detalhes específicos que o solicitante deseja cobrir; trate-os como obrigatórios, não opcionais, se fornecidos)*
* **Data de lançamento esperada**
* **Precisa de notificação** *(Sim/Não - apenas informativo; consulte a observação acima. Não atue neste campo.)*

Se a solicitação for vinculada a uma página wiki Confluence com a especificação completa, busque (`get_wiki_content`) antes de gravar a documentação. Não dependa apenas do resumo do Slack para obter detalhes técnicos (nomes exatos de campo, etapas, rótulos de interface do usuário), extraia-os da especificação do wiki quando um estiver vinculado.

Se a solicitação indicar que o recurso funciona da mesma forma que outros recursos existentes ou que deve ser documentado dessa forma (por exemplo, &quot;igual à conexão da API do aplicativo para Azure DevOps e SharePoint&quot;), leia esses artigos semelhantes na ramificação e modele a nova documentação sobre eles. Não vá para o wiki para isso; o conector do wiki pode estar indisponível (401).

Se, em vez disso, a solicitação for vinculada a uma fonte secundária de não Confluência (por exemplo, uma publicação da Experience League Community, um artigo de suporte, um resumo gerado por IA) em vez de uma especificação autoritativa, você poderá usá-la para preencher detalhes técnicos que o texto do Slack não contiver, mas tratá-la como menos confiável do que a própria solicitação do Slack. Quando estiver em conflito com ou for adicionado ao texto do Slack (um nome diferente para o mesmo botão/campo, um detalhe não mencionado no Slack), não escolha silenciosamente um - escreva o documento usando o texto da solicitação do Slack como fonte principal e sinalize a discrepância em linha com um comentário do HTML (por exemplo, `<!-- BECKY CHECK ME: Slack calls this "Activate," but the linked community post calls it "Reactivate" - confirm against the live UI. -->`) de acordo com as orientações da Etapa 3.

## Etapa 2: criar uma ramificação para a solicitação

Antes de tocar em qualquer arquivo, crie uma nova ramificação Git para essa solicitação e faça o check-out dela. Ramificação da ramificação padrão atual (`main`), não de qualquer ramificação cujo check-out seja feito.

Se o usuário já tiver criado e nomeado a ramificação, use-a em vez de criar uma nova e registre esse nome no campo `Documentation Branch` da tarefa na Etapa 4.

Nomeie a ramificação `becky-{short-kebab-case-description}`, derivada do **Título do Recurso** - a primeira palavra deve ser `becky`, correspondendo à convenção de ramificação existente do repositório (por exemplo, `becky-webhook-update`, `becky-storage-beta-sos`). Mantenha-o curto - algumas palavras, não o título completo textual.

Se a árvore de trabalho não estiver limpa (alterações não confirmadas de trabalho não relacionado), pare e informe ao usuário em vez de ramificar-se sobre ela. No Windows, as diferenças de fim de linha podem fazer com que quase todos os arquivos apareçam modificados em `git status`. Verifique se há alterações reais com `git diff --ignore-cr-at-eol --stat` antes de decidir que a árvore não está limpa e não trate o ruído de final de linha como trabalho não relacionado.

Essa habilidade nunca confirma, envia ou abre uma solicitação de pull. O usuário analisa as alterações e faz tudo isso sozinho.

## Etapa 3: atualizar a documentação

Encontre os artigos relevantes existentes neste repositório (grep para nomes de módulo relacionados, rótulos de interface do usuário ou nomes de configurações - não adivinhe o arquivo). Atualize-os para refletir a alteração, seguindo a estrutura existente, o nível do título e o estilo da casa desse artigo.

* Não invente detalhes técnicos (nomes de campos exatos, escopos de permissão, etapas de configuração) que não estejam na solicitação do Slack ou na especificação da wiki vinculada. Se algo não for confirmado, marque-o como um comentário do HTML (por exemplo, `<!-- BECKY CHECK ME: confirm the exact permission scope before publishing -->`), em vez de adivinhar - nunca como uma chamada visível. Ela não deve ser renderizada na página publicada.
* Se isso exigir um arquivo de artigo totalmente novo (não apenas uma edição para um existente), siga as convenções permanentes deste repositório: nenhum `exl-id`/`TQID` fabricado na frente e converta o arquivo para CRLF/sem BOM após criá-lo (o padrão da ferramenta `Write` é LF).
* Conectar uma nova página ao &quot;índice&quot; significa AMBOS, não apenas um. Uma página pode ser vinculada a partir de um subíndice, mas ainda ser invisível para os leitores:
  - O arquivo de navegação mestre da área do produto (por exemplo, `help/workfront-fusion/TOC.md`). Ele é o que realmente direciona a árvore de navegação publicada.
  - Qualquer subíndice do conteúdo interno/página de aterrissagem que também vincule a artigos desse tipo (por exemplo, `apps-and-modules-toc.md` para uma nova página de módulos do conector).
    Verifique explicitamente e confirme se a nova entrada está na mesma lista, no mesmo nível de aninhamento, já que seus artigos semelhantes mais próximos em cada arquivo - não suponha que adicioná-la a uma cubra a outra.
* Deixe as alterações do documento não confirmadas na ramificação. Nunca execute `git commit` ou `git add`, mesmo que seja solicitado ao meio da tarefa que &quot;termine&quot; - o usuário confirma depois de revisar as alterações.
* Os artigos existentes neste repositório usam terminações de linha CRLF. Ao editar um, preserve o CRLF. A ferramenta `Edit` pode falhar ao corresponder texto multilinha em arquivos CRLF. Portanto, faça a alteração com um script (por exemplo, Python, bytes de leitura e gravação e conversão de `\n` em `\r\n`) e confirme depois com `git diff --ignore-cr-at-eol --stat` que somente as linhas desejadas foram alteradas.
* Escreva cada linha de tabela e descrição de campo para que ela fique independente. Os leitores podem não ler o restante do artigo, portanto, não use referências como &quot;essa credencial&quot;, &quot;a acima&quot; ou &quot;conforme descrito anteriormente&quot;. Repita o item, por exemplo &quot;a credencial Adobe Developer Console Server-to-Server&quot;, ou aponte para ele com um link, por exemplo &quot;Conforme descrito em [Nome da seção] (link)&quot;.
* Se o usuário compartilhar uma captura de tela da interface do usuário, como uma caixa de diálogo de conexão, use-a para confirmar rótulos e campos exatos e para resolver sinalizadores `BECKY CHECK ME` abertos. É material de referência apenas e não entra no artigo.

## Etapa 4: criar a tarefa do Workfront

Projeto: **Tarefas de documentação do produto - para problemas de desenvolvimento que exigem mensagens**. Resolva sua ID com `insights_find_id_by_name` (entidade `project`) em vez de codificá-la, caso ela mude - consulte Valores conhecidos abaixo para obter a última ID resolvida.

Campos de tarefa:

| Campo | Valor |
|---|---|
| `name` | `Becky - {Feature Title}` |
| `projectID` | da pesquisa de projeto acima |
| `parentID` | a ID da tarefa pai (`parentID`, um campo do sistema - sem prefixo `DE:`) - consulte Valores conhecidos abaixo. Isso torna a nova tarefa uma subtarefa, não uma tarefa de nível superior no projeto. |
| `assignedToID` | o usuário atual, de `insights_get_current_user` |
| `categoryID` | a ID de formulário personalizado da Documentação do produto - consulte Valores conhecidos abaixo. Se não estiver claro, consulte `task.task_categoryID` em qualquer tarefa irmã recente neste projeto para confirmar. |
| `description` | o **texto completo da mensagem do Slack** (todos os campos do modelo de solicitação, não uma paráfrase), seguido de um link para a conversa do Slack |
| `DE:Release notes` | uma nota de versão formatada, consulte o formato abaixo |
| `DE:Preview Date Known` | `Yes`, por padrão |
| `DE:Preview Date` | a data citada na mensagem original do Slack (a **data de lançamento esperada** da solicitação), por padrão |
| `taskConstraint` + `constraintDate` | Defina `taskConstraint` como `MFO` (Deve terminar em) com `constraintDate` = a data citada na mensagem original do Slack (a **data de lançamento esperada** da solicitação), de modo que a data planejada de conclusão da tarefa também corresponda a ela. |
| `DE:Articles to update` | a lista de artigos que você criou ou atualizou para esta solicitação (veja abaixo) |
| `DE:Documentation Branch` | o nome da ramificação git na qual as alterações do documento estão (veja abaixo) |
| Produto/Área | selecionar `Fusion` (um campo de enumeração no formulário Documentação do produto; confirme o nome exato do campo com `insights_search_fields` se ele nunca estiver claro) |

`DE:Articles to update` (um campo de texto no formulário Documentação do produto) lista cada arquivo de artigo criado ou alterado na Etapa 3, um caminho relativo de repositório por linha (por exemplo `help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md`). Inclua novos artigos (adicione `(new)` após o caminho) e qualquer arquivo de índice ou índice editado. Como as edições de doc ocorrem na Etapa 3, a lista é conhecida pelo momento em que a tarefa é criada, portanto, defina-a na mesma chamada de criação. Se o usuário solicitar que você crie a tarefa sem fazer edições de documento, deixe o campo vazio e atualize-o posteriormente, se forem feitas edições de documento.

`DE:Documentation Branch` (um campo de texto no formulário Documentação do produto) contém o nome exato da ramificação Git em que as edições de documento estão, por exemplo `becky-explain-errors-with-ai`. Use a ramificação de nome do usuário ou a que está com check-out no repositório editado; não invente um nome. Defina-o na mesma chamada de criação dos outros campos. Se o usuário solicitar que você crie a tarefa sem fazer edições no documento e ainda não existir nenhuma ramificação, deixe o campo vazio e atualize-o posteriormente.

Defina os campos de data de visualização e a data de conclusão planejada como parte dessa mesma chamada de criação - não os deixe para depois ou aguarde para ser perguntado. Se o usuário fornecer uma data diferente posteriormente ou se disser que a data ainda não é realmente conhecida, atualize de acordo, mas use o padrão para preenchê-las sempre.

Novas tarefas assumem como padrão uma restrição O Mais Breve Possível com duração 0, sob a qual `plannedStartDate`/`plannedCompletionDate` são derivados do agendador e uma gravação direta em ambos é descartada silenciosamente (sem erro, a data simplesmente não muda). Configurar `taskConstraint: "MFO"` com `constraintDate` é uma maneira confiável de fixar a data de conclusão planejada na data citada na mensagem do Slack. Leia `workfront://knowledge/task/update` antes desta gravação - é um campo de agendamento/data de acordo com as regras do servidor MCP.

O campo `description` tem um limite rígido de 4.000 caracteres. Se o texto completo da mensagem do Slack não couber:

1. Em vez disso, crie a tarefa primeiro com um curto `description`: Título do recurso, Data de lançamento esperada, Anúncio de necessidades, um resumo em uma linha da solicitação, uma observação de que o texto completo da solicitação é postado como o primeiro comentário na tarefa e o link do thread do Slack.
1. Em seguida, poste o texto completo e textual da mensagem do Slack (todos os campos de modelo, não uma paráfrase) como um comentário na tarefa recém-criada, via `comment-stream_create_comment` (`objectCode` `task`, `objectID` a ID da nova tarefa) - esta ferramenta não tem limite de comprimento comparável. Incluir `content` (texto sem formatação) e `contentHTML` (estruturado com títulos/listas, não apenas marcas `<p>` puras).

Texto da nota de versão para o campo `DE:Release notes`: inicie a descrição com o benefício para o usuário, no formato &quot;Para {benefit}, temos {change}.&quot; Por exemplo, &quot;Para impedir que suas integrações sejam interrompidas quando uma pessoa deixa a empresa, adicionamos ...&quot;.

Formato da nota de versão para o campo `DE:Release notes`. Sempre comece com `***FUSION***` em sua própria linha, em seguida, uma linha em branco e, em seguida, o título. Isso marca a nota como pertencente ao Fusion (em vez do Core Workfront) rapidamente:

```markdown
***FUSION***

## {Feature Title}

{Description of what changed and why it matters, in second person. A sentence or two is enough for a simple change - use multiple paragraphs and/or a bulleted list for anything with several parts or steps, the same way a full weekly release note would.}

For more information, see [{Article title}](/help/workfront-fusion/{path-to-article}.md).
```

Antes de criar a chamada, chame `read_workflow_docs` com `workfront://tools/create-any-object`. Essa chamada define campos personalizados e um valor de enumeração (`DE:Preview Date Known`), o que exige isso de acordo com as regras do servidor MCP.

## Etapa 5: Confirmar ao usuário

Relatar claramente:

* A ramificação em que você trabalhou (nada confirmado, enviado por push ou aberto como uma solicitação de pull - por Etapa 2).
* Quais arquivos de documento você alterou e o que adicionou.
* Que os artigos alterados estão listados no campo `Articles to update` da tarefa.
* O nome da ramificação inserido no campo `Documentation Branch` da tarefa.
* Que as alterações não foram confirmadas na ramificação, aguardando a revisão do usuário.
* O nome da tarefa e o URL.
* Os valores exatos do campo definidos, incluindo os campos de data de visualização.
* Qualquer coisa com a qual você não tivesse total confiança, por exemplo, o Slack estava inacessível e você trabalhava somente com texto colado, o artigo de documento de destino era ambíguo ou um detalhe técnico não estava no material de origem e foi sinalizado em vez de adivinhado.

## Valores conhecidos (de execuções anteriores)

Confirme se eles ainda estão resolvidos, em vez de supor que sejam permanentes:

* O projeto &quot;Tarefas de documentação do produto - para problemas de desenvolvimento que exigem mensagens&quot; mapeia para a ID `5e69583f00236b9f767c3e3944100ee4`
* A tarefa pai &quot;Becky - Tarefas do canal Fusion-Documentation&quot; mapeia para a ID `6a9b065100003a7554832780c2015e93` (no mesmo projeto) - resolver com `insights_find_id_by_name` (entidade `task`) em vez de codificar, caso seja alterada
* O formulário personalizado (`categoryID`) da Documentação do produto é `5d7275b9000514604bd969d418725843`
* Campos personalizados usados: `DE:Release notes`, `DE:Preview Date Known`, `DE:Preview Date`, `DE:Articles to update`, `DE:Documentation Branch`
