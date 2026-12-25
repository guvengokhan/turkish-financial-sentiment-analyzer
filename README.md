# Turkish Financial News Sentiment & Keyword Analyzer

An end-to-end NLP and text analytics pipeline that collects and analyzes **10,000+ Turkish financial and economic news headlines** to extract market sentiment trends and high-frequency domain terminology.

![Sentiment Analysis Chart](sentiment_analysis_chart.png)

## Project Overview
Financial markets react rapidly to news flow. This project combines **live RSS web scraping** and **large-scale historical financial datasets** with a pre-trained Turkish BERT transformer model to classify market sentiment (`Positive` vs. `Negative`) and visualize key economic drivers.

### Key Results (10,000 Headlines Sample)
- **Negative Sentiment:** 5,882 headlines (**58.8%**)
- **Positive Sentiment:** 4,118 headlines (**41.2%**)
- **Live RSS Pipeline:** Real-time extraction of 330+ daily headlines across major Turkish financial outlets (BloombergHT, AA, TRT Haber, NTV, Habertürk).

## Tech Stack
- **Language:** Python 3
- **Data Manipulation & Scraping:** `pandas`, `requests`, `feedparser`
- **NLP & Deep Learning:** `transformers` (Hugging Face), `torch` (GPU-accelerated batch inference)
- **Model:** `savasy/bert-base-turkish-sentiment-cased`
- **Text Mining & Visualization:** `scikit-learn` (`CountVectorizer` + Regex tokenization), `matplotlib`

## Pipeline Architecture
1. **Data Ingestion:** Fetches live financial news via XML/RSS feeds and loads 10,000+ benchmark records from Hugging Face (`yusufbaykaloglu/turkish-finance-dataset`).
2. **Preprocessing & Deduplication:** Cleans text encodings, removes duplicate entries, and filters Turkish stop-words and suffixes using custom Regex patterns.
3. **Sentiment Inference:** Runs GPU-accelerated batch sentiment classification (`batch_size=64`) with confidence scoring.
4. **Visualization:** Generates high-resolution (300 DPI) comparative pie and horizontal bar charts (`sentiment_analysis_chart.png`).

## Repository Structure
- `sentiment_analyzer.py` — Main Python script for data ingestion, BERT inference, and chart generation.
- `sentiment_analyzer.ipynb` — Interactive Jupyter/Colab notebook with step-by-step execution outputs and visualizations.
- `sentiment_analysis_chart.png` — Visual summary of sentiment distribution and top financial keywords.
- `README.md` — Project documentation.

## CV Summary
> **Turkish Financial Sentiment & Text Analytics (Python, Pandas, HuggingFace):** Analyzed 10,000+ Turkish economic news headlines using pre-trained NLP transformer models and Regex to extract market sentiment trends and domain-specific terminology.
