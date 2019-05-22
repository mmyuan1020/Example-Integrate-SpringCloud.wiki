集成背景：springCloud应用可以调用快开平台的rest服务(目前只实现了一端的调用，比如：springCloud可以通过FeignClient 透明调用 快开提交的rest服务

集成步骤:
1) 准备springCloud服务工程，创建EurekaServer工程，用来提供Eureka注册服务中心
2) 创建服务生产者工程
3) 创建服务消费者工程

启动1工程-->启动2工程-->启动3工程

在浏览器输入：http://localhost:9001/say?name=ccccdfsfdsafdxxx
可以看到输出：
该响应来自于工程my-cloud-consumer --》注册中心--》 testExampleWeb




