Text Classification & NLP Preprocessing Pipeline
This project demonstrates an end-to-end Natural Language Processing (NLP) workflow to clean, preprocess, and categorize news articles. The system processes raw text data and uses keyword-based logic to identify articles related to the technology sector.

🚀 Features
Comprehensive Text Cleaning: Implements a modular preprocessing function to handle raw, noisy text.

NLP Normalization:

Lowercasing: Standardizes text to ensure case-insensitive matching.

Punctuation Removal: Strips special characters to focus on core semantic content.

Tokenization: Breaks down sentences into individual words using NLTK's word_tokenize.

Stopword Removal: Filters out common English words (e.g., "the", "is") that do not add significant meaning.

Lemmatization: Uses WordNetLemmatizer to reduce words to their root form (e.g., "automakers" to "automaker").

Automated Classification: Utilizes Regular Expressions (Regex) to detect tech-related terminology and create a binary classification column (tech).

🛠️ Requirements
To run this notebook, you will need the following Python libraries:

Pandas: For data handling and DataFrame manipulation.

NLTK (Natural Language Toolkit): For advanced linguistic processing.

String: For punctuation handling.

The system also requires the following NLTK resource downloads:

punkt & punkt_tab (Tokenizers).

stopwords (Corpora).

wordnet (Lemmatizer dictionary).

📂 Project Structure
The notebook follows a linear data science workflow:

Library Initialization: Importing tools and downloading NLTK datasets.

Data Loading: Reading the exported_20_articles.csv containing article IDs and full text.

Preprocessing Logic: Definition of the preprocess_text function to handle the cleaning pipeline.

Feature Engineering: Applying a boundary-aware regex (r"\btech") to label articles as "Tech" (1) or "Non-Tech" (0).

Analysis: Checking the distribution of the final labels.

📊 Dataset Overview
The dataset contains 20 articles from 2018 covering various topics such as Wall Street, corporate social responsibility, and tech giants like Huawei and Facebook.

Current Distribution:

Tech-related articles: 11.

Non-tech articles: 9.

📖 Usage
Place your dataset file (exported_20_articles.csv) in the same directory as the notebook.

Run the cells sequentially.

The final output will provide a cleaned DataFrame with a tech flag indicating relevant content.
