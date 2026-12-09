[https://github.com/Yassine-Baccari/Lab-Self-Hosted-GitLab-CE-Docker-Runner](https://github.com/Yassine-Baccari/Lab-Self-Hosted-GitLab-CE-Docker-Runner) &#x20;


based on that Docker-in-Docker needs a privileged runner. Mounting the socket is the simpler option for this lab. Add this to the runner's `config.toml` under `[runners.docker]`:
volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]
Then restart the runner (`docker compose restart gitlab-runner`) and use:
docker_build:   stage: build   image: docker:27-cli   script:     - docker version     - docker run --rm alpine:3.20 echo "docker inside a job"


please create anew lab wich coitnssoanrqube nalysis build docker images archive docker images in cointer gitlab regestry
