# 仓库简介

本人写的小工具, 遵循 MIT 开源协议.

# 内容一览

|       软件名        |                           源代码文件                           | 编程语言 |    状态    |                          维护者                          |
| :-----------------: | :------------------------------------------------------------: | :------: | :--------: | :------------------------------------------------------: |
|    必应每日壁纸     |               [py/BingImage.py](py/BingImage.py)               | Python 3 | ✅ 正常维护 | [Zhu-Xinrong (Kendall)](https://github.com/Zhu-Xinrong)  |
|   重复文件查找器    |     [py/DuplicateFileFinder.py](py/DuplicateFileFinder.py)     | Python 3 | ✅ 正常维护 | [Zhu-Xinrong (Kendall)](https://github.com/Zhu-Xinrong)  |
|     考试倒计时      |               [py/ExamTimer.py](py/ExamTimer.py)               | Python 3 | ✅ 正常维护 | [Zhu-Xinrong (Kendall)](https://github.com/Zhu-Xinrong)  |
|     二维码工具      |                  [py/QRCode.py](py/QRCode.py)                  | Python 3 | ✅ 正常维护 | [Zhu-Xinrong (Kendall)](https://github.com/Zhu-Xinrong)  |
|   随机密码生成器    | [py/RandomPasswordGenerator.py](py/RandomPasswordGenerator.py) | Python 3 | ✅ 正常维护 | [Zhu-Xinrong (Kendall)](https://github.com/Zhu-Xinrong)  |
|       连点器        |          [cpp/auto_clicker.cpp](cpp/auto_clicker.cpp)          |   C++    | ✅ 正常维护 | [MaxLHy0424 (Mingxu Ye)](https://github.com/MaxLHy0424 ) |
| 密码生成器 (命令行) |    [cpp/password_generator.cpp](cpp/password_generator.cpp)    |   C++    | ✅ 正常维护 | [MaxLHy0424 (Mingxu Ye)](https://github.com/MaxLHy0424 ) |

> [!NOTE]
> 对于 [cpp](cpp) 下的任意 `.cpp` 文件, 推荐使用以下编译命令 (需要安装 `g++` 和 `lld`):
> 
> ```bash
> g++ cpp/文件名 -DNDEBUG -static -pipe -finput-charset=utf-8 -fexec-charset=gbk -std=gnu++26 -W{all,extra,effc++,pedantic,cast-align,logical-op,redundant-decls,shadow,strict-null-sentinel} -D{ANSI,_ANSI} -I./include   -Ofast -flto=auto -fno-use-linker-plugin -fwhole-program -s -fvisibility=hidden -fvisibility-inlines-hidden -fno-rtti -fno-exceptions -fno-unwind-tables -fno-asynchronous-unwind-tables -fno-common -ffunction-sections -fdata-sections -fno-semantic-interposition -fdevirtualize-at-ltrans -fdevirtualize-speculatively -fipa-pta -fipa-ra -fipa-icf -fomit-frame-pointer -fno-plt -march=x86-64 -mtune=generic -msse3 -mfpmath=sse -fuse-ld=lld -Wl,-O3,--lto-O3,--lto-CGO3,--gc-sections,--strip-all,--as-needed,--no-insert-timestamp,--no-seh,--disable-runtime-pseudo-reloc,--disable-auto-import,--dynamicbase,--nxcompat,--high-entropy-va,--tsaware,--icf=all -o output.exe
> ```

# 该库的其他贡献者

[MaxLHy0424 (Mingxu Ye)](https://github.com/MaxLHy0424 "MaxLHy0424 (Mingxu Ye) 的 GitHub 主页")

---

<div align="center">

更新于 2026-01-01T003:07:00Z

</div>
