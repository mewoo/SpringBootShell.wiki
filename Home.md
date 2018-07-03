Welcome to the SpringBootShell wiki!

SpringBoot와 Shell이 통합된 SpringBoot Shell을 사용하여 간단한 쉘 어플리케이션을 만들어본다.

먼저 <https://start.spring.io/>에서 Spring Shell Dependency가 포함된 프로젝트를 다운받는다.
혹은 기본 Spring Boot 프로젝트에서 pom.xml에 아래의 Dependency 정보를 추가해도 된다.
* Spring Shell Dependency 
```
    <dependency>
        <groupId>org.springframework.shell</groupId>
        <artifactId>spring-shell-starter</artifactId>
        <version>2.0.0.RELEASE</version>
    </dependency>
```

