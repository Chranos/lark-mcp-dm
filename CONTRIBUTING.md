# 贡献指南 / Contributing Guide

感谢你对 Lark MCP 项目的关注！我们欢迎所有形式的贡献。

Thank you for your interest in the Lark MCP project! We welcome all forms of contributions.

---

## 中文

### 如何贡献

#### 报告问题 / Bug Reports

如果你发现了 bug 或有功能建议：

1. 在 [Issues](https://github.com/Chranos/lark-mcp-dm/issues) 中搜索是否已有相关问题
2. 如果没有，创建新的 Issue，并提供：
   - 清晰的标题和描述
   - 复现步骤
   - 预期行为和实际行为
   - 环境信息（操作系统、Node.js 版本等）
   - 相关日志或截图

#### 提交代码

1. **Fork 项目**
   ```bash
   # 在 GitHub 上 Fork 项目
   # 克隆你的 Fork
   git clone git@github.com:YOUR_USERNAME/lark-mcp-dm.git
   cd lark-mcp-dm
   ```

2. **创建分支**
   ```bash
   git checkout -b feature/your-feature-name
   # 或
   git checkout -b fix/your-bug-fix
   ```

3. **进行修改**
   - 遵循现有代码风格
   - 添加必要的测试
   - 更新相关文档

4. **提交更改**
   ```bash
   git add .
   git commit -m "feat: add new feature"
   # 或
   git commit -m "fix: resolve issue #123"
   ```

   提交信息格式：
   - `feat:` 新功能
   - `fix:` Bug 修复
   - `docs:` 文档更新
   - `style:` 代码格式调整
   - `refactor:` 代码重构
   - `test:` 测试相关
   - `chore:` 构建或辅助工具变动

5. **推送并创建 Pull Request**
   ```bash
   git push origin feature/your-feature-name
   ```
   然后在 GitHub 上创建 Pull Request

#### 改进文档

文档改进同样重要！你可以：
- 修正错别字或语法错误
- 添加更多使用示例
- 改进现有说明的清晰度
- 翻译文档到其他语言

### 开发指南

#### 环境准备

```bash
# 安装依赖
npm install

# 运行测试
npm test

# 代码检查
npm run lint
```

#### 代码规范

- 使用 TypeScript
- 遵循 ESLint 配置
- 保持代码简洁易读
- 添加必要的注释
- 编写单元测试

#### 测试

```bash
# 运行所有测试
npm test

# 运行特定测试
npm test -- --grep "test name"

# 生成覆盖率报告
npm run test:coverage
```

### 行为准则

- 尊重所有贡献者
- 保持友好和专业的交流
- 接受建设性的批评
- 关注对项目最有利的事情

---

## English

### How to Contribute

#### Bug Reports

If you find a bug or have a feature suggestion:

1. Search [Issues](https://github.com/Chranos/lark-mcp-dm/issues) for existing reports
2. If none exist, create a new Issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment info (OS, Node.js version, etc.)
   - Relevant logs or screenshots

#### Code Contributions

1. **Fork the Project**
   ```bash
   # Fork on GitHub
   # Clone your fork
   git clone git@github.com:YOUR_USERNAME/lark-mcp-dm.git
   cd lark-mcp-dm
   ```

2. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bug-fix
   ```

3. **Make Changes**
   - Follow existing code style
   - Add necessary tests
   - Update relevant documentation

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add new feature"
   # or
   git commit -m "fix: resolve issue #123"
   ```

   Commit message format:
   - `feat:` New feature
   - `fix:` Bug fix
   - `docs:` Documentation update
   - `style:` Code formatting
   - `refactor:` Code refactoring
   - `test:` Test related
   - `chore:` Build or tooling changes

5. **Push and Create Pull Request**
   ```bash
   git push origin feature/your-feature-name
   ```
   Then create a Pull Request on GitHub

#### Documentation Improvements

Documentation improvements are equally important! You can:
- Fix typos or grammar errors
- Add more usage examples
- Improve clarity of existing explanations
- Translate documentation to other languages

### Development Guide

#### Environment Setup

```bash
# Install dependencies
npm install

# Run tests
npm test

# Lint code
npm run lint
```

#### Code Standards

- Use TypeScript
- Follow ESLint configuration
- Keep code clean and readable
- Add necessary comments
- Write unit tests

#### Testing

```bash
# Run all tests
npm test

# Run specific test
npm test -- --grep "test name"

# Generate coverage report
npm run test:coverage
```

### Code of Conduct

- Respect all contributors
- Maintain friendly and professional communication
- Accept constructive criticism
- Focus on what's best for the project

---

## 许可证 / License

通过贡献代码，你同意你的贡献将在 MIT 许可证下发布。

By contributing, you agree that your contributions will be licensed under the MIT License.

---

## 联系方式 / Contact

- GitHub Issues: [提交问题 / Submit Issue](https://github.com/Chranos/lark-mcp-dm/issues)
- GitHub Discussions: [参与讨论 / Join Discussion](https://github.com/Chranos/lark-mcp-dm/discussions)

---

感谢你的贡献！🎉

Thank you for your contribution! 🎉
