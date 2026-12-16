# ruoyi-cloud

> 若依微服务版源码研读：网关鉴权、数据权限、代码生成器

上游开源项目 [ruoyi-cloud](https://github.com/yangzongzhuan/ruoyi-cloud) 的完整源码副本（浅克隆、已去 `.git`），供阅读与二次开发练习。保留原 LICENSE，版权归上游作者。

## 版本

| 部分 | 锁定提交 | 技术栈 |
|---|---|---|
| `ruoyi-cloud/` | `5f5f92fd` | Spring Boot 4.1.2 / Spring Cloud 2025.1.4 / Spring Cloud Alibaba 2025.1.0.0 / Nacos 3 / JDK 17 |
| `ui/RuoYi-Cloud-Vue3/` | `3ce5de1d` | Vue3 |

## 目录

```
ruoyi-cloud/   后端多模块工程
ui/RuoYi-Cloud-Vue3/  前端工程
docs/三个项目详解.md   功能拆解 / 实现原理 / 面试讲法 / 4 周计划（同时覆盖另外两个项目）
```

## 模块

ruoyi-gateway     网关（8080）：路由、鉴权过滤器、限流
ruoyi-auth        认证中心（9200）：登录、JWT 签发
ruoyi-modules-system  系统模块（9201）：用户/角色/菜单/部门/字典
ruoyi-modules-gen     代码生成（9202）
ruoyi-modules-job     定时任务（9203）
ruoyi-modules-file    文件服务（9300）
ruoyi-visual-monitor  监控（9100）
ruoyi-api / ruoyi-common  API 契约与公共组件

## 启动

1. 启动 Nacos（`docker/` 下有 compose，或本地装 Nacos 3）
2. 导入 `sql/` 下的初始化脚本（ry-cloud.sql、ry-config.sql 等）
3. 依次启动 `ruoyi-gateway` → `ruoyi-auth` → `ruoyi-modules-system`
4. `cd ui/RuoYi-Cloud-Vue3 && npm install && npm run dev`，经网关 8080 访问

## 可在简历中体现的技术要点

- `@DataScope` 数据权限：切面 + 角色部门范围，SQL 拼 `dept_id in (...)`，是最好的 AOP 教学样本
- 代码生成器：读 `information_schema` → Velocity 模板 → 直接产出前后端 CRUD
- 网关鉴权：`AuthFilter` 校验 token、透传 userId，配合 `@RequiresPermissions`
- 登录链路：前端 RSA 加密密码 → auth 校验 → JWT 下发 → 网关解析头
