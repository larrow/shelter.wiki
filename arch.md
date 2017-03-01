# 系统架构

### 架构图

![架构图](https://www.processon.com/chart_image/58b6ce1ae4b0f4e77b266745.png)

如图，Shelter启动时包括若干容器，其中的notification在实践中是web的一部分。

### 容器依赖

源码根目录下的 docker-compose.yml 文件描述了各容器及其依赖关系。

```
services:
  registry:
  db:
  redis:
  web:
    depends_on:
      - db
      - registry
      - redis
  worker:
    depends_on:
      - web
      - registry
      - redis
  proxy:
    depends_on:
      - registry
      - web

```
**单纯在本地准备这些依赖是繁琐而易错的，开发者应该基于 docker compose 进行统一管理**

