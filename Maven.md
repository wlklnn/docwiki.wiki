## MAVEN

### SNAPSHOT

````
对于版本，如果 Maven 以前下载过指定的版本文件，比如说 data-service:1.0，Maven 将不会再从仓库下载新的可用的 1.0 文件。若要下载更新的代码，data-service 的版本需要升到1.1。
快照的情况下，每次 app-ui 团队构建他们的项目时，Maven 将自动获取最新的快照(data-service:1.0-SNAPSHOT)。
````

### 命令

````
mvn [options] [<goal(s)>] [<phase(s)>]
    mvn clean           清除产生的项目
    mvn validate        验证工程是否正确，所有需要的资源是否可用
    mvn compile         编译源代码 
    mvn test            运行测试
    mvn test-compile    编译测试代码
    mvn package         打包
    mvn verify          运行任何检查，验证包是否有效且达到质量标准
    mvn install         在本地Repository中安装
    mvn site            产生site，Maven创建应用程序的文档
    mvn deploy          上传到私服

    mvn eclipse:eclipse     生成eclipse项目
    mvn idea:idea           生成idea项目
    mvn -Dtest package      只打包不测试
    mvn jar:jar             只打jar包
    mvn test -skipping compile -skipping test-compile       只测试而不编译，也不测试编译
    mvn eclipse:clean       清除eclipse的一些系统设置
    mvn dependency:list     查看当前项目已被解析的依赖
    mvn clean install-U     强制检查更新，由于快照版本的更新策略(一天更新几次、隔段时间更新一次)存在，如果想强制更新就会用到此命令:
    mvn source:jar          源码打包
    mvn source:jar-no-fork      源码打包
````

1. 创建Maven的普通Java项目：
   > mvn archetype:create -DgroupId=packageName -DartifactId=projectName

2. 创建Maven的Web项目：
   > mvn archetype:create -DgroupId=packageName -DartifactId=webappName -DarchetypeArtifactId=maven-archetype-webapp
3. 反向生成 maven 项目的骨架：
   > mvn archetype:generate -DgroupId=otowa.user.dao -DartifactId=user-dao -Dversion=0.01-SNAPSHOT
4. Maven安装jar包到本地仓库
   > cd 目的目录
   > mvn install:install-file -Dfile=jar包的位置 -DgroupId=groupId -DartifactId=artifactId -Dversion=version
   -Dpackaging=jar

### MAVEN依赖包

````
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-batch</artifactId>
</dependency>
````

### scope分类

1. compile：默认值 他表示被依赖项目需要参与当前项目的编译，还有后续的测试，运行周期也参与其中，是一个比较强的依赖。打包的时候通常需要包含进去
2. test：依赖项目仅仅参与测试相关的工作，包括测试代码的编译和执行，不会被打包，例如：junit
3. runtime：表示被依赖项目无需参与项目的编译，不过后期的测试和运行周期需要其参与。与compile相比，跳过了编译而已。例如JDBC驱动，适用运行和测试阶段
4. provided：打包的时候可以不用包进去，别的设施会提供。事实上该依赖理论上可以参与编译，测试，运行等周期。相当于compile，但是打包阶段做了exclude操作
5. system：从参与度来说，和provided相同，不过被依赖项不会从maven仓库下载，而是从本地文件系统拿。需要添加systemPath的属性来定义路径
