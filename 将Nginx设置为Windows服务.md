
将Nginx设置为Windows服务需要借助"Windows Service Wrapper"小工具。
项目地址： https://github.com/kohsuke/winsw
下载地址： http://repo.jenkins-ci.org/releases/com/sun/winsw/winsw/1.18/winsw-1.18-bin.exe
下载该工具后，将其放在 Nginx安装目录下，并重命名为nginx-service.exe，
创建配置文件nginx-service.xml（名字要和工具名一样），
创建nginx-service.exe.config（为支持NET 4.0 runtime，默认只支持NET 2.0 runtime）
文件结构如下：

nginx-service.xml 内容如下：
<service>
	<id>nginx</id>
	<name>Nginx Service</name>
	<description>High Performance Nginx Service</description>
	<logpath>D:\software\nginx-1.13.8\logs</logpath>
	<log mode="roll-by-size">
		<sizeThreshold>10240</sizeThreshold>
		<keepFiles>8</keepFiles>
	</log>
	<executable>D:\software\nginx-1.13.8\nginx.exe</executable>
	<startarguments>-p D:\software\nginx-1.13.8</startarguments>
	<stopexecutable>D:\software\nginx-1.13.8\nginx.exe</stopexecutable>
	<stoparguments>-p D:\software\nginx-1.13.8 -s stop</stoparguments>
</service>


nginx-service.exe.config 内容如下：
<configuration>
	<startup>
		<supportedRuntime version="v2.0.50727" />
		<supportedRuntime version="v4.0" />
	</startup>
	<runtime>
		<generatePublisherEvidence enabled="false" />
	</runtime>
</configuration>

在cmd中运行如下命令安装windows服务（注意win 相关权限，需要用管理员权限运行）
D:\software\nginx-1.13.8\nginx-service.exe install

之后就可以在Windows服务面板中启动服务了



浏览器中就可以正常访问了地址（注意自己nginx 端口号）
http://localhost/

 

Windows Servcie Wrapper的命令格式如下：
# 安装服务
CMD:\> nginx-service.exe install
# 卸载服务
CMD:\> nginx-service.exe uninstall
# 启动服务
CMD:\> nginx-service.exe start
# 停止服务
CMD:\> nginx-service.exe stop