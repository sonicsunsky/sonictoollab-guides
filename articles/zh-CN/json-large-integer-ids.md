---
title: "JavaScript JSON.parse 为什么会改写大整数 ID"
canonical_url: "https://sonictoollab.com/zh-CN/articles/json-large-integer-ids"
date_published: "2026-12-07"
date_modified: "2026-12-07"
category: "productivity"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/json-formatter"
---

# JavaScript JSON.parse 为什么会改写大整数 ID

如果订单 ID 在网络响应里以 `993` 结尾，进入 JavaScript 后却变成了 `992`，先保留一份原始响应。只看控制台里已经解析的对象，容易错过数字究竟在哪一层发生了变化。

## 用两条相邻 ID 复现

把下面的代码粘贴到 Node 或浏览器控制台。样例用字符串存放原始 JSON，避免 JavaScript 在执行解析前就把源码里的数字字面量舍入。

```
const raw = '[{"id":9007199254740992},{"id":9007199254740993}]'
const rows = JSON.parse(raw)
console.log(rows.map(row => row.id)) // [9007199254740992, 9007199254740992]
console.log(new Map(rows.map(row => [row.id, row])).size) // 1
```

两笔不同的订单现在拥有相同的 Map 键，后一笔覆盖前一笔。即使当前这批裸数字刚好可精确表示，安全整数范围之外也不能依赖相邻 ID 始终可区分。用响应原文、反序列化结果和 Map 的大小可以定位这三层分别发生了什么。

## 定位第一处改写数字的环节

先拿测试环境里的两条关联记录复现，比如订单和对应的退款记录。在数据库查询结果、驱动返回值、响应正文、客户端解析结果四处分别比对原始标识符与数据类型。可以把带参数的业务查询改成一条只返回测试行的只读查询，再把测试响应保存下来供前后端共同复测。按顺序比对很重要，数据库里的数字准确，并不能证明驱动交给应用的数字也准确。

1.  **数据库和驱动之间。** 用数据库自带客户端查看十进制文本，再检查 Node 应用中同一列的 `typeof`。只打印值容易遗漏从字符串到 Number 的转换。如果驱动返回的值已经错了，应优先查驱动配置、自定义类型解析器或 ORM 映射。
2.  **服务和 HTTP 响应之间。** 驱动返回精确字符串但网络响应成了裸数字，检查 DTO、验证器和响应序列化。确认测试取到的是 Network 面板的响应正文。Preview 面板里的对象可能已经被浏览器解析。
3.  **客户端和下游存储之间。** 如果响应原文有正确的数字，先比较文本解析与业务对象，再检查表格行键、缓存键和导出 CSV 的步骤。两条记录在页面同时可见，也可能在按 ID 构造的缓存里发生覆盖。

回归样本可加入有符号 64 位整数的最大值 `9223372036854775807`，再加入其前一个整数 `9223372036854775806`。这组样本覆盖比安全整数边界更远的一段范围。它们都合法，却仍可能被同一个 JavaScript Number 表示。订单号如果带前导零，再加入 `"000042"`，因为转成 BigInt 虽可保留数值，前导零会丢失。

## 根据你能控制的位置选方案

1.  **能改 API。** 服务端从数据库读取 ID 后，直接使用十进制字符串序列化，例如 `{"id":"9007199254740993"}`。检查数据库驱动是否更早把大整数转换成了 Number。已经舍入的值再转成字符串，只会保留舍入后的数字。
2.  **能拿到原始 JSON，并且运行环境支持 reviver 的 context.source。** 对已知 ID 字段读取原始数字字面量，然后保留为字符串，或按需转成 BigInt。做特性检测并验证数字格式。下面的代码在不支持这一能力时会直接报错，调用方可以转用保真解析器。
3.  **需要兼容旧运行环境。** 从 `response.text()` 读取原文，使用能保留原始数字的 JSON 解析器，按字段决定输出字符串、BigInt 或其他精确类型。用含转义引号、嵌套对象、数组、指数记法的输入验证解析器。用正则给数字加引号可能把文本字段中的内容也改掉。

### 服务端的几种常见入口

**PostgreSQL 和 pg。** node-postgres 默认把 `int8` 交给调用方时保留为字符串。排查时特别留意全局注册的类型解析器，有些项目为了让 `COUNT(*)` 表现为数字，会把同属 `int8` 的业务 ID 一起改成 Number。计数和标识符最好在各自的业务边界决定如何转换。对于单个有问题的查询，也可以明确投影为 `id::text AS id`，再核验返回的类型。

**MySQL 和 mysql2。** 同时启用 `supportBigNumbers` 与 `bigNumberStrings`，驱动会把 `BIGINT` 和 `DECIMAL` 列统一作为字符串返回。该配置会影响金额等其他字段。若你只想修改订单 ID 的表示，可以在相关查询中投影 `CAST(id AS CHAR) AS id`，保留其他列原本的契约，并用同样的边界样本复测 ORM 是否继续保留字符串。

**Go 或 Java 服务。** Go 把 JSON 解到通用 `any` 时，默认数值会变成 `float64`。必须暂存裸数字时，可在 Decoder 上启用 `UseNumber()`，再从 `json.Number.String()` 取原文。如果服务把对象继续序列化给浏览器，还需要把 ID 字段明确映射为字符串。Java 的 Jackson 可在无类型绑定中用 `USE_BIG_INTEGER_FOR_INTS` 保留整数精度，但同样需要定义出站字段类型，否则浏览器仍可能收到裸数字。已有强类型 DTO 时，优先在 DTO 处声明标识符类型并验证线上契约。

## 从原始数字字面量恢复 ID

```
const preciseRows = JSON.parse(raw, (key, value, context) => {
  if (key !== 'id') return value
  if (typeof value === 'string' && /^[0-9]+$/.test(value)) return value
  if (typeof value !== 'number' || !context?.source || !/^[0-9]+$/.test(context.source)) {
    throw new TypeError('Expected an integer ID with its original source')
  }
  return context.source
})
console.log(preciseRows.map(row => row.id)) // ['9007199254740992', '9007199254740993']
console.log(new Map(preciseRows.map(row => [row.id, row])).size) // 2
```

示例中的每个 `id` 都是非负十进制标识符。如果你的 API 在不同对象上复用 `id` 字段名，应按实际结构进一步限定。需做数学运算时，可以在验证后从字符串构造 BigInt。往外发送 JSON 时，再按接口约定显式转回字符串。原生 `JSON.stringify` 默认会拒绝包含 BigInt 的对象。

## 序列化和上线前验证

把仅用于计算的 BigInt 留在业务对象内部，在构造 HTTP 响应时显式转换指定字段。对整个应用设置 `BigInt.prototype.toJSON` 会改变其他接口和依赖包的行为。如果只为了迁移一个订单接口，优先修改这个接口的 DTO。升级客户端时，可先接受旧的数字与新的字符串，但旧数字只有通过 `Number.isSafeInteger` 检查后才转换，避免悄悄接受已经损坏的标识符。

```
const first = '9223372036854775806'
const second = '9223372036854775807'
console.log(Number(first) === Number(second)) // true

const internalOrder = { id: BigInt(second) }
try {
  JSON.stringify(internalOrder)
} catch (error) {
  console.log(error.name) // TypeError
}
const response = JSON.stringify({ id: internalOrder.id.toString() })
console.log(response) // {"id":"9223372036854775807"}
console.log(JSON.parse(response).id === second) // true
```

灰度期间可用测试流量先检查一个完整读写回路。发起测试查询后，先对照响应原文，再把返回的 ID 用于下一次查询。检查数据库仍返回原来的行、两条相邻 ID 都能出现在结果列表里、客户端按 ID 匹配时没有覆盖。做回归时断言字符串的值与类型，单测和接口测试各留一份，这样变更驱动或上线新的响应验证器时能看到错误出在哪一层。

### 检查消息队列、缓存和导出文件

如果订单服务将相同的 ID 再写入事件消息，补一条消费者测试。让测试消息携带两条相邻标识符，分别断言事件解码后的值和最终落库的外键。部分消费者会先把入站 JSON 解成通用对象，再转成业务对象，精度可能在第一次解码就丢失。还要验证去重表保留两个不同键。一个服务的 HTTP 接口返回正确，只覆盖了当前接口经过的序列化路径。

缓存中的键已经碰撞时，修好解析器只能保护新请求。旧缓存里被覆盖的记录可能没有可用的原值。先用可信数据源重建测试缓存，再比对修改前后的键集合。若系统有幂等键或退款关联，优先检查它们的审计日志和源事件，确认同一串错误数字是否曾被两笔交易共用。排查时使用脱敏样例，既能运行复现，也便于把边界条件交给其他团队核对。

导出 CSV 时，直接检查文本文件中的字段，然后用目标表格应用重新导入。很多表格程序在打开 CSV 时会推断列类型，即使文件里的数字字节完全正确，打开后也可能被改写或用科学计数法显示。让用户按文本列导入，或者提供在文件内部明确标记列类型的导出格式。用前导零样本和十六位以上标识符测试导出、打开、另存三个步骤；仅靠下载前的网页预览无法覆盖这个问题。

### 迁移接口时保持客户端兼容

如果旧版客户端要求数字类型，先确认谁依赖该字段。可以在接口版本里迁移，也可以暂时并行提供经过记录的字符串字段，待所有消费者改用它后再移除旧字段。双字段方案需要说明哪个字段是主标识符，并验证两者在安全范围内含义一致。对于超出安全范围的记录，应让老消费者收到明确的兼容性结果，避免它们继续使用不可靠的数字字段进行更新或幂等校验。

最后确认数据库查询条件也保持精确。浏览器把保留的字符串发回 API 后，有些参数验证器会习惯性地转成数字，再传给查询层。回归测试应从浏览器发送字符串开始，经过路由参数解析和数据库绑定，最终断言选中的行仍对应原始 ID。可以让两条相邻测试记录分别带不同的状态字段，验证应用读取和更新的确实是预期行。测试结束后再比较两条记录，避免更新一个 ID 时另一条被误改。

在 [JSON 格式化器](https://sonictoollab.com/zh-CN/tools/json-formatter) 里先粘贴裸数字样例，观察末位是否变化，再把两个 ID 加上引号后重试。它使用浏览器原生 `JSON.parse()`，适合重排普通 JSON。处理订单或数据库导出时，保留原件作为对照。

回归测试至少覆盖最大安全整数、紧邻的两个不同大 ID、引号包裹的同值 ID，以及数据库中需要保留前导零的字符串。端到端断言应检查原始字符串和值的类型，并确认两条记录最终都存在。

## 运行环境兼容性与检测

下表是 MDN 浏览器兼容数据中首次支持 reviver 上下文的版本。容器内的 Node、嵌入式 WebView 和受管浏览器可能采用不同引擎版本。让同一条检测在真正解析数据的进程里运行，尤其是 SSR 和浏览器都可能解析同一个响应的项目。

<table><thead><tr><th scope="col">运行环境</th><th scope="col">首个支持版本</th></tr></thead><tbody><tr><th scope="row">Chrome</th><td>114</td></tr><tr><th scope="row">Firefox</th><td>135</td></tr><tr><th scope="row">Safari</th><td>18.4</td></tr><tr><th scope="row">Node.js</th><td>21.0.0</td></tr></tbody></table>

```
let hasSource = false
JSON.parse('0', (key, value, context) => {
  if (key === '') hasSource = context?.source === '0'
  return value
})
console.log(hasSource)
```

检测为 false 时，字符串 ID 仍可用普通 JSON.parse 解析。只有既无法改接口又必须处理裸数字时，才需要从原始响应调用保真解析器。客户端如果先用了 response.json()，再尝试从已解析对象恢复原始字面量，此时已经太晚。

## 规范与参考来源

*   [RFC 8259 §6](https://www.rfc-editor.org/rfc/rfc8259#section-6)
*   [ECMAScript JSON.parse and JSON.stringify](https://tc39.es/ecma262/multipage/structured-data.html#sec-json-object)
*   [MDN Browser Compatibility Data — JSON](https://github.com/mdn/browser-compat-data/blob/main/javascript/builtins/JSON.json)
*   [node-postgres type parsers](https://github.com/brianc/node-pg-types)
*   [mysql2 connection options](https://sidorares.github.io/node-mysql2/docs/examples/connections/create-connection)
*   [Go Decoder.UseNumber](https://pkg.go.dev/encoding/json#Decoder.UseNumber)
*   [Jackson DeserializationFeature](https://github.com/FasterXML/jackson-databind/blob/2.19/src/main/java/com/fasterxml/jackson/databind/DeserializationFeature.java)

---

## 体验本文对应的在线工具

- **[JSON 格式化](https://sonictoollab.com/zh-CN/tools/json-formatter)** — JSON 美化与压缩、校验工具

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/json-large-integer-ids)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
