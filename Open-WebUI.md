## Run Open WebUI wi# th Ollama from Docker

`docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama`

## Models tried

```markdown

| Model    | Params | Memory | Disk Space |
| -------- | ------- | ------- | ------- |
| deepseek-r1:32b  | 32b    | 21.2Gb | ... |

```

```markdown
| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |
```

## Launch Ollama WebUI
1. Open your browser
1. Go to: http://0.0.0.0:3000