## Run Open WebUI with Ollama from Docker

`docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama`


## Launch Ollama WebUI
1. Open your browser
1. Go to: http://0.0.0.0:3000


***


Also, see: [Large Language Models](https://github.com/markvasey/mystuff/wiki/Large-Language-Models)


***

# Ollama running in Docker

[Open-Source ChatGPT UI Alternative with Open WebUI](https://alphasec.io/open-source-chatgpt-ui-alternative-with-open-webui/)

[Exploring Opeb WebUI](https://mydeveloperplanet.com/2025/02/05/explore-open-webui-your-offline-ai-interface/)

## Example web page (from Google)

![Open WebUI chat screenshot](https://alphasec.io/content/images/2024/05/Open-webui-dashboard.png)

## Docker architecture (components)

![Docker Ollama](https://github.com/markvasey/mystuff/blob/main/Drawings/docker-ollama.gif)