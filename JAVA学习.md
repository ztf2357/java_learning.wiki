Welcome to the java_learning wiki!
## 2017-10-12 学习进度更新 ##
1. [代码](https://github.com/ztf2357/java_learning/tree/master/week5/src)
2. 参考网址
    1. [Bean Validation](http://a52071453.iteye.com/blog/2231929)； [Hibernate Validation版本问题](https://howtodoinjava.com/spring/spring-mvc/solved-java-lang-noclassdeffounderror-could-not-initialize-class-org-hibernate-validator-engine-configurationimpl/)
    2. [Mybatis错误](http://blog.csdn.net/zengdeqing2012/article/details/46340357);
[Mybatis中LIKE](https://my.oschina.net/wangwang110/blog/360844)；[mybatis DEMO](http://blog.csdn.net/kangsenkangsen/article/details/51236279)
    3. [springboot Request](http://blog.csdn.net/u010399316/article/details/52913299)

## 2017-09-30 学习进度更新 ## 
1. [代码](https://github.com/ztf2357/java_learning/tree/master/week4/src/main/java/com/beyondhost/week4)
2. 参考
    1. [builder模式](http://www.jb51.net/article/113131.htm)
    2. [lombok](http://blog.csdn.net/victor_cindy1/article/details/72772841)

## 2017-09-23 学习进展更新 ##
1. [Gradle教程](https://gradle.org/install/#manually)
2. [执行结果](https://github.com/ztf2357/java_learning/blob/master/week3/src/main/java/com/beyondhost/week3/Week3Output.txt)

### 出现的问题 ###
开始时使用gretty插件出现以下错误
Exception in thread "main" java.lang.NoClassDefFoundError: Lorg/eclipse/jetty/server/session/HashSessionManager; 
后面换成springboot内置插件后解决

#### Gradle 内嵌容器代码 ####
     
`ext['jetty.version'] = '9.4.5.v20170502'`    
`compile('org.springframework.boot:spring-boot-starter-web')`    
`{`    
     `exclude module:'spring-boot-starter-tomcat'`    
`}`    


## 2017-9-17 学习进展更新 ##
1. [代码](https://github.com/ztf2357/java_learning/blob/master/week2/src/main/SequenceNumber.java)
2. 执行时间 _224ms_
3. [执行结果](https://github.com/ztf2357/java_learning/blob/master/week2/src/main/SequenceNumberOutput.txt)

***

## 2017-9-11 学习进展更新 ##
### 进度 ###
安装环境
1. IntelliJ 2017 Untimate
[激活](http://blog.csdn.net/zhangwenwu2/article/details/54948959)
2. virtual box
3. source tree
4. centos [安装教程](http://www.linuxidc.com/Linux/2016-09/135593.htm)

### 遇到的问题 ###
* virtualbox 安装 centos，如果安装64位需要去BIOS，Config中开启虚拟化,注意开启后电脑关闭一小段时间再重启，保证设置生效。
* sourcetree 安装需要注册，解决方案：[免登录跳过初始设置](http://www.cnblogs.com/leohe/p/6726120.html)