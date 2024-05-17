## Auxiliary class

"\+" 表示类所存储的数据
"?" 表示可选
用 `is` 开头函数名作为分类（如 `Typo::isTypo`）
\todo is开头的是和类型，实现方式有待设计，这里设计结构

- `Type` (`Type::Base`)
  可具有 `const` 属性，
  SysY中左值未指定运算，限制在 `Expr::DeclRef` 、 `Expr::ArraySubscript` 中
  - `Type::Bool` 仅 `if` 语句和布尔运算
  - `Type::Number`
    - `Type::Number::Int` 整数类型
    - `Type::Number::Float` 浮点数类型（/maybe 之后可能需要引入浮点库）
  - `Type::Void` SysY 中仅作为函数返回类型
  - `Type::Array` (`int[3][4]`:`Array<Array<Int, 3>, 4>`)
    SysY 中仅接受 `Type::isSysYType` 作为元素类型
    - \+ 数组类型 `Type::isSysYType`
      （SysY 中，数组每一维长度都被指定，长度应被计算为非负整数，如 `int a[2 * 3 - 1][3] = {1}`，则 `a` 的类型是 `int [5][3]`）
    - \+ 数组维数
  - `Type::Pointer` 仅接受 `Type::isSysYType` 作为参数，仅出现在类型最外层
    - \+ 所指类型 `Type::isSysYType`
  - `Type::Function` 函数签名
    - \+ 参数类型列表 `Type::isParamType`
    - \+ 返回类型 `Type::isReturnType`
  - `Type::isLValue`
    - `Type::Number`
    - `Type::Array`
    - `Type::Pointer`
  - `Type::isSysYType` SysY 中变量声明（非参数声明，参数声明可以声明如 `int*` 等）
    - `Type::Number`
    - `Type::Array`
  - `Type::isParamType`
    - `Type::Number` （`int`:`Int`)
    - `Type::Array`
    - `Type::Pointer` (`int*`:`Pointer<int>`, `int (*)[3]`:`Pointer<Array<Int, 3>>`)
  - `Type::isReturnType`
    - `Type::Number`
    - `Type::Void`

- `SourceLocation` 追踪`token`的源码位置

## AST Node

这里 `TypeName-Expr` 表示 `Expr::exprType().Name == Type::TypeName`
而 `isTypeName-Expr` 表示 `isTypeName(Expr::exprType().Name)` 为真
\todo 以上指值的类型为`TypeName`的表达式
-> 表示表达式求值类型

- `Decl` (`Decl::Base`) 声明，作用域应配备上下文用以存储声明信息
  - `Decl::Var` 变量的声明
    全局变量必须被初始化
    多个并列声明被展开（int a, b; -> int a; int b;)
    - \+ `Type::isSysYType` 变量类型
    - \? 可选的初始化器
      - `Expr::Number-Expr`
      - `Expr::InitList`
  - `Decl::ParamVar` SysY 语言中仅指定类型，无初始化器
    - \+ `Type::isParamType`
  - `Decl::Function`
    - \+ 参数列表 `Decl::ParamVar`
    - \+ 返回值类型 `Type::isReturnType`
    - \+ 函数体 `Stmt::Compound`
- `Expr` (`Expr::Base`)
表达式各层级的的类型应被推导出，使用`Expr::exprType()`获取
当位于常量环境（如 `const` 变量初始化、全局变量初始化、数组声明长度）应直接计算
`Type::Pointer` 和 `Type::Array` 不参与运算
  - `Expr::InitList`
    -> 与被初始化的数组类型相同
    - \+ `Expr::Number-Expr` 或 `Expr::InitList` 所构成的初始化列表
      （仅出现于 `Decl::Var` `Decl::ParamVar`, 下传数组长度以正确解析；仅存储给出项，隐式零初始化由`ImplictZeros`属性给出）
      `int[4][2] = {1,2,{4},3}`:
       ```
       InitList len=3 (ImplictZeros Array<Int, 2>)
        |-InitList len=2 
        |  |-Int 1
        |  `-Int 2
        |-InitList len=2 (ImplictZeros Int) 
        |  `-Int 4
        `-InitList len=2 (ImplictZeros Int)
           `-Int 3
       ```
       `int[4][2][3] = {}`:
       ```
       InitList len=4 (ImplictZeros Array<Array<int, 3>, 2>)
       ```
  - `Expr::Literal`
    -> `Expr::Number`
    - `Expr::Literal::Floating`
    - `Expr::Literal::Integer`
  - `Expr::Call`
    -> `function` 的 `ReturnType`
    - \+ 函数名 `Expr::DeclRef`
    - \+ 实参列表 `Expr::isSysYType-Expr`
  - `Expr::Paren` （\maybe 语法树可以不用）
    -> 与括号内表达式相同
    - \+ `Expr::Number-Expr` 或 `Expr::Bool-Expr`
  - `Expr::UnaryOp` (`!` `-`)
    -> 与参数表达式相同
    - \+ `Expr::Number-Expr` 或 `Expr::Bool-Expr`
  - `Expr::BinaryOp` (`||` `&&` `+` `-` `*` `/` `%` "`<=>`")
    -> 与参数表达式相同
    - \+ 两个相同类型参数 `Expr::Number-Expr` 或 `Expr::Bool-Expr`
  - `Expr::DeclRef` 变量的引用
    -> 变量类型（`Type::isSysType` `Type::Function`）
  - `Expr::ArraySubscript` 数组索引
    -> 解引用后类型
    - \+ `Expr::Array` 或 `Expr::Pointer-Expr`
  - `Expr::ImplictCast`
    -> 所处环境所接受的类型
    隐式类型转换，`if` 语句中算数表达式非零即为真，初始化时`Type::Int`和`Type::Float`相互转换
    - `Type::Number` -> `Type::Bool`
    - `Type::Int` <-> `Type::Float`
  - `Expr::exprType`
- `Stmt` (`Stmt::Base`)
  - `Stmt::If`
    - `Expr::Number-Expr` or `Expr::Bool-Expr`
    - \+ `Stmt::Base`
    - ? `Stmt::Else`
      ? \+ `Stmt::Base`
  - `Stmt::While`
    - \+ `Expr::Bool-Expr`
    - \+ `Stmt::Base`
  - `Stmt::Break`
  - `Stmt::Continue`
  - `Stmt::Compound`
    - \+ `Stmt::Base`
  - `Stmt::Return` 返回值应与当前函数返回值类型相匹配
    - ? `Expr::Number-Expr` or `Expr::Bool-Expr`
  - `Stmt::Assign`
    - \+ `Expr::isLValue-Expr` 且类型为 `Type::Number` LHS
      SysY 中未指定左值运算（所以只有 `Expr::DeclRef` 和 `Expr::ArraySubscript`)
      SysY 中仅能对`Type::Number`类型左值赋值（`a[2][3] = 1;` 可以；`a`、`b[1]`均为同类型`Array`，`a = b[1];`不可以）
      (\todo 注：原文是“当LVal 表示数组时，方括号个数必须和数组变量的维数相同（即定位到元素）”但函数调用可以传部分索引的数组左值，再看看)
    - \+ `Expr::Number-Expr` RHS
  - `Stmt::NumberExprStmt` 直接丢弃
    - \+ `Expr::Number-Expr`
  - `Stmt::Empty`