# ML-Model-as-a-Tool

Prototype for training an XGBoost demand-forecasting model on Amazon SageMaker and exposing the deployed endpoint as an MCP tool for downstream apps or chat agents. A couple of notebooks capture experimentation and data-prep steps.

## What’s here
- `script.py`: SageMaker training/inference entrypoint that loads train/validation CSVs, trains XGBoost, and saves the model + feature names for serving.
- `mcp_server.py`: Minimal MCP server that calls a SageMaker endpoint via `boto3`; expects AWS credentials and the endpoint name in env vars.
- `strands_model_as_a_tool.ipynb`, `xg_boost_forecasting.ipynb`: Exploration and forecasting notebooks.
- `mcp_server.err`: Sample server error/output log.

## Quick start
1) Install deps (Python 3.10+):  
   `pip install boto3 httpx numpy pandas xgboost mcp`
2) Run the MCP server (requires an existing SageMaker endpoint):  
   ```
   set AWS_ACCESS_KEY_ID=...
   set AWS_SECRET_ACCESS_KEY=...
   set AWS_SESSION_TOKEN=...      # if using temporary creds
   set AWS_REGION_NAME=...
   set SAGEMAKER_ENDPOINT_NAME=your-endpoint
   python mcp_server.py
   ```
   The server exposes a `generate_prediction_with_sagemaker` tool that forwards inputs to the endpoint.
3) Train locally (optional — SageMaker will pass these flags automatically):  
   `python script.py --train data/train --validation data/validation --model-dir model-artifacts`

## Notes
- Large CSV datasets are not included/pushed to the repo; add your own data under `data/` when training locally.
- If you use GitHub, keep large data out of commits or use Git LFS to avoid push failures.
