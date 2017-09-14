Welcome to the hystrix-example!

With the given project we are trying to implement fallback mechanism and improve project resilience.
### Implementation:
The Project is implemented as a spring-boot project 
* Spring boot : 1.5.4.RELEASE
* spring Cloud: Dalston.RELEASE
### Dependency:  
`<dependency>  `  
    `<groupId>org.springframework.boot</groupId>`  
  `<artifactId>spring-boot-starter-actuator</artifactId>`  
`</dependency>`  
`<dependency>`  
  `<groupId>org.springframework.cloud</groupId>`  
  `<artifactId>spring-cloud-starter-hystrix</artifactId>`  
`</dependency>`  

We require actuator dependency because whenever the command method is executed, actuator would publish the metrics on **http://<APP_HOST>:<APP_PORT>/hystrix.stream**
