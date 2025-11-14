# AI Anime Recommender

## Overview
AI Anime Recommender is a scalable, cloud-native system for recommending anime titles using advanced AI and data engineering technologies. The project leverages Grafana Cloud for monitoring, Minituke for orchestration, Kubernetes for container management, Chroma for vector storage, Hugging Face for NLP models, LangChain for LLM orchestration, Google Cloud Platform (GCP) for infrastructure, and Docker for containerization.

## Technologies Used
- **Grok**: LLM (LLama3)
- **Grafana Cloud**: Monitoring and observability
- **Minituke**: Workflow orchestration
- **Kubernetes**: Container orchestration and scaling
- **Chroma**: Vector database for embeddings
- **Hugging Face**: Pre-trained NLP models
- **LangChain**: LLM orchestration and chaining
- **Google Cloud Platform (GCP)**: Cloud infrastructure and services
- **Docker**: Containerization of services

## Architecture
```
[User] → [Frontend/API] → [LangChain + Hugging Face] → [Chroma Vector DB]
         |                |                        |
         |                |                        └─> [Anime Embeddings]
         |                └─> [Recommendation Engine]
         └─> [Monitoring: Grafana Cloud]
         └─> [Orchestration: Minituke, Kubernetes]
         └─> [Deployment: Docker, GCP]
```

## Setup Instructions
1. **Clone the repository**
   ```powershell
   git clone <repo-url>
   cd ai_anime_recommender
   ```
2. **Install dependencies**
   - Ensure Docker is installed
   - Set up GCP credentials
   - Configure Kubernetes cluster
   - Set up Grafana Cloud monitoring
   - Install Python dependencies (if applicable)

3. **Build and run with Docker**
   ```powershell
   docker build -t ai-anime-recommender .
   docker run -p 8000:8000 ai-anime-recommender
   ```

4. **Deploy on Kubernetes**
   - Apply Kubernetes manifests:
     ```powershell
     kubectl apply -f k8s/
     ```

5. **Monitor with Grafana Cloud**
   - Connect your cluster/services to Grafana Cloud for observability

## Usage
- Access the API or frontend at `http://localhost:8000` (or your deployed endpoint)
- Submit anime preferences to receive recommendations

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License
[MIT](LICENSE)

## Contact
For questions or support, please contact the maintainer.
