# Retrieval-augmented generation (RAG)

Embedding models could be used for several types of data: images, text, audio, video, multimodal. Also the length of the embedding is important. Length of the embedding depends due to model architecture. Only embeddings of the same length can be compared. Long = more granular, but more expensive. Shorter = less specific, but less cost 

## Different ways to compare vectors
1. Cosine
    1.1 Measures angles in hyperspace
    1.2 Expensive due to it beening higher computed
    1.3 Popular due to historical reason. Early NLP papers often used cosine distance on normalized vectors. 
    
2. Inner product
    2.1 is sometimes also referred to as dot product. 
    2.2 It measures the projection of one vector onto another. 
    2.3 It is the cheapest or least compute expensive of the three-mentioned methods. 
3. Euclidean distance 
    3.1 measures the actual distance between two points in hyperspace. 
    3.2 In terms of cost, it's in the middle of cosine and IP. 
    3.3 It makes the most sense to use on normalized vectors, but can also be used on non-normalized vectors. 

Some quick notes here. Normalized vectors are vectors with a magnitude of one. 

## Observability and evaluation of LLM applications

Using Arize Phoenix lets to see what's happening inside your LlamaIndex (or other) pipeline instead of treating it as a black box.
What it gives you

1. Tracing: Every step of a request is recorded: the user query, the retrieval step (which document chunks were fetched), the prompt sent to the LLM, the model's response, plus latency and token counts for each step. You browse these as a timeline in a local web UI.
2. Debugging RAG: If an answer is wrong, you can check whether retrieval pulled irrelevant chunks, whether the prompt was built badly, or whether the model ignored good context.
3. Evaluation: Tools to score outputs, for example with an LLM acting as judge to rate relevance, hallucination, or correctness, and to run these over datasets of test queries.
4. Datasets and experiments: Save example inputs and compare different prompts, models, or retrieval settings side by side.


## LLM Application available tools
1. Data storage
    1.1 Pinecone
    1.2 Zilliz
    1.3 MongoDb
2. Data movement
    2.1 Databricks
    2.2 Snowflake
    2.3 Airbyte
3. Inference
    First party
        3.1 OpenAI
        3.2 Meta
        3.3 Anthropic
    Third party
        3.4 Predibase
        3.5 TensorWave
        3.6 GMICloud
4. Observability
    4.1 Arize
    4.2 Comet
    4.3 Galileo
5. Orchestration
    First wave
        5.1 LangChain
        5.2 LlamaIndex
        5.3 Langflow
    Second Wave
        5.4 BAML
        5.5 PixelTable
        5.6 CopilotKit
6. Deployment
    6.1 Google CP
    6.2 Azure
    6.3 AWS
