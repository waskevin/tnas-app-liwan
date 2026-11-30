# Liwan for TerraMaster TOS

Liwan/DailyHot Web 是聚合 B 站、微博、抖音、知乎等平台热榜的前端页面，官方容器监听 80，NAS 映射端口为 10003。它只展示远端 API 数据，不保存业务数据，因此不需要持久化卷。


## 应用信息

- 上游项目：https://liwan.dev/
- Docker 镜像：`liwangsheng/dailyhot-web:latest`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name liwan --restart unless-stopped -e TZ=Asia/Shanghai liwangsheng/dailyhot-web:latest
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

