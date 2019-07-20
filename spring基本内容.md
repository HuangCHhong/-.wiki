## pom.xml
[配置详解](https://blog.csdn.net/qq_33363618/article/details/79438044)

 - 项目的标识：
 	- modelVersion：模型版本（maven2唯一支持4.0.0）
 	- groupId：组织唯一标识，配置时路径也由此生成
 	- artifactId：本项目的唯一Id(一个group下面可能有多个项目)
 	- version：本项目目前所处的版本
 	- packaging：打包机制（默认生成jar包）
 - dependencies定义本项目所需的依赖
 	- 通过groupId,artifactId和version三个坐标唯一标识依赖
 	- scope（该依赖的使用范围）：compile（编译范围）、provided（已提供范围）、runtime（运行时范围）、test（测试范围）、system（系统范围）
 	- exclusion：可用于屏蔽依赖版本
 - properties：为Pom定义一些常量，在Pom中的其他地方可以直接引用

 
## application.propertities
 - 完成各种插件的基本配置
	 - tomacat 端口号
	 - MySql IP、Port、UserName、Password

## bean文件的作用
   - Java面向对象，对象有方法和属性，那么就需要对象实例来调用方法和属性（即实例化）；
   - 凡是子类及带有方法或属性的类都要加上注册Bean到Spring IoC的注解；
   - 注解分为两类，使用Bean和注册Bean：
	  - 使用Bean，即是把已经在xml文件中配置好的Bean拿来用，完成属性、方法的组装；比如@Autowired , @Resource，可以通过byTYPE（@Autowired）、byNAME（@Resource）的方式获取Bean；
	  - 注册Bean,@Component , @Repository , @ Controller , @Service , @Configration这些注解都是把你要实例化的对象转化成一个Bean，放在IoC容器中，等你要用的时候，它会和上面的@Autowired , @Resource配合到一起，把对象、属性、方法完美组装。


## spring标签
 [参考链接](https://blog.csdn.net/u010648555/article/details/76299467)

  - 注解类介绍
	- Component：普通的spring bean类（将普通的project实例化到spring容器中，相当于配置文件的<bean id=""class=""/>）
	- Repository：标注一个DAO组件（实现dao）
	- Service：标注一个业务逻辑组件类（注入dao）
	- Controller：标注一个控制器组件类(注入服务)
- spring mvc常用模块注解
	-  Controller：作为与前端交互的控制层组件（Jsp）
	-  RequestMapping：将url映射到整个处理类或者特定的处理方法。
		- RequestParam：将请求的参数绑定在方法的参数中；
		- PathVariable：将修饰的方法参数变为可供使用使用的uri变量；
		- ResponseBody：将返回类型直接输入到HTTP response body中；
		- RestController：相当于RequestMapping+ResponseBody；
## mvn--target文件夹
 - 包含的内容：
 	- 编译生成的class文件
 	- 需要的依赖
 - 作用：
 	- 将代码进行编译打包
