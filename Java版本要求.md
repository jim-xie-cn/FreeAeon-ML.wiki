## 背景

由于h2o不支持java 21，如出现java版本错误，请按照以下步骤，检查并修复java版本问题。

## 一、检查 Java 版本

```bash
java -version
```

判断结果：

* ✅ 若输出类似 `openjdk version "17.0.x"`，表示 Java 版本符合要求
* ⚠️ 若输出类似 `openjdk version "21.0.x"`，表示已安装但**版本不兼容（建议降级）**
* ❌ 若提示 `command not found`，表示**未安装 Java**

---

## 二、安装 Java 17

在 Ubuntu / WSL 环境下执行：

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

安装完成后，可配置多版本管理：

```bash
sudo update-alternatives --config java
```

---

## 三、将 Java 17 设置为默认版本

### 1️⃣ 查看系统中已安装的 Java 版本

```bash
sudo update-alternatives --list java
```

---

### 2️⃣ 切换默认版本为 Java 17

```bash
sudo update-alternatives --config java
```

根据提示选择对应的 Java 17 路径（通常包含 `java-17-openjdk`）

---

### 3️⃣ 验证当前默认版本

```bash
java -version
```

若输出为 `17.0.x`，则说明配置成功 ✅

---

## 📌 补充说明

* 某些工具（如 H2O）对 Java 版本有严格要求，推荐使用 Java 17
* 避免使用过高版本（如 21），可能导致兼容性问题
