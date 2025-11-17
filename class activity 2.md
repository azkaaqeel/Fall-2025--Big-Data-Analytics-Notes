Azka Aqeel
27068

All steps show ss and learnings!


docker login


![](../attachments/Pasted%20image%2020250922121839.png)
![](../attachments/Pasted%20image%2020250922122011.png)


- mongodb
- redis
installed!
![](../attachments/Pasted%20image%2020250922122956.png)

i see 4 images

![](../attachments/Pasted%20image%2020250922123039.png)

Deleting detangled images:
![](../attachments/Pasted%20image%2020250922123146.png)
- **Dangling images**: are Docker images that are not tagged and are not referenced by any container. They often result from building new image versions, where the older, untagged images are left behind.

docker prune -a
![](../attachments/Pasted%20image%2020250922123431.png)

removed all images we had pulled because no container was running

![](../attachments/Pasted%20image%2020250922123624.png)
![](../attachments/Pasted%20image%2020250922123754.png)

created new tag!
![](../attachments/Pasted%20image%2020250922123905.png)


the image w reference remains,
![](../attachments/Pasted%20image%2020250922124049.png)


Pruning at system level :
![](../attachments/Pasted%20image%2020250922124148.png)
![](../attachments/Pasted%20image%2020250922124307.png)


- created dockerfile
- built image

![](../attachments/Pasted%20image%2020250922125128.png)



Container is up & running

![](../attachments/Pasted%20image%2020250922132150.png)

![](../attachments/Pasted%20image%2020250927225012.png)

(mounting shows since asna and i use same machine! she did the assignment first, i redid for my practise)

when pushing image to repo, some layers said mounted from which actually means Docker Hub found those same layers already stored in other public repositories. Since Docker images are built in layers, Docker just reused (or “mounted”) them instead of uploading everything again. This saved me time and bandwidth, and only the new or unique parts of my image were actually pushed to my own repository.

![](../attachments/Pasted%20image%2020250927225334.png)
heres ss of the repos^

## Docker Containers

- redis image pulled
- ![](../attachments/Pasted%20image%2020250927225556.png)

![](../attachments/Pasted%20image%2020250927225956.png)

info and container ids that are currently there:
![](../attachments/Pasted%20image%2020250927230101.png)






![](../attachments/Pasted%20image%2020250927230256.png)
- Ran Redis in detached mode: `docker run -d --name myredis -p 6379:6379 redis:latest`
    
- Ran my sample app: `docker run -d -p 8080:80 justasample:v1`
    
- Checked running containers: `docker ps` (saw container IDs, ports, names)
    
- Stopped containers with ID
    
- Cleaned up stopped containers: `docker container prune`
    
- Learned that Docker assigns random names if none are provided

Docker logs explored:
![](../attachments/Pasted%20image%2020250927230523.png)

Docker stopped using stop command after copying its id
![](../attachments/Pasted%20image%2020250927230855.png)
so it is no longer in list, but it is in the repo!
![](../attachments/Pasted%20image%2020250927230936.png)

now its running usinng start command![](../attachments/Pasted%20image%2020250927231026.png)

Copying file from host!

![](../attachments/Pasted%20image%2020250927231156.png)

copying its id,
successfully copied config file
![](../attachments/Pasted%20image%2020250927231513.png)



Copying  nginx.conf from my container to host folder
![](../attachments/Pasted%20image%2020250927231749.png)

##### Volumes
![](../attachments/Pasted%20image%2020250927232049.png)
using volume with containers
![](../attachments/Pasted%20image%2020250927232255.png)
