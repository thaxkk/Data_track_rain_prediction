# Bangkok Rainfall Prediction
### *Powered by AutoGluon & Advanced Feature Engineering*

## Project Overview
This project focuses on predicting rainfall  in Bangkok area using historical weather data from **2022 to 2025**. By leveraging **AutoGluon's Predictor**, the model identifies complex patterns between humidity, wind speed, and atmospheric pressure to forecast precipitation accurately.

## Tech Stack
* **Language:** Python
* **Machine Learning:** AutoGluon (Tabular)
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Evaluation Metrics:** F1-Score, Accuracy, Confusion Matrix

## Feature Engineering
To improve model performance, several time-series and temporal techniques were applied:
* **Lag Features:** Created features like `rain_prev_3h` and `pm25_prev_1h` to provide the model with short-term historical context.
* **Rolling Windows:** Computed 24-hour moving averages (`pm25_roll_mean_24h`) to capture long-term air quality trends.
* **Temporal Features:** Extracted `day_of_week`, `hour`, and `is_weekend` from timestamps to account for seasonal and daily cycles.


## Project Structure
* `model.ipynb`: The main notebook containing the full pipeline (EDA, Training, Evaluation).
* `ready_to_train_data.csv`: Cleaned and processed dataset ready for ML.
* `.gitignore`: Configured to exclude heavy model weights and environment files.

## How to Run
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/thaxkk/Data_track_rain_prediction.git](https://github.com/thaxkk/Data_track_rain_prediction.git)
    ```
2.  **Install Dependencies:**
    ```bash
    pip install autogluon pandas matplotlib seaborn
    ```
3.  **Run the Notebook:**
    Open `model.ipynb` in Jupyter Lab or VS Code and run all cells.

---


## Contact
Created by Thanyaporn Rattanacharoentham - feel free to reach out for collaboration!