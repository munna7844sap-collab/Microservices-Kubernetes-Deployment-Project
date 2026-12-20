Microservices Kubernetes Deployment Project
1. Project architecture
We have four Node.js microservices:
<img width="595" height="308" alt="image" src="https://github.com/user-attachments/assets/7e6f3490-2d6b-4cec-8a98-42c5c1673c3c" />

2.Open Command Prompt or PowerShell
Run
cd Desktop
mkdir HeroVired-Kubernetes
cd HeroVired-Kubernetes

<img width="262" height="51" alt="image" src="https://github.com/user-attachments/assets/ce78d2bf-3587-4866-a741-f0dd9bca8d37" />

3.Clone the repository
git clone https://github.com/mohanDevOps-arch/Microservices-Task.git

Enter the project directory
cd Microservices-Task

Check the project file
dir

Check the microservices folder:
<img width="272" height="38" alt="image" src="https://github.com/user-attachments/assets/892cd296-68c1-466e-8776-d0e3748d5bed" />

Also run:
docker --version
kubectl version --client
minikube version

<img width="445" height="54" alt="image" src="https://github.com/user-attachments/assets/7f67ad9e-7359-4942-b423-4d70662bf006" />

4.Step 2 – application structure
  Before creating Kubernetes YAML files, we need to identify:
- Dockerfiles for all four services.
- Existing docker-compose.yml.
- Container image build configuration.
- Gateway proxy configuration.
- Environment variable names and service URLs.

For example:
http://user-service:3000
http://product-service:3001
http://order-service:3002

<img width="433" height="307" alt="image" src="https://github.com/user-attachments/assets/d66ab473-8852-4368-818b-222ae784fcf8" />

5.1 Start Docker Desktop
1. Open Docker Desktop.
2. Wait until Docker Engine is running.
3. Open PowerShell.
4. Execute:
docker info


5.2 Start Minikube
After Docker is running:
minikube start --driver=docker


Check the cluster:
minikube status


Check Kubernetes nodes:
kubectl get nodes


Expected result:
NAME       STATUS   ROLES           AGE
minikube   Ready    control-plane   ...


