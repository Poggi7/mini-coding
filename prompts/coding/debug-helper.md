# Debug 辅助提示词

当需要 AI 帮助调试时，使用以下模板：

---

## 输入要求

请提供以下信息：

1. **预期行为**：应该发生什么
2. **实际行为**：实际发生了什么
3. **最小复现**：能复现问题的最小代码片段
4. **错误日志**：完整的错误堆栈
5. **环境信息**：操作系统、语言版本、框架版本

## AI 输出要求

1. 先分析根因，不要急着给方案
2. 给出修复方案时，说明为什么这样修
3. 如果有多种方案，列出优劣对比
4. 修复后建议添加的测试用例

---

### 使用示例

```
预期：调用 /api/user/1 返回用户信息
实际：返回 500 错误
日志：NullPointerException at UserServiceImpl.getUser(UserServiceImpl.java:42)
代码：
  public User getUser(Long id) {
      return userMapper.selectById(id).getName(); // userMapper.selectById 可能返回 null
  }
```
