# 一、使用vscode的json文件调试（适合单文件或小型项目）

在 VS Code 中，调试 C++ 依赖两个核心配置文件：launch.json（使用gdb调试）和tasks.json（使用g++编译） 。

- tasks.json

生成方式：在打开的 .cpp 文件中，按 Ctrl+Shift+B，选择“C/C++: g++ 生成活动文件”，VS Code 会自动在 .vscode 目录下生成 tasks.json。
示例：
```javascript
{
  // VS Code 任务配置：使用 g++ 编译当前项目
  "version": "2.0.0",
  "tasks": [
    {
      // 重要！！！任务名称，launch.json 里的 preLaunchTask 会用到这个名字
      "label": "build-debug",

      // 使用 shell 命令执行编译
      "type": "shell",
      "command": "g++",

      // g++ 的参数：
      // -g              生成带调试信息的可执行文件
      // first.cpp       要编译的源文件（你有更多 .cpp 时可以改成通配或 CMake 等）
      // -o first        输出的可执行文件名
      "args": [
        "-g",
        "${workspaceFolder}/first.cpp",
        "-o",
        "${workspaceFolder}/first"
      ],

      // 在项目根目录下执行命令
      "options": {
        "cwd": "${workspaceFolder}"
      },

      // 标记为“构建”任务，并设为默认构建任务
      "group": {
        "kind": "build",
        "isDefault": true
      },

      // 让 VS Code 识别 g++ 的错误/警告输出，高亮到编辑器里
      "problemMatcher": [
        "$gcc"
      ]
    }
  ]
}
```

- launch.json

生成方式：点击左侧“运行和调试”图标（Ctrl+Shift+D），点击“创建 launch.json 文件”，选择“C++ (GDB/LLDB)”。
示例：
```json
{
  // VS Code 调试配置：使用 gdb 调试 C++ 程序
  "version": "0.2.0",
  "configurations": [
    {
      "name": "(gdb) Launch 当前项目", //会显示在调试界面，根据这个名字选择调试那个文件
      "type": "cppdbg",
      "request": "launch",

      // 要调试的可执行文件路径（由 tasks.json 生成）
      "program": "${workspaceFolder}/first",

      // 传给程序的命令行参数（没有可以留空）
      "args": [],

      // 是否在 main 之前就停下来
      "stopAtEntry": false,

      // 调试时的工作目录，一般设为项目根目录
      "cwd": "${workspaceFolder}",

      // 环境变量（需要的话可以在这里配置）
      "environment": [],

      // 在 VS Code 内置终端中运行，而不是弹出单独的终端窗口
      "externalConsole": false,

      // 使用 gdb 作为调试器（WSL / Linux 默认）
      "MIMode": "gdb",
      "miDebuggerPath": "/usr/bin/gdb",

      // 重要！！！调试前自动执行的编译任务，名字要与 tasks.json 中的 label 对应
      "preLaunchTask": "build-debug",

      "setupCommands": [
        {
          "description": "为 gdb 启用漂亮打印（pretty-printing）",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true
        }
      ]
    }
  ]
}
```

**c_cpp_properties.json** 是专门给 VS Code 的 C/C++ 插件用的“智能提示配置文件”，用来让插件知道：

- 头文件在哪（`includePath`）
- 用哪个编译器（`compilerPath`）
- 用什么 C/C++ 标准（`cStandard` / `cppStandard`）
- 用哪种 IntelliSense 模式（`intelliSenseMode`）

它不负责编译/调试，只影响：代码提示、跳转、波浪线。
# 二、使用CMakeLists.txt文件调试（适合中大型、多文件项目）

1.前置准备

- 安装 VS Code 插件：CMake Tools 和 C/C++。
- 确保系统中安装了 cmake、make、g++ 和 gdb。

2.编写 CMakeLists.txt

在项目根目录创建 CMakeLists.txt,例如：
```cmake
cmake_minimum_required(VERSION 3.10)
# 工程名称（可以随便取）
project(first_cpp_project LANGUAGES CXX)
# 设置 C++ 标准（和你 c_cpp_properties.json 里的 c++17 对应）
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
# 生成一个可执行文件 first，源文件是 first.cpp
add_executable(first
    first.cpp
)
# 如果以后有更多源文件，就继续往下面加：
# add_executable(first
#     first.cpp
#     other.cpp
#     src/foo.cpp
# )
```

task.json
```javascript
{
  // 使用 CMake 配置和构建 Debug 版本
  "version": "2.0.0",
  "tasks": [
    {
      // 第一步：CMake 配置（生成 build 目录中的构建文件）
      "label": "cmake-configure-debug",
      "type": "shell",
      "command": "cmake",
      "args": [
        "-S", "${workspaceFolder}",       // 源码目录
        "-B", "${workspaceFolder}/build", // 构建目录
        "-DCMAKE_BUILD_TYPE=Debug"        // Debug 模式，带调试信息
      ],
      "options": {
        "cwd": "${workspaceFolder}"
      },
      "problemMatcher": []
    },
    {
      // 第二步：CMake 构建（实际编译可执行文件）
      "label": "cmake-build-debug",
      "type": "shell",
      "command": "cmake",
      "args": [
        "--build", "${workspaceFolder}/build",
        "--config", "Debug"
      ],
      "options": {
        "cwd": "${workspaceFolder}"
      },
      // 在构建前先确保已经完成 configure
      "dependsOn": "cmake-configure-debug",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": [
        "$gcc"
      ]
    }
  ]
}
```


launch.json
```javascript
{
  // 使用 gdb 调试由 CMake 构建的 first 可执行文件
  "version": "0.2.0",
  "configurations": [
    {
      "name": "(gdb) Launch CMake first",
      "type": "cppdbg",
      "request": "launch",
      // CMake 在 build 目录里生成的可执行文件
      "program": "${workspaceFolder}/build/first",
      // 程序命令行参数（没有可以留空）
      "args": [],
      // 是否在 main 之前就停下来
      "stopAtEntry": false,
      // 调试时的工作目录
      "cwd": "${workspaceFolder}",
      // 环境变量（需要时再加）
      "environment": [],
      // 在 VS Code 内置终端中运行
      "externalConsole": false,
      // 使用 gdb 作为调试器
      "MIMode": "gdb",
      "miDebuggerPath": "/usr/bin/gdb",
      // 调试前自动执行的构建任务：用 CMake 构建 Debug 版本
      "preLaunchTask": "cmake-build-debug",
      "setupCommands": [
        {
          "description": "为 gdb 启用 pretty-printing",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true
        }
      ]
    }
  ]
}
```

# 三、使用g++编译器调试