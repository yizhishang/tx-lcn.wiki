编译报对应的class找不到 具体找不到的class为 EnableTransactionManagerServer
我查看jar包以及源码都有这个jar包，这个项目的依赖也没有冲突
但是我把txlcn的版本改成5.0.2.RELEASE 就可以正常运行，编译

编译txlcn项目的jar 的方式为 mvn clean install -Dmaven.test.skip=true
请问还需要什么特殊操作才能生成可以依赖使用的jar包吗

自己的项目springcloud版本为 Greenwich.RELEASE

和IDE工具没有关系，因为我是直接使用 终端命令行编译依然报错，引用也都是引用这个项目的版本1.0.0.RELEASE,jar都是正常拿到的