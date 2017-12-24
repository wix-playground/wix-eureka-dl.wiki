![Eureka](https://static.wixstatic.com/media/c36976_a77af615bf2f46fd88f53dc20ce985e2~mv2.png/v1/fit/w_320,h_80/eureka.png)
# Eureka DL Engine by Wix Promote
_(An experimental project)_
## RPC Client
### Add a dependency
```xml
<dependency>
    <groupId>com.wixpress.eureka</groupId>
    <artifactId>wix-eureka-dl-api</artifactId>
</dependency>
```
### ERB file
Put in your ERB file the following line:
```xml
<eurekaUrl><%= service_url("com.wixpress.eureka.wix-eureka-dl-engine") %></eurekaUrl>
```
## RPC Services
### [ClassificationService](https://github.com/wix-private/wix-eureka/blob/master/wix-eureka-dl/wix-eureka-dl-api/src/main/scala/com/wix/eureka/dl/service/ClassificationService.scala)
#### RPC client initialization
Init ClassificationService with rpcProxyFactory 
```scala
rpcProxyFactory.builderFor(classOf[ClassificationService])
	.withAbsoluteUrl(eurekaUrl + "/ClassificationService")
	.build()
```
### [PredictionService](https://github.com/wix-private/wix-eureka/blob/master/wix-eureka-dl/wix-eureka-dl-api/src/main/scala/com/wix/eureka/dl/service/PredictionService.scala)
#### RPC client initialization
Init PredictionService with rpcProxyFactory 
```scala
rpcProxyFactory.builderFor(classOf[PredictionService])
	.withAbsoluteUrl(eurekaUrl + "/PredictionService")
	.build()
```
### [CorrelationService](https://github.com/wix-private/wix-eureka/blob/master/wix-eureka-dl/wix-eureka-dl-api/src/main/scala/com/wix/eureka/dl/service/CorrelationService.scala)
#### RPC client initialization
Init CorrelationService with rpcProxyFactory 
```scala
rpcProxyFactory.builderFor(classOf[PredictService])
	.withAbsoluteUrl(eurekaUrl + "/CorrelationService")
	.build()
```