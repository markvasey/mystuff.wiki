## Run Open WebUI wi# th Ollama from Docker

`docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama`

## Models tried


| Model    | Params | Memory | Disk Space | Query | CPU Intensive | Response Time |
| -------- | ------- | ------- | ------- | ------- | ------- | ------- |
| deepseek-r1:32b  | 32 billion    | 21.2 Gb | 31 Gb | Tell me an interesting fact about the Romans<br>is Donald Trump a Russian spy? | 16 cores, 100% | 5 minutes (~1 word / second) |



## Launch Ollama WebUI
1. Open your browser
1. Go to: http://0.0.0.0:3000