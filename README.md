# Calibration Science

**500-market calibration analysis** — Deep dive into prediction accuracy across crypto vs sports markets.

## 📊 Overview

This project analyzes calibration metrics (Expected Calibration Error, Brier Score) across 500+ resolved prediction markets to identify which categories are most predictable and where forecasters have blind spots.

## 🔬 Methodology

- **Data source**: Polymarket resolved markets (historical outcomes)
- **Metrics**:
  - **ECE** (Expected Calibration Error): How well predicted probabilities match actual outcomes
  - **Brier Score**: Mean squared error of probability predictions
  - **Reliability diagrams**: Bin-wise calibration analysis
- **Categories**: Sports, Politics, Crypto, Economics, AI, Science

## 📈 Key Findings

_Analysis coming soon_

## 🚀 Quick Start

### Installation

```bash
npm install
```

### Running Analysis

```bash
# Analyze all markets
npm run analyze

# Generate calibration report
npm run report

# Export metrics as JSON
npm run export
```

## 📂 Data Format

Input: JSONL file with resolved markets

```json
{"market_id": "1", "category": "sports", "predicted_prob": 0.65, "actual_outcome": 1, "volume": 5000}
{"market_id": "2", "category": "crypto", "predicted_prob": 0.42, "actual_outcome": 0, "volume": 12000}
```

## 📊 Output

Analysis generates:
- `calibration_results.json` — Full metrics per category
- `reliability_diagrams.json` — Binned calibration data
- `report.html` — Visual analysis dashboard

## 🔧 Configuration

See `.env.example` for required environment variables:

```bash
cp .env.example .env
# Edit .env with paths to market data
```

## 📝 License

MIT
