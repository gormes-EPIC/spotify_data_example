# Are Hit Songs Getting Shorter?

An example data story for the [Answering a Research Question with Data Lab](https://gormes-epic.github.io/#Foundations-of-AI/Answering-a-Research-Question-with-Data-Lab) in Foundations of AI. Use it as a model for what a finished lab looks like.

## The Research Question

**Are songs that make Spotify's Top 50 charts today shorter than hit songs from earlier years?**

**Short answer:** Yes. Hits released in 2022–2024 are about 25 seconds shorter than hits from the 2010s, and 44% of them are under three minutes. The drop shows up on all 10 charts in the data. The data shows *that* songs got shorter, but not *why*.

## What's Inside

| File | What it is |
| --- | --- |
| [`Spotify-Data-Story-Example.ipynb`](Spotify-Data-Story-Example.ipynb) | The notebook. Open it here on GitHub to read it, charts included |
| `Spotify-Data-Story-Example.html` | The same notebook as a web page. Download it and open it in a browser |
| `data/` | One CSV file per chart: 9 countries plus Global |

The notebook follows the same steps as the lab:

1. **Research question:** one specific, testable question
2. **Data:** loading the 10 CSV files and exploring them
3. **Cleaning:** a cleaning log that lists every change and why
4. **Analysis:** `groupby`, a pivot table, and correlation
5. **Data story:** three charts that go from context, to pattern, to why it matters
6. **Conclusion:** the answer, correlation vs. causation, and limitations

## The Data

The data comes from the [Spotify Top 50 Playlist Songs](https://www.kaggle.com/datasets/anxods/spotify-top-50-playlist-songs-anxods) dataset on Kaggle, created by anxods. It saved Spotify's Top 50 playlist every day from **May 18, 2023 to November 27, 2024** for the USA, UK, Spain, Italy, France, Mexico, Argentina, Japan, South Korea, and the Global chart.

Each row is one song at one position on one day's chart. The notebook uses these columns:

| Column | Meaning |
| --- | --- |
| `date` | The day of the chart |
| `position` | The song's spot on the chart, 1 to 50 |
| `song` | The song's name |
| `artist` | The artist(s), separated by `&` |
| `popularity` | Spotify's popularity score, 0 to 100 |
| `duration_ms` | The song's length in milliseconds |
| `release_date` | When the song came out |

## Run It Yourself

1. Clone this repository and open the folder in VS Code.
2. Create and activate a virtual environment, then install the libraries:

    ```
    pip install -r requirements.txt
    ```

3. Open `Spotify-Data-Story-Example.ipynb` and choose **Run All**. Keep the `data` folder next to the notebook.
