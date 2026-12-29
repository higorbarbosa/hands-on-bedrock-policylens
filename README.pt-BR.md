# Hands-on | Filtrando buscas no Amazon Bedrock Knowledge Bases com Amazon S3 Vectors

[English](README.md) · **PolicyLens** · AIP-C01 · Skill 1.5.6

É comum uma empresa guardar as normas antigas junto com as que estão em vigor. Quem faz uma auditoria precisa desse histórico. Já quem está viajando quer saber quanto pode gastar hoje. Como fazer o assistente consultar a versão certa?

Em uma aplicação com geração aumentada por recuperação (RAG), a busca por trechos acontece antes de o modelo escrever a resposta. O Amazon Bedrock Knowledge Bases gerencia essa busca. Vamos primeiro olhar os trechos, mudar quais documentos podem participar da consulta e só então pedir ao Amazon Nova Lite que escreva a resposta.

## O que é o PolicyLens?

O PolicyLens é um assistente de consulta às normas de viagem que você testa no próprio console do Bedrock. Imagine que uma colega vai viajar pelo Brasil em 2026 e quer saber quanto pode pedir de reembolso por alimentação. Há duas normas brasileiras e uma de Portugal no acervo. Vamos manter a mesma pergunta e informar o país e o ano nos filtros, como faria um sistema que já conhece os dados da viagem.

| Arquivo | País | Ano | Limite diário |
|---|---|---|---|
| BR-2025.txt | BR | 2025 | R$ 90 |
| BR-2026.txt | BR | 2026 | R$ 130 |
| PT-2026.txt | PT | 2026 | EUR 45 |

## Como os documentos ficam disponíveis para busca

![Ingestão dos arquivos do S3 em um índice do S3 Vectors pelo Bedrock.](architecture/1-pt.png)

*Ingestão dos arquivos do S3 em um índice do S3 Vectors pelo Bedrock.*

1. Para cada política, envie um texto e um arquivo de metadados.
2. Ao clicar em **Sync**, o Bedrock lê os pares. O Titan Text Embeddings V2 transforma o texto em uma lista de números que representa seu significado.
3. O Bedrock grava os vetores e os metadados no índice. As linhas tracejadas representam as permissões concedidas à função de serviço.

## Antes de começar
- [ ] Use **US East (N. Virginia) · us-east-1** do início ao fim. Entre com um usuário ou uma função do IAM. No teste, o assistente de criação da base recusou o acesso root.
- [ ] Confira se você pode criar, consultar e excluir os dois buckets, o índice, a base e a fonte de dados, sincronizar e consultar a base, invocar Titan e Nova Lite e criar ou repassar a função do Bedrock. Confira também as permissões de limpeza.
- [ ] Armazenamento, operações com vetores e chamadas de modelos podem gerar cobranças. Use os arquivos fictícios abaixo e exclua os recursos ao terminar.

### O que vem no download?

Baixe [policies.zip](policies.zip) e descompacte. Todo o exercício acontece no navegador. Não é preciso clonar o repositório nem executar código. A pasta [data](data/) contém os mesmos arquivos.

```text
📂 data/
   📄 BR-2025.txt   +   BR-2025.txt.metadata.json
   📄 BR-2026.txt   +   BR-2026.txt.metadata.json
   📄 PT-2026.txt   +   PT-2026.txt.metadata.json
📂 iam/            trust.json · index.json
📂 architecture/   EN · PT-BR
📂 images/         AWS Console
```

Abra [BR-2026.txt.metadata.json](data/BR-2026.txt.metadata.json). O nome completo do texto, inclusive o trecho `.txt`, indica a qual política pertencem os atributos. Mantenha o ano como número. As pastas architecture e images ilustram o guia.

```json
{"metadataAttributes": {"country": "BR", "year": 2026}}
```

## 1. Guarde as políticas no Amazon S3

Em **S3 → General purpose buckets → Create bucket**, escolha um nome único, como `policylens-docs-<sufixo>`. Mantenha o bloqueio de acesso público, as ACLs desativadas e a criptografia padrão. Clique em **Create bucket**.

![Bucket de uso geral na região do exercício.](images/console-01.png)

*Bucket de uso geral na região do exercício.*

Abra o bucket criado. A aba **Objects** ainda estará vazia. Anote o nome para usar no Bedrock.

![Bucket de origem antes do envio.](images/console-02.png)

*Bucket de origem antes do envio.*

Clique em **Upload → Add files**. Selecione os seis arquivos extraídos de uma só vez. Deixe o ZIP no computador.

![Tela de envio antes de selecionar os arquivos.](images/console-03.png)

*Tela de envio antes de selecionar os arquivos.*

Confira os pares antes de clicar em **Upload**. Aguarde a confirmação dos seis envios. Se faltar um JSON, uma política pode aparecer na busca geral e sumir quando você aplicar o filtro.

![Três textos acompanhados dos três arquivos de metadados.](images/console-04.png)

*Três textos acompanhados dos três arquivos de metadados.*

## 2. Crie o índice vetorial

No menu lateral do S3, escolha **Vector buckets → Create vector bucket**. Esse segundo bucket vai guardar as representações numéricas dos textos.

![Buckets vetoriais na região selecionada.](images/console-05.png)

*Buckets vetoriais na região selecionada.*

Use outro nome, como `policylens-vectors-<sufixo>`. Mantenha a criptografia padrão e confirme em **Create vector bucket**.

![O bucket vetorial tem nome e configuração de criptografia próprios.](images/console-06.png)

*O bucket vetorial tem nome e configuração de criptografia próprios.*

Abra o bucket e clique em **Create vector index**.

![Bucket pronto para receber um índice.](images/console-07.png)

*Bucket pronto para receber um índice.*

Em **Vector index name**, digite `policies`. Em **Dimension**, informe `1024`. Mantenha **Cosine** em **Distance metric**. O índice espera receber 1.024 números por vetor, por isso vamos usar a dimensão padrão do Titan Text Embeddings V2.

![Propriedades do índice e métrica de similaridade.](images/console-08.png)

*Propriedades do índice e métrica de similaridade.*

Em **Non-filterable metadata**, clique duas vezes em **Add key**, uma para cada chave reservada, `AMAZON_BEDROCK_TEXT` e `AMAZON_BEDROCK_METADATA`. Deixe `country` e `year` fora dessa lista para usá-los como filtros. Clique em **Create vector index** e copie o ARN nos detalhes do índice.

![Confirmação de criação do índice.](images/console-10.png)

*Confirmação de criação do índice.*

## 3. Dê ao Bedrock acesso aos recursos do exercício

Sua identidade abre o console. Quando você pede uma sincronização, o Bedrock assume uma função do IAM para ler os documentos e atualizar o índice. A pasta 📂 [iam](iam/) traz dois exemplos em JSON para colar no console.

1. Em **IAM → Roles → Create role → Custom trust policy**, cole [trust.json](iam/trust.json). Substitua as duas ocorrências de `ACCOUNT_ID` pelos 12 dígitos da sua conta. Essa política define quem pode assumir a função.
2. Avance sem anexar políticas gerenciadas. Dê à função o nome `AmazonBedrockExecutionRoleForKnowledgeBase_PolicyLens156` e clique em **Create role**.
3. Abra a função e siga por **Permissions → Add permissions → Create inline policy → JSON**. Cole [index.json](iam/index.json). Troque `ACCOUNT_ID`, `DOCS_BUCKET` e `VECTOR_BUCKET` pelo ID da conta e pelos dois nomes, sem `s3://`. Clique em **Next**, dê o nome `PolicyLensIndex` e salve.

## 4. Conecte a origem ao índice

Em **Amazon Bedrock → Knowledge Bases**, abra a seta ao lado de **Create Managed KB** e escolha **Unstructured Vector Store KB**. Essa opção permite usar o índice que você acabou de criar. Digite `PolicyLens156`, marque **Use an existing service role** e selecione a função do passo 3.

![Seleção da função de serviço no assistente da base.](images/console-11.png)

*Seleção da função de serviço no assistente da base.*

Selecione **Amazon S3 → Next**. Dê o nome `policies` à origem. Em **This AWS account**, preencha `s3://DOCS_BUCKET/` com o nome do bucket de uso geral. Mantenha o analisador padrão para esses textos simples.

![Origem no S3 e opções de leitura.](images/console-12.png)

*Origem no S3 e opções de leitura.*

Em **Chunking strategy**, escolha **No chunking**. Cada arquivo já é uma resposta curta sobre um país e um ano. Se fosse um manual longo, valeria a pena dividi-lo em trechos. Clique em **Next → Select model → Titan Text Embeddings V2 → Apply**. Mantenha 1.024 dimensões.

![O Titan cria os vetores usados na busca.](images/console-13.png)

*O Titan cria os vetores usados na busca.*

Marque **Use an existing vector store** e escolha **S3 Vectors**. A criação rápida provisionaria outro armazenamento.

![Escolha de um armazenamento vetorial existente.](images/console-14.png)

*Escolha de um armazenamento vetorial existente.*

Clique em **Browse S3**, marque o círculo ao lado do bucket vetorial e confirme em **Choose**. Abra **S3 vector index ARN** e selecione `policies`.

![Seleção do bucket vetorial no console do Bedrock.](images/console-15.png)

*Seleção do bucket vetorial no console do Bedrock.*

Clique em **Next**. Confira a URI da origem, a função e o ARN do índice terminado em `/index/policies`. Clique em **Create Knowledge Base**.

![Revisão das configurações antes da criação.](images/console-16.png)

*Revisão das configurações antes da criação.*

## 5. Sincronize os arquivos

O estado **Available** indica que a base existe. Ela ainda precisa ler os arquivos. Em **Data sources**, marque a caixa ao lado de `policies` e clique em **Sync**.

![A base recém-criada e a fonte de dados.](images/console-17.png)

*A base recém-criada e a fonte de dados.*

Durante a sincronização, o Bedrock lê cada arquivo, gera o vetor correspondente e o grava no índice. Aguarde a confirmação antes de testar.

![Ingestão em andamento.](images/console-18.png)

*Ingestão em andamento.*

Se você editar um texto ou o JSON correspondente, execute **Sync** novamente para atualizar o índice.

![Sincronização de policies concluída.](images/console-19.png)

*Sincronização de policies concluída.*

## 6. O que a busca realmente encontra?

![A busca e a geração são etapas distintas.](architecture/2-pt.png)

*A busca e a geração são etapas distintas.*

1. O console envia a pergunta à base.
2. A base consulta o índice vetorial. Com **Retrieve**, você pode examinar diretamente os trechos encontrados.
3. Com **RetrieveAndGenerate**, um modelo também recebe o contexto da busca para redigir uma resposta com referências. Vamos ativar essa etapa no passo 8.

Clique em **Test** e escolha **Standard retrieval only**. Deixe os filtros desativados. Cole a pergunta abaixo e clique em **Run**. Repare que ela não menciona nem o país nem o ano.

**Qual é o limite diário de reembolso para alimentação?**

![As três políticas tratam do reembolso de alimentação.](images/console-20.png)

*As três políticas tratam do reembolso de alimentação.*

Neste teste, Brasil 2025 apareceu em primeiro lugar. Se usássemos o primeiro resultado, nossa colega receberia a orientação de gastar até R$ 90. Um texto pode ser muito parecido com a pergunta e ainda assim pertencer ao ano errado. A ordem pode variar.

## 7. Mude uma condição de cada vez

![Três recortes para a mesma busca.](architecture/3-pt.png)

*Três recortes para a mesma busca.*

1. **Brasil.** Expanda **Metadata filters**, marque **Manual filters** e digite `country` no campo **Enter**. Pressione Enter. Clique em `country =`, mantenha **equals**, digite `BR` em **Value**, confirme a sugestão com Enter e clique em **Apply**.

![O painel de teste mantém os resultados anteriores para comparação.](images/console-21.png)

*O painel de teste mantém os resultados anteriores para comparação.*

Confira se aparece `country = BR`. Se aparecer `BR =`, você criou uma segunda propriedade. Remova-a e edite a primeira. Repita a pergunta e leia a resposta mais recente. Agora restam as duas políticas brasileiras.

![Mesmo com o país definido, ainda temos dois anos possíveis.](images/console-23.png)

*Mesmo com o país definido, ainda temos dois anos possíveis.*
2. **Brasil em 2026.** No mesmo grupo, adicione `year` como fez com `country`. Edite o valor para `2026`. Confira se o operador é **and** e repita a pergunta. Com **or**, Portugal 2026 e Brasil 2025 também entrariam na busca.

![As duas condições precisam valer para o mesmo documento.](images/console-24.png)

*As duas condições precisam valer para o mesmo documento.*

Clique em **Details** abaixo do resultado mais recente. Expanda **Source chunks → Metadata associated with this chunk**. Procure `BR-2026.txt`, `country = BR` e `year = 2026`.

![Uma única fonte sustenta o limite de R$ 130.](images/console-25.png)

*Uma única fonte sustenta o limite de R$ 130.*
3. **Canadá.** Remova o ano, altere o país para `CA` e repita a pergunta. Clique em **Details** nessa nova resposta. Até você fazer isso, o painel pode continuar mostrando os detalhes da consulta anterior.

![Source chunks (0) confirma que nenhuma política corresponde ao filtro.](images/console-26.png)

*Source chunks (0) confirma que nenhuma política corresponde ao filtro.*

O console exibiu uma mensagem genérica em inglês. O dado que explica o resultado é a contagem zero. Em um sistema de despesas, esse seria o momento de pedir à equipe de viagens a política que falta.

## 8. Gere uma resposta com base na fonte

Selecione **Standard retrieval with answer generation → Select model → Amazon → Nova Lite 1.0 → On-demand → Apply**. Restaure `country = BR` e `year = 2026` com **and**. Confira os filtros antes de repetir a mesma pergunta.

![Seleção do modelo da Amazon para gerar a resposta.](images/console-27.png)

*Seleção do modelo da Amazon para gerar a resposta.*

O teste com o Canadá continua visível acima da nova resposta. Agora o Nova Lite informa o limite diário de R$ 130 por pessoa e menciona os recibos. Confira os dois pontos no texto original.

![O Nova Lite responde à mesma pergunta com uma referência.](images/console-28.png)

*O Nova Lite responde à mesma pergunta com uma referência.*

Abra **Details** nessa resposta e siga a fonte da referência **[1]**. Ela deve apontar para a política brasileira de 2026.

![A resposta gerada tem um trecho de origem.](images/console-29.png)

*A resposta gerada tem um trecho de origem.*

## Se algo não funcionar

O usuário IAM restrito recebeu avisos em painéis opcionais de Lambda, Guardrails, acesso a modelos e CloudWatch. A sincronização, a busca e a geração funcionaram. Se a sincronização falhar, confira a confiança da função, os nomes dos buckets, o ARN do índice e a dimensão dos vetores. Se faltarem resultados, confira os sufixos dos nomes e os tipos dos metadados antes de sincronizar de novo.

## 9. Limpeza

1. No Bedrock, selecione **PolicyLens156 → Delete**. Mantenha a função de serviço e o índice disponíveis até a exclusão terminar.
2. Em **S3 → Vector buckets**, exclua o índice `policies` se ele ainda existir e depois exclua o bucket vetorial do exercício.
3. Esvazie o bucket exclusivo dos textos e exclua-o. No IAM, exclua a função de serviço criada para o exercício. Preserve funções compartilhadas e arquivos de outros projetos.

## Dicas para o exame

- Escolha **Retrieve** quando a aplicação precisa analisar ou processar os trechos. Use **RetrieveAndGenerate** para obter uma resposta gerada com referências.

- Um filtro de metadados restringe os documentos candidatos. Controle o acesso separadamente e obtenha filtros sensíveis de um contexto confiável da aplicação.

## Resumo e conclusão

A mesma pergunta trouxe três trechos, depois dois e, por fim, um. Para o Canadá, nenhum. O que mudou foi o contexto da viagem. Antes de ajustar o prompt de geração, confira se o documento certo chegou ao modelo. No PolicyLens, combinar país e ano foi o que permitiu distinguir o limite atual do anterior.
