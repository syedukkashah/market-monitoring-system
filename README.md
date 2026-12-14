# Agentic AI Coursework

## Submission index

| Question | Submission |
| --- | --- |
| [Question 1](#question-1) | Four class activity PDFs |
| [Question 2](#question-2) | Six executed notebooks for Class Activities 1–4 |
| [Question 3](#question-3) | Local market monitoring notebook, CPU setup, and results |

## Question 1

Browse the [Question 1 folder](question-1/) or open an individual PDF.

| Class activity | PDF |
| --- | --- |
| 1 | [Activity 1](question-1/activity-1.pdf) |
| 2 | [Activity 2](question-1/activity-2.pdf) |
| 3 | [Activity 3](question-1/activity-3.pdf) |
| 4 | [Activity 4](question-1/activity-4.pdf) |

## Question 2

The [Question 2 folder](question-2/) contains all six executed notebooks and their saved outputs.

| Class activity | Notebook |
| --- | --- |
| 1 | [Traffic-interchange agents](question-2/01_traffic_interchange.ipynb) |
| 1 | [Agent A monitoring coverage](question-2/02_agent_coverage.ipynb) |
| 1 | [Contextual embeddings](question-2/03_attention_embeddings.ipynb) |
| 2 | [LoRA and TrafficMind.AI](question-2/04_activity_2_lora_trafficmind.ipynb) |
| 3 | [MCP orchestration](question-2/05_activity_3_mcp_orchestration.ipynb) |
| 4 | [A2A orchestration](question-2/06_activity_4_a2a_orchestration.ipynb) |

The TrafficMind.AI notebook can reuse the local model and CPU runtime from the setup below for its optional JSON demo.

## Question 3

### Local Market Monitoring System

The [executed notebook](market_monitoring.ipynb) replays historical [Olist orders and reviews](https://www.kaggle.com/olistbr/brazilian-ecommerce) for three sellers in São Paulo. The replay covers 2,698 sales line items, 2,411 single-seller delivery records, and 2,458 review ratings. The review index contains 144 Portuguese excerpts. Inventory counts, suspicious refunds, and after-hours access are simulated.

### Run the notebook on CPU

Use Windows x64 and Python 3.12. Run the blocks below in the same PowerShell window. The first run needs internet access for the free data, models, and Python packages. Inference runs locally with zero GPU layers and no API key.

#### 1. Clone the repository and install the notebook packages

```powershell
git clone https://github.com/syedukkashah/market-monitoring-system.git
Set-Location market-monitoring-system
$env:MARKET_CACHE = Join-Path $env:LOCALAPPDATA 'market-monitoring-system'
New-Item -ItemType Directory -Path $env:MARKET_CACHE -Force | Out-Null

$marketVenv = Join-Path $env:MARKET_CACHE '.venv'
py -3.12 -m venv $marketVenv
$marketPython = Join-Path $marketVenv 'Scripts\python.exe'
& $marketPython -m pip install jupyterlab==4.2.5 ipykernel==6.29.5 pandas==2.2.2 numpy==1.26.4 matplotlib==3.9.2 scikit-learn==1.5.0 langgraph==1.3.3 langchain-openai==1.8.9
```

#### 2. Download the data, models, and portable runtime

The block below places the Olist ZIP, both Qwen GGUF models, and llama.cpp in the cache outside the checkout. If a download stops, rerun this block to resume it.

```powershell
$marketFiles = [ordered]@{
    'olist.zip' = 'https://www.kaggle.com/api/v1/datasets/download/olistbr/brazilian-ecommerce'
    'qwen2.5-1.5b-instruct-q4_k_m.gguf' = 'https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF/resolve/91cad51170dc346986eccefdc2dd33a9da36ead9/qwen2.5-1.5b-instruct-q4_k_m.gguf'
    'Qwen3-Embedding-0.6B-Q8_0.gguf' = 'https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/370f27d7550e0def9b39c1f16d3fbaa13aa67728/Qwen3-Embedding-0.6B-Q8_0.gguf'
    'llama-b13171-bin-win-cpu-x64.zip' = 'https://github.com/ggml-org/llama.cpp/releases/download/b13171/llama-b13171-bin-win-cpu-x64.zip'
}
$marketHashes = @{
    'qwen2.5-1.5b-instruct-q4_k_m.gguf' = '6a1a2eb6d15622bf3c96857206351ba97e1af16c30d7a74ee38970e434e9407e'
    'Qwen3-Embedding-0.6B-Q8_0.gguf' = '06507c7b42688469c4e7298b0a1e16deff06caf291cf0a5b278c308249c3e439'
    'llama-b13171-bin-win-cpu-x64.zip' = '5d91f747a77f5418ba825ec7f6b7a51c31fdbada720a51ad6ba3c3982525fbef'
}

foreach ($marketName in $marketFiles.Keys) {
    $marketTarget = Join-Path $env:MARKET_CACHE $marketName
    if (Test-Path -LiteralPath $marketTarget) {
        $marketDownloaded = $marketTarget
    } else {
        $marketDownloaded = "$marketTarget.part"
        curl.exe --fail --location --retry 3 --continue-at - --output $marketDownloaded $marketFiles[$marketName]
        if ($LASTEXITCODE -ne 0) { throw "Download failed for $marketName. Rerun this block to resume." }
    }
    if ($marketHashes.ContainsKey($marketName) -and
        (Get-FileHash -LiteralPath $marketDownloaded).Hash -ne $marketHashes[$marketName]) {
        throw "Checksum mismatch for $marketDownloaded. Remove that file and rerun this block."
    }
    if ($marketDownloaded -ne $marketTarget) {
        Move-Item -LiteralPath $marketDownloaded -Destination $marketTarget -ErrorAction Stop
    }
}

Expand-Archive -LiteralPath (Join-Path $env:MARKET_CACHE 'llama-b13171-bin-win-cpu-x64.zip') `
    -DestinationPath (Join-Path $env:MARKET_CACHE 'llama-cpu') -Force
```

#### 3. Open JupyterLab and run all cells

```powershell
& $marketPython -m jupyterlab .\market_monitoring.ipynb --ServerApp.ip=127.0.0.1
```

Select the Python 3 kernel and choose **Run → Run All Cells**. The notebook reads the Olist archive directly, starts the local CPU inference servers, and reuses review embeddings on subsequent runs. A successful run reaches **Compare outcomes** and shows the forecast chart and the CPU replay summary. Save the notebook to keep the new outputs.

### CPU run results

| Evaluation | Baseline | Notebook comparison | Sample |
| --- | --- | --- | --- |
| Completed late orders detected during the replay | On-arrival alerts caught 6 of 7 | Deadline alerts caught **7 of 7** | 7 completed late Olist orders |
| Median detection delay after the deadline | On-arrival alerts took 90.77 hours | Deadline alerts fired at the deadline (0 hours) | Late Olist orders detected by each method |
| Weekly sales forecast mean absolute error | Previous week's sales **1.250 items** | Three-week average 1.931 items | 24 held-out seller–product weeks from Olist |
| Review retrieval mean recall@3 | Keyword 0.208 | Hybrid **0.244** | 4 phrase-labeled queries over the Olist review index |
| Review retrieval hit@3 | Keyword 4 of 4 | Hybrid 4 of 4 | 4 phrase-labeled queries |
| Security and refund detection | Simple thresholds had F1 0.727, 2 false alerts, and 1 missed incident | Checking refund records and access authorization had **F1 1.000** and caught all 5 incidents with no false alerts | 10 simulated scenarios |
| Median and p95 batch latency | Rules only **16.66 ms** median and **17.01 ms** p95 | Local model recommendations took 7.31 s median and 7.59 s p95 | The same 3 replay days, excluding startup and indexing |

Four additional overdue alerts had no delivery timestamp in Olist. The forecast baseline had the lowest error on this sample. The local run used six CPU threads, zero GPU layers, and zero paid API calls. Both agents returned six validated recommendations across six calls. Two recommendations included dated excerpts from the cited reviews.

Start with **Replay the evaluation window** in the notebook for the alerts and cited excerpts, then open **Compare outcomes** for the comparison tables and forecast chart.
