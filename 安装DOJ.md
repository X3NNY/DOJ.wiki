# 环境配置

* DOJ分为两个部分，Web端和Judge端，在您搭建DOJ之前，请先选择您的需求，我们对不同的需求提供了不同的搭建方案。

    1. 个人/学校/内网（小规模）

    2. 组织/公网（中规模）

    3. 负载均衡（大规模）

---

## 小规模DOJ搭建

* 对于此类需求，流量和判题不会太大，可以直接使用我们已经配置好的docker容器，您只需要使用以下命令即可快速构建一个DOJ

    ```bash
    命令被吃掉了
    ```

    请确保您已经安装了docker服务，如果没有安装请先安装docker服务。

    你问我命令呢，镜像还没制作完成，所以往下看吧= =/。

---

## 中规模DOJ搭建

* 对于此类需求，我们建议您使用一台或两台服务器来运行DOJ的服务，此类搭建过程便于后期维护以及个人DIY。下面是在一台服务器上安装DOJ的过程，如果您需要在多台服务器上运行，只需要把不同的部分分开即可。

### Redis安装

* DOJ使用Redis作为缓存数据库，验证码、用户注册等会存储在Redis里面。下面是使用Ubuntu 16.04安装Redis的方法（若无特殊声明，下面均为使用Ubuntu 16.04的执行命令），如果您的服务器是其他类型（CentOS，Windows等），请自行查找相应的Redis安装方式

    ```bash
    sudo apt install redis-server
    ```

    之后请修改`/etc/redis/redis.conf`中的相关配置。

    您可以使用如下命令管理`redis`服务。

    ```bash
    sudo service redis-server start #启动
    sudo service redis-server stop #停止
    sudo service redis-server restart #重启
    ```

### RabbitMQ安装

* DOJ中的Web端和Judge端进行通信的桥梁便是RabbitMQ，当用户提交代码后，会将SID发送至消息队列。以下是RabbitMQ的安装方式。

    ```bash
    sudo apt install rabbitmq-server
    ```

    之后设置一个管理员账户，并添加一个名为`ojvroot`的Virtual host。

### MySQL安装

* DOJ将数据信息存储在MySQL数据库中，以下是MySQL的安装方式

    ```bash
    sudo apt install mysql-server
    ```

    安装之后请进入MySQL中执行以下操作：

    ```bash
    sudo mysql -uroot -proot #分别替换为您的用户名和密码

    source ~/DOJ/onlinejudge.sql #把路径替换为您下载后的onlinejudge.sql路径
    ```

    如果以上成功执行的话，你可以使用图形化数据库连接软件连接您的MySQL，将会看见一个名为`onlinejudge`的数据库并包含若干数据表。

    如果服务器多的话，可以使用专门的数据库存储服务器 (

### Maven安装

* 在安装`Maven`服务之前，请确保您已经安装了JDK以及JRE服务且版本不得低于8。您可以使用如下的方法安装`Maven`。

    ```bash
    sudo apt install maven
    ```

    如果没有安装Java服务可使用下面命令安装

    ```bash
    sudo apt install openjdk-11-jdk
    sudo apt install openjdk-11-jre
    ```

    安装之后，请在`/etc/profile`末尾加上下面几句

    ```bash
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 #请替换为你的javahome路径
    export M2_HOME=/opt/apache-maven-3.6.3 #maven路径
    export M2=$M2_HOME/bin
    export PATH=$M2:$PATH
    ```

    之后请输入如下命令使上述修改生效

    ```bash
    source /etc/profile
    ```

    然后再修改`Maven`的`conf/setting.xml`文件，添加如下xml标签

    ```xml
    <localRepository>/opt/.m2/MavenDir</localRepository>
    ```

    注意，如果已经有了上述标签的话这替换里面的路径即可，里面的路径即您的Maven仓库位置，可随意设置。

### Tomcat安装

* 您可以使用如下的方法安装`Tomcat`。

    ```bash
    sudo apt install tomcat8 #请确保安装版本不低于8
    ```

### Docker安装

* 您可以使用如下的方式安装`Docker`。

    ```bash
    sudo apt install docker.io
    ```

    安装成功之后使用以下命令下载`Judge`端所需的判题镜像。

    ```bash
    sudo docker pull xenny/doj #不推荐 太大了 后续我写个Dockerfile
    ```

### 修改DOJ配置

* 您可以使用IDE或文本编辑器打开并修改下列几个文件中的配置信息

    对于`Web`端，您要修改的有以下几个文件，相应文件内部有额外注释，此处不再声明。

    1. 请修改`web/src/main/resources/redis.properties`中关于`Redis`配置的参数。

    2. 请修改`web/src/main/resources/spring-rabbitmq.xml`中关于`RabbitMQ`配置的参数。

    3. 请修改`web/src/main/resources/dbconfig.propertis`中关于`MySQL`配置的参数

    4. 请修改`web/src/main/mail.properties`中关于发件邮箱配置的参数。

    5. 请修改`web/src/main/webapp/setting.jsp`中的`webUrl`和`judgeUrl`。

    修改完毕之后则可以打包成war文件，然后将本地`Maven`仓库内的jar包上传至服务器的`Maven`仓库中，之后便可部署war包。具体步骤请搜索关键词：SSM项目部署至Linux服务器。

    >P.S. 需要将`Web`部署在根目录，可将部署完成后的目录内文件移动至`tomcat`的`webapps/ROOT`，或修改`tomcat`的`server.xml`文件进行配置。

    完成了上述步骤之后，您的DOJ已经基本搭建完成，网站上除判题之外的功能已经都可以用了，这个时候如果提交代码的话，将会一直处于`Wating`状态，将会在Judge端部署完毕之后自动开始评测。

    对于`Judge`端，您要修改的有以下几个文件，相应文件内部有额外注释，此处不再声明。

    1. 请修改`judge/src/main/resources/application.properties`中相应配置参数。

    可以选择修改`CodeConfig.properties`中的参数。

    上述过程完毕之后请在服务器中创建`CodeConfig.properties`中的数据存储路径。如果您没有修改的话，则使用下列命令创建

    ```bash
    sudo mkdir /var/oj
    sudo mkdir /var/oj/problem
    sudo chown tomcat8:tomcat8 -R /var/oj #如果tomcat版本不为8的话则对应相应的tomcat用户，可在/etc/passwd中查看
    ```

    并且您需要将`tomcat8`用户（可能是`tomcat9`，可在`/etc/passwd`中查看具体用户名）添加至`docker`组，否则无法操作docker进行判题。

    ```bash
    usermod -a -G docker tomcat8
    ```

    做了这些修改之后便可以对`Judge`端进行打包了，同样需要上传本地`Maven`仓库的jar包，部分jar包是相同的，跳过即可。

    以上部署完成之后，您的DOJ便成功的运行在了服务器中。

* 以上部署过程皆可以分开部署至不同的服务器，不同的操作系统

---

## 大规模DOJ搭建

* 技术并不成熟 ( ，这里只提供一些我们使用的配置进行参考，如果有更好的方式欢迎交流。

### 负载均衡

* 我们使用`Nginx`进行负载均衡，为了支撑更高的并发量，还对服务器做了如下修改。

    ```bash
    修改被吃掉了
    ```

    代码呢？还没整理 （

    `nginx.conf`内修改的配置如下

    ```txt
    配置被吃掉了
    ```

    同上 （

### 文件同步

* 我们使用了`unison`+`inofity`的方案，自动监视文件进行同步

    需要同步的文件夹有`Web`端的`media/`文件夹和题目数据文件夹。

    具体步骤可参考`增加评测机`关于文件同步的详细配置。

### Session同步

* 被吃了

### 数据库缓存

* 被吃了

---
