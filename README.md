# Lab 2 – SonarQube Analysis, Docker Image Build & GitLab Container Registry

## 1. Lab Overview

In this lab, you will extend your existing **Self-Hosted GitLab CE + Docker Runner** environment to implement a complete CI/CD pipeline.

You will learn how to:

- Integrate SonarQube for source code quality analysis.
- Configure GitLab CI/CD to execute SonarQube analysis.
- Build Docker images automatically using GitLab Runner.
- Archive Docker images as GitLab CI/CD artifacts.
- Configure and use GitLab Container Registry.
- Authenticate and push Docker images to GitLab Registry.
- Pull and run published Docker images.

**Duration:** 3–4 hours  
**Level:** Intermediate  
**Platform:** Self-hosted GitLab CE, Docker Compose and GitLab Runner.

## 2. Prerequisites

Before starting this lab, you must have completed:

[Lab 1 – Self-Hosted GitLab CE + Docker Runner](https://github.com/Yassine-Baccari/Lab-Self-Hosted-GitLab-CE-Docker-Runner)

Required environment:

| Component | Requirement |
|---|---|
| GitLab CE | Running |
| GitLab Runner | Registered and online |
| Docker | Installed |
| Docker Compose | Installed |
| Docker executor | Configured |
| Docker socket | Mounted into runner jobs |
| RAM | 12 GB recommended |
| CPU | 4 cores recommended |
| Free disk | 25 GB recommended |

## 3. Target Architecture

The final CI/CD workflow will look like this:

```text
                 Developer
                     |
                     | Git Push
                     v
              GitLab CE Server
                     |
                     v
               GitLab Runner
                     |
          +----------+-----------+
          |          |           |
          v          v           v
      SonarQube   Docker Build  Docker Archive
      Analysis        |             |
          |           |             |
          v           v             v
      Quality     Docker Image   .tar Artifact
       Gate
                     |
                     v
              GitLab Registry
                     |
                     v
               Docker Pull
                     |
                     v
              Run Application
```

## 4. Exercise 1 – Configure Docker Socket Binding

Docker socket binding allows Docker commands inside CI jobs to communicate with the host Docker daemon.

Open the GitLab Runner `config.toml` file.

Inside the `[runners.docker]` section, configure:

```toml
[runners.docker]
  volumes = [
    "/cache",
    "/var/run/docker.sock:/var/run/docker.sock"
  ]
```

Restart the runner:

```bash
docker compose restart gitlab-runner
```

Verify Docker access by creating a test job:

```yaml
docker-check:
  stage: test
  image: docker:27-cli
  script:
    - docker version
    - docker run --rm alpine:3.20 echo "Docker inside a GitLab job!"
```

**Expected result:** The job successfully communicates with the Docker daemon and starts an Alpine container.

> Security warning: Docker socket binding grants CI jobs powerful access to the host Docker daemon. Use a dedicated training environment and trusted projects.

## 5. Exercise 2 – Deploy SonarQube

SonarQube will be used to analyze application source code and identify code-quality issues.

### Step 1: Configure Docker Compose

Add the following services to your existing `docker-compose.yml`.

Keep your existing GitLab and GitLab Runner services.

```yaml
services:

  sonarqube-db:
    image: postgres:16
    container_name: sonarqube-db
    restart: always
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar_lab_password
      POSTGRES_DB: sonarqube
    volumes:
      - ./sonarqube/postgres:/var/lib/postgresql/data
    networks:
      - gitlab-lab-net

  sonarqube:
    image: sonarqube:community
    container_name: sonarqube
    restart: always
    depends_on:
      - sonarqube-db
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://sonarqube-db:5432/sonarqube
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar_lab_password
    ports:
      - "9000:9000"
    volumes:
      - ./sonarqube/data:/opt/sonarqube/data
      - ./sonarqube/extensions:/opt/sonarqube/extensions
      - ./sonarqube/logs:/opt/sonarqube/logs
    networks:
      - gitlab-lab-net

networks:
  gitlab-lab-net:
    external: true
```

**Important:** If your existing Compose file already declares `gitlab-lab-net`, reuse that network declaration rather than defining it twice.

### Step 2: Configure Linux requirements

SonarQube uses Elasticsearch and requires appropriate Linux kernel settings.

On the Docker host:

```bash
sudo sysctl -w vm.max_map_count=524288
```

For persistence after reboot:

```bash
echo "vm.max_map_count=524288" | sudo tee /etc/sysctl.d/99-sonarqube.conf

sudo sysctl --system
```

### Step 3: Start SonarQube

```bash
docker compose up -d sonarqube-db sonarqube
```

Check the logs:

```bash
docker compose logs -f sonarqube
```

Open:

http://localhost:9000

Default credentials:

```text
Username: admin
Password: admin
```

Change the default password when prompted.

**Expected result:** SonarQube is running and accessible.

## 6. Exercise 3 – Create a Sample Application

Create a new GitLab project called:

`hello-devops`

Clone the repository:

```bash
git clone <GITLAB_PROJECT_URL>
cd hello-devops
```

Create the following project structure:

```text
hello-devops/
├── app.py
├── Dockerfile
├── sonar-project.properties
└── .gitlab-ci.yml
```

### Step 1: Create the Python application

Create `app.py`:

```python
def main():
    print("Hello from DevOps CI/CD!")

if __name__ == "__main__":
    main()
```

### Step 2: Create the Dockerfile

Create `Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

CMD ["python", "app.py"]
```

### Step 3: Create SonarQube configuration

Create `sonar-project.properties`:

```properties
sonar.projectKey=hello-devops
sonar.projectName=Hello DevOps
sonar.sources=.
sonar.sourceEncoding=UTF-8
sonar.python.version=3.12
```

## 7. Exercise 4 – Integrate SonarQube with GitLab CI/CD

### Step 1: Create a SonarQube project

1. Open SonarQube.
2. Create a project named `hello-devops`.
3. Select manual configuration.
4. Generate a project analysis token.
5. Copy the generated token.

### Step 2: Configure GitLab CI/CD variables

Open:

`GitLab Project → Settings → CI/CD → Variables`

Create the following variables:

| Variable | Value |
|---|---|
| SONAR_HOST_URL | http://sonarqube:9000 |
| SONAR_TOKEN | Your generated token |

Configure `SONAR_TOKEN` as a masked variable.

### Step 3: Configure the SonarQube job

Add the following job to `.gitlab-ci.yml`:

```yaml
stages:
  - quality
  - build
  - archive
  - publish

sonarqube-check:
  stage: quality
  image:
    name: sonarsource/sonar-scanner-cli:latest
    entrypoint: [""]
  script:
    - sonar-scanner
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.token=$SONAR_TOKEN
      -Dsonar.qualitygate.wait=true
```

**Expected result:**

- GitLab successfully executes the SonarQube analysis.
- The project appears in the SonarQube dashboard.
- The quality gate result is available.
- The pipeline fails if the quality gate fails.

Note: The `sonarqube` hostname must resolve from the scanner job container. Ensure that the runner's Docker network is connected to the same network as SonarQube.

## 8. Exercise 5 – Build Docker Images

Create a new job in `.gitlab-ci.yml`:

```yaml
docker-build:
  stage: build
  image: docker:27-cli
  tags:
    - docker
  script:
    - docker version
    - docker build -t hello-devops:$CI_COMMIT_SHORT_SHA .
    - docker images
```

**Expected result:**

The GitLab Runner successfully builds the Docker image.

Example:

```text
hello-devops:abc12345
```

The image tag uses the short Git commit SHA.

## 9. Exercise 6 – Archive Docker Images

In this exercise, you will export the Docker image into a TAR archive.

Create the following job:

```yaml
docker-archive:
  stage: archive
  image: docker:27-cli
  tags:
    - docker
  script:
    - docker save hello-devops:$CI_COMMIT_SHORT_SHA -o hello-devops.tar
    - ls -lh hello-devops.tar
  artifacts:
    name: "docker-image-$CI_COMMIT_SHORT_SHA"
    paths:
      - hello-devops.tar
    expire_in: 7 days
```

### Verify the archive

After the pipeline finishes:

1. Open the GitLab pipeline.
2. Open the `docker-archive` job.
3. Download the `hello-devops.tar` artifact.

Load the image locally:

```bash
docker load -i hello-devops.tar
```

Verify:

```bash
docker images
```

**Expected result:** The Docker image is available as a downloadable GitLab artifact.

## 10. Exercise 7 – Configure GitLab Container Registry

GitLab Container Registry allows you to store and distribute Docker images directly from your GitLab project.

### Step 1: Configure GitLab Registry

In your existing GitLab Docker Compose service, expose port `5050`:

```yaml
ports:
  - "8080:8080"
  - "8443:8443"
  - "2222:22"
  - "5050:5050"
```

Add the following configuration to your existing `GITLAB_OMNIBUS_CONFIG`:

```ruby
registry_external_url 'http://<HOST_IP>:5050'
gitlab_rails['registry_enabled'] = true
```

Replace `<HOST_IP>` with the IP address or DNS name accessible from the Docker host and CI jobs.

Restart/reconfigure GitLab:

```bash
docker compose up -d gitlab

docker compose exec gitlab gitlab-ctl reconfigure
```

### Step 2: Configure HTTP registry access

For this local training environment, if you use HTTP, configure the Docker daemon on the host to trust the registry.

Edit:

`/etc/docker/daemon.json`

Example:

```json
{
  "insecure-registries": ["<HOST_IP>:5050"]
}
```

Restart Docker after applying the configuration:

```bash
sudo systemctl restart docker
```

**Important:** For production environments, configure HTTPS with a trusted TLS certificate instead of using an insecure registry.

### Step 3: Verify Registry availability

Open your GitLab project:

`Deploy → Container Registry`

You should see the project's Container Registry page.

## 11. Exercise 8 – Push Docker Images to GitLab Registry

GitLab provides predefined CI/CD variables that can be used to authenticate and publish Docker images.

Important variables:

| Variable | Description |
|---|---|
| CI_REGISTRY | GitLab Registry hostname |
| CI_REGISTRY_IMAGE | Project Registry image path |
| CI_REGISTRY_USER | Job registry username |
| CI_REGISTRY_PASSWORD | Job registry password |
| CI_COMMIT_SHORT_SHA | Short Git commit SHA |

Create the following job:

```yaml
docker-publish:
  stage: publish
  image: docker:27-cli
  tags:
    - docker
  needs:
    - job: docker-archive
      artifacts: true
  script:
    # Load archived image
    - docker load -i hello-devops.tar

    # Login to GitLab Registry
    - echo "$CI_REGISTRY_PASSWORD" |
      docker login "$CI_REGISTRY"
      -u "$CI_REGISTRY_USER" --password-stdin

    # Tag image
    - docker tag hello-devops:$CI_COMMIT_SHORT_SHA
      $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

    - docker tag hello-devops:$CI_COMMIT_SHORT_SHA
      $CI_REGISTRY_IMAGE:latest

    # Push images
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
```

**Expected result:**

The Docker image is published to GitLab Container Registry with two tags:

```text
<registry>/<namespace>/<project>:<commit-sha>

<registry>/<namespace>/<project>:latest
```

Open:

`GitLab Project → Deploy → Container Registry`

Verify that both tags are available.

## 12. Exercise 9 – Pull and Run the Published Image

Now verify that the published Docker image can be downloaded and executed.

Login:

```bash
docker login <HOST_IP>:5050
```

Pull the image:

```bash
docker pull <HOST_IP>:5050/<namespace>/<project>:latest
```

Run the container:

```bash
docker run --rm \
  <HOST_IP>:5050/<namespace>/<project>:latest
```

Expected output:

```text
Hello from DevOps CI/CD!
```

**Congratulations!** You have successfully implemented a complete CI/CD workflow.

## 13. Final CI/CD Pipeline

The complete pipeline must contain four stages:

| Stage | Job | Responsibility |
|---|---|---|
| Quality | sonarqube-check | Source code analysis |
| Build | docker-build | Build Docker image |
| Archive | docker-archive | Export image to TAR |
| Publish | docker-publish | Push image to GitLab Registry |

The pipeline workflow:

```text
Git Push
   |
   v
SonarQube Analysis
   |
   v
Quality Gate
   |
   v
Docker Build
   |
   v
Docker Archive (.tar)
   |
   v
GitLab Container Registry
   |
   v
Docker Pull & Run
```

## 14. Troubleshooting

| Problem | Possible solution |
|---|---|
| SonarQube connection refused | Verify Docker network and SONAR_HOST_URL |
| SonarQube authentication failed | Check SONAR_TOKEN |
| Docker command not found | Verify job Docker image |
| Cannot connect to Docker daemon | Verify socket binding |
| Docker build fails | Check Dockerfile |
| Docker login fails | Verify registry URL and credentials |
| Docker push denied | Check registry permissions |
| Registry connection refused | Verify port 5050 and GitLab configuration |
| HTTP registry rejected | Configure Docker insecure registry for the lab |
| TAR artifact missing | Check artifact paths |
| Quality Gate fails | Review SonarQube analysis results |

## 15. Final Deliverables

Students must submit:

- [ ] GitLab project containing the Python application.
- [ ] Dockerfile.
- [ ] SonarQube project and analysis results.
- [ ] Complete `.gitlab-ci.yml`.
- [ ] Successful GitLab CI/CD pipeline.
- [ ] Downloadable Docker image TAR artifact.
- [ ] Docker image available in GitLab Container Registry.
- [ ] Screenshot showing both Docker image tags.
- [ ] Successful execution of the published Docker image.

## 16. Bonus Challenges

For students who finish early:

1. Configure the pipeline to stop if the SonarQube Quality Gate fails.
2. Publish Docker images using Git tags.
3. Publish the `latest` tag only from the default branch.
4. Add a Trivy security scanning stage.
5. Add automatic Docker image cleanup.
6. Implement a deployment stage that runs the published image.

## 17. Evaluation

| Criteria | Points |
|---|---:|
| SonarQube deployment and configuration | 15 |
| SonarQube integration | 20 |
| Docker image build | 15 |
| Docker image archive | 15 |
| GitLab Container Registry configuration | 15 |
| Docker image publishing | 15 |
| Pull and run Docker image | 5 |
| **Total** | **100** |

## 18. Useful Documentation

- [GitLab CI/CD Documentation](https://docs.gitlab.com/ci/)
- [GitLab Container Registry](https://docs.gitlab.com/user/packages/container_registry/)
- [SonarQube Documentation](https://docs.sonarsource.com/sonarqube-server/)
- [SonarScanner Documentation](https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/scanners/sonarscanner/)
- [Docker Documentation](https://docs.docker.com/)

---

**End of Lab 2**

**Learning outcome:** Students will be able to implement a complete DevOps CI/CD pipeline integrating code quality analysis, Docker image creation, artifact management and container image publishing using GitLab CE and GitLab Runner.
