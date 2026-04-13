# ZeroClaw Rust 学习计划

**目标**：从 Rust 初学者到能够理解并贡献 ZeroClaw 项目  
**预计时间**：8-12 周（根据每日学习时间调整）  
**学习方式**：理论 + 实践 + 项目代码阅读

---

## 📚 学习路线图

```
Week 1-2   → Rust 基础语法
   ↓
Week 3-4   → Rust 核心概念
   ↓
Week 5     → 异步编程与 Tokio
   ↓
Week 6     → Cargo 与项目结构
   ↓
Week 7     → Trait 与泛型
   ↓
Week 8     → 安全与错误处理
   ↓
Week 9-10  → ZeroClaw 代码阅读
   ↓
Week 11-12 → 实践贡献
```

---

## 📅 第 1-2 周：Rust 基础语法

### 目标
掌握 Rust 的基本语法和概念，能够编写简单的程序

### 学习资源
- [Rust 官方教程](https://doc.rust-lang.org/book/)
- [Rust By Example](https://doc.rust-lang.org/rust-by-example/)
- [The Rust Programming Language](https://doc.rust-lang.org/book/)（中文版：[Rust 语言圣经](https://course.rs/)）

### 每日任务

#### Day 1-2：环境搭建与 Hello World
- [ ] 安装 Rust（使用 rustup）
- [ ] 配置开发环境（VS Code + Rust Analyzer）
- [ ] 编写第一个 Rust 程序
- [ ] 理解 `cargo new` 和 `cargo build`

```bash
# 安装 Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 创建新项目
cargo new hello-rust
cd hello-rust
cargo run
```

#### Day 3-4：变量与数据类型
- [ ] 可变变量（`let mut`）
- [ ] 数据类型（整数、浮点数、布尔、字符）
- [ ] 复合类型（元组、数组）
- [ ] 类型推断

```rust
let mut x = 5;
x = 10;

let tuple: (i32, f64, bool) = (1, 2.5, true);
let arr: [i32; 3] = [1, 2, 3];
```

#### Day 5-6：控制流
- [ ] `if` 表达式
- [ ] `match` 表达式
- [ ] `loop`、`while`、`for` 循环
- [ ] `break` 和 `continue`

```rust
let number = 3;
if number < 5 {
    println!("小于 5");
} else {
    println!("大于等于 5");
}

match number {
    1 => println!("一"),
    2 => println!("二"),
    _ => println!("其他"),
}
```

#### Day 7-8：函数
- [ ] 函数定义与参数
- [ ] 返回值
- [ ] 语句与表达式
- [ ] 作用域与生命周期（初步）

```rust
fn add(x: i32, y: i32) -> i32 {
    x + y
}

fn main() {
    let result = add(5, 3);
    println!("结果: {}", result);
}
```

#### Day 9-10：字符串与集合
- [ ] 字符串（`String` 和 `&str`）
- [ ] 向量（`Vec<T>`）
- [ ] 哈希映射（`HashMap`）
- [ ] 集合操作

```rust
let mut s = String::from("Hello");
s.push_str(", World!");

let mut map = HashMap::new();
map.insert("key", "value");
```

#### Day 11-12：结构体与枚举
- [ ] 结构体定义与使用
- [ ] 方法（`impl`）
- [ ] 枚举（`enum`）
- [ ] `Option` 和 `Result`

```rust
struct User {
    username: String,
    email: String,
    active: bool,
}

impl User {
    fn &self {
        println!("用户名: {}", self.username);
    }
}

enum Color {
    Red,
    Green,
    Blue,
}
```

#### Day 13-14：包管理与模块
- [ ] `Cargo.toml` 配置
- [ ] 模块系统（`mod`）
- [ ] `pub` 关键字
- [ ] 使用外部包

```toml
[dependencies]
serde = "1.0"
tokio = { version = "1.0", features = ["full"] }
```

```rust
mod network {
    pub fn connect() {
        println!("连接中...");
    }
}

use std::collections::HashMap;
```

### 实践项目
1. **命令行计算器**：支持加减乘除
2. **待办事项列表**：使用 `Vec` 存储任务
3. **联系人管理**：使用 `HashMap` 存储联系人信息

---

## 📅 第 3-4 周：Rust 核心概念

### 目标
深入理解 Rust 的所有权、借用、生命周期等核心概念

### 学习资源
- [Rust 官方教程 - 所有权章节](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- [Rust 借用检查器详解](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)

### 每日任务

#### Day 15-16：所有权（Ownership）
- [ ] 所有权规则
- [ ] 内存模型（栈与堆）
- [ ] 移动语义（Move）
- [ ] 克隆（`clone`）

```rust
let s1 = String::from("Hello");
let s2 = s1; // s1 被移动，不能再使用
// println!("{}", s1); // 错误！

let s3 = s2.clone(); // 深拷贝
println!("s2: {}, s3: {}", s2, s3);
```

#### Day 17-18：借用（Borrowing）
- [ ] 不可变借用（`&T`）
- [ ] 可变借用（`&mut T`）
- [ ] 借用规则
- [ ] 悬垂引用

```rust
let mut s = String::from("Hello");
let r1 = &s; // 不可变借用
let r2 = &s; // 可以有多个不可变借用
// let r3 = &mut s; // 错误！不能同时有可变借用

println!("{}, {}", r1, r2);
```

#### Day 19-20：切片（Slices）
- [ ] 字符串切片（`&str`）
- [ ] 数组切片（`&[T]`）
- [ ] 切片引用规则

```rust
let s = String::from("Hello World");
let word = &s[0..5]; // "Hello"

let arr = [1, 2, 3, 4, 5];
let slice = &arr[1..3]; // [2, 3]
```

#### Day 21-22：结构体高级用法
- [ ] 元组结构体
- [ ] 单元结构体
- [ ] `Debug` trait
- [ ] `Drop` trait

```rust
struct Point(i32, i32); // 元组结构体

struct Unit; // 单元结构体

#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}
```

#### Day 23-24：错误处理（初步）
- [ ] `panic!` 宏
- [ ] `Result` 类型
- [ ] `?` 运算符
- [ ] 自定义错误

```rust
fn read_file(path: &str) -> Result<String, std::io::Error> {
    std::fs::read_to_string(path)
}

fn main() {
    let content = read_file("test.txt")?;
    println!("{}", content);
}
```

#### Day 25-26：测试
- [ ] 单元测试（`#[test]`）
- [ ] 集成测试
- [ ] 测试结果断言
- [ ] 测试文档示例

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        assert_eq!(add(2, 3), 5);
    }
}
```

#### Day 27-28：泛型与 trait（初步）
- [ ] 泛型函数
- [ ] 泛型结构体
- [ ] Trait 定义
- [ ] Trait 实现

```rust
fn largest<T: Ord>(list: &[T]) -> T {
    let mut largest = list[0];
    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }
    largest
}

trait Summary {
    fn summarize(&self) -> String;
}
```

### 实践项目
1. **文件读写工具**：读取、写入、追加文件
2. **简单的数据库**：使用结构体存储数据
3. **命令行工具**：实现一个简单的 `grep` 工具

---

## 📅 第 5 周：异步编程与 Tokio

### 目标
理解 Rust 的异步编程模型，掌握 Tokio 的基本使用

### 学习资源
- [Tokio 官方教程](https://tokio.rs/tokio/tutorial)
- [Rust 异步编程](https://rust-lang.github.io/async-book/)

### 每日任务

#### Day 29-30：理解异步编程
- [ ] 同步 vs 异步
- [ ] `async`/`await` 语法
- [ ] `Future` trait
- [ ] 任务（Task）

```rust
use std::time::{Duration, Instant};

async fn hello() {
    println!("Hello");
    tokio::time::sleep(Duration::from_secs(1)).await;
    println!("World");
}

#[tokio::main]
async fn main() {
    let start = Instant::now();
    hello().await;
    println!("耗时: {:?}", start.elapsed());
}
```

#### Day 31-32：Tokio 基础
- [ ] `#[tokio::main]` 宏
- [ ] `tokio::spawn`（.spawn）
- [ ] `tokio::time`（定时器）
- [ ] `tokio::select!`（选择）

```rust
#[tokio::main]
async fn main() {
    let handle = tokio::spawn(async {
        println!("后台任务");
        42
    });

    let result = handle.await.unwrap();
    println!("结果: {}", result);
}
```

#### Day 33-34：Tokio 实用技巧
- [ ] 通道（`mpsc`）
- [ ] 互斥锁（`Mutex`）
- [ ] 原子操作（`Atomic`）
- [ ] 任务句柄

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(100);

    tokio::spawn(async move {
        tx.send("Hello").await.unwrap();
    });

    if let Some(msg) = rx.recv().await {
        println!("收到: {}", msg);
    }
}
```

#### Day 35-36：Tokio 网络编程
- [ ] TCP 客户端/服务器
- [ ] UDP 编程
- [ ] HTTP 客户端（`reqwest`）
- [ ] WebSocket（`tokio-tungstenite`）

```rust
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    
    loop {
        let (mut socket, _) = listener.accept().await?;
        
        tokio::spawn(async move {
            let mut buffer = [0; 1024];
            socket.read(&mut buffer).await?;
            socket.write(&buffer).await?;
        });
    }
}
```

### 实践项目
1. **异步文件下载器**：并发下载多个文件
2. **聊天服务器**：使用 TCP 实现简单的聊天服务器
3. **HTTP 客户端**：使用 `reqwest` 调用 API

---

## 📅 第 6 周：Cargo 与项目结构

### 目标
理解 Cargo 的工作原理，掌握大型项目的组织方式

### 学习资源
- [Cargo 手册](https://doc.rust-lang.org/cargo/)
- [Rust 项目实战](https://rust-lang-nursery.github.io/rust-cookbook/)

### 每日任务

#### Day 37-38：Cargo 高级配置
- [ ] `Cargo.toml` 详解
- [ ] 依赖版本管理
- [ ] 特性（Features）
- [ ] 工作空间（Workspaces）

```toml
[package]
name = "my-project"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }

[features]
default = []
full = ["serde/derive", "tokio/full"]

[workspace]
members = [
    "crates/core",
    "crates/network",
]
```

#### Day 39-40：工作空间（Workspaces）
- [ ] 多包项目结构
- [ ] 模块依赖管理
- [ ] 工作空间测试
- [ ] 工作空间构建

```
my-project/
├── Cargo.toml
├── Cargo.lock
├── src/
│   └── main.rs
└── crates/
    ├── Cargo.toml
    └── src/
        └── lib.rs
```

#### Day 41-42：构建配置
- [ ] Profile 配置（Debug/Release）
- [ ] 自定义 Profile
- [ ] 构建脚本（`build.rs`）
- [ ] 环境变量

```toml
[profile.release]
opt-level = "z"    # 优化大小
lto = "fat"        # 完全 LTO
strip = true       # 移除调试符号

[profile.bench]
inherits = "release"
```

#### Day 43-44：文档与示例
- [ ] Rustdoc 生成文档
- [ ] 文档测试（`cargo test --doc`）
- [ ] 示例代码（`examples/`）
- [ ] README 编写

```bash
# 生成文档
cargo doc --open

# 运行文档测试
cargo test --doc

# 运行示例
cargo run --example my-example
```

### 实践项目
1. **多包项目**：将之前的项目拆分为工作空间
2. **构建脚本**：编写 `build.rs` 生成代码
3. **示例代码**：为项目添加示例

---

## 📅 第 7 周：Trait 与泛型

### 目标
深入理解 Trait 系统，掌握泛型编程

### 学习资源
- [Rust 官方教程 - Trait](https://doc.rust-lang.org/book/ch10-02-traits.html)
- [Rust 高级编程](https://doc.rust-lang.org/nomicon/)

### 每日任务

#### Day 45-46：Trait 深入
- [ ] Trait 定义与实现
- [ ] 默认方法
- [ ] Trait bound
- [ ] `impl Trait` 语法

```rust
trait Summary {
    fn summarize(&self) -> String {
        String::from("(Read more...)")
    }
}

fn notify<T: Summary>(item: &T) {
    println!("通知: {}", item.summarize());
}
```

#### Day 47-48：泛型高级用法
- [ ] 泛型函数
- [ ] 泛型结构体
- [ ] 泛型 Trait
- [ ] 生命周期注解

```rust
struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }
}

fn largest<T: Ord>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list.iter() {
        if item > largest {
            largest = item;
        }
    }
    largest
}
```

#### Day 49-50：生命周期
- [ ] 引用生命周期
- [ ] 生命周期注解
- [ ] 生命周期省略规则
- [ ] 静态生命周期

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

fn main() {
    let s1 = String::from("Hello");
    let s2 = String::from("World!");
    let result = longest(&s1, &s2);
    println!("最长的字符串: {}", result);
}
```

#### Day 51-52：常用 Trait
- [ ] `Clone`、`Copy`
- [ ] `Debug`、`Display`
- [ ] `From`、`Into`
- [ ] `Default`、`PartialEq`

```rust
#[derive(Debug, Clone, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

impl Default for Point {
    fn default() -> Self {
        Self { x: 0, y: 0 }
    }
}

impl From<(i32, i32)> for Point {
    fn from(value: (i32, i32)) -> Self {
        Self { x: value.0, y: value.1 }
    }
}
```

#### Day 53-54：Trait 对象
- [ ] `dyn Trait`
- [ ] 对象安全
- [ ] Trait 对象 vs 泛型
- [ ] `Sized` trait

```rust
trait Draw {
    fn draw(&self) -> String;
}

struct Button;
impl Draw for Button {
    fn draw(&self) -> String {
        "Button drawn".to_string()
    }
}

struct TextBox;
impl Draw for TextBox {
    fn draw(&self) -> String {
        "TextBox drawn".to_string()
    }
}

fn render(component: &dyn Draw) {
    println!("{}", component.draw());
}
```

### 实践项目
1. **Trait 实现**：为结构体实现多个 Trait
2. **泛型容器**：实现一个泛型栈或队列
3. **Trait 对象**：实现一个绘图系统

---

## 📅 第 8 周：安全与错误处理

### 目标
掌握 Rust 的安全机制和错误处理模式

### 学习资源
- [Rust 安全编码指南](https://rust-lang.github.io/security/)
- [Error Handling in Rust](https://doc.rust-lang.org/book/ch09-00-error-handling.html)

### 每日任务

#### Day 55-56：错误处理深入
- [ ] `Result` 类型
- [ ] `?` 运算符
- [ ] `anyhow` crate
- [ ] `thiserror` crate

```rust
use anyhow::{Context, Result};
use thiserror::Error;

#[derive(Error, Debug)]
enum MyError {
    #[error("文件未找到: {0}")]
    NotFound(String),
    #[error("权限错误: {0}")]
    Permission(String),
}

fn read_file(path: &str) -> Result<String> {
    std::fs::read_to_string(path)
        .with_context(|| format!("无法读取文件: {}", path))
}
```

#### Day 57-58：安全模式
- [ ] 输入验证
- [ ] 边界检查
- [ ] 类型安全
- [ ] 不安全代码（`unsafe`）

```rust
fn safe_divide(a: i32, b: i32) -> Option<i32> {
    if b == 0 {
        None
    } else {
        Some(a / b)
    }
}

fn unsafe_example() {
    unsafe {
        // 不安全代码
    }
}
```

#### Day 59-60：内存安全
- [ ] 所有权回顾
- [ ] 借用检查器
- [ ] 内存泄漏检测
- [ ] 循环引用

#### Day 61-62：并发安全
- [ ] `Send` trait
- [ ] `Sync` trait
- [ ] 线程安全集合
- [ ] 原子操作

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let counter = Arc::clone(&counter);
    let handle = thread::spawn(move || {
        let mut num = counter.lock().unwrap();
        *num += 1;
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}

println!("结果: {}", *counter.lock().unwrap());
```

### 实践项目
1. **自定义错误类型**：为项目定义错误类型
2. **安全 API**：实现一个带输入验证的 API
3. **并发程序**：实现一个并发下载器

---

## 📅 第 9-10 周：ZeroClaw 代码阅读

### 目标
理解 ZeroClaw 的架构和核心实现

### 学习资源
- [ZeroClaw 项目结构](https://github.com/zeroclaw-labs/zeroclaw)
- [ZeroClaw 文档](https://github.com/zeroclaw-labs/zeroclaw/tree/master/docs)

### 每日任务

#### Day 63-64：项目结构分析
- [ ] 目录结构理解
- [ ] `Cargo.toml` 分析
- [ ] 依赖关系图
- [ ] Feature 标志

```
zeroclaw/
├── src/
│   ├── main.rs          # 入口点
│   ├── lib.rs           # 库导出
│   ├── agent/           # Agent 编排
│   ├── gateway/         # 网关服务器
│   ├── channels/        # 消息渠道
│   ├── providers/       # LLM 提供商
│   ├── tools/           # 工具系统
│   ├── memory/          # 记忆系统
│   ├── security/        # 安全系统
│   └── ...
├── crates/              # 工作空间
├── docs/                # 文档
└── tests/               # 测试
```

#### Day 65-66：入口点分析
- [ ] `main.rs` 流程
- [ ] CLI 参数解析（`clap`）
- [ ] 命令路由
- [ ] 配置加载

```rust
// src/main.rs
#[derive(Parser)]
#[command(name = "zeroclaw")]
#[command(about = "ZeroClaw AI Assistant")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Onboard,
    Agent {
        message: Option<String>,
    },
    Gateway {
        #[arg(short, long)]
        port: Option<u16>,
    },
}
```

#### Day 67-68：Agent 模块分析
- [ ] `Agent` 结构体
- [ ] 编排循环
- [ ] 工具调用
- [ ] 提示词构建

```rust
// src/agent/mod.rs
pub struct Agent {
    provider: Arc<dyn Provider>,
    tools: Vec<Arc<dyn Tool>>,
    memory: Arc<dyn Memory>,
    policy: SecurityPolicy,
}

impl Agent {
    pub async fn run(&mut self, message: &str) -> Result<String> {
        // 1. 加载记忆
        // 2. 构建提示词
        // 3. 调用 LLM
        // 4. 执行工具
        // 5. 返回结果
    }
}
```

#### Day 69-70：Trait 系统分析
- [ ] `Provider` trait
- [ ] `Channel` trait
- [ ] `Tool` trait
- [ ] `Memory` trait

```rust
// src/providers/traits.rs
#[async_trait]
pub trait Provider: Send + Sync {
    fn name(&self) -> &str;
    fn model(&self) -> &str;
    async fn chat(&self, request: ChatRequest) -> Result<ChatResponse>;
}

// src/channels/traits.rs
#[async_trait]
pub trait Channel: Send + Sync {
    fn name(&self) -> &str;
    async fn send(&self, message: &SendMessage) -> Result<()>;
    async fn listen(&self, tx: mpsc::Sender<ChannelMessage>) -> Result<()>;
}
```

#### Day 71-72：工具系统分析
- [ ] 工具注册
- [ ] 工具执行
- [ ] 安全检查
- [ ] 工具结果处理

```rust
// src/tools/mod.rs
pub fn all_tools_with_runtime(
    config: &Config,
    runtime: Arc<dyn RuntimeAdapter>,
) -> Vec<Arc<dyn Tool>> {
    let mut tools = Vec::new();
    tools.push(Arc::new(ShellTool::new(config)));
    tools.push(Arc::new(FileReadTool::new(config)));
    // ...
    tools
}
```

#### Day 73-74：网关服务器分析
- [ ] Axum 路由
- [ ] WebSocket 处理
- [ ] HTTP 处理
- [ ] 状态管理

```rust
// src/gateway/mod.rs
pub fn create_router(config: Arc<Config>, state: GatewayState) -> Router {
    Router::new()
        .route("/api/status", get(api::status))
        .route("/api/chat", post(api::chat))
        .route("/ws", get(ws::websocket_handler))
        .with_state(state)
}
```

#### Day 75-76：安全系统分析
- [ ] 安全策略
- [ ] 沙箱机制
- [ ] 配对系统
- [ ] 速率限制

```rust
// src/security/policy.rs
pub struct SecurityPolicy {
    pub autonomy: AutonomyLevel,
    pub workspace_dir: PathBuf,
    pub allowed_paths: Vec<PathBuf>,
    pub forbidden_paths: Vec<PathBuf>,
}

pub enum AutonomyLevel {
    ReadOnly,
    Supervised,
    Full,
}
```

#### Day 77-78：记忆系统分析
- [ ] 记忆存储
- [ ] SQLite 后端
- [ ] 记忆搜索
- [ ] 记忆分类

```rust
// src/memory/sqlite.rs
pub struct SqliteMemory {
    pool: SqlitePool,
    workspace_dir: PathBuf,
}

#[async_trait]
impl Memory for SqliteMemory {
    async fn load(&self, key: &str) -> Result<Option<String>> { ... }
    async fn store(&self, key: &str, value: &str) -> Result<()> { ... }
    async fn search(&self, query: &str, limit: usize) -> Result<Vec<MemoryEntry>> { ... }
}
```

#### Day 79-80：配置系统分析
- [ ] TOML 解析
- [ ] 配置验证
- [ ] 环境变量
- [ ] 配置热更新

```rust
// src/config/mod.rs
#[derive(Debug, Clone, Deserialize)]
pub struct Config {
    pub default_provider: String,
    pub default_model: String,
    pub default_temperature: f64,
    pub workspace: WorkspaceConfig,
    pub security: SecurityConfig,
}
```

### 实践项目
1. **代码注释**：为 ZeroClaw 代码添加中文注释
2. **架构图**：绘制 ZeroClaw 架构图
3. **模块分析**：选择一个模块进行深入分析

---

## 📅 第 11-12 周：实践贡献

### 目标
实际参与项目贡献，巩固所学知识

### 学习资源
- [ZeroClaw 贡献指南](https://github.com/zeroclaw-labs/zeroclaw/blob/master/CONTRIBUTING.md)
- [Rust Cookbook](https://rust-lang-nursery.github.io/rust-cookbook/)

### 每日任务

#### Day 81-82：环境搭建
- [ ] 克隆项目
- [ ] 构建项目
- [ ] 运行测试
- [ ] 配置开发环境

```bash
# 克隆项目
git clone git@github.com:zeroclaw-labs/zeroclaw.git
cd zeroclaw

# 构建
cargo build --release

# 运行测试
cargo test

# 运行 linter
cargo clippy --all-targets -- -D warnings

# 格式化代码
cargo fmt --all
```

#### Day 83-84：简单 Issue
- [ ] 寻找 "good first issue"
- [ ] 阅读 Issue 描述
- [ ] 实现修复
- [ ] 提交 PR

```bash
# 创建分支
git checkout -b fix/issue-123

# 实现修复
# ...

# 提交
git commit -m "fix: 修复 XXX 问题

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>"
git push origin fix/issue-123
```

#### Day 85-86：添加新功能
- [ ] 选择小功能
- [ ] 设计实现方案
- [ ] 编写代码
- [ ] 添加测试

#### Day 87-88：优化代码
- [ ] 性能优化
- [ ] 代码重构
- [ ] 文档改进
- [ ] 示例完善

#### Day 89-90：文档编写
- [ ] 编写用户文档
- [ ] 编写 API 文档
- [ ] 编写示例代码
- [ ] 翻译文档

#### Day 91-92：代码审查
- [ ] 学习审查指南
- [ ] 参与代码审查
- [ ] 改进代码
- [ ] 学习最佳实践

#### Day 93-94：深入模块
- [ ] 选择一个模块深入
- [ ] 阅读相关代码
- [ ] 理解设计模式
- [ ] 尝试改进

#### Day 95-96：性能分析
- [ ] 使用 `perf` 分析
- [ ] 使用 `flamegraph` 生成火焰图
- [ ] 识别性能瓶颈
- [ ] 进行优化

```bash
# 使用 flamegraph
cargo install flamegraph
flamegraph cargo build --release
```

#### Day 97-98：测试驱动开发
- [ ] 编写单元测试
- [ ] 编写集成测试
- [ ] 提高覆盖率
- [ ] 添加基准测试

```bash
# 运行测试
cargo test

# 生成覆盖率报告
cargo tarpaulin

# 运行基准测试
cargo bench
```

#### Day 99-100：项目总结
- [ ] 总结学习成果
- [ ] 撰写学习笔记
- [ ] 分享经验
- [ ] 规划下一步

### 实践项目
1. **修复 Issue**：修复一个简单的 Issue
2. **添加工具**：实现一个新的 Tool
3. **优化性能**：优化一个性能瓶颈
4. **编写文档**：为模块编写详细文档

---

## 📚 学习资源汇总

### 官方资源
- [Rust 官方文档](https://doc.rust-lang.org/book/)
- [Rust 标准库文档](https://doc.rust-lang.org/std/)
- [Cargo 手册](https://doc.rust-lang.org/cargo/)
- [Rust 安全编码指南](https://rust-lang.github.io/security/)

### 社区资源
- [Rust 中文社区](https://rust.cc/)
- [Rust 语言圣经](https://course.rs/)
- [Rust By Example](https://doc.rust-lang.org/rust-by-example/)
- [Rust Cookbook](https://rust-lang-nursery.github.io/rust-cookbook/)

### 工具
- [Rust Analyzer](https://rust-analyzer.github.io/)：IDE 插件
- [Clippy](https://github.com/rust-lang/rust-clippy)：Linter
- [rustfmt](https://github.com/rust-lang/rustfmt)：代码格式化
- [cargo-expand](https://github.com/dtolnay/cargo-expand)：宏展开
- [cargo-udeps](https://github.com/est31/cargo-udeps)：未使用依赖检查

### 视频教程
- [Rust Programming Course](https://www.youtube.com/watch?v=1i7bBPqzbOE)
- [ZeroClaw 代码解读](https://github.com/zeroclaw-labs/zeroclaw)

---

## 🎯 学习建议

### 1. 循序渐进
- 不要跳过基础，Rust 的所有权系统需要时间理解
- 每天坚持学习，哪怕只有 30 分钟

### 2. 实践为主
- 每个概念都要通过代码实践
- 尝试修改 ZeroClaw 的代码

### 3. 提问与分享
- 加入 Rust 中文社区
- 在 GitHub 上提问
- 分享你的学习笔记

### 4. 代码阅读
- 先阅读简单的代码
- 逐步阅读复杂的代码
- 画图理解架构

### 5. 项目驱动
- 从简单的项目开始
- 逐步增加复杂度
- 参与开源项目

---

## 📝 学习笔记模板

```markdown
# 学习笔记 - [日期]

## 学习内容
- [ ] 概念 1
- [ ] 概念 2
- [ ] 概念 3

## 代码示例
```rust
// 你的代码
```

## 问题与解决
- 问题 1：...
- 解决：...

## 收获与反思
...

## 下一步计划
...
```


## 🎉 完成标志

当你完成以下任务时，恭喜你已经成为 Rust 中级开发者！

1. ✅ 理解所有权、借用、生命周期
2. ✅ 熟练使用 Trait 和泛型
3. ✅ 掌握异步编程和 Tokio
4. ✅ 能够阅读和理解 ZeroClaw 代码
5. ✅ 能够为 ZeroClaw 贡献代码
6. ✅ 独立完成一个 Rust 项目

---

**祝你学习愉快！** 🦀


根据 tech.md 的内容，我推荐以下源码学习顺序（由核心到外围）：

## 推荐的源码学习顺序

### 第一阶段：核心基础（必须先学）

1. **`src/main.rs`** - CLI 入口点，了解程序启动流程
2. **`src/lib.rs`** - 模块导出，了解整体架构

### 第二阶段：智能体核心

3. **`src/agent/loop_.rs`** - 核心 LLM 循环，最重要的文件
4. **`src/agent/agent.rs`** - Agent 结构定义
5. **`src/agent/prompt.rs`** - 提示词构建逻辑

### 第三阶段：支撑模块

6. **`src/providers/mod.rs`** - LLM 提供商 trait 定义
7. **`src/tools/mod.rs`** - 工具系统 trait 定义
8. **`src/memory/mod.rs`** - 记忆系统 trait 定义

### 第四阶段：网关与安全

9. **`src/gateway/mod.rs`** - HTTP/WebSocket 服务器
10. **`src/security/policy.rs`** - 安全策略实现

### 第五阶段：扩展模块

11. **`src/channels/mod.rs`** - 消息渠道 trait
12. **`src/hands/mod.rs`** - 多智能体编排
13. **`src/sop/mod.rs`** - 标准操作流程

## 学习建议

- **先看 trait 定义**：每个模块的 `mod.rs` 文件包含核心 trait，这是理解架构的关键
- **结合数据流图**：tech.md 第 5 节有完整的请求-响应数据流，理解这个流程很重要
- **从 agent 出发**：因为它依赖最多，是整个系统的核心

按照这个顺序学习，你可以逐步理解 ZeroClaw 的整体架构设计。