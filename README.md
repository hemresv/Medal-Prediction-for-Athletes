# Olympic Medal Prediction

Can athlete records help identify medal winners? We compared logistic regression, a decision tree and a random forest on 271,116 Olympic athlete-event records from 1896 to 2016. Each prediction concerns one athlete in one event. Gold, silver and bronze all count as a positive result.

[Project slides](sunum.pdf) · [Analysis and training](codeSource.py) · [Streamlit dashboard](app.py)

## Findings

The random forest was selective. Roughly three out of four predicted medal finishes were correct, but the model identified fewer than half of all medal-winning entries.

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Random forest (reported in the slides) | 89.62% | 76.49% | 42.28% | 0.5446 |

The experiment used a stratified random split. Some features, including total team medals, were calculated before splitting the data. This can leak information from the test set. To evaluate predictions for future Games, split by year first and compute historical features using only earlier results.

## Explore the dashboard

For a quick preview, download [olimpiyat_paneli.html](olimpiyat_paneli.html) and open it in a browser with internet access. The page loads Plotly from a CDN.

To run the Python dashboard, download [120 years of Olympic history](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results) and place the extracted file named `athlete_events.csv` beside `app.py`. Run these commands in Windows Command Prompt from the project folder.

```bat
py -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Filter the data by season, sex and sport. The medal counts represent athlete-event rows, so a team medal can contribute multiple entries.

## Run the analysis

Stop Streamlit with Ctrl+C, then run the following command in the same environment.

```bat
python -X utf8 codeSource.py
```

The script explores missing values, builds features, compares classifiers and tunes hyperparameters. It saves plots in the working directory. Close plot windows as they appear to continue. Grid searches can take substantial time and memory.

## Optional prediction demo

[canli_sunum.py](canli_sunum.py) selects a random test entry and compares its prediction with the recorded outcome. It requires two saved files that the analysis script does not export.

1. Obtain [the team's saved model](https://drive.google.com/file/d/1xtl1q9e76vj3n7X9_Du0IhVHctps-pf8/view?usp=sharing) as `olimpiyat_sistemi.pkl`.
2. Extract `sunum_verisi.pkl` from [sunum_verisi.rar](sunum_verisi.rar).
3. Place both files beside the script. Only load trusted files, as joblib can execute code during loading. The saved model may require the original training environment.
4. Run `python -X utf8 canli_sunum.py`.

## Contributors

Eren Güner · Halit Emre Seçgin · Mehmet Ersoy  
COM2502 — Introduction to Data Science
