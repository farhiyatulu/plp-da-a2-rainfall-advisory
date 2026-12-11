# County Rainfall and Planting Advisory

## Summary
This project cleans hand-typed monthly rainfall data for Machakos, analyses rainfall for five Kenyan counties (Nairobi, Nakuru, Kisumu, Mombasa, Machakos) using NumPy, and produces a planting advisory for a farmer-support NGO. Results are saved in `rainfall_summary.csv`.

## Files
- `rainfall_analysis.ipynb`: cleaning, analysis, Data Quality Notes and Planting Advisory
- `rainfall_summary.csv`: annual total, wettest month, dry months and planting window per county
- `requirements.txt`: Python dependencies

## How to run
1. Open `rainfall_analysis.ipynb` in Google Colab, or in Jupyter with Python 3.
2. Install the dependency: `pip install -r requirements.txt`
3. Choose **Runtime → Run all** (Colab) to run every cell in order.
4. The notebook writes `rainfall_summary.csv` in the working folder.

## Planting advisory
- Farmers in Nairobi, Nakuru, Kisumu and Mombasa should plant in April to May, their wettest two-month window, while Machakos farmers should plant in November to December (278 mm).
- Machakos has 6 dry months compared with none in Kisumu, so its farmers should plan water-saving practices outside its planting window.
- Two Machakos months were estimated and its July and August values look suspicious, and this is only one year of data, so confirm with local forecasts before planting.
