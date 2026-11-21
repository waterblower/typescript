# TypeScript 代码规范

既有代码不代表已经符合规范。当已有代码与本规范冲突时，新代码需要遵守本规范，而不是模仿已有的代码。如果冲突很大，告知用户。

## File and Module Organization

Put exported functions, variables, names should be at the top and private names at the bottom.

## 1. 错误处理 Error Handling

- never `throw`
- return `T | Error` for functions that might fail
- 异步函数使用 `Promise<T | Error>`
- 没有成功返回值时使用 `void | Error` 或 `Promise<void | Error>`
- 成功值不能同时是 `Error`，避免与失败分支混淆。需要将错误对象作为正常数据时，用具名对象包装成功数据。

- 禁止空 `catch`、`catch { return undefined; }` 等隐藏失败的处理。Never silently swallow an error
- 标准库、第三方库及平台 API 仍可能抛异常或拒绝 Promise。At the closest call site, use `try/catch` to convert to `Error`
  返回，捕获值按 `unknown` 处理。

## 2. 类型与输入边界

- 默认采用最小可见性和只读／不可变数据，仅在实际调用或状态更新需要时，放宽对应成员的可见性或可变性。
- 模块成员默认不导出
- default to `private`
- 仅对外部调用方必需的接口使用 `public`
- 仅对子类必需的成员使用`protected`
- 导出函数、跨模块接口与可能失败的函数显式声明参数及返回类型；局部变量优先使用推导，避免重复标注显而易见的类型。
- 外部 JSON、请求参数、存档和第三方输入先视为 `unknown`，完成运行时校验后才进入业务类型
- `type` 用于联合、别名和组合
- `interface` 用于对象契约

## 3. Module and File organization

- put types at the top
- put functions at the bottom

## Source Code Locality

- if a function is only used by a file, don't define a separate file for this function. Always put callee as close to
  caller as possible

## 4. 测试

- 不新增自动化测试、模糊测试、自动试玩或循环测试脚本

## 5. 不要过度定义 interface

- 只有一份实现的对象，不单独定义 interface。工厂函数返回的对象由实现推导类型，需要引用时使用
  `ReturnType<typeof createX>`，签名只在实现处维护一份。
- 出现第二份实现，或需要在模块边界约束外部数据形状时，再提取 interface。

## 其他

- prefer to loops over map/reduce
- prefer to explicit `if/else` over conditional (ternary) operator `a ? b : c`
- 不写注释
- don't annotate return types when it's unnecessary
- Avoid closure when a closure is not necessary.
- 不要为了解决循环引用而使用依赖注入，ES 模块之间只互相引用函数时，循环引用本身就能正常工作。
- use stake_case for function names
- avoid function overload

**Do** define 1 variable per line:
```typescript
const b = state.battle;
const layout = handLayout(b.hero.hand.length);
```

**Do not** define multiple variables on the same line:
```typescript
const b = state.battle, layout = handLayout(b.hero.hand.length);
```
