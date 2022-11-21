# iotgateway 
## [iotgateway在线体验](http://online.iotgateway.net/)访问：http://online.iotgateway.net/
## [iotgateway教程文档](http://iotgateway.net/)访问：http://iotgateway.net/
# 运行
## windows主机运行：
1. [下载Releasev 1.0.0](https://github.com/iioter/iotgateway/releases/download/v1.0.0/iotgateway-e-v1.0.0-win-x86.zip)发布版本
2. 解压release包，运行IoTGateway.exe
## linux-x64主机运行：
1. [下载Releasev 1.0.0](https://github.com/iioter/iotgateway/releases/download/v1.0.0/iotgateway-e-v1.0.0-linux-x64.zip)发布版本
2. 解压release包，运行IoTGateway
## linux-arm主机运行：
1. [下载Releasev 1.0.0](https://github.com/iioter/iotgateway/releases/download/v1.0.0/iotgateway-e-v1.0.0-linux-arm.zip)发布版本
2. 解压release包，运行IoTGateway
## linux-arm64主机运行：
1. [下载Releasev 1.0.0](https://github.com/iioter/iotgateway/releases/download/v1.0.0/iotgateway-e-v1.0.0-linux-arm64.zip)发布版本
2. 解压release包，运行IoTGateway
## linux/amd64,win/amd64 docker运行(官方仓)
1. docker run -d -p 518:518 -p 1888:1888 -p 62541:62541 -p 503:503 --name iotgateway --restart always 15261671110/iotgateway
## linux/amd64,win/amd64 docker运行(阿里仓)
1. docker pull registry.cn-hangzhou.aliyuncs.com/iotgateway/iotgateway 
2. docker tag registry.cn-hangzhou.aliyuncs.com/iotgateway/iotgateway 15261671110/iotgateway
3. docker run -d -p 518:518 -p 1888:1888 -p 62541:62541 -p 503:503 --name iotgateway --restart always 15261671110/iotgateway
 
## linux/arm64 docker运行(官方仓)
1. docker run -d -p 518:518 -p 1888:1888 -p 62541:62541 -p 503:503 --name iotgateway --restart always 15261671110/iotgateway:arm
## linux/arm64 docker运行(阿里仓)
1. docker pull registry.cn-hangzhou.aliyuncs.com/iotgateway/iotgateway:arm 
2. docker tag registry.cn-hangzhou.aliyuncs.com/iotgateway/iotgateway:arm 15261671110/iotgateway
3. docker run -d -p 518:518 -p 1888:1888 -p 62541:62541 -p 503:503 --name iotgateway --restart always 15261671110/iotgateway

# 登入系统
1. 访问[iotgateway](http://localhost:518/)后台：http://localhost:518
2. 用户名 admin,密码 000000
3. [iotgateway教程文档](http://iotgateway.net/docs/iotgateway/driver/tcpclient)
