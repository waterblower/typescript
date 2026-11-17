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
    } catch (cause: unknown) {
        return new Error("读取文件失败", { cause });
    }
}
```

## 2. 类型与输入边界

- 默认采用最小可见性和只读／不可变数据，仅在实际调用或状态更新需要时，放宽对应成员的可见性或可变性。
- 模块成员默认不导出
- 类成员默认 `private`
- 仅对外部调用方必需的接口使用 `public`
- 仅对子类必需的成员使用`protected`
- 导出函数、跨模块接口与可能失败的函数显式声明参数及返回类型；局部变量优先使用推导，避免重复标注显而易见的类型。
- 外部 JSON、请求参数、存档和第三方输入先视为 `unknown`，完成运行时校验后才进入业务类型
- `type` 用于联合、别名和组合
- `interface` 用于对象契约

## 3. 模块与依赖

- 仅作为类型使用的依赖采用`import type`；
- 并发操作须明确顺序、失败处理和状态归属。
- `Promise.all` 返回的每项 `T | Error` 都要检查

## 4. 测试

- 不新增自动化测试、模糊测试、自动试玩或循环测试脚本

## 5. 不要过度定义 interface

- 只有一份实现的对象，不单独定义 interface。工厂函数返回的对象由实现推导类型，需要引用时使用
  `ReturnType<typeof createX>`，签名只在实现处维护一份。
- 出现第二份实现，或需要在模块边界约束外部数据形状时，再提取 interface。

## 其他

- prefer to loops over map/reduce
- prefer to explicit `if/else` over conditional (ternary) operator `a ? b : c`
- 只要代码逻辑清晰，尽量不写注释
