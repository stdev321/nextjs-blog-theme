Next.js Blog - DevOps Setup test

This project showcases a basic DevOps pipeline for containerizing a Next.js app, configuring CI/CD, and deploying to Kubernetes.
Run Locally with Docker

1. Build and run the app:
   docker-compose up --build

2. View in browser:
   http://localhost:3000

 CI/CD (GitHub Actions)

 On push to main branch, the pipeline will:
  1. Install dependencies
  2. Run lint/tests (if present)
  3. Build the Next.js application
  4. Build & push Docker image to DockerHub

Remember to add GitHub Secrets: in secuirty ==> Actions secrets and variables ==> New repository secret
DOCKER_USERNAME
DOCKER_PASSWORD

Kubernetes (Local Setup)

1. Initialize a local Kubernetes cluster (Minikube or Kind).

2. Apply manifests:
   kubectl apply -f k8s/

3. Access the app:
   - NodePort: http://localhost:30080



