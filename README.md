# Network Security Project: Phishing Data Classification

This project is an end-to-end Machine Learning pipeline designed to classify phishing network data. It includes data ingestion, validation, transformation, model training, and prediction serving via a FastAPI application.

## Tech Stack Used

- **Programming Language**: Python 3.11
- **Web Framework**: FastAPI, Uvicorn
- **Machine Learning**: Scikit-Learn, Pandas, Numpy
- **ML Experiment Tracking**: MLflow, DagsHub
- **Database**: MongoDB (via `pymongo`)
- **Containerization**: Docker
- **Cloud Infrastructure**: AWS (EC2, ECR)
- **CI/CD Deployment**: GitHub Actions

## Project Structure

The codebase is organized in a modular architecture following MLOps best practices:

- `app.py`: The entry point for the FastAPI application. Provides `/train` for triggering the ML pipeline and `/predict` for getting inferences from uploaded CSV files.
- `main.py`: A script to directly run the training pipeline components (Ingestion, Validation, Transformation, and Training) for testing or local runs.
- `networksecurity/`: The core package containing the entire ML logic.
  - `components/`: Contains individual steps of the ML pipeline:
    - `data_ingestion`: Reads data from MongoDB.
    - `data_validation`: Validates the structure and schema of the incoming data.
    - `data_transformation`: Preprocesses the data, handles missing values, and scales features.
    - `model_trainer`: Trains the ML model using the transformed data.
  - `pipeline/`: Combines components to orchestrate the end-to-end `training_pipeline`.
  - `entity/`: Contains data classes defining configurations (`config_entity.py`) and artifacts (`artifact_entity.py`) for type safety between components.
  - `logging/`: Custom logger implementation to track application execution.
  - `exception/`: Custom exception handling to trace errors accurately across the pipeline.
  - `utils/`: Common helper functions (e.g., saving/loading models, interacting with databases).
  - `cloud/`: Utilities for cloud interactions (e.g., AWS S3 synchronization).
  - `constant/`: Centralized constants and configuration variables used throughout the project.
- `Dockerfile`: Instructions to build the Docker image for the application.
- `requirements.txt`: Project dependencies.
- `setup.py`: Script to package the `networksecurity` module.

## Deployment Setup

### GitHub Actions Secrets
The CI/CD pipeline requires specific AWS credentials and ECR configurations set as GitHub Secrets. 
> **Note:** The exact schema and variable names for these configurations have been stored in`config_schema.yaml` for security and reference. Please consult that file when configuring your deployment environment.

### Docker Setup In EC2 (Commands to be Executed)

**Optional steps:**
```bash
sudo apt-get update -y
sudo apt-get upgrade -y
```

**Required steps to install Docker:**
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker
```
