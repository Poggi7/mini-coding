# Java CRUD 代码生成技能

## 描述
根据实体定义，自动生成 Controller、Service、Mapper、Entity、DTO 的 CRUD 代码。

## 触发条件
当用户说"生成 CRUD"、"创建增删改查"时激活。

## 输入要求
- 实体名称（英文，大驼峰）
- 字段列表（字段名、类型、是否必填、备注）
- 包名前缀

## 输出规范
- Entity：使用 MyBatis-Plus 注解
- Mapper：继承 BaseMapper
- Service：继承 IService，实现类继承 ServiceImpl
- Controller：RESTful 风格，统一返回 Result<T>
- DTO：创建请求和响应两个 DTO

## 模板

```java
// Controller 模板
@RestController
@RequestMapping("/api/{entityLower}")
@RequiredArgsConstructor
public class {Entity}Controller {
    private final {Entity}Service {entity}Service;

    @GetMapping("/{id}")
    public Result<{Entity}DTO> getById(@PathVariable Long id) { }

    @PostMapping
    public Result<Long> create(@RequestBody @Valid {Entity}CreateDTO dto) { }

    @PutMapping("/{id}")
    public Result<Void> update(@PathVariable Long id, @RequestBody @Valid {Entity}UpdateDTO dto) { }

    @DeleteMapping("/{id}")
    public Result<Void> delete(@PathVariable Long id) { }
}
```
