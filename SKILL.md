# TypeScript 代码规范

适用于项目维护的 TypeScript
源码。新代码与本次修改涉及的逻辑遵循本规范；既有代码不代表已经符合规范，不为补充规范而顺带进行全仓库重构。

## File and Module Organization

Put exported functions, variables, names should be at the top and private names at the bottom.

## 1. 错误处理 Error Handling

- never use `throw`
- return `T | Error` for functions that might fail
- 异步函数使用 `Promise<T | Error>`
- 没有成功返回值时使用 `void | Error` 或 `Promise<void | Error>`
- 成功值不能同时是 `Error`，避免与失败分支混淆。需要将错误对象作为正常数据时，用具名对象包装成功数据。

- 禁止空 `catch`、`catch { return undefined; }` 等隐藏失败的处理。Never silently swallow an error
- 标准库、第三方库及平台 API 仍可能抛异常或拒绝 Promise。At the closest call site, use `try/catch` to convert to `Error`
  返回，捕获值按 `unknown` 处理。

### 平台 API 适配：

```ts
async function readText(path: string): Promise<string | Error> {
   try {
      return await Deno.readTextFile(path);
   }
   catch (cause: unknown) {
      return new Error("读取文件失败", { cause });
   }
}
```

## 2. 类型与输入边界

- 默认采用最小可见性和只读／不可变数据，仅在实际调用或状态更新需要时，放宽对应成员的可见性或可变性。
- 模块成员默认不导出；类成员默认 `private`，仅对外部调用方必需的接口使用 `public`，仅对子类必需的成员使用
  `protected`。公开数据优先

- 函数仅需读取输入时，接受只读视图；确需修改的数据由明确的状态所有者持有，并仅放宽需要修改的字段或局部集合。需要派生、排序或加工只读数据时优先创建副本，不用类型断言去掉只读限制。类型层只读不替代外部输入校验；只有确需运行时防护时才冻结对象。
- 导出函数、跨模块接口与可能失败的函数显式声明参数及返回类型；局部变量优先使用推导，避免重复标注显而易见的类型。
- 外部 JSON、请求参数、存档和第三方输入先视为 `unknown`，完成运行时校验后才进入业务类型。`as T` 不是校验。

- 使用可辨识联合表达互斥状态，避免多个布尔值组合出无效状态；优先复用已有领域类型，不为同一数据重复定义不同形状。
- `type` 用于联合、别名和组合，`interface` 用于对象契约；延续所在模块风格，不为形式统一批量改写。
- 可选字段代表可能缺失；`null` 代表明确的空值。不得仅凭真假判断排除合法的 `0`、`false` 或空字符串。
- 编译选项以根 `deno.json` 为准。当前 `strict: true`、`strictNullChecks: false`，不能据此假定编译器已检查空值；查找、索引、DOM
  查询等结果必须按实际可能性检查。修改编译选项另行评估范围。

## 3. 模块与依赖

- `production/backend/` 放后端能力，`production/frontend/` 放浏览器交互与展示，`production/shared/` 放两端可用的规则和类型。
- shared 不依赖 frontend/backend，不访问 DOM、后端文件系统或环境变量。前后端通过共享契约协作，不相互导入实现。
- 仅作为类型使用的依赖采用
  `import type`；本地导入使用明确的源文件扩展名。优先直接导入定义模块，避免循环依赖与不必要的全量转导出。
- 不手改生成文件；浏览器产物与设计产物遵循已有构建流程。业务改动不顺带调整构建链或引入新的依赖。
- 并发操作须明确顺序、失败处理和状态归属。`Promise.all` 返回的每项 `T | Error` 都要检查，不能把 Promise 已兑现等同于业务成功。

## 4. 修改与验证

- 格式化规则和命令统一遵循上级 [编程规范](../SKILL.md)，不维护第二套格式参数。Markdown 不运行格式化。
- 修改 TypeScript 后执行覆盖改动的最小必要类型检查；完整维护源码检查入口为仓库根目录的
  `deno task --config production/deno.json check`。该任务会先构建设计产物，执行后检查 diff。
- 审查失败路径：函数是否声明 `Error`
  返回，调用方是否先检查，外部拒绝是否被捕获，是否存在主动抛出或静默忽略，以及副作用失败后状态是否仍一致。
- 不新增自动化测试、模糊测试、自动试玩或循环测试脚本。交互行为由用户手动验证，报告中区分静态检查与实际运行验证。

## 5. 不要过度定义 interface

- 只有一份实现的对象，不单独定义 interface。工厂函数返回的对象由实现推导类型，需要引用时使用
  `ReturnType<typeof createX>`，签名只在实现处维护一份。
- 出现第二份实现，或需要在模块边界约束外部数据形状时，再提取 interface。

## 其他

- 只要代码逻辑清晰，尽量不写注释
