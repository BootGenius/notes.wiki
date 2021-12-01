### Copy files from container to host
```
docker cp <containerId>:/file/path/within/container /host/path/target
```

### Prune old images
```
docker image prune -f
```

### Run own private registry with web interface (variant 1)
```
version: '3'

services:
  registry:
    image: registry:2
    container_name: docker-registry
    restart: always
    ports:
    - "5000:5000"
    environment:
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data
    volumes:
      - /home/docker-registry/data:/data

  registry-web:
    image: hyper/docker-registry-web
    container_name: docker-registry-web
    restart: always
    ports:
    - "8070:8080"
    links:
      - "registry"
    environment:
      REGISTRY_URL: http://jenkins.ebydos.local:5000/v2
      REGISTRY_NAME: jenkins.ebydos.local:5000

```

### Run own private registry with web interface (variant 2 Modern interface)
```
version: '3'

services:
  registry:
    image: registry:latest
    container_name: docker-registry
    restart: always
    ports:
    - "5000:5000"
    environment:
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data
      REGISTRY_HTTP_HEADERS_Access-Control-Allow-Origin: '[http://localhost:8070]'
    volumes:
      - /home/docker-registry/data:/data
      
  registry-web:
    image: joxit/docker-registry-ui:latest
    container_name: docker-registry-web
    restart: always
    ports:
    - "8070:80"
    links:
      - "registry"
    environment:
      REGISTRY_URL: http://localhost:5000
      REGISTRY_TITLE: localhost:5000      
      SINGLE_REGISTRY: "true"
```