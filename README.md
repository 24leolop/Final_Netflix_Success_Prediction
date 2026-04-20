## Dataset Setup

## This project uses:
[Netflix Movies and TV Shows Dataset]
(https://www.kaggle.com/datasets/shivamb/netflix-shows)

[NETFLIX IMDB DATA STATS]
https://github.com/nimeslug/NETFLIX-IMDB-DATA-STATS/blob/main/NETFLIX%20IMDB%20DATA%20STATS/netflix.xlsx
(Will have to convert to csv) (-Save As- -csv-)

## To run this project:
1. Download the dataset from the link above
2. Place `netflix_titles.csv` and `netflix.csv` in the `data/` folder
3. The file structure should be: `data/netflix_titles.csv` and `data/netflix.csv`

## Results
- Random Forest Accuracy: 0.6780
- Neural Network Accuracy: 0.7095

The Neural Network performed slightly better.

## Key Insights
- Content length is the most important
- Content age is second to length

## Recommendation
The model suggests that focusing on content length may improve success rates. However, these predictions should be used as guidance rather than having the final say.

## Limitations
- Dataset lacks full viewer engagement data
- Ratings may not fully represent success as some content might have a small fanbase
- Model should not be used as the only metric for decision making as this can lead to issues

## Future Improvements
- Incorporate additional datasets (box office or viewership)
- Improve feature engineering