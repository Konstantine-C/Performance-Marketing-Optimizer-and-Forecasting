# Performance-Marketing-Optimizer-and-Forecasting

Performance-Marketing-Optimizer-and-Forecasting is a browser-based AI tool for Marketing Mix Modeling (MMM) and Media Planning. It runs entirely on the client-side (in your browser), meaning **your data never leaves your device**.

Key Features

Offline AI Engine: Powered by [TensorFlow.js](https://www.tensorflow.org/js), the neural network trains directly in your browser's RAM.
Privacy First: Zero data transmission. You can use this tool without an internet connection.
Omni-Channel Forecasting: Predicts Revenue, Impressions, or Clicks based on historical data.
Anti-Leakage Architecture: Uses chronological time-series splitting to ensure statistically valid predictions.

How It Works

1.  Upload: Drop your historical marketing data (CSV/Excel).
2.  Train: The MLP (Multi-Layer Perceptron) Neural Network analyzes your specific channel mix, seasonality, and adstock effects.
3.  Plan: Set your budget and flight dates. The AI allocates spend to maximize your objective (Revenue/Impressions).

Data Schema

Your input file must contain columns roughly matching these concepts (headers are auto-detected):
Date: `Date`, `Month`, `Year`
Dimensions: `Country`, `Channel`, `Banner`
Metrics: `Spend`, `Revenue`, `Impressions`, `Clicks`

Tech Stack

Core: HTML5, Vanilla JavaScript
ML: TensorFlow.js (Layers API)
Vizualization: Plotly.js
Data: PapaParse, SheetJS
UI: Bootstrap 5

Quick Start
Simply download `index.html` and open it in Chrome, Edge, or Safari. No server installation required.

---
*Open Source / MIT License*
