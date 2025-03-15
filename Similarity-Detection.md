# **Using SBERT and FAISS for Similar Message Detection in a Chat System**

## **1. Introduction**
In a group chat system, users may send messages that have already been mentioned before. To improve user experience and reduce redundancy, we propose a system that detects similar messages in real-time and notifies users and the host before sending. This document explains two technologies for this task: **Sentence-BERT (SBERT)** and **FAISS (Facebook AI Similarity Search)**, detailing how they work and why they are suitable for the project.

## **2. Sentence-BERT (SBERT)**

### **2.1 What is SBERT?**
SBERT (Sentence-BERT) is a modification of the BERT model designed specifically for **semantic similarity tasks**. Unlike traditional BERT, which processes sentence pairs independently, SBERT generates dense vector representations (embeddings) that capture the semantic meaning of sentences. These embeddings can be compared using cosine similarity to determine how similar two messages are.

### **2.2 How SBERT Works**
1. A sentence is converted into a high-dimensional numerical vector.
2. Similar sentences have embeddings that are closer in vector space.
3. The similarity between two messages is measured using **cosine similarity** (ranges from -1 to 1, where 1 means identical and 0 means unrelated).

### **2.3 Why SBERT is a Good Fit**
- **Optimized for Similarity Search** – Unlike traditional BERT, SBERT produces embeddings suitable for direct similarity comparison.
- **Fast Inference** – SBERT can efficiently process messages and compare their embeddings in real time.
- **Lightweight Model** – The "all-MiniLM-L6-v2" variant is small yet highly effective for sentence comparisons.

## **3. FAISS (Facebook AI Similarity Search)**

### **3.1 What is FAISS?**
FAISS (Facebook AI Similarity Search) is a library designed for **fast retrieval of nearest neighbors** in large-scale vector datasets. It is highly optimized for handling large numbers of embeddings, making it ideal for chat history storage and retrieval.

### **3.2 How FAISS Works**
1. Converts each message into an embedding using SBERT.
2. Stores these embeddings in an **efficient indexing structure**.
3. When a new message arrives, it retrieves the most similar stored embeddings **in milliseconds**.

### **3.3 Why FAISS is a Good Fit**
- **Scalability** – Can handle millions of stored chat messages efficiently.
- **Real-Time Search** – Provides fast similarity lookup, critical for interactive chat systems.
- **Low Memory Usage** – Optimized for storing and retrieving embeddings with minimal resource overhead.

## **4. Integration Strategy**
To implement message similarity detection in the chat system, we propose the following workflow:

1. **Message Encoding** – Convert each new message into an SBERT embedding.
2. **Similarity Search** – Compare the new embedding against past messages stored in FAISS.
3. **Threshold-Based Notification** – If the similarity score exceeds a threshold (e.g., 0.85), notify the user before sending.

## **5. Language Support**
The multilingual SBERT model of "sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2" can be used as it has been trained on multiple languages, including Turkish, and works well for cross-lingual similarity tasks. 

## **6. Conclusion**
By using SBERT for generating sentence embeddings and FAISS for efficient similarity retrieval, we can build a fast, scalable, and accurate system for detecting duplicate messages in a chat application. This approach ensures a better user experience by reducing redundant discussions and encouraging more meaningful conversations.

