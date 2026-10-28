# TypeScript 代码规范

适用于项目维护的 TypeScript
源码。新代码与本次修改涉及的逻辑遵循本规范；既有代码不代表已经符合规范，不为补充规范而顺带进行全仓库重构。

## 1. 错误是函数返回类型的一部分

- 禁止使用 `throw`，包括业务校验、内部异常、断言失败及重新抛出。禁止通过 `Promise.reject` 或主动调用 Promise 的 `reject`
  绕过本规则。
- 可能失败的函数显式声明返回类型 `T | Error`；异步函数使用 `Promise<T | Error>`；没有成功返回值时使用 `void | Error` 或
  `Promise<void | Error>`。不会失败的纯函数保留正常返回类型，不机械添加 `Error`。
- 成功值不能同时是 `Error`，避免与失败分支混淆。需要将错误对象作为正常数据时，用具名对象包装成功数据。
- 调用方先用 `result instanceof Error`
  缩窄类型，再使用成功值。错误必须向上传递、转换成明确的边界响应，或进入有说明的恢复流程。不能丢弃返回值、用断言跳过检查，或只打印日志就当作成功继续执行。
- 禁止空 `catch`、`catch { return undefined; }` 等隐藏失败的处理。不能用空数组、默认成功值或 `null`
  代替错误；正常的“没有结果”须在接口约定中与失败明确区分。
- 标准库、第三方库及平台 API 仍可能抛异常或拒绝 Promise。在最近的适配边界用 `try/catch` 转换成 `Error` 返回，捕获值按 `unknown`
  处理。`try` 内异步调用必须 `await`，确保其拒绝也被捕获。
- 优先返回原始 `Error`；需要补充上下文时使用 `new Error(message, { cause })` 保留原因。需要稳定错误码时使用 `Error`
  子类，调用方按错误码处理，不比较错误消息文本。
- 可能失败的初始化使用返回 `T | Error` 的工厂函数，不将校验失败藏在构造函数或模块顶层初始化中。
- 事件回调、定时器等没有返回值接收方的入口，必须消费错误并明确反馈或记录失败状态。异步任务必须被等待或由明确的任务管理入口处理；不能用
  `void task()` 隐藏失败。
- HTTP 等传输边界把 `Error` 映射为项目约定的状态码与错误响应体，不直接 JSON 序列化 `Error`。客户端适配层将失败响应转换为 `Error`
  返回；内部错误细节不直接展示给玩家。

同步函数及调用方：

```ts
function parseCount(value: unknown): number | Error {
   if (typeof value !== "number" || !Number.isSafeInteger(value) || value < 0) {
      return new Error("数量必须是非负安全整数");
   }
   return value;
}

function calculatePrice(value: unknown, unitPrice: number): number | Error {
   const count = parseCount(value);
   if (count instanceof Error) {
      return count;
   }
   return count * unitPrice;
}
```

平台 API 适配：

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

`T | Error` 让失败分支可见，但 TypeScript
不会强制消费所有返回值，也没有检查异常的类型系统。审查时仍须检查调用方是否处理结果，以及外部异常是否在边界转换；不能宣称仅靠类型签名就能杜绝吞错。

## 2. 类型与输入边界

- 默认采用最小可见性和只读／不可变数据，仅在实际调用或状态更新需要时，放宽对应成员的可见性或可变性。
- 模块成员默认不导出；类成员默认 `private`，仅对外部调用方必需的接口使用 `public`，仅对子类必需的成员使用
  `protected`。公开数据优先 `readonly`，不为方便而暴露内部状态或可变集合。
- 对象属性默认 `readonly`；只读集合使用 `readonly T[]`、`ReadonlyMap`、`ReadonlySet`
  或只读索引签名，嵌套配置同样保持只读。`const` 只禁止重新绑定，`Readonly<T>` 只约束一层，均不等于深度不可变或运行时冻结。
- 函数仅需读取输入时，接受只读视图；确需修改的数据由明确的状态所有者持有，并仅放宽需要修改的字段或局部集合。需要派生、排序或加工只读数据时优先创建副本，不用类型断言去掉只读限制。类型层只读不替代外部输入校验；只有确需运行时防护时才冻结对象。
- 导出函数、跨模块接口与可能失败的函数显式声明参数及返回类型；局部变量优先使用推导，避免重复标注显而易见的类型。
- 外部 JSON、请求参数、存档和第三方输入先视为 `unknown`，完成运行时校验后才进入业务类型。`as T` 不是校验。
- 不新增无理由的 `any`、`as unknown as T`、非空断言 `!` 或类型检查抑制注释。第三方类型确有缺口时，将适配限制在边界，并说明原因。
- 使用可辨识联合表达互斥状态，避免多个布尔值组合出无效状态；优先复用已有领域类型，不为同一数据重复定义不同形状。
- `type` 用于联合、别名和组合，`interface` 用于对象契约；延续所在模块风格，不为形式统一批量改写。
- 可选字段代表可能缺失；`null` 代表明确的空值。不得仅凭真假判断排除合法的 `0`、`false` 或空字符串。
- 编译选项以根 `deno.json` 为准。当前 `strict: true`、`strictNullChecks: false`，不能据此假定编译器已检查空值；查找、索引、DOM
  查询等结果必须按实际可能性检查。修改编译选项另行评估范围。

## 3. 命名与函数设计

- 类型、接口和类使用 `PascalCase`；函数、变量和属性使用 `camelCase`；布尔值使用明确的 `is`、`has`、`can`
  等语义。常量沿用模块约定，真正的固定常量可用 `UPPER_SNAKE_CASE`。
- 文件命名沿用所在目录惯例，不顺带重命名现有文件。名称表达领域含义，避免含糊缩写及 `data2`、`tempResult` 等无语义名称。
- 默认使用 `const`，仅需重新赋值时使用 `let`，不使用 `var`。只读输入用 `readonly` 表达约束，但不将其当作运行时深度冻结。
- 函数围绕单一职责组织，优先提前返回。计算与 I/O、副作用尽量分离；修改传入状态的函数须在命名或接口说明中明确副作用。
- 注释说明业务限制、单位、原因和不明显的边界，不重复翻译代码。复杂参数优先使用具名对象，避免多个含义不清的布尔参数。

## 4. 模块与依赖

- `production/backend/` 放后端能力，`production/frontend/` 放浏览器交互与展示，`production/shared/` 放两端可用的规则和类型。
- shared 不依赖 frontend/backend，不访问 DOM、后端文件系统或环境变量。前后端通过共享契约协作，不相互导入实现。
- 仅作为类型使用的依赖采用
  `import type`；本地导入使用明确的源文件扩展名。优先直接导入定义模块，避免循环依赖与不必要的全量转导出。
- 不手改生成文件；浏览器产物与设计产物遵循已有构建流程。业务改动不顺带调整构建链或引入新的依赖。
- 并发操作须明确顺序、失败处理和状态归属。`Promise.all` 返回的每项 `T | Error` 都要检查，不能把 Promise 已兑现等同于业务成功。

## 5. 修改与验证

- 格式化规则和命令统一遵循上级 [编程规范](../SKILL.md)，不维护第二套格式参数。Markdown 不运行格式化。
- 修改 TypeScript 后执行覆盖改动的最小必要类型检查；完整维护源码检查入口为仓库根目录的
  `deno task --config production/deno.json check`。该任务会先构建设计产物，执行后检查 diff。
- 审查失败路径：函数是否声明 `Error`
  返回，调用方是否先检查，外部拒绝是否被捕获，是否存在主动抛出或静默忽略，以及副作用失败后状态是否仍一致。
- 不新增自动化测试、模糊测试、自动试玩或循环测试脚本。交互行为由用户手动验证，报告中区分静态检查与实际运行验证。
