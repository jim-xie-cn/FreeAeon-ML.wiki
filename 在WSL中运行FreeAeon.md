## 背景

- FreeAeon-ML可在Window，Linux，Marc OS上直接安装运行。
- WSL是Window环境中的Linux虚拟机，h2o在WSL中直接运行会出现程序卡死现象，可以通过以下方法解决。

## 一、问题产生的原因

H2O 的启动过程通常分为两个阶段：

1. Python 启动 JVM：执行 `java -jar h2o.jar ...`
2. Python 通过 stdout 通道等待 JVM 输出集群初始化的 JSON 信息

在 WSL 环境中，问题出现在第二阶段：

* Java 虚拟机虽然成功启动，但其 stdout 输出被缓冲，未能及时刷新；
* Python 端无法及时接收到 “cluster is up” 的 JSON 信号；
* 导致程序一直阻塞在 `h2o.init()` 调用处，表现为卡死或长时间无响应。

---

## 二、解决方案

### 1️⃣ 手动启动 H2O 服务

假设 `h2o.jar` 位于以下目录：

```
./site-packages/h2o/backend/bin/
```

在 WSL2 环境中，推荐使用单节点模式启动，以避免多节点网络探测失败：

```bash
java -jar ./site-packages/h2o/backend/bin/h2o.jar \
  -ip 127.0.0.1 \
  -port 54321 \
  -flatfile /dev/null \
  -nthreads 2
```

---

### 2️⃣ 修改代码中的连接方式

将原有初始化方式：

```python
h2o.init(nthreads=-1, verbose=False)
```

修改为直接连接已启动的服务：

```python
h2o.connect(ip="127.0.0.1", port=54321)
```

---

## 📌 总结

该问题的本质是：**WSL 环境下 stdout 缓冲导致 Python 无法感知 JVM 已启动完成**。
通过“手动启动服务 + 显式连接”的方式，可以绕过该问题，保证系统稳定运行。
