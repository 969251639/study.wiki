Spring 的模型-视图-控制器（MVC）框架是围绕一个 DispatcherServlet 来设计的，这个 Servlet会把请求分发给各个处理器，并支持可配置的处理器映射、视图渲染、本地化、时区与主题渲染等，甚至还能支持文件上传。  
![](https://note.youdao.com/yws/public/resource/e33c65bd998e2553fef01499428487a9/xmlnote/986F6E1F8E0B4519AD6C4BEA41C4D5D9/1405)  
Http 请求 到 DispatcherServlet  
(1) 客户端请求提交到 DispatcherServlet。  
HandlerMapping 寻找处理器  
(2) 由 DispatcherServlet 控制器查询一个或多个 HandlerMapping，找到处理请求的Controller。  
调用处理器 Controller  
(3) DispatcherServlet 将请求提交到 Controller。Controller 调用业务逻辑处理后，返回 ModelAndView  
(4)(5)调用业务处理和返回结果：Controller 调用业务逻辑处理后，返回 ModelAndView。DispatcherServlet 查询 ModelAndView  
(6)(7)处理视图映射并返回模型： DispatcherServlet 查询一个或多个 ViewResoler 视图解析器，找到 ModelAndView 指定的视图。  
ModelAndView 反馈浏览器 HTTP  
(8) Http 响应：视图负责将结果显示到客户端。   
![](https://note.youdao.com/yws/public/resource/e33c65bd998e2553fef01499428487a9/xmlnote/341498CF5567447E93B3E75DDD7B2998/1408)