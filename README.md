# Gitlab Setup

This setup was AI-generated using OpenRouter and the meta-llama/llama-3-8b-instruct model.

```
Here is the Docker Compose configuration for GitLab CE:
```
version: '3'

services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    restart: always
    ports:
      - "8080:80"
      - "443:443"
      - "2222:22"
    environment:
      - GITLAB_OMNIBUS_CONFIGExternalUrl=http://localhost:8080
      - GITLAB_OMNIBUS_CONFIGSSLCertificateChain=ssl.crt
      - GITLAB_OMNIBUS_CONFIGSSLCertificateKey=ssl.key
      - GITLAB_OMNIBUS_CONFIGSSLVerifyPeer=true
    volumes:
      - gitlab-config:/etc/gitlab
      - gitlab-data:/var/gitlab
    depends_on:
      - redis
    networks:
      - gitlab-network

  redis:
    image: redis:alpine
    restart: always
    volumes:
      - redis-data:/data

volumes:
  gitlab-config:
  gitlab-data:
  redis-data:

networks:
  gitlab-network:
```
Note:

* The `ports` section maps the container ports to the host ports: 8080 for the web UI, 443 for HTTPS, and 2222 for SSH.
* The `environment` section sets the `ExternalUrl` configuration variable to `http://localhost:8080`.
* The `volumes` section mounts persistent volumes for GitLab's configuration (`gitlab-config`) and data (`gitlab-data`), as well as for Redis (`redis-data`).
* The `depends_on` section specifies that the GitLab service depends on the Redis service.
* The `networks` section defines a network (`gitlab-network`) that connects the services.

This configuration should allow you to run a GitLab CE instance with persistent storage and expose it to the host machine on ports 8080, 443, and 2222.
```
