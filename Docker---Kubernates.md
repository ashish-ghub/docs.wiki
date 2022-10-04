Dockerfile
https://docs.docker.com/engine/reference/builder/

few useful command for docker :

1) install and run redis standalone in docker desktop 

**docker run --name my-redis -p 6379:6379 -d redis**


----------
**1. https://spring.io/guides/topicals/spring-boot-docker/**


## Kubernates:

 
**1. Kubernetes best practices**

https://cloud.google.com/blog/products/containers-kubernetes/your-guide-kubernetes-best-practices
   
**2. Commands : 

https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands


## Trouble shooting : 

**1. Exit code 137 - Pods terminated**

     137 exit code mostly because of memory but found that this is not always true as below 2 cases :

  **a) Because of memory as OOMKilled**

     Last State:   Terminated
     Reason:       OOMKilled
     Exit Code:    137

https://komodor.com/learn/how-to-fix-oomkilled-exit-code-137/

  **b) because of disk space : ephemeral-storage**

     Last State:   Terminated
     Reason:       Error
     Exit Code:    137

  https://discuss.kubernetes.io/t/exit-code-137-pods-terminated/9291

  Found that there was no issue with memory , gc logs was fine but pod got restarted. from application logs found that debug logs were enabled.
  Seems like this might cause to eat up the disk spaces as debug logs are very frequent result to increase log file size.
