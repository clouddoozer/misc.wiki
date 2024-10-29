# Open-WebUI

This guide provides the steps to deploy Open-WebUI as docker containers with bundled Ollama

[TOC]

## Install Open WebUI on Windows 

1. Install and enable WSL - [Set up a WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
   Remember to enable Docker
2. Enable GPU support - [Get started with GPU acceleration for ML in WSL](https://learn.microsoft.com/en-us/windows/wsl/tutorials/gpu-compute)
3. Install open-webui as docker containers - [Quick Start with Docker 🐳 (Recommended)](https://docs.openwebui.com/getting-started/#quick-start-with-docker--recommended)
   Run the command to enable GPU support

``` bash
 docker run -d -p 3000:8080 --gpus=all -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama
```

4. To update following installation, use

``` bash
docker run --rm --volume /var/run/docker.sock:/var/run/docker.sock containrrr/watchtower --run-once open-webui
```

5. Add models as needed. Models can found here: [ollama.com](https://ollama.com/)

## Add Open WebUI to Continue.dev in VS code

1. Verify that you can access Open-WebUI on http://127.0.0.1:3000 
2. Generate an API key _(User -> Settings -> Account -> API keys -> API Key )_
3. Add the below JSON to you continue config file ([Integrating Continue.dev VSCode Extension with Open WebUI](https://docs.openwebui.com/tutorials/integrations/continue-dev/))

``` json
  "models": [
    {
      "title": "Ollama Remote - codellama:7b",
      "provider": "openai", 
      "model": "codellama:7b", //replace with the LLM model of your choice. 
      "completionOptions": {},
      "contextLength": 8192,
      "apiBase": "http://127.0.0.1:3000/ollama/v1",
      "apiKey" :"<API Key>" // replace with your own API key
    }
  ],
  "customCommands": [
    {
      "name": "test",
      "prompt": "{{{ input }}}\n\nWrite a comprehensive set of unit tests for the selected code. It should setup, run tests that check for correctness including important edge cases, and teardown. Ensure that the tests are complete and sophisticated. Give the tests just as chat output, don't edit any file.",
      "description": "Write unit tests for highlighted code"
    }
  ],
  "tabAutocompleteModel": {
    "title": "Ollama Remote Autocomplete - codellama:7b",
    "provider": "openai", 
    "model": "codellama:7b", //replace with the LLM model of your choice. 
    "completionOptions": {},
    "contextLength": 8192,
      "apiBase": "http://127.0.0.1:3000/ollama/v1",
      "apiKey" :"<API Key>" // replace with your own API key
  },
```