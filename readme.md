## Hate speech detection

# Objectives
-Create Multilingual Detection Models: Build models (mBERT, XLM-RoBERTa, DistilmBERT) to accurately detect hate speech across languages. 
-Improved Classification Accuracy: Improve precision, recall, and F1 scores in classifying hate speech to reduce false negatives and false positives. 
-Address Linguistic Challenges: Tackle the multifarious challenges presented by diverse languages, their cultural nuances, dialects, and idiomatic expressions. 
-Model Optimization: Balance accuracy with computational efficiency, making scalable models accessible for broader use.

 
# Problem Overview
 -Social media has gained momentum, with the rise allowing hate speech to diffuse at hyperspeed and across many languages and regions. 
 -Detecting hate speech in various languages is uniquely challenging because of variety in linguistic diversity, cultural nuances, and dialect variations. 
 -Hate speech creates a toxic online environment that results in psychological harm, social division, and in the worst cases, real-world violence. 
 -While existing systems of detection in hate speech mainly focus on one language, it is unable to treat the multi-lingual nature of online communication. 
 -Therein lies the need for robust, multilingual detection models capable of accurately spotting hate speech across different languages, thus bettering content moderation to promote safer online spaces.
 
# Datasets
* English: 24,783 social media posts, annotated for hate/offensive speech and non-hate speech.
* Arabic: 5,240 social media posts, annotated specifically for misogyny.
* Bengali: 30,000 social media posts, labeled for hate speech detection.
* German: 10,996 social media posts, with binary labels indicating hate or non-hate speech.
* Indonesian: 13,169 social media posts, labeled for hate speech detection.

# Methodology
-Data Preprocessing: Involves noise removal, tokenization, normalization, and removal of irrelevant content to prepare the data for model training.
-Model Development: Fine-tuning pre-trained models (mBERT, XLM-RoBERTa, DistilBERT) on the datasets. Models were trained for 10 epochs with specific configurations, including a batch size of 16 for training and 32 for evaluation.
-Model Evaluation: Models were evaluated using accuracy, precision, recall, and F1 score to gauge their performance.
-Prediction: Apply the models to new, unseen text data to predict hate speech.

# Error Analysis
We analyze deeper the performance of the multilingual models for detecting hate speech: mBERT, XLM-RoBERTa, and DistilBERT, through their error analysis. These errors, especially within the Indonesian dataset, point towards very promising directions but also specify areas that still need improvement.

# Assumptions 
-Language Coverage: The pre-trained multilingual models (mBERT, XLM-RoBERTa, DistilBERT) are assumed to effectively handle the linguistic diversity of English, Arabic, Bengali, German, and Indonesian.
-Data Annotation Consistency: It is assumed that the datasets used for each language are consistently annotated, meaning that hate speech and non-hate speech are labeled accurately and uniformly across all languages.
-Transfer Learning Efficacy: The fine-tuning approach is assumed to be effective in adapting the pre-trained models to the specific characteristics of the hate speech datasets, enabling good performance in each language.
-Model Generalization: The models are expected to generalize well to unseen data within each language, meaning that the performance on the test datasets is indicative of how the models would perform.
-Cultural and Linguistic Context: It is assumed that the models can adequately capture and understand cultural nuances, idiomatic expressions, and context-specific language that could influence the detection of hate speech in different languages.
-Computational Resources: The available computational resources are assumed to be sufficient for training and fine-tuning the large transformer models, enabling optimal model performance without significant resource limitations.

# Results
The project has shown that XLM-RoBERTa outperformed the other models, particularly in identifying hate speech across diverse languages.