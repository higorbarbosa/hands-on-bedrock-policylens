# Hands-on | Filtering retrieval in Amazon Bedrock Knowledge Bases with Amazon S3 Vectors

[Português (Brasil)](README.pt-BR.md) · **PolicyLens** · AIP-C01 · Skill 1.5.6

A company often keeps old policies alongside the ones in force today. That makes sense for an audit. It also gives a search engine several perfectly relevant answers to the same question. How do you make sure a travel assistant quotes the right one?

With retrieval-augmented generation (RAG), an application finds passages before a model writes its answer. Amazon Bedrock Knowledge Bases manages that retrieval step. We'll inspect the passages first, change which documents are eligible and only then ask Amazon Nova Lite to write a response.

## What is PolicyLens?

PolicyLens is a small travel policy assistant you test directly in the Bedrock console. Imagine a colleague in Brazil asking about meal expenses for a trip in 2026. The archive contains two Brazilian policies and a Portuguese one. The question stays the same throughout the lab. You'll supply the trip details as filters, as an expense application could do from a travel request.

| File | Country | Year | Daily limit |
|---|---|---|---|
| BR-2025.txt | BR | 2025 | R$ 90 |
| BR-2026.txt | BR | 2026 | R$ 130 |
| PT-2026.txt | PT | 2026 | EUR 45 |

## How the documents become searchable

![Ingestion from S3 into an S3 Vectors index through Bedrock.](architecture/1-en.png)

*Ingestion from S3 into an S3 Vectors index through Bedrock.*

1. Upload one text file and one metadata file per policy.
2. When you choose **Sync**, Bedrock reads each pair. Titan Text Embeddings V2 converts the text into a list of numbers that represents its meaning.
3. Bedrock stores those vectors with metadata in the index. The dashed lines show the access granted to the service role.

## Before you start
- [ ] Use **US East (N. Virginia) · us-east-1** throughout. Use an IAM user or role. The KB wizard rejected root in this test.
- [ ] Arrange access to create, read and delete the two buckets, index, knowledge base and data source, sync and query the base, invoke Titan and Nova Lite, and create or pass the Bedrock role. Check cleanup permissions before you start.
- [ ] S3 storage, vector operations and model calls can incur charges. Use the fictional files below and delete the resources when done.

### What's in the download?

Download [policies.zip](policies.zip) and unzip it. You can complete the lab in a browser without cloning or running code. The [data](data/) folder contains the same files.

```text
📂 data/
   📄 BR-2025.txt   +   BR-2025.txt.metadata.json
   📄 BR-2026.txt   +   BR-2026.txt.metadata.json
   📄 PT-2026.txt   +   PT-2026.txt.metadata.json
📂 iam/            trust.json · index.json
📂 architecture/   EN · PT-BR
📂 images/         AWS Console
```

Open [BR-2026.txt.metadata.json](data/BR-2026.txt.metadata.json). The full text filename, including `.txt`, tells Bedrock which policy these attributes describe. Keep the year numeric. The architecture and images folders illustrate this guide.

```json
{"metadataAttributes": {"country": "BR", "year": 2026}}
```

## 1. Store the policies in Amazon S3

In **S3 → General purpose buckets → Create bucket**, enter a unique name such as `policylens-docs-<suffix>`. Keep public access blocked, ACLs disabled and default encryption. Choose **Create bucket**.

![General purpose bucket in the lab Region.](images/console-01.png)

*General purpose bucket in the lab Region.*

Open the new bucket. An empty **Objects** tab is expected. Copy the bucket name for the Bedrock wizard.

![The source bucket before upload.](images/console-02.png)

*The source bucket before upload.*

Choose **Upload → Add files**. Select the six extracted files together, leaving the ZIP on your computer.

![Upload form before selecting the files.](images/console-03.png)

*Upload form before selecting the files.*

Check each pair before choosing **Upload**. Wait for all six uploads to succeed. A missing JSON file can leave a searchable policy outside your filtered results.

![Three text files and their three sidecars.](images/console-04.png)

*Three text files and their three sidecars.*

## 2. Create the vector index

In the S3 sidebar choose **Vector buckets → Create vector bucket**. This is a separate destination for the numerical representations.

![Vector buckets in the selected Region.](images/console-05.png)

*Vector buckets in the selected Region.*

Give it a different name such as `policylens-vectors-<suffix>`. Keep the default encryption and confirm **Create vector bucket**.

![The vector bucket has its own name and encryption settings.](images/console-06.png)

*The vector bucket has its own name and encryption settings.*

Open the bucket and choose **Create vector index**.

![The bucket is ready to receive an index.](images/console-07.png)

*The bucket is ready to receive an index.*

Set **Vector index name** to `policies`, **Dimension** to `1024` and **Distance metric** to **Cosine**. The index expects 1,024 numbers per vector, so we'll use the default dimension of Titan Text Embeddings V2.

![Index properties and similarity metric.](images/console-08.png)

*Index properties and similarity metric.*

Under **Non-filterable metadata**, use **Add key** twice for `AMAZON_BEDROCK_TEXT` and `AMAZON_BEDROCK_METADATA`. Leave `country` and `year` out of this list so you can filter by them later. Choose **Create vector index** and copy its ARN from the index details.

![Confirmation of index creation.](images/console-10.png)

*Confirmation of index creation.*

## 3. Give Bedrock access to the lab resources

Your identity opens the console. A separate IAM role lets Bedrock read the policies and update the index when you start a sync. The 📂 [iam](iam/) folder contains two JSON examples to paste into the console.

1. Go to **IAM → Roles → Create role → Custom trust policy**. Paste [trust.json](iam/trust.json) and replace both occurrences of `ACCOUNT_ID` with your 12-digit account ID. This limits who can assume the role.
2. Continue without attaching managed policies. Name the role `AmazonBedrockExecutionRoleForKnowledgeBase_PolicyLens156` and choose **Create role**.
3. Open the role, then **Permissions → Add permissions → Create inline policy → JSON**. Paste [index.json](iam/index.json). Replace `ACCOUNT_ID`, `DOCS_BUCKET` and `VECTOR_BUCKET` with your account ID and the two names, without `s3://`. Choose **Next**, name it `PolicyLensIndex` and save.

## 4. Connect the source and the index

In **Amazon Bedrock → Knowledge Bases**, open the arrow next to **Create Managed KB** and choose **Unstructured Vector Store KB**. This option lets you supply the index you just created. Enter `PolicyLens156`, select **Use an existing service role** and choose the role from step 3.

![Service role selection in the knowledge base wizard.](images/console-11.png)

*Service role selection in the knowledge base wizard.*

Choose **Amazon S3 → Next**. Name the source `policies`. Under **This AWS account**, enter `s3://DOCS_BUCKET/` with your general purpose bucket name. Keep the default parser for these plain text files.

![S3 source and parsing options.](images/console-12.png)

*S3 source and parsing options.*

Set **Chunking strategy → No chunking**. Each file is already a short answer about one country and year. Splitting a long manual into passages would be a different design choice. Click **Next → Select model → Titan Text Embeddings V2 → Apply**. Keep 1,024 dimensions.

![Titan creates embeddings for retrieval.](images/console-13.png)

*Titan creates embeddings for retrieval.*

Choose **Use an existing vector store** and select **S3 Vectors**. Quick creation would provision another store.

![Selecting an existing vector store.](images/console-14.png)

*Selecting an existing vector store.*

Use **Browse S3**, select the radio button beside the vector bucket and click **Choose**. Open **S3 vector index ARN** and select `policies`.

![Choosing the vector bucket in the Bedrock console.](images/console-15.png)

*Choosing the vector bucket in the Bedrock console.*

Click **Next**. Check the source URI, role and index ARN ending in `/index/policies`. Then choose **Create Knowledge Base**.

![Review the configuration before creating the base.](images/console-16.png)

*Review the configuration before creating the base.*

## 5. Sync the files

**Available** means the base exists. It still needs to read the files. Under **Data sources**, select the checkbox beside `policies` and click **Sync**.

![The newly created knowledge base and its data source.](images/console-17.png)

*The newly created knowledge base and its data source.*

While the sync runs, Bedrock reads each file, generates its embedding and writes it to the index. Wait for the completion message before testing.

![Ingestion in progress.](images/console-18.png)

*Ingestion in progress.*

If you edit a file or its metadata later, run **Sync** again so the index reflects the change.

![Successful synchronization of policies.](images/console-19.png)

*Successful synchronization of policies.*

## 6. What does the search actually find?

![Retrieval and generation are separate steps.](architecture/2-en.png)

*Retrieval and generation are separate steps.*

1. The console sends your question to the base.
2. The base looks up passages in the vector index. **Retrieve** lets you inspect those passages directly.
3. **RetrieveAndGenerate** also gives a model the retrieved context to compose a cited answer. We'll enable that in step 8.

Click **Test** and choose **Standard retrieval only**. Leave filters off. Paste the question below and click **Run**. We used Portuguese throughout so you can compare your screen with the screenshots. It asks for the daily meal reimbursement limit.

**Qual é o limite diário de reembolso para alimentação?**

![All three policies discuss meal reimbursement.](images/console-20.png)

*All three policies discuss meal reimbursement.*

In this run, Brazil 2025 came first. Taking the first match would have given our traveler R$ 90. Even an excellent semantic match can belong to the wrong year. The order can vary.

## 7. Change one condition at a time

![Three ways to narrow the same search.](architecture/3-en.png)

*Three ways to narrow the same search.*

1. **Brazil.** Expand **Metadata filters**, enable **Manual filters** and type `country` in **Enter**. Press Enter. Click the resulting `country =` chip, keep **equals**, type `BR` in **Value**, press Enter to confirm the suggestion and click **Apply**.

![The test panel keeps the previous results for comparison.](images/console-21.png)

*The test panel keeps the previous results for comparison.*

Check that the filter reads `country = BR`. If you see `BR =`, you created a second property. Remove it and edit the first one. Run the same question again. Only the two Brazilian policies should remain in the latest response.

![Filtering by country still leaves two valid years.](images/console-23.png)

*Filtering by country still leaves two valid years.*
2. **Brazil in 2026.** In the same group, add `year` just as you added `country`. Edit its value to `2026`. Confirm **and**, then run the same question. Using **or** would also admit Portugal 2026 and Brazil 2025.

![Both conditions must hold for the same document.](images/console-24.png)

*Both conditions must hold for the same document.*

Choose **Details** below the latest result. Expand **Source chunks → Metadata associated with this chunk**. Look for `BR-2026.txt`, `country = BR` and `year = 2026`.

![A single source supports the R$ 130 limit.](images/console-25.png)

*A single source supports the R$ 130 limit.*
3. **Canada.** Remove the year, edit the country to `CA` and ask again. Click **Details** on this new response. The previous details can remain open until you do.

![Source chunks (0) confirms that no policy matched.](images/console-26.png)

*Source chunks (0) confirms that no policy matched.*

The console showed a generic apology. The useful evidence is the zero count. In an expense app, this is when you'd ask the travel team for the missing policy.

## 8. Generate a grounded answer

Switch to **Standard retrieval with answer generation → Select model → Amazon → Nova Lite 1.0 → On-demand → Apply**. Restore both `country = BR` and `year = 2026` with **and**. Check the filters before submitting the same question.

![Amazon model selection for answer generation.](images/console-27.png)

*Amazon model selection for answer generation.*

The Canadian test is still visible above the new answer. Nova Lite now reports R$ 130 per person per day and mentions receipts. Check both claims against the text.

![Nova Lite answers the same question with a citation.](images/console-28.png)

*Nova Lite answers the same question with a citation.*

Open **Details** under this answer and follow the source for **[1]**. It should point back to the Brazilian policy for 2026.

![The generated answer has one source chunk.](images/console-29.png)

*The generated answer has one source chunk.*

## Troubleshooting

Our restricted IAM user saw warnings for optional Lambda, Guardrails, model access and CloudWatch panels. Sync, retrieval and generation still succeeded. For a failed sync, check the role's trust policy, bucket names, index ARN and embedding dimension. For missing results, check filename suffixes and metadata types before syncing again.

## 9. Clean up

1. In Bedrock, select **PolicyLens156 → Delete**. Keep the service role and index available until deletion finishes.
2. In **S3 → Vector buckets**, delete the `policies` index if it remains, then delete the lab vector bucket.
3. Empty the dedicated source bucket and delete it. In IAM, delete the dedicated service role. Preserve shared roles and unrelated files.

## Exam tips

- Choose **Retrieve** when the application needs passages for inspection or custom processing. Choose **RetrieveAndGenerate** when it needs a generated answer with references.

- A metadata filter narrows the candidate set. Enforce access separately and derive sensitive filters from trusted application context.

## Summary and conclusion

The same question returned three passages, then two, then one. Canada returned none. What changed was the trip context. Before tuning the generation prompt, check whether the right document reached the model at all. Here the decisive step was combining country and year.
