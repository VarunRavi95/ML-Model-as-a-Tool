# ML-Model-as-a-Tool

Prototype for training an XGBoost demand-forecasting model on Amazon SageMaker and exposing the deployed endpoint as an MCP tool for downstream apps or chat agents. A couple of notebooks capture experimentation and data-prep steps.

## What’s here
- `script.py`: SageMaker training/inference entrypoint that loads train/validation CSVs, trains XGBoost, and saves the model + feature names for serving.
- `mcp_server.py`: Minimal MCP server that calls a SageMaker endpoint via `boto3`; expects AWS credentials and the endpoint name in env vars.
- `strands_model_as_a_tool.ipynb`, `xg_boost_forecasting.ipynb`: Exploration and forecasting notebooks.
