# Tech Stack Wiki

## Table of Contents

### Frontend
- [**React**](#react) + [**TypeScript**](#typescript-frontend) + [**Tailwind**](#tailwind)
- [**Fetch API**](#fetch-api)
- [**Recharts**](#recharts)

### Backend
- [**Node.js**](#nodejs) + [**TypeScript**](#typescript-backend)
- [**Express**](#express)
- [**node-postgres**](#node-postgres)
- [**Built-in fetch**](#built-in-fetch)
- [**child_process**](#child_process)

### Database
- [**Supabase**](#supabase)

### Python ML
- [**scikit-learn**](#scikit-learn) - Time series forecasting models, regression algorithms
- [**pandas**](#pandas) - Built-in functions for resampling, rolling windows, date handling
- [**numpy**](#numpy) - Arrays and matrices for mathematical operations
- [**yfinance**](#yfinance) - Free stock data
- [**No Flask**](#no-flask) - Just scripts that print JSON to stdout


---


## Structure:
```
stock-predictor/
├── frontend/
│   ├── src/
│   │   ├── components/        # UI components
│   │   ├── hooks/            # Custom React hooks
│   │   ├── lib/              # API calls, utilities
│   │   ├── App.tsx
│   │   └── main.tsx
│   └── [config files]
│
├── backend/
│   ├── src/
│   │   ├── routes/           # Routes + logic (no separate controllers)
│   │   │   ├── company.ts
│   │   │   ├── stock.ts
│   │   │   └── prediction.ts
│   │   ├── services/         # Business logic, DB, Python calls
│   │   │   ├── database.ts
│   │   │   ├── stockData.ts
│   │   │   └── mlBridge.ts
│   │   └── index.ts
│   └── [config files]
│
├── shared/
│   └── types/               # Single source of TypeScript types
│
├── ml/
│   ├── main.py             # Single entry point
│   ├── predictor.py        # Prediction logic
│   ├── trainer.py          # Training logic
│   └── requirements.txt
│
└── [root config files]
```

## Data Flow
```
1. User types "AAPL" → Frontend fetch() → Backend
2. Backend checks PostgreSQL (simple SELECT query)
3. If no data: fetch from yfinance (free), store it
4. Run: exec('python predict.py AAPL')
5. Return JSON to frontend
6. Display with recharts


## Frontend - Specs

### React
[Content about React usage in the project]

### TypeScript Frontend
[Content about TypeScript in frontend]

### Tailwind
[Content about Tailwind CSS]

### Fetch API
[Content about Fetch API usage]

### Recharts
[Content about Recharts for displaying stock graphs]

## Backend

### Node.js
[Content about Node.js]

### TypeScript Backend
[Content about TypeScript in backend]

### Express
[Content about Express server]

### node-postgres
[Content about PostgreSQL connection]

### Built-in fetch
[Content about Node's fetch]

### child_process
 - To run Python scripts - Instead of setting up a separate Python web server (Flask), you simply run Python scripts directly from Node.js

## Database

### Supabase
[Content about Supabase setup and usage]

## Python ML

### scikit-learn
[Content about scikit-learn models]

### pandas
[Content about pandas data manipulation]

### numpy
[Content about numpy operations]

### yfinance
[Content about fetching stock data]

### No Flask
[Content about why we're not using Flask]


## Data Pipeline (Predictions & Database)
...

1. User searches "AAPL"
           ↓
2. Node.js backend receives request
           ↓
3. Check Supabase: "Are predictions fresh?"
           ↓
   ┌───────┴───────┐
   YES             NO
   ↓               ↓
4a. Return      4b. Run Python script:
    cached          - Fetch 60 days history (yfinance)
    data            - Train simple model (scikit-learn)
                    - Predict next 5 days
                    - Output JSON
           ↓
5. Node.js reads JSON output
           ↓
6. Insert/update predictions in Supabase
           ↓
7. Return predictions to frontend
           ↓
8. StockChart displays them (already works!)



