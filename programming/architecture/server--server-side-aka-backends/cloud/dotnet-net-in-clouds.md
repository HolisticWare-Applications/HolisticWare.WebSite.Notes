# .NET `dotnet` in Clouds

## Azure

## Google Cloud

*   Debian

    *   https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx

    *   https://learn.microsoft.com/en-us/dotnet/core/install/linux-debian

    *   https://learn.microsoft.com/en-us/dotnet/core/deploying/#self-contained-deployments-scd

```
uname -a
Linux instance-20250726-141058 6.1.0-37-cloud-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.140-1 (2025-05-22) x86_64 GNU/Linux

sudo apt-get update \
&& \
sudo apt-get install -y aspnetcore-runtime-9.0

sudo apt-get update \
&& \
sudo apt-get install -y nginx

dotnet publish \    
    -r linux-x64 \
    -c Release \
    -p:PublishReadyToRun=true \
    -p:PublishSingleFile=true \
    -p:PublishTrimmed=true \
    -p:PublishSingleFileForSelfContained=true \
    -p:EnableCompressionInSingleFile=true \
    -p:IncludeNativeLibrariesForSelfExtract=true \
    -p:DebugType=None \
    -p:DebugSymbols=false \
    -p:PublishAot=true \
    -p:PublishReadyToRunShowWarnings=false \
    -p:PublishReadyToRunUseCrossgen2=true \
    -p:PublishReadyToRunUseCrossgen=true \
    -p:PublishReadyToRunUseCrossgen2ForSelfContained=true \
    -p:PublishReadyToRunUseCrossgenForSelfContained=true \
    --self-contained true \ 
    -o /var/www/html/aspnetcoreapp
```

