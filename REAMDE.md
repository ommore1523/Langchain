# Session 1 - Introduction 

## Uses Of Components : 
1. **Langchain** : To Create Application
2. **Langsmith** : To Debug Application
3. **Langserve** : To Serve Application Over APIS


## What is Retrival Augmentation Generation ?

- It is technique that enables LLM models to retriev and incorporate new information.
- It has 2 phases : 
   - 1. Data Loading Phase :
        1. Load Data
        2. Split Data
        3. Embed Data (Convert Text Into Vectors)
        4. Store Data in Vector Store DB

   - 2. Retrival Phase:
        1. Query Vector Store DB
        2. Combine Output with Prompt 
        3. Give it to LLM 
        4. Get result


