# Gitlab Setup

This setup was AI-generated using OpenRouter and the meta-llama/llama-3-8b-instruct model.

```
Here is the Docker Compose configuration for GitLab CE:

```yaml
version: '3'
services:
  gitlab:
    image: 'gitlab/gitlab-ce:latest'
    restart: always
    hostname: 'gitlab.example.com'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://localhost:8080'
        gitlab_shell_ssh ListenAddress 127.0.0.1:2222
        gitlab_rails['smtp_enable'] = false
        gitlab_rails['smtp_address'] = nil
        gitlab_rails['smtp_port'] = nil
        gitlab_rails['smtp_domain'] = nil
        gitlab_rails['smtp_user_name'] = nil
        gitlab_rails['smtp_password'] = nil
        gitlab_rails['smtp_authentication'] = 'none'
        gitlab_rails['smtp_enable_startTLS'] = false
    ports:
      - "8080:80"
      - "443:443"
      - "2222:22"
    volumes:
      - /path/to/data:/var/gitlab
```

Make sure to replace `/path/to/data` with the actual path to the persistent volume on your host system.
```
