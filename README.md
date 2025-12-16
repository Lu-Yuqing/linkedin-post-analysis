# LinkedIn Post Audience & Performance Analysis

This notebook implements transforming LinkedIn post data into structured insights.

## Structure
- **Part A – Audience Intelligence:**
  Demonstrates how to parse LinkedIn titles and compute relevance scores.
  Data Source: mock audience data (due to API limitations)

  Keyword Extraction: Based on analysis of the Klarna post, relevant keywords are stored in dictionaries.json for audience scoring. These keywords are used to identify audiences with relevant expertise or interests.


- **Part B – Post Optimisation:**
  Extracts text-based features (word count, question, hashtags, emojis, external link) and classifies post performance.
  Data Source: Real Klarna post content analysis

## How It Works
1. **Feature Extraction:**  
   The script analyses the post text and metadata to compute:
   - Word Count  
   - Presence of Question  
   - Hashtag Count  
   - Emoji Count  
   - External Link Indicator  

2. **Performance Evaluation:**  
The post performance score is calculated using five key features, each contributing specific points:
**Word Count:**  
   - 50–150 words → **+2 points**  
   - 25–200 words → **+1 point**

**Question Presence:**  
   - Contains a question mark (?) → **+1 point**

**Hashtags:**  
   - 1–3 hashtags → **+2 points**  
   - 0 or up to 5 hashtags → **+1 point**

**Emojis:**  
   - 1–2 emojis → **+1 point**

**External Link:**  
   - Contains an external link → **−1 point**

The total score determines the predicted engagement category:
- **Score ≥ 4:** Overperform  
- **Score ≥ 2:** Average  
- **Score < 2:** Underperform  


3. **Output:**  
  - Word count (209): 0 pts - exceeds optimal range
  - Question: 0 pts
  - Hashtags (0): +1 pt
  - Emojis (4): 0 pts - too many
  - External link: -1 pt
  -Total Score: 0/7
Performance Prediction: Underperform


4. **Optimazation Suggestions**:
  - Reduce word count to 50-150 words
  - Add 1-2 relevant hashtags
  - Reduce emoji usage to 1-2
  - Consider removing external link

## Requirements
- Python 3.8+
- Libraries: `pandas`, `re`, `emoji`

## How to Run
1. Open the notebook in Jupyternotebook or VS Code.  
2. Run all cells sequentially.  
3. The final cell will display the feature table and performance classification.

## File Structure
├── linkedin_analysis.ipynb
├── linkedin_post_analysis.csv
├── linkedin_audience_analysis.csv
├── dictionaries.json
├── README



