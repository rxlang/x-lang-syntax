<div align="center">

# x-lang-syntax

**x-lang（`.x` 文件）语法高亮规则**：TextMate 版（VS Code / Sublime / Atom 等）+ MT 管理器版（Android）。

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![language](https://img.shields.io/badge/x--lang-v1.0-green.svg)](https://github.com/rxlang/x-lang)

[语言仓库](https://github.com/rxlang/x-lang) · [官网](https://rxlang.github.io) · [下载安装](https://github.com/rxlang/x-lang/releases/tag/v1.0.0)

</div>

---

覆盖关键字、类型、内置函数、字面量、运算符、字符串（含 f-string / rf / raw / 三引号 / 反引号模板 / Vue 模板插值与指令）、注释、装饰器（含属性元表装饰器）、上下文关键字（`macro` / `extend` / `extension` / `by` / 属性访问器）、类型类、`app` 响应式原语、管道与类型注解等全部语法要素。

## 文件

| 文件 | 适用编辑器 |
| --- | --- |
| [`syntaxes/x-lang.tmLanguage.json`](syntaxes/x-lang.tmLanguage.json) | VS Code、Sublime Text、Atom 等所有支持 **TextMate** 语法的编辑器 |
| [`x-lang.mtsx`](x-lang.mtsx) | Android 上的 **MT 管理器**（文本编辑器语法高亮） |

> 仓库根目录也保留了一份 `x-lang.tmLanguage.json`，方便直接用 raw 链接引用。

## 1. TextMate（VS Code 等）

### 方式一：临时使用（不改插件）

安装 VS Code 扩展 **"TextMate Languages"**，或新建目录 `~/xlang-syntax/`，把语法文件放进去，然后在设置里加入：

```json
"grammars": [
  { "language": "xlang", "scopeName": "source.xlang", "path": "~/xlang-syntax/x-lang.tmLanguage.json" }
],
"files.associations": { "*.x": "xlang" }
```

### 方式二：打包成 VS Code 扩展

1. 新建目录，放入本仓库的 `syntaxes/x-lang.tmLanguage.json`。
2. 创建 `package.json`：

```json
{
  "name": "x-lang-syntax",
  "displayName": "x-lang Syntax",
  "version": "1.0.0",
  "engines": { "vscode": "^1.0.0" },
  "contributes": {
    "languages": [{
      "id": "xlang",
      "aliases": ["x-lang", "xlang"],
      "extensions": [".x"]
    }],
    "grammars": [{
      "language": "xlang",
      "scopeName": "source.xlang",
      "path": "./syntaxes/x-lang.tmLanguage.json"
    }]
  }
}
```

3. `npx vsce package` 打包后安装，或用 `yo code` 选 "New Language Support" 快速搭建。

> `scopeName` 为 `source.xlang`，与 MT 版相互独立。

## 2. MT 管理器（Android）

把 [`x-lang.mtsx`](x-lang.mtsx) 传到手机，在 MT 管理器中打开即会提示安装。安装后在文本编辑器中把语法切到 **x-lang**（后缀 `.x` 会自动识别）。

- 注释切换：`#`（由 `comment` 属性提供）
- 括号高亮：`{}` `[]` `()`（由 `bracketPairs` 提供）
- 文件头声明 `// require MT >= 2.26.9`（使用了 `defines` / `include` 匹配器与 `@BIUS` 样式修饰符），低版本 MT 安装时会给出友好提示。

若使用 [MT Syntax Skill](https://github.com/L-JINBIN/mt-syntax-skill) 维护，可用其代码样例与预览功能验证高亮效果。

## 覆盖的语法要素

| 类别 | 示例 |
| --- | --- |
| 关键字 | `if/elif/else`、`when/unless/until`、`for/while`、`def/class/interface/enum`、`async/await/go/defer/select/chan`、`xen_cmd` 等 |
| 上下文关键字 | `macro`（编译期卫生宏）、`extend`（扩展方法）、`extension`（类型扩展块 / `extension type` 名义新类型）——仅在语句起始高亮，可照常作变量/参数/字段/方法名；`class C(Base) by self.g:` 的 `by` 与 `get` / `set` / `willSet` / `didSet` / `subscript` 按声明形态高亮 |
| 类型关键字 | `concept`、`constexpr`、`implements`、`satisfies`、`instanceof`、`as` |
| 常量 | `True`、`False`、`None` |
| 内置函数 | `print`、`len`、`eval`、`exec`、`compile`、`map`、`filter`、类型类组合子 `fmap`/`ap`/`bind`/`pure`/`then_` 等（后跟 `(` 才高亮）|
| 内置模块 | 45 个内置模块名（基础 `sys`/`os`/`os.path`/`system`/`math`/`cmd`…，满血库 `hashlib`/`pathlib`/`sql`/`registry`，内置原生库 `fiso`/`socket`/`openssl`，能力层 `peg`/`quote`/`cordis`/`util`/`proxy`/`buildgraph`/`sourcemap` 等）以及语言内核 `app`（`import class app.*` / `app.*`） |
| 类型类与 app 类型 | `Functor`、`Applicative`、`Monad`；`Ref`、`Computed`、`Reactive`、`VNode`、`App` |
| app 响应式函数 | `ref`、`reactive`、`computed`、`watch`、`watch_effect`、`watchEffect`、`define_model`、`defineModel`、`create_app`、`createApp`、`is_ref`、`next_tick`、`h`（后跟 `(` 才高亮） |
| 内置类型 | `int`、`float`、`str`、`bool`、`list`、`dict`、`set`、`tuple`、`bytes`、`bytearray`、`range`、`object`，以及类型描述名 `string`、`number`、`boolean`、`array`、`any`、`unknown`、`void`、`never`（支持 `Frag[]` / `list[Frag]` / `unknown[]` 泛型注解与 `(A, B) -> R` / `Recv.(A) -> R` 函数类型注解） |
| 异常类型 | 24 个内建异常类（含 `UnboundLocalError`、`UnicodeError`、`UnicodeDecodeError`） |
| 字符串 | `"..."`、`'...'`、`"""..."""`、`'''...'''`、`f"..."`、`r"..."`、`rf"..."` / `fr"..."`、反引号 `` `...` ``（含 `${...}` 时按模板字面量类型高亮）及转义；普通字符串内支持 Vue 模板 `{{ expr }}` 插值与 `v-if` / `v-for` / `v-model` / `:attr` / `@evt` 指令高亮 |
| 数字 | `0xFF`、`0o17`、`0b1010`、`1_000`、`1.5`、`1e10` |
| 运算符 | `+ - * / % ** // << >> == != <= >= := -> \|>`、`++` / `--`、`<-`、`??`、`?.` / `?[` / `?(` 及增强赋值 |
| 装饰器 | `@deco`、`@deco2(arg=1)`；属性元表装饰器 `@route` / `@inject` / `@serialize` / `@meta` / `@attr` 同样按装饰器高亮 |
| 注释 | `# ...` |

## 校验

两套文件在提交前均通过静态校验：

- **TextMate**：JSON 解析通过（根目录副本与 `syntaxes/` 内容一致），39 个 repository 规则、全部正则均可编译，所有 `include` 引用有效。
- **MT**：结构括号配对、`styles` 风格引用、`defines`/`include()` 引用均有效；`/.../` 正则内的 `/` 已按规范转义为 `\/`。
- 注意 MT 的两种 include：`include("name")` 是**函数**，返回 defines 中的**正则片段**（写在 `match:` 里）；`{include: "name"}` 是**匹配器**，只能引用 defines 中的**匹配器定义**。

## 许可证

MIT © rxlang
