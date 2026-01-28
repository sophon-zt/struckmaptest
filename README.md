# struckmaptest

一个最小可运行的 Spring Boot（Spring Web）Hello World 示例项目。

## 环境要求

- Java 17+
- Maven 3.9+

## 运行

在项目根目录执行：

```bash
mvn spring-boot:run
```

启动后访问：

- `http://localhost:8080/` → `hello world`

## 测试

```bash
mvn test
```

## 打包

```bash
mvn -DskipTests package
```

生成的 jar 位于：

- `target/struckmaptest-0.0.1-SNAPSHOT.jar`

运行 jar：

```bash
java -jar target/struckmaptest-0.0.1-SNAPSHOT.jar
```

