# User-Based Product Recommendation System
---

## Objective
Build a recommendation system that suggests **fashion products** based on user queries like e-commerce searches.
---

## Data Source
- Amazon women’s apparel dataset from Kaggle:  
  https://www.kaggle.com/datasets/ajaysh/women-apparel-recommendation-engine-amazoncom

---
## Approach
1. **Data Collection & Preprocessing:**  
   - Collected and cleaned Amazon product data.  
   - Applied NLP preprocessing including one-hot encoding for categorical features.  

2. **Model Implementation:**  
   - Built recommendation models using **Bag of Words**, **TF-IDF**, **IDF**, and **SBERT/Word2Vec embeddings**.  

3. **Hybrid Model:**  
   - Combined title embeddings with brand and color similarity to improve recommendation relevance.  

---

## Result
- The **hybrid model** showed improved relevance in testing, returning semantically and contextually appropriate products with images.  
- Further **A/B testing** on real-world data is suggested to validate performance.  

---

## Technologies Used
- Python, NLP preprocessing, Bag of Words, TF-IDF, SBERT, Word2Vec embeddings  
- Data handling and cleaning using Pandas and NumPy  
---

## Future Work
- Integrate real-time user interactions for dynamic recommendations.  
- Extend evaluation with large-scale A/B testing on live e-commerce platforms.  

---
