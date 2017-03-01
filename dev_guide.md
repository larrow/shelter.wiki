# Shelter 开发指南

## 技能要求

* [Ruby on Rails](https://www.rubyonrails.org): Shelter基于RoR，数据库使用 postgresql
* [Docker/Compose](https://docs.docker.com): Shelter系统中的各服务交付为 Docker 镜像，并使用 Docker Compose 进行组织
* [12 factors](https://12factor.net): 尽可能遵循 Cloud native 的实践，推崇将研发、测试、运维三种过程进行统一的方法论
* [Git/Github](https://github.com): 源码管理基于Git

## 环境准备

实际上，由于 Shelter 的开发可以完全在容器中进行，所以开发环境不需要特别设定，只要本机的 docker compose 正常工作即可。

> 如果要启动 shelter 系统，那么你还要确保 docker 宿主机的80端口没有被占用，否则查看这里——[更改proxy的缺省端口-TODO](change_proxy.md)

## 研发步骤

> **说明**: 本节所有涉及 docker-compose 的命令都在 [docker-compose 相关命令](fig_commands.md)中有详细解释

### 基本步骤

* 将项目源码clone到本地（假定是 /home/tom/shelter 目录）

```
$ cd /home/tom
$ git clone git@github.com:larrow/shelter.git
$ cd shelter
```

* 修改代码：根据实际需要执行修改
* 构建镜像

```
$ docker-compose build
```

* 运行系统

```
$ docker-compose up -d
```

* 手工验证：访问 `http://<your_docker_host_ip>` ，详细说明参见[这里](test_on_local.md)
* 如果有错误，重复上述步骤 :-P
* 验证完毕后，提交代码并推送至 github
* github自动触发 travis CI ，如果执行无误可以提交 PR
* 维护者验证后执行合并

### 代码热更新

基于 docker ，开发可以很容易的建立分布式系统，但是由于代码必须进入容器才能生效，如果按照`build-rerun-test`这个过程，会比较浪费时间。

为了便于开发，我们添加了一个`docker-compose-development.yml`文件，在开发阶段，程序员可以使用这个文件来驱动 docker compose ，它启动的 Rails 应用是可以支持代码热更新的。

> **如何启用**
> 
> `-development`文件是配合 docker-compose 使用的，只要在 docker-compose 命令后附加一个 -f 参数即可，例如：
> 
> ```
> $ docker-compose -f docker-compose-development.yml up -d
> ```
> 
> 系统将会按照开发模式的描述规格启动，其余 docker-compose 命令以此类推。
> 
> 为了方便起见，建议你使用一个`alias`，缺省附加 `-development` 文件，用户可以在自己的 .bashrc 文件中添加这句话——
> 
> ```
> alias fig='docker-compose -f docker-compose-development.yml'
> ```

和标准`docker-compose.yml`相比，这个`-development`文件主要有以下变化：

* 添加 volume 映射，使用当前目录的新代码（而不是镜像中的代码）启动Rails应用。
* 设定环境变量 RAILS_ENV 的值为 development （否则缺省为 production），激活 Rails 的开发模式
* 开启 tty 和 stdin ，便于通过 docker attach 进入 pry 的断点


## 补充说明

> #### 容器和依赖
> Shelter启动时包括若干容器，源码下的 docker-compose.yml 文件描述了各服务及其依赖关系。
> 
> ```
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

> ```
> **单纯在本地准备这些依赖是繁琐而易错的，开发者应该基于 docker compose 进行统一管理**

