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





