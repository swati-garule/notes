# Introduction to Spring Boot

## Introduction to Spring Boot

[Back to handbook](https://learncodewithdurgesh.com/tutorials/spring-boot-tutorials)

## **What is Spring Boot?**

**Spring Boot** is a **Java-based framework** that helps developers create **production-ready applications quickly** without worrying about complex configurations.

It simplifies the Spring Framework by providing:

* Pre-configured setups
* Built-in tools
* Auto-configuration
* Embedded servers

**In simple words:**

> Spring = powerful but complex toolbox
>
> Spring Boot = smart assistant that picks the right tools and sets them up for you

With Spring Boot, you can focus on writing your **business logic** instead of spending hours on setup.

#### Simple Definition <a href="#simple-definition" id="simple-definition"></a>

Spring Boot is a tool that helps **Java developers** create applications **fast**, **easily**, and **without complicated setup**.

It comes with:

* Built-in configurations
* Starter dependencies
* Embedded server support

**In short:**

> Spring Boot = Less Setup + Less Code + Faster Development

***

### Real-World Analogy <a href="#real-world-analogy" id="real-world-analogy"></a>

Imagine you want to build a **Student Management System**.

#### **Traditional Spring** <a href="#traditional-spring" id="traditional-spring"></a>

You have to set up everything manually:

* Configure **Tomcat Server**
* Configure **DispatcherServlet**
* Add **Spring MVC Jars manually**
* Configure **ViewResolvers**
* Set up **DataSource**
* Configure **Jackson JSON parser**
* Write long **XML configuration files**

This process takes **hours or days**, especially for beginners.

#### **Spring Boot** <a href="#spring-boot" id="spring-boot"></a>

Spring Boot handles all setup automatically:

1. Add dependency → `spring-boot-starter-web`
2. Write `@SpringBootApplication` main class
3. Create your controller
4. Run the application

Spring Boot starts the **embedded Tomcat server** automatically.

***

### Real-World Example: Student Management API <a href="#real-world-example-student-management-api" id="real-world-example-student-management-api"></a>

#### ? Main Application Class <a href="#main-application-class" id="main-application-class"></a>

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StudentApp {
    public static void main(String[] args) {
        SpringApplication.run(StudentApp.class, args);
    }
}
```

***

#### ? REST Controller <a href="#rest-controller" id="rest-controller"></a>

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.List;

@RestController
public class StudentController {

    @GetMapping("/students")
    public List<String> getStudents() {
        return List.of("Rahul", "Neha", "Aman", "Priya");
    }
}
```

***

#### Run the Application <a href="#run-the-application" id="run-the-application"></a>

Just run the application like any Java program.

Open your browser:

```java
<http://localhost:8080/students>
```

**Output:**

```css
["Rahul", "Neha", "Aman", "Priya"]
```

**? Notes :**

* Traditional Spring → heavy setup, many configurations
* Spring Boot → automatic setup, minimal code, runs instantly

This is why **Spring Boot is so popular for beginners and enterprise apps.**

***

### Who Created Spring Boot? <a href="#who-created-spring-boot" id="who-created-spring-boot"></a>

Spring Boot was developed by the _**Spring Team at Pivotal Software**_ (now part of VMware).

#### Key Contributors <a href="#key-contributors" id="key-contributors"></a>

* **Phillip Webb (Lead Developer)** → Auto-Configuration, Starters, Embedded Server
* Dave Syer
* Andy Wilkinson
* Josh Long
* The Spring Engineering Team

***

### Why Spring Boot Was Created <a href="#why-spring-boot-was-created" id="why-spring-boot-was-created"></a>

Developers faced many problems with traditional Spring, such as:

**1. Too Much Configuration**

* Long XML files and manual setup
* Spring Boot solves this with **Auto-Configuration**

**2. Slow Project Setup**

* Spring projects took hours
* Spring Boot + **Spring Initializr** creates projects in seconds

**3. Hard to Manage Dependencies**

* Manual addition of libraries
* Spring Boot **Starters** include everything automatically

**4. Difficulty Running Apps**

* External Tomcat/Jetty required
* Spring Boot has **embedded servers**, run apps with `java -jar app.jar`

***

#### Why Spring Boot Is Important <a href="#why-spring-boot-is-important" id="why-spring-boot-is-important"></a>

Spring Boot is important because it makes Java development **easy, fast, and modern**.

![learn code with durgesh images](<.gitbook/assets/Why Spring Boot Is Important_20251205_112204.png>)

**1. Fast Development**

* **Auto-Configuration →** Configures your app automatically based on dependencies.
* **Rapid Development →** Just run your app like a normal Java program (main method).
* **Example:** Create a REST API in minutes without manually setting up Tomcat or DispatcherServlet.

***

**2. No XML Configuration**

* Everything is **annotation-based** (`@SpringBootApplication`, `@RestController`).
* **Opinionated Defaults →** “Just works” without extra setup.
* Cleaner code, easier maintenance, fewer errors.

***

**3. Microservices Ready**

* Build **independent, scalable services**.
* Used by Netflix, Amazon, Uber.
* Works perfectly with Spring Cloud for distributed systems.

***

**4. Production-Ready Features**

* **Actuator →** Health checks, metrics, monitoring, logging.
* **Security Defaults →** Basic authentication, easy Spring Security integration.
* Apps run safely in production without extra setup.

***

**5. Easy to Run**

* **Embedded Server →** No need for external Tomcat/Jetty installation.
* Run with:

```java
java -jar myapp.jar
```

* Ideal for cloud deployment & continuous integration.

***

**6. Huge Community & Documentation**

* Millions of developers, tutorials, open-source projects.
* Strong enterprise adoption → long-term support.
* Easy to find help and solutions online.

***

**7. Cloud & Docker Friendly**

* Easily containerize with **Docker**, deploy with **Kubernetes**.
* Supports externalized configuration → adapt to different environments.
* Build, deploy, and scale in the cloud with minimal effort.

***

**Analogy:** Imagine building a house:

* **Spring →** Buy all materials, tools, hire workers yourself
* **Spring Boot →** Ready-made house with electricity, plumbing, furniture — just move in and decorate

***

#### Key Features of Spring Boot <a href="#key-features-of-spring-boot" id="key-features-of-spring-boot"></a>

![learn code with durgesh images](<.gitbook/assets/Key Features of Spring Boot_20251205_112217.png>)

* **Starters** → Predefined dependencies (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`)
* **Auto-Configuration** → Reduces manual setup
* **Embedded Servers** → Tomcat, Jetty, Undertow included
* **Actuator** → Monitoring and health check endpoints
* **Spring Boot CLI** → Run Groovy scripts
* **Spring Initializr** → Online project generator: [start.spring.io](https://start.spring.io/)

***

#### Conclusion <a href="#conclusion" id="conclusion"></a>

Spring Boot makes Java development **super fast, easy, and beginner-friendly**.

* No XML
* No manual server setup
* No boilerplate
* Ready for production
* Perfect for microservices & REST APIs

> **If Spring is the engine, Spring Boot is the full-featured car with AC, GPS, music system — you just drive.**

#### Keep reading

[NextOverview of Spring Framework Features and Limitations](https://learncodewithdurgesh.com/tutorials/spring-boot-tutorials/overview-of-spring-framework-features-limitations)
