**1.  Spring Bean  作用域**  
Spring 3 中为 Bean 定义了 5 中作用域，分别为 singleton（单例）、prototype（原型）、request、session 和 global session，5 种作用域说明如下：  

1.  singleton：单例模式 （多线程下不安全），Spring IoC 容器中只会存在一个共享的 Bean 实例，无论有多少个Bean 引用它，始终指向同一对象。该模式在多线程下是不安全的。Singleton 作用域是Spring 中的缺省作用域，也可以显示的将 Bean 定义为 singleton 模式，配置为：  
<bean id="userDao" class="com.ioc.UserDaoImpl" scope="singleton"/>  

2.  prototype:原型模式(每次使用时创建)，每次通过 Spring 容器获取 prototype 定义的 bean 时，容器都将创建一个新的 Bean 实例，每个 Bean 实例都有自己的属性和状态，而 singleton 全局只有一个对象。根据经验，对有状态的bean使用prototype作用域，而对无状态的bean使用singleton作用域。    

3.  request(一次 request 一个实例)：在一次 Http 请求中，容器会返回该 Bean 的同一实例。而对不同的 Http 请求则会产生新的 Bean，而且该 bean 仅在当前 Http Request 内有效,当前 Http 请求结束，该 bean实例也将会被销毁。   
<bean id="loginAction" class="com.cnblogs.Login" scope="request"/>   

4.  session：在一次 Http Session 中，容器会返回该 Bean 的同一实例。而对不同的 Session 请求则会创建新的实例，该 bean 实例仅在当前 Session 内有效。同 Http 请求相同，每一次session 请求创建新的实例，而不同的实例之间不共享属性，且实例仅在自己的 session 请求内有效，请求结束，则实例将被销毁。   
<bean id="userPreference" class="com.ioc.UserPreference" scope="session"/>     

5.  global Session：在一个全局的 Http Session 中，容器会返回该 Bean 的同一个实例，仅在使用 portlet context 时有效。

**2.  Spring Bean  生命周期**
实例化  
1.  实例化一个 Bean，也就是我们常说的 new。IOC 依赖注入  
2.  按照 Spring 上下文对实例化的 Bean 进行配置，也就是 IOC 注入。setBeanName 实现  
3.  如果这个 Bean 已经实现了 BeanNameAware 接口，会调用它实现的 setBeanName(String)方法，此处传递的就是 Spring 配置文件中 Bean 的 id 值BeanFactoryAware 实现  
4.  如果这个 Bean 已经实现了 BeanFactoryAware 接口，会调用它实现的 setBeanFactory，setBeanFactory(BeanFactory)传递的是 Spring 工厂自身（可以用这个方式来获取其它 Bean，只需在 Spring 配置文件中配置一个普通的 Bean 就可以）。  
5.  如果这个 Bean 已经实现了 ApplicationContextAware 接口，会调用setApplicationContext(ApplicationContext)方法，传入 Spring 上下文（同样这个方式也可以实现步骤 4 的内容，但比 4 更好，因为 ApplicationContext 是 BeanFactory 的子接口，有更多的实现方法）  
6. postProcessBeforeInitialization 接口实现 - 初始化预处理, 如果这个 Bean 关联了BeanPostProcessor 接口，将会调用postProcessBeforeInitialization(Object obj, String s)方法，BeanPostProcessor 经常被用作是 Bean 内容的更改，并且由于这个是在 Bean 初始化结束时调用那个的方法，也可以被应用于内存或缓存技术。  
7.  init-method, 如果 Bean 在 Spring 配置文件中配置了 init-method 属性会自动调用其配置的初始化方法。  
8.  postProcessAfterInitialization, 如果这个 Bean 关联了 BeanPostProcessor 接口，将会调用postProcessAfterInitialization(Object obj, String s)方法。  
注：以上工作完成以后就可以应用这个 Bean 了，那这个 Bean 是一个 Singleton 的，所以一般情况下我们调用同一个 id 的 Bean 会是在内容地址相同的实例，当然在 Spring 配置文件中也可以配置非 Singleton。  
9.  Destroy 过期自动 清理阶段, 当 Bean 不再需要时，会经过清理阶段，如果 Bean 实现了DisposableBean 这个接口，会调用那个其实现的 destroy()方法；  
10. destroy-method 自配置清理, 最后，如果这个 Bean 的 Spring 配置中配置了 destroy-method 属性，会自动调用其配置的销毁方法。  
![](https://note.youdao.com/yws/public/resource/bd9a1cd2cb8c5a9530e999989503fa1e/xmlnote/D110C793838F4B3F99FDF30F866C1135/1389)  
11. bean 标签有两个重要的属性（init-method 和 destroy-method）。用它们你可以自己定制初始化和注销方法。它们也有相应的注解（@PostConstruct 和@PreDestroy）。  
<bean id="" class="" init-method="初始化方法" destroy-method="销毁方法">
