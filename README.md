# Vietnamese News Classification & Analysis

## Overview
This project provides an end-to-end solution for collecting, processing, and classifying Vietnamese news articles. By leveraging modern NLP techniques and machine learning models, the system automatically categorizes news headlines into four major topics: **Technology, World, Sports, and Current Affairs**.

## Key Features
- **Automated Data Harvesting**: Multi-source news scraper supporting both static and dynamic (JavaScript-rendered) websites.
- **Vietnamese NLP Pipeline**: Specialized preprocessing including word segmentation and stopword removal tailored for the Vietnamese language.
- **Comprehensive Benchmarking**: Comparative analysis of 20+ model-feature combinations, from classic ML (Logistic Regression, Naive Bayes) to Deep Learning (PhoBERT).
- **Exploratory Data Analysis**: Visual insights into data distribution and headline characteristics.

## Technology Stack
- **Languages**: Python 3.10+
- **Data Scraping**: Selenium, BeautifulSoup4, Requests
- **NLP**: `underthesea` (Word Segmentation), `transformers` (PhoBERT)
- **Machine Learning**: Scikit-Learn (LR, NB, k-NN, DT), Gensim (Doc2vec)
- **Deep Learning**: PyTorch (PhoBERT Embeddings)
- **Visualization**: Matplotlib, Seaborn

## Directory Structure
- `data/`: Contains raw and processed datasets (e.g., `dataset.csv`, `preprocessing.csv`, and individual scraped files).
- `notebooks/`: Contains the implementation source code.
  - `news_scraper.ipynb`: Data collection using **Selenium** and **BeautifulSoup4** to scrape major news sites (Thanh Nien, Tuoi Tre, Tien Phong, ZNews, VNExpress, Dan Tri, VietnamNet).
  - `source.ipynb`: Core logic for preprocessing, exploratory data analysis, and implementation of multiple machine learning models (LR, NB, k-NN, etc.).
- `reports/`: Contains the official project report (`report.pdf`).

## Pipeline Workflow
1. **Data Scraping**: `news_scraper.ipynb` uses **Selenium** for dynamic content (Thanh Nien, Tuoi Tre, ZNews) and **BeautifulSoup/Requests** for static sites (VNExpress, Dan Tri, VietnamNet) to collect headlines across World, Sports, Technology, and Current Affairs categories.
2. **Preprocessing**: Handled in `source.ipynb` using **Pandas** and **Underthesea**:
   - Lowercasing and noise removal.
   - Vietnamese Stopwords filtering.
   - Text Tokenization (Word Segmentation) using `underthesea`.
   - Normalizing abbreviations and special characters.
3. **EDA (Exploratory Data Analysis)**: Statistical analysis and visualization using **Matplotlib** and **Seaborn** to analyze headline lengths and category distributions.
4. **Model Training & Evaluation**: 
   - Feature Extraction: TF-IDF, Count, Frequent, Binary, Doc2vec, and PhoBERT.
   - Classifiers: Logistic Regression, Naive Bayes, k-Nearest Neighbors (k-NN), and Decision Tree.

## Getting Started

### Prerequisites
- Python 3.10 or higher
- Chrome Browser & WebDriver (for scraping)

### Installation
1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-name>
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy selenium underthesea matplotlib seaborn beautifulsoup4 requests scikit-learn gensim transformers torch
   ```

### Usage
- **Data Collection**: Open and run `notebooks/news_scraper.ipynb` to gather the latest news.
- **Analysis & Training**: Open and run `notebooks/source.ipynb` to execute the preprocessing and model benchmarks.

