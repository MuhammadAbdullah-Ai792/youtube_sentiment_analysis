# Sentiment Analysis of YouTube Comments: Sahil Adeem

A "Pakistani Social Media Content Detective" project. It analyzes the sentiment of audience comments on Dr. Zeeshan USmani YouTube videos to find what type of content gets Pakistani audiences to engage.

## Project Goal

- Collect comments from Dr. Zeeshan USmani YouTube videos.
- Classify each comment as **Positive**, **Negative**, or **Neutral**.
- Find which video topics and content types get the most engagement and the most positive response.

## Dataset

- **Source:** YouTube comments (collected using [YouTube Data API ])
- **Creator:** Dr. Zeeshan USmani
- **Videos covered:** [2112] videos
- **Total comments:** [375025]
- **Languages:** English, Urdu, Roman Urdu (mixed)

## Tech Stack

- Python
- Pandas, NumPy
- NLTK / TextBlob / VADER / Transformers 
- Matplotlib / Seaborn
- Jupyter Notebook

## Project Structure

```
├── data/
│   ├── raw_comments.csv
│   └── cleaned_comments.csv
├── notebooks/
│   └── sentiment_analysis.ipynb
├── src/
│   └── scraper.py
├── requirements.txt
└── README.md
```

## Methodology

1. **Data Collection:** Comments are scraped from selected videos.
2. **Preprocessing:** Remove links, emojis, duplicates, and extra symbols; lowercase the text; handle Roman Urdu spelling variations.
3. **Sentiment Analysis:** Each comment is labeled using .
4. **Analysis:** Compare sentiment across videos, topics, and time.
5. **Visualization:** Charts of sentiment distribution, top words, and engagement trends.

## Key Findings

- [Finding 1, e.g. Which topics got the most positive comments]
- [Finding 2, e.g. Which topics got the most negative comments]
- [Finding 3, e.g. Overall sentiment split: X% positive, Y% negative, Z% neutral]

## How to Run

```bash
git clone https://github.com/username/repo-name.git
cd repo-name
pip install -r requirements.txt
jupyter notebook notebooks/sentiment_analysis.ipynb
```

## Limitations

- Mixed Urdu / Roman Urdu text is hard for standard sentiment models.
- Comments may not represent the whole audience.
- Sarcasm is often misclassified.

## Author

**Muhammad**
BS Artificial Intelligence, University of Management Technology (UMT)

## License

This project is for educational purposes.
