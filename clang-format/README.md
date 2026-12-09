# clang-format 配置

`.clang-format` 是 C/C++ 的代码风格配置源，基于 LLVM 预设，主要改动：缩进 4 空格（不用 tab）、行宽 120、`BreakBeforeBraces: Linux`（函数括号换行、控制语句不换行）、`PointerAlignment: Left`（`int* p`）、include 自动排序分组。

已在 clang-format **23.1.7** 验证可正常解析并生效。

## 部署

clang-format 从被格式化文件的所在目录**向上逐级查找** `.clang-format`，文件名必须一致。所以把它放到**项目根目录**（或需要独立风格的代码子目录）即可：

```sh
cp clang-format/.clang-format <项目根目录>/.clang-format
```

注意：

- 会**覆盖**目标目录下已有的 `.clang-format`，先备份。
- 查找会在 `git` 仓库根或文件系统根停止；子目录里的 `.clang-format` 优先于上层的。

## 不拷贝直接引用

指定 `--style=file:<路径>` 可以让某个文件用这份配置（相对路径按当前工作目录解析）：

```sh
clang-format --style=file:clang-format/.clang-format <file>
```

## 一次性格式化

```sh
# 已跟踪的 C/C++ 文件
clang-format -i $(git ls-files '*.c' '*.cc' '*.cpp' '*.h' '*.hpp')

# 或按目录递归
find . -type f \( -name '*.c' -o -name '*.cc' -o -name '*.cpp' -o -name '*.h' -o -name '*.hpp' \) \
  -print0 | xargs -0 clang-format -i
```

只想校验不想改文件：

```sh
clang-format --dry-run --Werror $(git ls-files '*.c' '*.cc' '*.cpp' '*.h' '*.hpp')
```

格式不一致时返回非 0，适合放进 CI。

## 注意事项

- `NumericLiteralCase`（16 进制大小写）和嵌套写法 `AlignTrailingComments.Kind` 是较新版本才支持的键。**低版本 clang-format 会报未知选项警告并忽略**，配置其余部分仍生效；若想零警告，降低这两个键或升级 clang-format。
- 修改本文件后建议先在仓库外的小样例上跑一遍 `clang-format --style=file:clang-format/.clang-format` 再批量执行，避免一次格式化产生大量无关 diff。