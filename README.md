# notes

后端技术笔记，按月份归档。

每条只记一个具体问题：现象、原因、结论、可运行的片段。不写泛泛的概念介绍。

## 归档

| 月份 | 内容 | 条数 |
|---|---|---|
| [2026-12](notes/2026-12.md) | Docker Compose depends_on、MySQL max_allowed_packet、Nginx 413 上传 / proxy_read_timeout、Go typed nil 误判、Linux ulimit -n 文件句柄、Redis UNLINK 异步删大 key、systemd Restart 自动拉起、Docker 容器时区与 tzdata、MySQL 无索引 UPDATE 锁全表、MySQL utf8 存 emoji 改 utf8mb4、Go http.Client 不设超时、PHP foreach 引用遍历后忘 unset、Redis KEYS 阻塞改 SCAN、Go 子切片 append 改写原数组、Nginx add_header 继承覆盖 | 16 条 |
| [2026-11](notes/2026-11.md) | PDO 预处理、Nginx proxy_pass / HTTPS / alias、MySQL 隐式类型转换 / 慢查询 / 连接池、Redis 分布式锁 / Session、Go defer / context、ThinkPHP 注入、Docker 多阶段构建 / 日志轮转、缓存击穿 / JWT 安全 / API 限流 | 18 条 |

## 快速索引

### Nginx
- proxy_pass 带不带尾斜杠 → [11-07](notes/2026-11.md#11-07-proxy_pass-带不带尾斜杠转发路径完全不同)
- proxy_pass Host 头透传问题 → [11-09](notes/2026-11.md#11-09-proxy_pass-后转发到上游时host-头可能不是你以为的那个)
- HTTPS 配置与强制跳转 → [11-10](notes/2026-11.md#11-10-nginx-https-配置和-http-强制跳转的标准写法)
- alias 和 root 的区别 → [11-10](notes/2026-11.md#11-10-nginx-的-alias-和-root-路径拼接规则完全不同)
- 上传 413 与 client_max_body_size → [12-04](notes/2026-12.md#12-04-nginx-上传大文件报-413改-client_max_body_size-只是第一步)
- proxy_read_timeout 慢接口 504 → [12-16](notes/2026-12.md#12-16-nginx-proxy_read_timeout-默认-60s-导致慢接口被断返回-504)
- location 里写 add_header 会让上层全部失效 → [12-26](notes/2026-12.md#12-26-nginx-在-location-里写一条-add_header上层所有-add_header-全部失效)

### MySQL
- 字符串列与数字比较索引用不上 → [11-08](notes/2026-11.md#11-08-字符串列与数字比较会让索引失效还会多匹配出数据)
- 慢查询完整排查步骤 → [11-10](notes/2026-11.md#11-10-mysql-慢查询完整排查步骤)
- 连接池三个关键参数 → [11-14](notes/2026-11.md#11-14-mysql-连接池的三个关键参数)
- max_allowed_packet 大 SQL 直接断连接 → [12-03](notes/2026-12.md#12-03-mysql-max_allowed_packet-导致大-sql-直接报错)
- WHERE 列没索引的 UPDATE 会锁住全表扫过的行 → [12-20](notes/2026-12.md#12-20-mysql-update-的-where-列没索引锁的是全表扫过的每一行)
- utf8 存不了 emoji 报 1366，改用 utf8mb4 → [12-21](notes/2026-12.md#12-21-mysql-用-utf8-存-emoji-报-1366改用-utf8mb4)

### Redis
- 分布式锁的三个正确姿势 → [11-09](notes/2026-11.md#11-09-redis-分布式锁的三个正确姿势)
- PHP Session 存 Redis → [11-10](notes/2026-11.md#11-10-php-用-redis-存-session-的配置和坑)
- DEL 大 key 阻塞主线程，UNLINK 异步删 → [12-17](notes/2026-12.md#12-17-redis-del-删除大-key-会阻塞主线程改用-unlink-异步删)
- KEYS 全量遍历阻塞，SCAN 游标增量迭代 → [12-24](notes/2026-12.md#12-24-redis-keys-阻塞主线程全量遍历改用-scan)

### PHP
- PDO 关闭模拟预处理的差异 → [11-07](notes/2026-11.md#11-07-pdo-关闭模拟预处理后三个行为会变)
- ThinkPHP whereRaw SQL 注入 → [11-09](notes/2026-11.md#11-09-thinkphp-5x-的-whereraw--query-闭包没转义直接拼用户输入就是-sql-注入)
- foreach 引用遍历后必须 unset 循环变量 → [12-23](notes/2026-12.md#12-23-php-foreach-引用遍历结束后必须-unset-循环变量)

### Go
- defer 和 named return → [11-09](notes/2026-11.md#11-09-go-中-defer-和-named-return-一起用时会修改返回值)
- context 超时与取消 → [11-10](notes/2026-11.md#11-10-go-的-context-在超时和取消时的正确用法)
- 返回 typed nil 让 err 判空失效 → [12-05](notes/2026-12.md#12-05-go-返回-typed-nil-会让-err-非空判断失效)
- http.Client 不设超时，请求永久挂起 → [12-22](notes/2026-12.md#12-22-go-httpclient-不设超时请求会永久挂起)
- 子切片 append 会改写原切片数据 → [12-25](notes/2026-12.md#12-25-go-切片共用底层数组append-会悄悄改掉另一个切片的数据)

### 缓存
- 击穿 vs 穿透 vs 雪崩 → [11-11](notes/2026-11.md#11-11-缓存击穿-vs-缓存穿透-vs-缓存雪崩-三个概念和解决方案完全不同)

### 安全
- JWT 三个常见安全坑 → [11-12](notes/2026-11.md#11-12-jwt-的三个常见安全坑)

### API
- 限流的四种实现方式 → [11-13](notes/2026-11.md#11-13-api-限流的四种实现方式)

### Linux / 系统
- ulimit -n 文件句柄限制 → [12-15](notes/2026-12.md#12-15-linux-ulimit--n-太小导致服务报-too-many-open-files)
- systemd 服务崩溃自动重启 → [12-18](notes/2026-12.md#12-18-systemd-服务崩溃后不会自动重启要配-restart-与启动限速)

### DevOps
- Docker 多阶段构建瘦身 → [11-10](notes/2026-11.md#11-10-docker-多阶段构建瘦身镜像)
- Docker 日志驱动 + logrotate → [11-15](notes/2026-11.md#11-15-docker-容器日志驱动--logrotate-防止磁盘被日志撑爆)
- 容器时区差 8 小时，TZ 不等于生效 → [12-19](notes/2026-12.md#12-19-docker-容器里时间差-8-小时只加-tz-环境变量不一定生效)

## 约定

- 结论优先，先给答案再给原因
- 涉及版本差异的地方标注版本
- 代码片段可以直接复制运行
- 不记录未验证的猜测

## 贡献

欢迎提交 PR 补充更多踩坑记录，保持「结论 + 现象 + 可运行代码」的结构。