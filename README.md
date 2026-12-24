# Popular Artist Prediction 2024

An analysis of the most popular songs and artists on Spotify in 2023, with a prediction of popular artists in 2024 using linear regression. It was the final project for the Artificial Intelligence course.

## Analysis Steps

- Data cleaning and correlation analysis
- Identification of the 10 songs and 10 artists with the most streams
- Linear regression training on playlist and chart data
- Comparison of 80:20 and 50:50 data splits using Mean Squared Error

## Tech Stack

- Python
- pandas and scikit-learn
- Matplotlib
- Jupyter Notebook or Google Colab

## Getting Started

1. Download the [Most Streamed Spotify Songs 2023](https://www.kaggle.com/code/adhamtarek147/most-streamed-spotify-songs-2023/) dataset from Kaggle.
2. Open `Tubes_Kecerdasan_Buatan.ipynb` in Google Colab or Jupyter.
3. Set the file location in the `path_file` variable, then run all cells.

## Notes

- The test MSE is lower with the 80:20 split (3.21 × 10^17) than with the 50:50 split (4.47 × 10^17).
- The model is trained on data from a single period, so the 2024 results are estimates based on 2023 patterns, not a time series forecast.

## License

[MIT License](LICENSE). Copyright (c) 2025 Rifki Aditya Hariyanto. Keep this copyright notice when you copy or reuse the code.
