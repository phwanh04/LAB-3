# LAB 3 - AIoT Anomaly Event Intelligence

Project nay trien khai pipeline phat hien bat thuong cho du lieu IoT/time-series, tu buoc lay du lieu, train model, danh gia ket qua, sinh event log den deploy API bang FastAPI.

## Muc tieu

- Su dung dataset IoT public de mo phong telemetry cua cam bien nhiet do.
- Train model phat hien bat thuong voi Isolation Forest va demo Autoencoder/MLP.
- Chuyen ket qua model thanh event co `event_type`, `severity`, `decision` va `explanation`.
- Luu ket qua du doan, metric, bieu do va log su kien bat thuong.
- Cung cap API `/detect-anomaly` de kiem thu deployment cuc bo.

## Dataset

Dataset su dung trong bai:

- Numenta Anomaly Benchmark (NAB)
- File: `ambient_temperature_system_failure.csv`
- Source: https://github.com/numenta/NAB/tree/master/data/realKnownCause

Thu muc `data/` da co san cac file du lieu can thiet de chay project khi khong co Internet.

## Cau truc thu muc

```text
lab3_aiot_anomaly_event_intelligence_v3/
|-- data/                 # Dataset va du lieu da gan nhan
|-- diagrams/             # So do pipeline va luong xu ly
|-- figures/              # Bieu do ket qua
|-- models/               # Model da train
|-- notebooks/            # Notebook thuc hanh
|-- outputs/              # Metric, prediction va event log
|-- src/                  # Source code chinh
|   |-- app.py            # FastAPI app
|   |-- download_data.py  # Tai/chuan bi dataset
|   |-- plot_results.py   # Ve bieu do
|   |-- test_api.py       # Test API khi server dang chay
|   |-- test_api_local.py # Test logic API cuc bo
|   |-- train_anomaly.py  # Train va danh gia model
|   `-- utils.py          # Ham tien ich dung chung
|-- requirements.txt
|-- run_all.py
|-- REPORT.md
|-- KAGGLE.md
`-- README.md
```

## Cai dat moi truong

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Chay pipeline

Chay tung buoc:

```powershell
python src\download_data.py
python src\train_anomaly.py
python src\plot_results.py
python src\test_api_local.py
```

Hoac chay toan bo:

```powershell
python run_all.py
```

Sau khi chay, ket qua duoc luu trong:

- `models/`: model da train.
- `outputs/`: metrics, predictions, event log va ket qua test API.
- `figures/`: bieu do anomaly score va detection result.

## Chay notebook

```powershell
jupyter notebook notebooks\01_anomaly_detection_event_intelligence.ipynb
```

## Chay API FastAPI

Khoi dong server:

```powershell
uvicorn src.app:app --reload
```

Mo tai:

```text
http://127.0.0.1:8000/docs
```

Kiem tra API:

```powershell
python src\test_api.py
```

## Endpoint chinh

- `GET /health`: kiem tra trang thai API va model.
- `GET /model-info`: xem thong tin model, threshold va metrics.
- `POST /detect-anomaly`: gui telemetry history va nhan ket qua anomaly/event.

Ket qua tra ve gom:

- `anomaly_score`
- `threshold_used`
- `is_anomaly`
- `event_type`
- `severity`
- `decision`
- `explanation`

## Checklist nop bai

- Notebook chay het khong loi.
- Co model trong `models/`.
- Co metrics trong `outputs/iforest_metrics.json` va `outputs/autoencoder_metrics.json`.
- Co event log trong `outputs/anomaly_event_log.csv`.
- Co bieu do trong `figures/`.
- API `/health` tra ve `model_loaded: true`.
- API `/detect-anomaly` tra ve anomaly score, severity va decision.

