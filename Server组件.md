![](https://camo.githubusercontent.com/796e6345bfee84ae0ef9d05a15cb5608c18a7aea/68747470733a2f2f6e6f74652e796f7564616f2e636f6d2f7977732f7075626c69632f7265736f757263652f34313065336336373332323761343030316530396235396162396333653138332f786d6c6e6f74652f5745425245534f5552434565636565643365326331656563373065633133633831616339653063393436622f31393836)

从上图可以看到Server是最外围的一个组件，也是Tomcat的最大一个组件，在tomcat内部它的基本实现类是StandardServer（tomcat的所有基础组件的实现类都是以Standard开头，比如StandardService等）  
```
public final class StandardServer extends LifecycleMBeanBase implements Server
```
StandarServer集成了Server，Server接口定义服务基础信息（Server继承了Lifecycle接口，所以它也是一个具有生命周期的组件），下面列出了Server一些比较重要的方法  
```
public interface Server extends Lifecycle {
    //端口号相关
    public int getPort();
    public void setPort(int port);

    //地址相关
    public String getAddress();
    public void setAddress(String address);

    //Catalina相关，Catalina是tomcat用来包装Server操作的一个工具类
    public Catalina getCatalina();
    public void setCatalina(Catalina catalina);

    //端口号相关
    public void addService(Service service);
    public Service findService(String name);
    public Service[] findServices();
    public void removeService(Service service);
}
```

在分析Server之前得先分析Tomcat的启动过程  
