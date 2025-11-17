# MVP Architecture

## Frontend
- **React** + **TypeScript** + **Tailwind**
- **Fetch API** 
- [[**recharts** ]]

## Backend
- **Node.js** + **TypeScript** 
- **Express**
- **node-postgres**
- **Built-in fetch**
- **child_process** - To run Python scripts - Instead of setting up a separate Python web server (Flask), you simply run Python scripts directly from Node.js
## Database
- **Supabase** 

## Python ML 
- **scikit-learn** - time series forecasting models, regression algorithms
- **pandas** - Built-in functions for resampling, rolling windows, date handling
- **numpy** - Arrays and matrices for mathematical operations 
- **yfinance** - Free stock data
- **No Flask** - Just scripts that print JSON to stdout


## File Structure
```
stock-predictor/
├── frontend/
│   ├── src/
│   │   ├── App.tsx           (main component)
│   │   ├── CompanySearch.tsx (search bar)
│   │   ├── StockChart.tsx    (graph component)
│   │   └── main.tsx          (entry point)
│   ├── package.json
│   └── index.html
│
├── backend/
│   ├── index.ts              (Express server)
│   ├── db.ts                 (PostgreSQL connection)
│   ├── package.json
│   └── .env                  (Supabase credentials)
│
├── ml/
│   ├── predict.py            (Main prediction script)
│   ├── train.py              (Train model once)
│   ├── model.pkl             (Saved model)
│   └── requirements.txt      (pandas, scikit-learn, yfinance)
│
└── README.md
```

## Data Flow
```
1. User types "AAPL" → Frontend fetch() → Backend
2. Backend checks PostgreSQL (simple SELECT query)
3. If no data: fetch from yfinance (free), store it
4. Run: exec('python predict.py AAPL')
5. Return JSON to frontend
6. Display with recharts
