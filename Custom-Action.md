## Introduction

The idea is to create a custom GitHub Action that would:

- take all Bicep files in a given path and run `bicep build .` to produce ARM JSON templates
- use `az ts create --name storageSpec --version "1.0" --resource-group templateSpecRG --location "westus2" --template-file .\azuredeploy.json` command to deploy a new **templateSpec** to Azure

## Docker image

This `Dockerfile` was used to create the image:

```dockerfile
FROM ubuntu
RUN apt-get update
RUN apt-get install python3 -y
RUN apt-get install python3-pip -y
RUN pip3 install wheel
COPY /src/ /tmp/
WORKDIR /tmp
RUN pip3 install azure_cli_core-2.11.0-py3-none-any.whl
RUN pip3 install azure_cli-2.11.0-py3-none-any.whl
RUN apt-get install curl -y
RUN curl -Lo bicep https://github.com/Azure/bicep/releases/latest/download/bicep-linux-x64
RUN chmod +x ./bicep
RUN mv ./bicep /usr/local/bin/bicep
#ENTRYPOINT ["bash","-File","/tmp/deploy.sh"]
```

The image was tagged and pushed to **Docker Hub** as `pazdedav/azure:biceptospecs`.

