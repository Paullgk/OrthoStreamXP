FROM ubuntu:26.04

RUN apt update && apt-get install -y \
    dotnet-sdk-10.0

WORKDIR /opt/fusedotnet
RUN dotnet new classlib && dotnet add package LTRData.FuseDotNet