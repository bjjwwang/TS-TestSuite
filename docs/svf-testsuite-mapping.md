# SVF Test-Suite: 工具与测试用例映射分析

## 概述

Test-Suite 包含约 **847 个手写测试用例**，分布在 16 个目录中。
所有测试输入均为 **LLVM bitcode（.bc 文件）**，存放在 `test_cases_bc/` 下。
对应的 C/C++ 源码存放在 `src/` 下，按相同目录结构组织。

---

## 一、工具 → 测试用例映射

### 1. `wpa`（Whole-Program Analysis，全程序指针分析）

| 命令 | 测试目录 | 用例数 | ctest 命令 |
|------|---------|--------|-----------|
| `wpa -ander` | `basic_c_tests` | 62 | `ctest -R wpa_tests` |
| `wpa -ander` | `basic_cpp_tests` | 52 | `ctest -R wpa_tests` |
| `wpa -fspta` | `fs_tests` | 26 | `ctest -R wpa_tests` |
| `wpa -vfspta` | `vfs_tests` | 0（目录不存在） | `ctest -R wpa_tests` |
| `wpa -type -stat=false` | `objtype_tests` | 5 | `ctest -R objtype` |
| `wpa -vfspta -dump-vfg` | `crux-bc`（dc/bc/libbz2.so/bunzip2/htop） | 5 | `ctest -R diff-perf-cruxbc-small` |
| `wpa -ander` | `crux-bc`（libcurl.so/bash） | 2 | `ctest -R diff-perf-cruxbc-big` |

**说明**：`wpa` 是最核心的工具，覆盖 Andersen、Flow-sensitive、VFlow-sensitive 三种指针分析算法。
`basic_c_tests` 和 `basic_cpp_tests` 测试经典 C/C++ 指针场景（结构体、数组、函数指针、继承等）。

---

### 2. `dvf`（Data-Value Flow Analysis，数据值流分析）

| 命令 | 测试目录 | 用例数 | ctest 命令 |
|------|---------|--------|-----------|
| `dvf -dfs -print-pts=false` | `fs_tests` | 26 | `ctest -R dvf_tests` |
| `dvf -cxt -print-pts=false` | `cs_tests` | 33 | `ctest -R dvf_tests` |

**说明**：`dvf` 做流敏感（DFS）和上下文敏感（CXT）分析，复用 `fs_tests` 目录，
`cs_tests` 专为上下文敏感设计，包含调用链追踪、递归等场景。

---

### 3. `mta`（Multithreaded Analysis，多线程分析）

| 命令 | 测试目录 | 用例数 | ctest 命令 |
|------|---------|--------|-----------|
| `mta` | `mta` | 59 | `ctest -R dvf_tests`（与 dvf 共用 pattern） |

**说明**：`mta` 目录测试多线程场景的数据竞争、线程间指针别名等。
验证宏在 `aliascheck.h` 中（`RC_ACCESS`、`CXT_THREAD`、`TCT_ACCESS` 等）。

---

### 4. `saber`（Bug Detection，漏洞检测）

| 命令 | 测试目录 | 用例数 | ctest 命令 |
|------|---------|--------|-----------|
| `saber -leak -valid-tests -stat=false` | `mem_leak` | 92 | `ctest -R mem_leak` |
| `saber -dfree -valid-tests -stat=false` | `double_free` | 47 | `ctest -R double_free` |

**说明**：基于路径敏感 SVFG 的漏洞检测。验证宏在 `memleak_check.h` / `doublefree_check.h` 中：
- `SAFEMALLOC()` — 预期被正确释放
- `NFRMALLOC()` — 预期永不释放（泄漏）
- `PLKMALLOC()` — 预期部分路径泄漏
- `CLKMALLOC()` — 预期上下文泄漏

---

### 5. `ae`（Abstract Execution，抽象执行）

| 命令 | 测试目录 | 用例数 | ctest 命令 |
|------|---------|--------|-----------|
| `ae` | `ae_assert_tests` | 108 | `ctest -R ae_assert_tests` |
| `ae -ae-sparsity=semi-sparse` | `ae_assert_tests` | 108 | `ctest -R semi_sparse_ae_assert_tests` |
| `ae -overflow -field-limit=1024` | `ae_overflow_tests` | 63 | `ctest -R ae_overflow_tests` |
| `ae -overflow -handle-recur=widen-narrow -field-limit=1024` | `ae_overflow_tests` | 63 | `ctest -R ae_recursion_tests` |
| `ae -overflow -handle-recur=widen-narrow -field-limit=1024 -widen-delay=10` | `ae_recursion_tests` | 33 | `ctest -R ae_recursion_tests` |
| `ae -null-deref` | `ae_nullptr_deref_tests` | 80 | `ctest -R ae_nullptr_deref_tests` |
| `ae -symabs`（无输入文件，单元测试） | — | 1 | `ctest -R symabs` |
| `ae -aetest`（无输入文件，单元测试） | — | 1 | `ctest -R aetest` |

**所有 ae 模式均有 `-ae-sparsity=semi-sparse` 变体（semi_sparse_* 系列）。**

**说明**：AE 测试使用源码级 CHECK 注释 + `svf_assert()` API 进行验证，例如：
```c
// CHECK: ^unsat$
svf_assert(x > 0);
```
这是所有工具中**最接近源码级**的测试形式，无需编译期注入。

---

### 6. `cfl`（Context-Free Language Reachability）

| 命令 | 测试目录 | 用例数 | ctest 命令 |
|------|---------|--------|-----------|
| `cfl -grammar=PAGGrammar.txt -pocr-alias` | `basic_c_tests` + `basic_cpp_tests` | 62+52 | `ctest -R cfl_tests` |
| `cfl -grammar=PAGGrammar.txt -pocr-hybrid` | `basic_c_tests` 仅 | 62 | `ctest -R cfl_tests` |
| `cfl -grammar=PEGGrammar.txt -peg-transfer` | `basic_c_tests` 仅 | 62 | `ctest -R cfl_tests` |
| `cfl -grammar=VFGGrammar.txt -cflsvfg` | `basic_c_tests` 仅 | 62 | `ctest -R cfl_tests` |
| `cfl -grammar=PAGGrammar.txt` | `basic_c_tests` 仅 | 62 | `ctest -R cfl_tests` |

**说明**：CFL 工具复用 `basic_c_tests` 和 `basic_cpp_tests` 的 bitcode，
用不同 grammar 文件驱动别名分析，grammar 文件在 SVF 源码的 `svf/include/CFL/grammar/` 下。

---

### 7. `svf-ex`（差分 read/write 测试）

| 命令对 | 测试目录 | ctest 命令 |
|--------|---------|-----------|
| `svf-ex -ander -write-ander=ir_annotator` vs `-read-ander=ir_annotator` | `basic_c_tests`, `basic_cpp_tests`, `complex_tests`, `fs_tests` | `ctest -R diff_tests-wr-ander` |
| `wpa -ander -write-svfg=read_write_file` vs `-read-svfg=read_write_file` | `crux-bc`（bc/dc/xxd/libbz2.so/bzip2recover） | `ctest -R diff_tests-wr-svfg-cruxbc` |

**说明**：差分测试框架通过 `diff_tests/difftest.py` 驱动，比对两次运行的输出是否一致，
用于验证序列化/反序列化的正确性，以及不同算法在相同输入上的等价性。

---

### 8. `graphdb-*`（数据库持久化，write + read 成对运行）

每个 graphdb 测试都执行 **write2db → read-from-db** 两阶段，两阶段都成功才算 pass。

| 工具 | 命令参数 | 测试目录 | ctest 命令 |
|------|---------|---------|-----------|
| `graphdb-wpa` | `-ander` | `basic_c_tests`, `basic_cpp_tests` | `ctest -R graphdb-wpa_tests` |
| `graphdb-wpa` | `-fspta` | `fs_tests` | `ctest -R graphdb-wpa_tests` |
| `graphdb-wpa` | `-vfspta` | `vfs_tests`（空） | `ctest -R graphdb-wpa_tests` |
| `graphdb-wpa` | `-type` | `objtype_tests` | `ctest -R graphdb-objtype_tests` |
| `graphdb-dvf` | `-dfs -print-pts=false` | `fs_tests` | `ctest -R graphdb-dvf_tests` |
| `graphdb-dvf` | `-cxt -print-pts=false` | `cs_tests` | `ctest -R graphdb-dvf_tests` |
| `graphdb-mta` | （无额外参数） | `mta` | `ctest -R graphdb-dvf_tests` |
| `graphdb-saber` | `-leak -valid-tests -stat=false` | `mem_leak` | `ctest -R graphdb-saber_tests` |
| `graphdb-saber` | `-dfree -valid-tests -stat=false` | `double_free` | `ctest -R graphdb-saber_double_free_test` |

---

### 未被注册到 CMakeLists.txt 的目录

| 目录 | 用例数 | 状态 |
|------|--------|------|
| `path_tests` | 22 | 目录存在，未注册测试 |
| `cpp_types` | 1 | 目录存在，未注册测试 |

---

## 二、各工具测试输入汇总

| 工具 | 输入类型 | 关键输入目录 |
|------|---------|------------|
| `wpa` | `.bc` 文件 | `basic_c_tests`, `basic_cpp_tests`, `fs_tests`, `objtype_tests`, `crux-bc` |
| `dvf` | `.bc` 文件 | `fs_tests`, `cs_tests` |
| `mta` | `.bc` 文件 | `mta` |
| `saber` | `.bc` 文件 | `mem_leak`, `double_free` |
| `ae` | `.bc` 文件 | `ae_assert_tests`, `ae_overflow_tests`, `ae_nullptr_deref_tests`, `ae_recursion_tests` |
| `cfl` | `.bc` 文件 + grammar `.txt` 文件 | `basic_c_tests`, `basic_cpp_tests` |
| `svf-ex` | `.bc` 文件（成对） | `basic_c_tests`, `basic_cpp_tests`, `complex_tests`, `fs_tests` |
| `graphdb-*` | `.bc` 文件（write+read） | 与对应非 graphdb 工具相同 |

---

## 三、前端换成 Tree-Sitter 后的测试策略

### 精确的替换范围

用户的目标是**只替换 LLVM IR 这一层**，SVFIR 及其下游完全不变。两种 pipeline 对比如下：

```
【现在 - LLVM 路径】
C/C++ 源码
    │
    ▼ Clang 编译
LLVM IR (.bc 文件)          ← 当前测试输入
    │
    ▼ SVF LLVMModule2SVFIRBuilder
SVFIR
    │
    ▼
PAG / ICFG / SVFG / CallGraph
    │
    ▼
wpa / dvf / mta / saber / ae / cfl ...（分析工具，不变）

【目标 - Tree-Sitter 路径】
C/C++ 源码                  ← 新的测试输入
    │
    ▼ Tree-Sitter parser
CST（Concrete Syntax Tree）
    │
    ▼ 新的 TreeSitter2SVFIRBuilder（待实现）
SVFIR                       ← 从这里开始完全相同
    │
    ▼
PAG / ICFG / SVFG / CallGraph
    │
    ▼
wpa / dvf / mta / saber / ae / cfl ...（完全不变）
```

**关键推论**：
- 所有分析工具（wpa/dvf/mta/saber/ae/cfl）的逻辑**零修改**
- 测试的**预期结果不变**（同一份源码，SVFIR 应该等价，分析结论应该相同）
- 唯一的变量是：**Tree-Sitter CST → SVFIR 的翻译是否正确**
- 测试的本质变成了：**验证新 frontend 构建的 SVFIR 与 LLVM frontend 的等价性**

---

### 核心技术挑战：从 CST 到 SVFIR 的语义鸿沟

LLVM IR 在交给 SVF 之前，Clang 已经完成了大量语义分析工作。
Tree-Sitter 只做语法解析（生成 CST），这些工作需要在 `TreeSitter2SVFIRBuilder` 中重新实现：

| 语义信息 | LLVM IR 如何提供 | Tree-Sitter CST 的状态 | 需要新实现 |
|---------|----------------|----------------------|-----------|
| 名字解析 | 已完成（每个 use 直接引用 def） | 只有原始标识符字符串 | 作用域分析、符号表 |
| 类型信息 | 每条指令带完整类型 | 无（需推导） | 类型推断 |
| SSA 形式 | 天然 SSA（每个值只赋值一次） | 普通赋值语句 | SSA 构建或等价处理 |
| 控制流图 | 显式 BasicBlock + terminator | if/for/while 嵌套结构 | CFG 构建 |
| 内存操作 | `alloca` / `load` / `store` / `getelementptr` | 变量声明 / `*p` / `p->f` / `p[i]` | 内存模型映射 |
| 函数调用 | `call` 指令，参数类型明确 | 函数调用表达式 | 调用图构建 |
| 指针算术 | `getelementptr` with indices | `p + n`、`p->field`、`p[i]` | GEP 等价计算 |
| C++ 虚函数 | vtable 已降级为 `load` + `call` | 类声明 + 虚函数调用语法 | 虚函数表分析 |
| 线程操作 | `call @pthread_create(...)` 等 | 同，但无类型保证 | 线程 API 识别 |

---

### 测试策略：差分验证是核心手段

由于 SVFIR 及下游不变，**最有价值的测试策略**是：
对同一份源码同时跑两条 pipeline，比较 SVFIR（或最终分析结果）是否一致。

```
同一份 .c 源码
    ├─ LLVM 路径 → SVFIR_llvm → 分析结果 A
    └─ Tree-Sitter 路径 → SVFIR_ts → 分析结果 B

测试通过条件：结果 A == 结果 B
```

这可以复用现有的 `diff_tests/difftest.py` 框架，只需增加一种新的命令对比模式。
现有 `test_cases_bc/` 里的 `.bc` 文件在过渡期内仍有价值，作为 LLVM 路径的 ground truth。

---

### 各工具的测试迁移分析

**重要修正**：由于 SVFIR 下游不变，之前认为"验证宏需要重新设计"是错误的。
`aliascheck.h` 中的 `MUSTALIAS(p,q)` 等宏展开后在 LLVM IR 中以特定的函数调用或全局变量形式存在，
SVF 在 SVFIR 构建时识别这些 pattern 并转换为验证节点。
**新 frontend 只需在 CST→SVFIR 阶段同样识别这些函数调用即可**，宏本身不需要修改。

#### 难度：低 -- `ae` 工具（`ae_assert_tests` / `ae_overflow_tests` / `ae_nullptr_deref_tests`）

**优势**：
- `svf_assert(expr)` 是普通函数调用，CST 中天然可识别
- `// CHECK: ^unsat$` 是注释，Tree-Sitter 可直接解析
- AE 的分析核心是数值区间/抽象域，对 CFG 的构建精度要求相对明确

**测试输入变化**：
```bash
# 现在：
ae test_cases_bc/ae_assert_tests/BASIC_xxx.bc

# 迁移后：
ae src/ae_assert_tests/BASIC_xxx.c
```

#### 难度：中 -- `wpa -ander`（`basic_c_tests`, `basic_cpp_tests`）

**优势**：
- Andersen 分析对 SSA 精确性要求不如流敏感分析高
- `MUSTALIAS`/`NOALIAS` 宏只需在 CST→SVFIR 时识别函数名即可，不需要宏系统配合
- 62 个 basic_c_tests 覆盖了最典型的指针场景，是验证 frontend 核心能力的最佳用例集

**主要挑战**：名字解析和内存模型建立（局部变量、堆分配、全局变量的 SVFIR 节点映射）

#### 难度：中高 -- `saber`（`mem_leak`, `double_free`）

**主要挑战**：`saber` 依赖完整且精确的 SVFG（Static Value-Flow Graph），
SVFG 构建于 SVFIR 之上，精度直接影响漏报/误报率。
`SAFEMALLOC`/`NFRMALLOC` 等宏同理，只需 frontend 识别函数名。

#### 难度：高 -- `dvf -fspta`/`-cxt`，`mta`

**主要挑战**：
- 流敏感分析需要精确的 CFG（基本块划分、phi 节点等价处理）
- 上下文敏感分析需要精确的调用图
- `mta` 需要识别线程 API（`pthread_create` 等）并建模线程间关系

#### 难度：极高 -- `crux-bc` 真实程序

**根本问题**：`crux-bc` 下是**第三方预编译 bitcode**，没有源码。
过渡期内这部分测试只能继续用 LLVM 路径，或替换为有源码的真实程序（如从源码编译的 coreutils 等）。

---

### 建议迁移路线图

```
第一阶段：验证 frontend 基础可用性
  目标：ae 工具跑通 ae_assert_tests（108 个用例）
  核心工作：
    - Tree-Sitter C 语法解析 -> 识别 svf_assert() 调用
    - 基础 CFG 构建（顺序语句、if/else、循环）
    - 基础内存模型（局部变量、简单指针）
  验证命令：ctest -R ae_assert_tests

第二阶段：验证指针分析 frontend
  目标：wpa -ander 跑通 basic_c_tests（62 个用例）
  核心工作：
    - 完整名字解析 + 符号表
    - 堆分配（malloc/new）和全局变量建模
    - aliascheck.h 宏的函数名识别
    - 可用差分测试验证：比对 LLVM 路径和 Tree-Sitter 路径的别名分析结果
  验证命令：ctest -R wpa_tests（basic_c 部分）

第三阶段：C++ 支持
  目标：wpa -ander 跑通 basic_cpp_tests（52 个用例）
  核心工作：虚函数表、继承、构造/析构、STL 容器

第四阶段：流敏感与上下文敏感
  目标：dvf 跑通 fs_tests + cs_tests
  核心工作：精确 CFG、SSA 等价处理、调用图精化

第五阶段：漏洞检测
  目标：saber 跑通 mem_leak + double_free
  核心工作：SVFG 精度验证

第六阶段：多线程与真实程序
  目标：mta 跑通 mta 目录；替换 crux-bc
```

---

### 关键结论（修订版）

1. **替换范围明确**：只有 LLVM IR -> SVFIR 这一步被替换，下游所有工具和分析逻辑零修改。
   测试的目标是**验证 Tree-Sitter frontend 产生等价 SVFIR**，而不是验证分析算法。

2. **验证宏无需修改**：`aliascheck.h`、`memleak_check.h` 等头文件的宏不需要重设计，
   只需新 frontend 在构建 SVFIR 时正确识别对应函数调用即可。

3. **差分测试是过渡期最强武器**：在 `.bc` 文件还存在的过渡期，
   同一份源码跑两条 pipeline 比较结果，可以精确定位 frontend 的构建缺陷。

4. **`src/` 目录是完整的测试资产**：所有 847 个用例的 C/C++ 源码均已存在，
   直接作为新 frontend 的输入，无需重新编写测试。

5. **最大的工程挑战是语义鸿沟**：Tree-Sitter 只提供语法树，
   名字解析、类型推断、CFG 构建、内存模型建立都需要在 `TreeSitter2SVFIRBuilder` 中实现，
   这是 Clang/LLVM frontend 已经做好的事情。
