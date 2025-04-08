# Azure Container Registry

Luuppi's production docker images live in azure container registry and need to be pulled if you try to run production systems locally. For this you need [Azure cli](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?pivots=winget).

## To see available images

### Login into Azure

Run azure cli command on terminal

```
az login
```

Login with normal Luuppi Azure credentials (luuppi.onmicrosft.com) as organization account. 

### Login into ACR

```
az acr login --name luuppi
```

### List images

```
az acr repository list --name luuppi --output table
```

You should now see images listed

![image](https://github.com/user-attachments/assets/5415f41e-c210-4472-9ccc-5d41c12405e4)
