# ML Deployment Pipeline

A production-style machine learning deployment using Kubernetes and FastAPI.

## Overview

This project demonstrates end-to-end ML systems engineering: training a model, containerizing it with Docker, orchestrating the deployment with Kubernetes, and serving predictions through a FastAPI endpoint. The goal was to move beyond notebook-based modeling and build something that mirrors a real production ML workflow.

## Architecture

- **Model** -- trained and serialized for inference
- **FastAPI** -- REST API for serving predictions via HTTP endpoint
- **Docker** -- containerized application for environment reproducibility
- **Kubernetes** -- orchestrates container deployment and scaling

## Key Concepts Demonstrated

- Model serialization and serving
- Containerization with Docker
- Kubernetes pod and service configuration
- REST API design with FastAPI
- End-to-end reproducibility

## Tools & Technologies

- Python (FastAPI, scikit-learn)
- Docker
- Kubernetes
- Linux / shell scripting

## Repository Structure

```
├── src/
│   ├── model/
│   ├── api/
│   └── inference/
├── Dockerfile
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
└── requirements.txt
```
