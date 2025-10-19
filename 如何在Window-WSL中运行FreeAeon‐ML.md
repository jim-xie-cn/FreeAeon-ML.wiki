# 检查Java版本
1️⃣ 执行命令 `java -version`

   ✅如过输出类似openjdk version "17.0.x"，表示java可用

   ❌如过输出类似openjdk version "21.0.x"，表示java可用

   ❌如果出现报错 “command not found”，表示为安装java

2️⃣ 安装java 17

   `sudo apt install openjdk-17-jdk -y`

   `sudo update-alternatives --config java`

3️⃣ 将java 17设置为默认配置

   1. 查看系统中的 Java 版本
      `sudo update-alternatives --list java`

   2. 切换默认版本到 17
      `sudo update-alternatives --config java`

   3. 检查默认的java版本
      `java -version`

# 手工运行h2o

   在WSL下推荐H2o的单节点模式（-flatfile /dev/null -nthreads 2），避免网络多节点探测失败

   1️⃣ 启动h2o

      假设h2o.jar文件在目录中./site-packages/h2o/backend/bin/)
  
      `java -jar ./site-packages/h2o/backend/bin/h2o.jar -ip 127.0.0.1 -port 54321 -flatfile /dev/null -nthreads 2`

    2️⃣ 修改demo代码中的连接方式

       将代码中的h2o.init(nthreads=-1,verbose=False)改成h2o.connect(ip="127.0.0.1",port=54321)

       `h2o.init(nthreads=-1,verbose=False) ---> 2o.connect(ip="127.0.0.1",port=54321)`