# Zookeeper:

### basic

https://zookeeper.apache.org/doc/current/zookeeperStarted.html#sc_Prerequisites

https://zookeeper.apache.org/doc/current/zookeeperProgrammers.html#ch_programStructureWithExample

https://www.youtube.com/watch?v=2RfBHqDWa60

- how-to-do-distributed-locking
https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html


### curator recipes :
https://curator.apache.org/getting-started.html
https://curator.apache.org/curator-recipes/index.html

https://www.instaclustr.com/blog/apache-zookeeper-meets-the-dining-philosophers/



# pattern-microservices

- https://microservices.io/patterns
- https://martinfowler.com/tags/application%20architecture.html
- https://github.com/wuyichen24/microservices-patterns

https://www.baeldung.com/cs/saga-pattern-microservices

https://medium.com/design-microservices-architecture-with-patterns

https://medium.com/design-microservices-architecture-with-patterns/service-registry-pattern-75f9c4e50d09


- **multi-tenant-architecture**

https://www.clickittech.com/saas/multi-tenant-architecture/

example : 
 1. gitlab.mycom1.com
 2. mycom1.awsapps.com

Based on organization providing different url where it seems like it single dedicated system, but underlaying resources are shared among organization there, It could be possible only compute resource only shared with different db per org 
 

![Single-tenant-Multy-tenant](https://images.clickittech.com/wp-content/uploads/2020/08/Single-tenant-Multy-tenat-33.png)

- **12-factor-app**

    **The twelve-factor app is a methodology for building software-as-a-service apps that:**

Use declarative formats for setup automation, to minimize time and cost for new developers joining the project;
Have a clean contract with the underlying operating system, offering maximum portability between execution environments;
Are suitable for deployment on modern cloud platforms, obviating the need for servers and systems administration;
Minimize divergence between development and production, enabling continuous deployment for maximum agility;
And can scale up without significant changes to tooling, architecture, or development practices.

1. https://12factor.ne
2. https://www.redhat.com/architect/12-factor-app
3. https://www.baeldung.com/spring-boot-12-factor
