# Java Spring Boot 项目模板

## 标准目录结构

```
src/
├── main/
│   ├── java/com/example/project/
│   │   ├── controller/          # REST 控制器
│   │   ├── service/             # 业务逻辑接口
│   │   │   └── impl/            #   业务逻辑实现
│   │   ├── mapper/              # MyBatis Mapper
│   │   ├── entity/              # 数据库实体
│   │   ├── dto/                 # 数据传输对象
│   │   │   ├── request/         #   请求 DTO
│   │   │   └── response/        #   响应 DTO
│   │   ├── config/              # 配置类
│   │   ├── common/              # 公共组件
│   │   │   ├── Result.java      #   统一响应
│   │   │   ├── PageResult.java  #   分页响应
│   │   │   ├── ErrorCode.java   #   错误码枚举
│   │   │   └── exception/       #   自定义异常
│   │   └── util/                # 工具类
│   └── resources/
│       ├── application.yml      # 主配置
│       ├── application-dev.yml  # 开发环境
│       ├── application-prod.yml # 生产环境
│       └── mapper/              # MyBatis XML
└── test/
    └── java/com/example/project/
        ├── controller/          # Controller 测试
        ├── service/             # Service 测试
        └── mapper/              # Mapper 测试
```

## 统一响应格式

```java
public class Result<T> {
    private int code;
    private String message;
    private T data;

    public static <T> Result<T> ok(T data) { }
    public static <T> Result<T> fail(String message) { }
    public static <T> Result<T> fail(ErrorCode code) { }
}
```

## 分层规则

| 层 | 职责 | 可以依赖 |
|----|------|----------|
| Controller | 接收请求、参数校验、调用 Service | Service |
| Service | 业务逻辑、事务管理 | Mapper |
| Mapper | 数据访问 | Entity |
| Entity | 数据库映射 | 无 |
| DTO | 数据传输 | 无 |

## 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| Controller | XxxController | UserController |
| Service 接口 | XxxService | UserService |
| Service 实现 | XxxServiceImpl | UserServiceImpl |
| Mapper | XxxMapper | UserMapper |
| Entity | Xxx | User |
| 请求 DTO | XxxRequest / XxxCreateDTO / XxxUpdateDTO | UserCreateDTO |
| 响应 DTO | XxxResponse / XxxVO | UserVO |
