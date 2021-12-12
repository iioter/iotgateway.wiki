# 运行
## windows运行：
1. [下载Releasev0.01](https://github.com/iioter/iotgateway/releases/download/v0.01/iotgateway-winx64-v0.01.zip)发布版本
2. [下载.net5](https://dotnet.microsoft.com/en-us/download/dotnet/5.0) sdk或runtime
3. 安装.net5 
4. 解压release包，运行IoTGateway.exe
5. 访问[iotgateway](http://localhost:518/)后台：http://localhost:518
## docker运行
1. docker push 15261671110/iotgateway
2. docker run -d -p 518:518 --name iotgateway --restart always 15261671110/iotgateway
## 登入系统
1. 用户名 admin,密码 000000
2. 打开发布文件路径下的ReadMe文件夹中的手摸手，按照顺序添加设备进行采集
3. 有问题提Issue，谢谢