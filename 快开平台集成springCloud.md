集成背景：springCloud应用可以调用快开平台的rest服务(目前只实现了一端的调用，比如：springCloud可以通过FeignClient 透明调用 快开提交的rest服务

集成步骤:
1) 准备springCloud服务工程，创建EurekaServer工程，用来提供Eureka注册服务中心
2) 创建服务生产者工程
3) 创建服务消费者工程

启动1工程-->启动2工程-->启动3工程






1) 准备springCloud服务工程，创建EurekaServer工程，用来提供Eureka注册服务中心


1.1) 其中EurekaServerApplication.java代码如下：
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {

        public static void main(String[] args) {
                SpringApplication.run(EurekaServerApplication.class, args);
        }
}
1.2)其中application.properties代码如下：
spring.application.name=spring-cloud-eureka

server.port=8000
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false

eureka.client.serviceUrl.defaultZone=http://localhost:${server.port}/eureka/

1.3)其中，pom.xml文件代码如下:
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>

        <groupId>com.example</groupId>
        <artifactId>my-cloud-eureka-server</artifactId>
        <version>0.0.1-SNAPSHOT</version>
        <packaging>jar</packaging>

        <name>demo</name>
        <description>Demo project for Spring Boot</description>

        <parent>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-parent</artifactId>
                <version>2.0.4.RELEASE</version>
                <relativePath/> <!-- lookup parent from repository -->
        </parent>

        <properties>
                <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
                <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
                <java.version>1.8</java.version>
                <spring-cloud.version>Finchley.SR1</spring-cloud.version>
        </properties>

        <dependencies>
                <dependency>
                        <groupId>org.springframework.boot</groupId>
                        <artifactId>spring-boot-starter-web</artifactId>
                </dependency>
                <dependency>
                        <groupId>org.springframework.cloud</groupId>
                        <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
                </dependency>
                <dependency>
                        <groupId>org.springframework.cloud</groupId>
                        <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
                </dependency>

                <dependency>
                        <groupId>org.springframework.boot</groupId>
                        <artifactId>spring-boot-starter-test</artifactId>
                        <scope>test</scope>
                </dependency>
        </dependencies>

        <dependencyManagement>
                <dependencies>
                        <dependency>
                                <groupId>org.springframework.cloud</groupId>
                                <artifactId>spring-cloud-dependencies</artifactId>
                                <version>${spring-cloud.version}</version>
                                <type>pom</type>
                                <scope>import</scope>
                        </dependency>
                </dependencies>
        </dependencyManagement>

        <build>
                <plugins>
                        <plugin>
                                <groupId>org.springframework.boot</groupId>
                                <artifactId>spring-boot-maven-plugin</artifactId>
                        </plugin>
                </plugins>
        </build>


</project>





2)创建服务生产者工程

2.1) 关键集成类（从官方网站demo里扒下来）
ExampleEurekaGovernatedService.java源码如下:
package org.lsqt.components.springcloud;

import com.google.inject.AbstractModule;
import com.netflix.appinfo.EurekaInstanceConfig;
import com.netflix.appinfo.MyDataCenterInstanceConfig;
import com.netflix.config.DynamicPropertyFactory;
import com.netflix.discovery.guice.EurekaModule;
import com.netflix.governator.InjectorBuilder;
import com.netflix.governator.LifecycleInjector;

/**
 * Sample Eureka service that registers with Eureka to receive and process requests, using EurekaModule.
 */
public class ExampleEurekaGovernatedService {

    static class ExampleServiceModule extends AbstractModule {
        @Override
        protected void configure() {
            bind(ExampleServiceBase.class).asEagerSingleton();
        }
    }

    private static LifecycleInjector init() throws Exception {
        System.out.println("Creating injector for Example Service");

        LifecycleInjector injector = InjectorBuilder
                .fromModules(new EurekaModule(), new ExampleServiceModule())
                .overrideWith(new AbstractModule() {
                    @Override
                    protected void configure() {
                        DynamicPropertyFactory configInstance = com.netflix.config.DynamicPropertyFactory.getInstance();
                        bind(DynamicPropertyFactory.class).toInstance(configInstance);
                        // the default impl of EurekaInstanceConfig is CloudInstanceConfig, which we only want in an AWS
                        // environment. Here we override that by binding MyDataCenterInstanceConfig to EurekaInstanceConfig.
                        bind(EurekaInstanceConfig.class).to(MyDataCenterInstanceConfig.class);

                        // (DiscoveryClient optional bindings) bind the optional event bus
                        // bind(EventBus.class).to(EventBusImpl.class).in(Scopes.SINGLETON);
                    }
                })
                .createInjector();

        System.out.println("Done creating the injector");
        return injector;
    }

    public static void main(String[] args) throws Exception {
        LifecycleInjector injector = null;
        try {
            injector = init();
            injector.awaitTermination();
        } catch (Exception e) {
            System.out.println("Error starting the sample service: " + e);
            e.printStackTrace();
        } finally {
            if (injector != null) {
                injector.close();
            }
        }
    }

}
ExampleEurekaService.java源码如下：
/*
 * Copyright 2012 Netflix, Inc.
 *
 *    Licensed under the Apache License, Version 2.0 (the "License");
 *    you may not use this file except in compliance with the License.
 *    You may obtain a copy of the License at
 *
 *        http://www.apache.org/licenses/LICENSE-2.0
 *
 *    Unless required by applicable law or agreed to in writing, software
 *    distributed under the License is distributed on an "AS IS" BASIS,
 *    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 *    See the License for the specific language governing permissions and
 *    limitations under the License.
 */

package org.lsqt.components.springcloud;

import com.netflix.appinfo.EurekaInstanceConfig;
import com.netflix.appinfo.InstanceInfo;
import com.netflix.appinfo.providers.EurekaConfigBasedInstanceInfoProvider;
import com.netflix.discovery.DiscoveryClient;
import com.netflix.discovery.EurekaClient;

import com.netflix.appinfo.ApplicationInfoManager;
import com.netflix.appinfo.MyDataCenterInstanceConfig;
import com.netflix.config.DynamicPropertyFactory;
import com.netflix.discovery.DefaultEurekaClientConfig;
import com.netflix.discovery.EurekaClientConfig;

/**
 * Sample Eureka service that registers with Eureka to receive and process requests.
 * This example just receives one request and exits once it receives the request after processing it.
 *
 */
public class ExampleEurekaService {

    private static ApplicationInfoManager applicationInfoManager;
    private static EurekaClient eurekaClient;

    public static synchronized ApplicationInfoManager initializeApplicationInfoManager(EurekaInstanceConfig instanceConfig) {
        if (applicationInfoManager == null) {
            InstanceInfo instanceInfo = new EurekaConfigBasedInstanceInfoProvider(instanceConfig).get();
            applicationInfoManager = new ApplicationInfoManager(instanceConfig, instanceInfo);
        }

        return applicationInfoManager;
    }

    public static synchronized EurekaClient initializeEurekaClient(ApplicationInfoManager applicationInfoManager, EurekaClientConfig clientConfig) {
        if (eurekaClient == null) {
            eurekaClient = new DiscoveryClient(applicationInfoManager, clientConfig);
        }

        return eurekaClient;
    }


    public static void main(String[] args) throws Exception {

        DynamicPropertyFactory configInstance = com.netflix.config.DynamicPropertyFactory.getInstance();
        ApplicationInfoManager applicationInfoManager = initializeApplicationInfoManager(new MyDataCenterInstanceConfig()); //这里改成 自定义的获取IP地址的数据中心
        EurekaClient eurekaClient = initializeEurekaClient(applicationInfoManager, new DefaultEurekaClientConfig());

        ExampleServiceBase exampleServiceBase = new ExampleServiceBase(applicationInfoManager, eurekaClient, configInstance,null);
       
        exampleServiceBase.start();
        exampleServiceBase.stop();// the stop calls shutdown on eurekaClient
    }
    
    
}

ExampleServiceBase.java源码如下:
package org.lsqt.components.springcloud;

import com.alibaba.fastjson.JSON;
import com.netflix.appinfo.ApplicationInfoManager;
import com.netflix.appinfo.InstanceInfo;
import com.netflix.config.DynamicPropertyFactory;
import com.netflix.discovery.EurekaClient;

import javax.annotation.PostConstruct;
import javax.annotation.PreDestroy;
import javax.inject.Inject;
import javax.inject.Singleton;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintStream;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.Date;
import javax.servlet.Filter;
/**
 * An example service (that can be initialized in a variety of ways) that registers with eureka
 * and listens for REST calls on port 8001.
 */
@Singleton
public class ExampleServiceBase {

    private final ApplicationInfoManager applicationInfoManager;
    private final EurekaClient eurekaClient;
    private final DynamicPropertyFactory configInstance;

    private final Filter filter;
    
    @Inject
    public ExampleServiceBase(ApplicationInfoManager applicationInfoManager,
                              EurekaClient eurekaClient,
                              DynamicPropertyFactory configInstance,Filter filter) {
        this.applicationInfoManager = applicationInfoManager;
        this.eurekaClient = eurekaClient;
        this.configInstance = configInstance;
        this.filter = filter;
    }

    @PostConstruct
    public void start() {
        // A good practice is to register as STARTING and only change status to UP
        // after the service is ready to receive traffic
        System.out.println("Registering service to eureka with STARTING status");
        applicationInfoManager.setInstanceStatus(InstanceInfo.InstanceStatus.STARTING);

        System.out.println("Simulating service initialization by sleeping for 2 seconds...");
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            // Nothing
        }

        // Now we change our status to UP
        System.out.println("Done sleeping, now changing status to UP");
        applicationInfoManager.setInstanceStatus(InstanceInfo.InstanceStatus.UP);
        waitForRegistrationWithEureka(eurekaClient);
        System.out.println("Service started and ready to process requests..");
        
/*
        try {
            int myServingPort = applicationInfoManager.getInfo().getPort();  // read from my registered info
            ServerSocket serverSocket = new ServerSocket(myServingPort);
            final Socket s = serverSocket.accept();
            System.out.println("Client got connected... processing request from the client");
            processRequest(s);

        } catch (IOException e) {
            e.printStackTrace();
        }
*/
        System.out.println("模拟服务正在工作 ，处理" + 5 + " 秒...");
        try {
            Thread.sleep(5 * 1000);
        } catch (InterruptedException e) {
            // Nothing
        }
    }

    @PreDestroy
    public void stop() {
        if (eurekaClient != null) {
            System.out.println("Shutting down server. Demo over.");
            eurekaClient.shutdown();
        }
    }
    com.netflix.config.DynamicPropertyFactory tt;
    private void waitForRegistrationWithEureka(EurekaClient eurekaClient) {
        // my vip address to listen on
        String vipAddress = configInstance.getStringProperty("eureka.vipAddress", "o2o").get();
        InstanceInfo nextServerInfo = null;
        while (nextServerInfo == null) {
            try {
                nextServerInfo = eurekaClient.getNextServerFromEureka(vipAddress, false);
               
                System.out.println(JSON.toJSONString(nextServerInfo, true));
            } catch (Throwable e) {
                System.out.println("Waiting ... verifying service registration with eureka ...");
                
                try {
                    Thread.sleep(5000);
                } catch (InterruptedException e1) {
                    e1.printStackTrace();
                }
            }
        }
    }

    private void processRequest(final Socket s) {
        try {
            BufferedReader rd = new BufferedReader(new InputStreamReader(s.getInputStream()));
            String line = rd.readLine();
            if (line != null) {
                System.out.println("Received a request from the example client: " + line);
            }
            String response = line;
            System.out.println("Sending the response to the client: " + response);

            PrintStream out = new PrintStream(s.getOutputStream());
            out.println(response);

        } catch (Throwable e) {
            System.err.println("Error processing requests");
        } finally {
            if (s != null) {
                try {
                    s.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
    }
}

MyInstanceConfig.java源码如下:
package org.lsqt.components.springcloud;

import com.netflix.appinfo.MyDataCenterInstanceConfig;
import java.net.InetAddress;
import java.net.UnknownHostException;

/**
 * Created by kowalski on 2017/5/25
 */
import java.io.IOException;
import java.net.Inet4Address;
import java.net.InetAddress;
import java.net.NetworkInterface;
import java.net.UnknownHostException;
import java.util.Enumeration;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import com.netflix.appinfo.MyDataCenterInstanceConfig;

/**
 * @ClassName: MyInstanceConfig
 * @Description:  
 * @author SuXun
 * @date 2018年3月7日 上午9:33:31
 */
public class MyInstanceConfig extends MyDataCenterInstanceConfig {
    private static final Logger LOG = LoggerFactory.getLogger(MyInstanceConfig.class); 
    @Override
    public String getHostName(boolean refresh) {

        try {
              InetAddress result =findFirstNonLoopbackAddress();//.getHostAddress();
              
              return result.getHostName();
        } catch (Exception e) {
            return super.getHostName(refresh);
        }
    }
    
    public InetAddress findFirstNonLoopbackAddress() {
        InetAddress result = null;
        try {
            int lowest = Integer.MAX_VALUE;
            for (Enumeration<NetworkInterface> nics = NetworkInterface.getNetworkInterfaces(); nics.hasMoreElements();) {
                NetworkInterface ifc = nics.nextElement();
                if (ifc.isUp()) {
                    LOG.trace("Testing interface: " + ifc.getDisplayName());
                    if (ifc.getIndex() < lowest || result == null) {
                        lowest = ifc.getIndex();
                    }
                    else if (result != null) {
                        continue;
                    }

                    // @formatter:off
                        for (Enumeration<InetAddress> addrs = ifc
                                .getInetAddresses(); addrs.hasMoreElements();) {
                            InetAddress address = addrs.nextElement();
                            if (address instanceof Inet4Address && !address.isLoopbackAddress()) {
                                LOG.trace("Found non-loopback interface: "  + ifc.getDisplayName());
                                result = address;
                            }
                        }
                    // @formatter:on
                }
            }
        }
        catch (IOException ex) {
            LOG.error("Cannot get first non-loopback address", ex);
        }

        if (result != null) {
            return result;
        }

        try {
            return InetAddress.getLocalHost();
        }
        catch (UnknownHostException e) {
            LOG.warn("Unable to retrieve localhost");
        }

        return null;
    }
}

启动类源码如下（使用的是内嵌的jetty服务器）
package web;

import java.util.EnumMap;
import java.util.EnumSet;
import java.util.EventListener;

import javax.servlet.DispatcherType;

import org.eclipse.jetty.server.Server;
import org.eclipse.jetty.servlet.ServletContextHandler;
import org.eclipse.jetty.util.component.LifeCycle;
import org.eclipse.jetty.webapp.WebAppContext;

public class JettyMain {
        public static void main(String[] args) throws Exception {
            long start = System.currentTimeMillis();
                Server server = new Server(8088);
                //WebAppContext webappHandler = new WebAppContext("src/main/webapp", "/");
                
                //webappHandler.addBean(new JspStarter(webappHandler)); 
                //WebAppContext webappHandler = new WebAppContext();
                //webappHandler.setContextPath("/");
                 
                
                //webappHandler.setResourceBase("./");
                //webappHandler.addServlet(MyServlet.class, "*."); 	
                
                ServletContextHandler hd = new ServletContextHandler(ServletContextHandler.SESSIONS);
                
                //EnumSet<DispatcherType>  es = EnumSet.allOf(DispatcherType.class);
                hd.addFilter(MyFilter.class, "/*",null);
                hd.addServlet(MyServlet.class, "/*");
                
 
                
        
         
                //hd.addServlet(MyServlet.class, "/");
                
                server.setHandler(hd);
                server.start();
                long end = System.currentTimeMillis();
                System.out.println("jetty+webapp startup cost->"+(end-start)+"(ms)");
                server.join();
                server.stop();
                
                
        }
}


本例使用过滤器处理请求（没有用到servlet，因为快开平台框架是使用过滤器来处理请求）
package web;

import java.io.IOException;
import java.io.InputStream;
import java.io.PrintWriter;

import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.http.HttpServletRequest;

import org.apache.commons.io.IOUtils;
import org.lsqt.components.springcloud.ExampleEurekaService;
import org.lsqt.components.springcloud.ExampleServiceBase;
import org.lsqt.components.springcloud.MyInstanceConfig;

import com.netflix.appinfo.ApplicationInfoManager;
import com.netflix.appinfo.MyDataCenterInstanceConfig;
import com.netflix.config.DynamicPropertyFactory;
import com.netflix.discovery.DefaultEurekaClientConfig;
import com.netflix.discovery.EurekaClient;


public class MyFilter implements Filter{
        ExampleServiceBase exampleServiceBase ;
        public void init(FilterConfig filterConfig) throws ServletException {
        DynamicPropertyFactory configInstance = com.netflix.config.DynamicPropertyFactory.getInstance();
        ApplicationInfoManager applicationInfoManager = ExampleEurekaService.initializeApplicationInfoManager(new MyDataCenterInstanceConfig());
        EurekaClient eurekaClient = ExampleEurekaService.initializeEurekaClient(applicationInfoManager, new DefaultEurekaClientConfig());

        exampleServiceBase = new ExampleServiceBase(applicationInfoManager, eurekaClient, configInstance,this);
       
        exampleServiceBase.start();
      //  exampleServiceBase.stop();// the stop calls shutdown on eurekaClient
                System.out.println("MyFilterxxxxxxxxxxx");
        }

        public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
                        throws IOException, ServletException {

                HttpServletRequest req = (HttpServletRequest) request;
                InputStream is = req.getInputStream();

                java.util.Enumeration<String> et = req.getParameterNames();
                while (et.hasMoreElements()) {
                        System.out.println("请求参数:" + et.nextElement());
                }

                String util = IOUtils.toString(is, "utf-8");
                System.out.println(util);

                response.setCharacterEncoding("utf-8");
                PrintWriter p = response.getWriter();
                p.println("获取的请求参数:" + request.getParameter("name")+"<br/>Stream值：" + util);
                p.flush();
                
        }

        public void destroy() {
                exampleServiceBase.stop();
        }
}

重点配置文件，如下（注意标红配置）

源代码如下：
eureka.region=default
eureka.name=o2oProjectServer
eureka.vipAddress=o2oProjectServer
#This must config tomcat/jetty http port!!!
eureka.port=8088
eureka.preferSameZone=true
eureka.shouldUseDns=false
eureka.us-east-1.availabilityZones=default
eureka.serviceUrl.default=http://localhost:8000/eureka/
eureka.decoderName=JacksonJson

工程的pom.xml文件代码如下：
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>lsqt.org</groupId>
  <artifactId>testExampleWeb</artifactId>
  <packaging>war</packaging>
  <version>0.0.1-SNAPSHOT</version>
  <url>http://maven.apache.org</url>
  	<properties>
                <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
                <spring>5.0.8.RELEASE</spring>
        </properties>
  <dependencies>
  
 <!-- https://mvnrepository.com/artifact/commons-io/commons-io -->
<dependency>
    <groupId>commons-io</groupId>
    <artifactId>commons-io</artifactId>
    <version>2.6</version>
</dependency>
 
  
     <dependency>
         <groupId>log4j</groupId>
         <artifactId>log4j</artifactId>
         <version>1.2.16</version>
     </dependency>
     
     <dependency>
                <groupId>org.slf4j</groupId>
            <artifactId>slf4j-log4j12</artifactId>
            <version>1.7.25</version>
     </dependency>
            
                 
 
            
                <dependency>
                        <groupId>org.slf4j</groupId>
                        <artifactId>slf4j-api</artifactId>
                        <version>1.7.7</version>
                </dependency>
          
          <dependency>
                        <groupId>org.eclipse.jetty.aggregate</groupId>
                        <artifactId>jetty-all-server</artifactId>
                        <version>8.1.19.v20160209</version>
                        <!--<scope>provided</scope>-->
                </dependency>

                <dependency>
                        <groupId>org.mortbay.jetty</groupId>
                        <artifactId>jsp-2.1-glassfish</artifactId>
                        <version>9.1.1.B60.25.p2</version>
                        <!--<scope>provided</scope>-->
                </dependency>
   
                <dependency>
                        <groupId>com.alibaba</groupId>
                        <artifactId>fastjson</artifactId>
                        <version>1.2.29</version>
                </dependency>
                   
                <dependency>
                        <groupId>junit</groupId>
                        <artifactId>junit</artifactId>
                        <version>4.12</version>
                </dependency>
                 
                
                <!-- 项目服务注册到eureka使用 begin: -->
                <dependency>
                    <groupId>com.netflix.eureka</groupId>
                    <artifactId>eureka-client</artifactId>
                    <version>1.9.8</version>
                </dependency>
                <!-- 项目服务注册到eureka使用 end!! -->

                <dependency>
                    <groupId>com.netflix.governator</groupId>
                    <artifactId>governator</artifactId>
                    <version>1.17.4</version>
                </dependency>


  </dependencies>
  
<build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                	<compilerArgument>-parameters</compilerArgument>
                	<encoding>UTF-8</encoding>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>



 <repositories>
        <repository>
                <!-- Maven 自带的中央仓库使用的Id为central 如果其他的仓库声明也是用该Id 就会覆盖中央仓库的配置 --> 
                <id>mvnrepository</id>
                <name>mvnrepository</name>
                <url>http://clojars.org/repo/</url>
                <layout>default</layout>
                <releases>
                        <enabled>true</enabled>
                </releases>
                <snapshots>
                        <enabled>false</enabled>
                </snapshots>
        </repository>
</repositories>
</project>


3) 创建服务消费者工程

3.1)创建controller，源码如下：
package com.example.controller;

import java.util.Map;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.client.ServiceInstance;
import org.springframework.cloud.client.loadbalancer.LoadBalancerAutoConfiguration;
import org.springframework.cloud.client.loadbalancer.LoadBalancerClient;
import org.springframework.cloud.netflix.ribbon.RibbonClientConfiguration;
import org.springframework.cloud.netflix.ribbon.RibbonLoadBalancerClient;
import org.springframework.cloud.netflix.ribbon.SpringClientFactory;
import org.springframework.cloud.netflix.ribbon.eureka.DomainExtractingServerList;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.context.annotation.Bean;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import com.netflix.client.config.IClientConfig;
import com.netflix.config.ChainedDynamicProperty;
import com.netflix.loadbalancer.DynamicServerListLoadBalancer;
import com.netflix.loadbalancer.ILoadBalancer;
import com.netflix.loadbalancer.Server;
import com.netflix.loadbalancer.ZoneAwareLoadBalancer;
import com.netflix.niws.loadbalancer.DiscoveryEnabledNIWSServerList;

import feign.RequestLine;

@RestController
public class ConsumerController {
        /*
        @Autowired HelloRemote helloRemote;
        
        @RequestMapping("/hello")
        public String hello(@RequestParam String name) {
                org.springframework.http.converter.ByteArrayHttpMessageConverter t;
                org.springframework.http.converter.StringHttpMessageConverter t1;
                org.springframework.cloud.netflix.ribbon.eureka.DomainExtractingServerList t2;
                com.netflix.config. ChainedDynamicProperty t3;
                LoadBalancerAutoConfiguration t4; 
                RibbonClientConfiguration t5;
                ZoneAwareLoadBalancer t6;
                ChainedDynamicProperty t7;
        //	feign.SynchronousMethodHandler ttt;
                org.springframework.cloud.openfeign.support.SpringMvcContract ttt;
                System.out.println("consumer: ==========================================>  "+name);
                return helloRemote.hello(name.toUpperCase());
        }
        
        @RequestMapping("/getUserMap2")
        @ResponseBody
        public  Map<String,Object> getUserMap() {
                return helloRemote.getUserMap();
        }

           @Autowired
           private LoadBalancerClient loadBalancerClient;
        
        */
        
        
        @Autowired ExamplePlatform examplePlatform;
        @RequestMapping("/say")
        public String say(@RequestParam  String name) {
                org.springframework.cloud.netflix.ribbon.RibbonLoadBalancerClient tt;
                //ServiceInstance instance = this.loadBalancerClient.choose("o2oProjectServer");
                //System.out.println("111: " + instance.getServiceId() + ": " + instance.getHost() + ": " + instance.getPort());
                 return examplePlatform.say(name);
        }
        
        
        public static class  MyBalancerConfig {
                //@Autowired IClientConfig clientConfig;
                //@Bean
                public ILoadBalancer rinbbonBalancer() {
                        LoadBalancerAutoConfiguration t1;
                        SpringClientFactory t2;
                        org.springframework.cloud.netflix.ribbon.eureka.DomainExtractingServerList t3;
                        
                        DynamicServerListLoadBalancer<Server> b = new ZoneAwareLoadBalancer<>();
                        
                        DiscoveryEnabledNIWSServerList t4;
                        
                        
                        
                        Server ser=new Server("o2oProjectServer");
                        ser.setHost("localhost");
                        
                        ser.setPort(8088);
                        //ser.setSchemea("http");
                        //ser.setZone("defalut");
                                        
                        b.addServer(ser);;
                        return b;
                }
        }
}

/*
@FeignClient(name= "spring-cloud-producer")
interface HelloRemote {
    @RequestMapping("/hello")
    String hello(@RequestParam(value = "name") String name);
    
    @RequestMapping(value = "/getUserMap")
    Map<String,Object> getUserMap();
}

*/





@FeignClient(name= "o2oProjectServer")
interface ExamplePlatform {
    @RequestMapping(value = "/say")
    String say(@RequestParam String name);
}











3.2)创建应用启动类，源码如下：
package com.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
import org.springframework.cloud.netflix.ribbon.RibbonClient;
import org.springframework.cloud.openfeign.EnableFeignClients;

import com.example.controller.ConsumerController;

@SpringBootApplication
@EnableDiscoveryClient
@EnableFeignClients
//@RibbonClient(name="ribbonClient",configuration=ConsumerController.MyBalancerConfig.class)
public class ConsumerApplication {

        public static void main(String[] args) {org.springframework.boot.actuate.endpoint.web.ServletEndpointRegistrar tt;
        org.springframework.beans.factory.support.DefaultListableBeanFactory t2;
                SpringApplication.run(ConsumerApplication.class, args);
        }
}
3.3) 应用配置文件，源码如下：


application.properties文件源码如下：
spring.application.name=spring-cloud-consumer
server.port=9001
eureka.client.serviceUrl.defaultZone=http://localhost:8000/eureka/


eureka.instance.prefer-ip-address=true
#ribbo
#eureka.vipAddress=o2o
#o2oProjectServer.ribbon.listofServers=localhost:8088
在浏览器输入：http://localhost:9001/say?name=ccccdfsfdsafdxxx
可以看到输出：


该响应来自于工程my-cloud-consumer --》注册中心--》 testExampleWeb





