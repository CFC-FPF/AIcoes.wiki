# MVP Architecture

## Frontend
- **React** + **TypeScript** + **Tailwind**
- **Fetch API** - Built into browsers, no axios needed!
- **recharts** - For the graph (lightest option)
- **No state management library** - Just useState and props

## Backend
- **Node.js** + **TypeScript** 
- **Express** - You need this for routing
- **node-postgres (pg)** - Direct PostgreSQL connection
- **Built-in fetch** (Node 18+) - No axios needed!
- **child_process** - To run Python scripts

## Database
- **Supabase** - Handles PostgreSQL hosting
- **4 simple tables** - Created manually via Supabase UI

## Python ML 
- **scikit-learn** + **pandas** + **numpy**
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
