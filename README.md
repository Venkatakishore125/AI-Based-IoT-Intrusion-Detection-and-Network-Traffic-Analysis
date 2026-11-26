# AI-Based IoT Intrusion Detection and Network Traffic Analysis

An AI-assisted Intrusion Detection System (IDS) for analyzing IoT network traffic. The project combines a **Random Forest classifier** with **rule-based traffic checks** and presents detection results in a **Streamlit dashboard**.

## Project Overview

IoT devices exchange large volumes of network traffic, making it important to identify suspicious activity quickly. This project provides two ways to inspect traffic:

- **CSV analysis:** Upload a network-traffic CSV file to the dashboard and receive model-based risk scores and intrusion predictions.
- **Live MQTT monitoring:** Receive IoT traffic messages over MQTT, evaluate them with rule-based checks and the trained Random Forest model, save results to a CSV file, and view the live activity in the dashboard.

The dashboard uses a prediction threshold of **0.6** for uploaded CSV analysis. The live extractor has its own rule threshold of **0.5**.

## Features

- Random Forest model loaded from `rf_model.joblib`.
- CSV upload and batch traffic analysis.
- Anomaly/probability scores and binary intrusion predictions.
- Live MQTT message consumption using Paho MQTT.
- Hybrid detection in the live extractor:
  - Rule-based checks for high traffic rates, packet floods, unusual ports, protocol patterns, short bursts, and other traffic indicators.
  - Random Forest probability scoring for traffic not flagged by the rules.
- Streamlit dashboard metrics, charts, and recent-event tables.
- Wokwi/MQTT traffic extraction support through `wokwi_extractor.py`.

## Repository Contents

| File | Description |
|---|---|
| `app.py` | Streamlit dashboard for CSV analysis and live monitoring from `live_data.csv`. |
| `wokwi_extractor.py` | MQTT subscriber that processes incoming JSON traffic messages, performs detection, and writes results to `live_data.csv`. |
| `requirements.txt` | Python package dependencies. |
| `rf_model.joblib` | Serialized Random Forest model used by the application and extractor. |
| `rl_config.joblib` | Serialized configuration artifact included in the repository. |
| `Capstone Project report.docx` | Capstone project report. |
| `Capstonefinalreview2.pptx` | Capstone project presentation. |
| `Poster.pdf` | Project poster. |

## Technology Stack

- **Language:** Python
- **Machine Learning:** scikit-learn, Random Forest
- **Data Processing:** pandas, NumPy
- **Dashboard:** Streamlit
- **Model Persistence:** Joblib
- **Messaging / IoT Data:** MQTT, Paho MQTT
- **Traffic source:** MQTT messages; the repository's extractor is configured for a Wokwi-oriented workflow

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Venkatakishore125/AI-Based-IoT-Intrusion-Detection-and-Network-Traffic-Analysis.git
cd AI-Based-IoT-Intrusion-Detection-and-Network-Traffic-Analysis
```

### 2. Create and activate a virtual environment (recommended)

**Windows PowerShell**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the Streamlit dashboard

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit in your browser.

## Using CSV Analysis

1. Start the dashboard with `streamlit run app.py`.
2. Select **Upload CSV File** in the sidebar.
3. Upload a CSV containing the network-traffic features expected by the trained model.
4. The app aligns the uploaded columns to the model's training feature list. Missing model features are filled with zero.
5. Review the total-flow count, high-risk intrusion count, anomaly-score chart, and prediction table.

The dashboard uses `model.predict_proba(...)` and classifies a row as an intrusion when its positive-class probability is at least **0.6**.

> **Input note:** Use traffic data with the same feature definitions and units used when training `rf_model.joblib`. Filling missing columns with zero keeps the app running, but does not guarantee meaningful predictions when the input schema is incorrect.

## Using Live MQTT Monitoring

Live mode requires the extractor and dashboard to run as separate processes.

### Terminal 1: Start the MQTT extractor

```bash
python wokwi_extractor.py
```

The extractor currently connects to:

- Broker: `broker.hivemq.com`
- Port: `1883`
- Topic: `agiot/ids/traffic`

It expects MQTT messages whose payload is JSON containing traffic fields used by the extractor, such as `rate`, `pkts`, `bytes`, `dur`, `dport`, `proto`, `srate`, and `stddev`.

The script creates or resets `live_data.csv` at startup, appends processed packet results, and trims the file to the most recent 500 rows.

### Terminal 2: Start the dashboard

```bash
streamlit run app.py
```

In the dashboard sidebar, select **Live MQTT Monitoring**. The dashboard reads `live_data.csv`, displays packet and intrusion metrics, plots recent anomaly scores, and refreshes periodically.

**Important:** Both processes should run from the repository directory so they can access the model and the same `live_data.csv` file. The broker and topic are configured in `wokwi_extractor.py`; update them there when using a different MQTT setup.

## Detection Logic

### CSV mode

CSV analysis uses the trained Random Forest model. The dashboard calculates the positive-class probability for every row and applies a threshold of **0.6** to produce the prediction:

- `0`: Not flagged by the threshold
- `1`: Flagged as a potential intrusion

### Live mode

The MQTT extractor applies rule-based checks for traffic indicators including:

- High packet or traffic rates
- Large packet counts / possible floods
- High byte counts / possible data exfiltration
- Suspicious destination ports
- ICMP or ARP traffic bursts
- Very short, high-volume bursts
- High source rates and unusual standard deviation

When a rule flags a message, the rule score is used and the packet is marked as an intrusion. Otherwise, the Random Forest model score is recorded; the current extractor marks that path as normal. These are heuristic and model-based indicators, not a guarantee that every attack will be detected.

## Output Data

The live extractor writes the following monitoring fields to `live_data.csv`:

- Packet number and timing fields
- Traffic statistics such as duration, mean, standard deviation, rate, source rate, and destination rate
- `anomaly_score`: final score selected by the live detection logic
- `prediction`: `1` for flagged traffic or `0` for traffic not flagged by the current live rules

## Troubleshooting

- **Model file not found:** Make sure `rf_model.joblib` is present in the repository directory and run commands from that directory.
- **Missing Python package:** Activate the virtual environment and run `pip install -r requirements.txt`.
- **No live data appears:** Check that the MQTT extractor is running, the publisher is sending valid JSON to `agiot/ids/traffic`, and both scripts use the same working directory.
- **MQTT connection problems:** Check network access and verify the broker address, port, and topic in `wokwi_extractor.py`.
- **Unexpected CSV results:** Confirm that the uploaded columns match the model's training features and use the expected units.

## Limitations and Responsible Use

- Detection quality depends on the training data, model, selected features, and thresholds.
- The live rule checks use fixed thresholds and may produce false positives or miss attacks.
- The current app is a demonstration and analysis tool; it should not be treated as a production-grade security control without further testing, validation, monitoring, and hardening.
- The configured public MQTT broker is suitable for testing only. Do not send sensitive or private network information through a public broker.

## Future Improvements

- Add model evaluation metrics and a documented test dataset.
- Add configurable thresholds and broker/topic settings.
- Improve input validation and alert logging.
- Add authentication and secure MQTT transport for deployments.
- Add automated tests and deployment instructions.

## Author

**Venkat Kishore**

GitHub: [@Venkatakishore125](https://github.com/Venkatakishore125)

---

*This README describes the files and behavior currently present in the repository. Adjust the setup and data details if the model or traffic source changes.*
