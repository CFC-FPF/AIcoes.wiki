# API Documentation

## Endpoints

### Search Company
`GET /api/company/search?query={name}`

**Response:**
```json
{
  "name": "Apple Inc.",
  "ticker": "AAPL",
  "sector": "Technology",
  "ceo": "Tim Cook",
  "website": "https://apple.com",
  "description": "..."
}
```

### Get Stock Data + Prediction
`GET /api/stock/{ticker}`

**Response:**
```json
{
  "historical": [
    {"date": "2025-10-15", "close": 150.25},
    ...
  ],
  "prediction": [
    {"date": "2025-11-01", "predicted_close": 152.30},
    ...
  ],
  "confidence": 0.85
}
```

[Add all endpoints as you build them]