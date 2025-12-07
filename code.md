Godot 4.5.1 引擎源码修改完整指南
面向类EVE Online大型太空MMO游戏优化
目录
准备工作
源码结构详解
开发环境配置
核心系统修改
渲染系统优化
网络系统优化
物理系统优化
自定义模块开发
编译与发布
调试与性能分析
最佳实践
第一章 准备工作
1.1 硬件要求
配置项	最低要求	推荐配置
CPU	4核心	8核心以上（编译速度差距巨大）
内存	8GB	32GB（链接阶段内存占用高）
硬盘	50GB SSD	100GB NVMe SSD
显卡	支持Vulkan	RTX 3060以上（调试渲染）
1.2 软件要求
Windows
PowerShell

# 1. 安装 Visual Studio 2022
# 下载地址：https://visualstudio.microsoft.com/
# 安装时选择："使用C++的桌面开发"

# 2. 安装 Python 3.10+
# 下载地址：https://www.python.org/downloads/
# 安装时勾选 "Add Python to PATH"

# 3. 安装 SCons
pip install scons

# 4. 安装 Git
# 下载地址：https://git-scm.com/download/win

# 5. 验证安装
python --version    # 应显示 Python 3.10+
scons --version     # 应显示 SCons 4.x
git --version       # 应显示 git version 2.x
Linux (Ubuntu/Debian)
Bash

# 1. 更新系统
sudo apt update && sudo apt upgrade -y

# 2. 安装编译依赖
sudo apt install -y \
    build-essential \
    scons \
    pkg-config \
    libx11-dev \
    libxcursor-dev \
    libxinerama-dev \
    libgl1-mesa-dev \
    libglu1-mesa-dev \
    libasound2-dev \
    libpulse-dev \
    libdbus-1-dev \
    libudev-dev \
    libxi-dev \
    libxrandr-dev \
    libxrender-dev \
    libxkbcommon-dev \
    libwayland-dev \
    libegl1-mesa-dev \
    libvulkan-dev \
    vulkan-validationlayers \
    git \
    python3 \
    python3-pip

# 3. 可选：安装 Clang（编译更快）
sudo apt install -y clang lld

# 4. 验证
scons --version
clang --version
macOS
Bash

# 1. 安装 Xcode Command Line Tools
xcode-select --install

# 2. 安装 Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. 安装依赖
brew install scons python@3.11 vulkan-headers molten-vk

# 4. 验证
scons --version
python3 --version
1.3 获取源码
Bash

# 创建工作目录
mkdir ~/godot-eve-project
cd ~/godot-eve-project

# 克隆源码（约1.5GB）
git clone https://github.com/godotengine/godot.git
cd godot

# 切换到4.5.1稳定版
git checkout 4.5.1-stable

# 创建自己的开发分支
git checkout -b eve-optimization

# 查看当前状态
git status
git log --oneline -5
1.4 目录结构规划
text

godot-eve-project/
├── godot/                      # 引擎源码（修改后）
│   ├── core/
│   ├── servers/
│   ├── scene/
│   ├── modules/
│   │   ├── eve_core/           # 自定义：核心优化
│   │   ├── eve_network/        # 自定义：网络优化
│   │   ├── eve_renderer/       # 自定义：渲染优化
│   │   └── eve_physics/        # 自定义：物理优化
│   └── ...
├── game/                       # 游戏项目
│   ├── project.godot
│   ├── scripts/
│   ├── scenes/
│   └── assets/
├── tools/                      # 构建工具
│   ├── build.sh
│   ├── build.bat
│   └── custom.py
├── docs/                       # 文档
│   └── modifications.md
└── tests/                      # 测试
    └── benchmarks/
第二章 源码结构详解
2.1 核心目录说明
text

godot/
├── core/                       # 引擎核心（最底层）
│   ├── config/                 # 引擎配置
│   │   ├── engine.cpp/h        # Engine单例，全局设置
│   │   └── project_settings.cpp/h
│   ├── error/                  # 错误处理
│   ├── io/                     # 输入输出
│   │   ├── resource_loader.cpp # 资源加载
│   │   ├── file_access.cpp     # 文件访问
│   │   └── packet_peer.cpp     # 网络包
│   ├── math/                   # 数学库
│   │   ├── vector3.h           # 3D向量
│   │   ├── transform_3d.h      # 3D变换
│   │   ├── quaternion.h        # 四元数
│   │   └── aabb.h              # 包围盒
│   ├── object/                 # 对象系统
│   │   ├── object.cpp/h        # 所有对象基类
│   │   ├── class_db.cpp/h      # 类注册数据库
│   │   └── ref_counted.cpp/h   # 引用计数
│   ├── os/                     # 操作系统抽象
│   │   ├── main_loop.cpp       # 主循环
│   │   ├── thread.cpp          # 线程
│   │   └── mutex.cpp           # 互斥锁
│   ├── string/                 # 字符串
│   ├── templates/              # 模板容器
│   │   ├── vector.h            # 动态数组
│   │   ├── hash_map.h          # 哈希表
│   │   └── local_vector.h      # 栈分配数组
│   └── variant/                # 变体类型
│       ├── variant.cpp/h       # 万能类型
│       └── dictionary.cpp/h    # 字典
│
├── servers/                    # 服务器层（核心功能实现）
│   ├── rendering/              # 渲染服务器 ★重点
│   │   ├── renderer_rd/        # RenderingDevice实现
│   │   │   ├── renderer_scene_render_rd.cpp  # 场景渲染
│   │   │   ├── renderer_canvas_render_rd.cpp # 2D渲染
│   │   │   └── shader_rd.cpp   # 着色器编译
│   │   ├── rendering_server_default.cpp
│   │   └── storage/            # 资源存储
│   ├── physics_3d/             # 3D物理服务器 ★重点
│   │   ├── godot_physics_server_3d.cpp
│   │   ├── godot_space_3d.cpp  # 物理空间
│   │   ├── godot_body_3d.cpp   # 刚体
│   │   └── godot_collision_solver_3d.cpp
│   ├── audio/                  # 音频服务器
│   └── navigation/             # 导航服务器
│
├── scene/                      # 场景层（节点系统）
│   ├── main/                   # 主要类
│   │   ├── scene_tree.cpp/h    # 场景树 ★重点
│   │   ├── node.cpp/h          # 节点基类
│   │   ├── viewport.cpp/h      # 视口
│   │   └── window.cpp/h        # 窗口
│   ├── 3d/                     # 3D节点
│   │   ├── node_3d.cpp/h       # 3D节点基类
│   │   ├── mesh_instance_3d.cpp
│   │   ├── camera_3d.cpp
│   │   └── gpu_particles_3d.cpp
│   ├── resources/              # 资源类
│   │   ├── mesh.cpp/h
│   │   ├── material.cpp/h
│   │   └── texture.cpp/h
│   └── multiplayer/            # 多人游戏 ★重点
│       ├── scene_multiplayer.cpp
│       ├── multiplayer_spawner.cpp
│       └── multiplayer_synchronizer.cpp
│
├── modules/                    # 可选模块
│   ├── enet/                   # ENet网络库
│   ├── websocket/              # WebSocket
│   ├── gdscript/               # GDScript
│   ├── mono/                   # C#支持
│   └── ... 
│
├── drivers/                    # 驱动层
│   ├── vulkan/                 # Vulkan驱动
│   ├── gles3/                  # OpenGL ES 3驱动
│   └── ...
│
├── platform/                   # 平台层
│   ├── windows/
│   ├── linuxbsd/
│   ├── macos/
│   └── android/
│
├── editor/                     # 编辑器
│   ├── editor_node.cpp
│   └── plugins/
│
├── thirdparty/                 # 第三方库
│   ├── enet/
│   ├── vulkan/
│   ├── zstd/
│   └── ...
│
└── main/                       # 入口
    └── main.cpp                # 程序入口点
2.2 关键类继承关系
text

Object                          # 最基础的类
├── RefCounted                  # 引用计数
│   ├── Resource                # 资源基类
│   │   ├── Mesh
│   │   ├── Material
│   │   ├── Texture
│   │   └── PackedScene
│   └── ...
└── Node                        # 节点基类
    ├── CanvasItem              # 2D基类
    │   ├── Node2D
    │   └── Control
    └── Node3D                  # 3D基类
        ├── VisualInstance3D
        │   ├── MeshInstance3D
        │   └── MultiMeshInstance3D
        ├── Camera3D
        ├── CollisionObject3D
        │   ├── RigidBody3D
        │   ├── CharacterBody3D
        │   └── StaticBody3D
        └── ...
2.3 核心类说明
Engine 类
C++

// core/config/engine.h - 引擎全局单例

class Engine : public Object {
    GDCLASS(Engine, Object);
    
    // 关键成员
    double _physics_step = 1.0 / 60.0;      // 物理步长
    int _max_physics_steps_per_frame = 8;   // 每帧最大物理步数
    double _time_scale = 1.0;               // 时间缩放
    int _target_fps = 0;                    // 目标帧率
    
public:
    static Engine *get_singleton();
    
    void set_physics_ticks_per_second(int p_ticks);
    int get_physics_ticks_per_second() const;
    
    void set_max_physics_steps_per_frame(int p_steps);
    int get_frames_per_second() const;
    
    // EVE需要：时间膨胀（TiDi）支持
    void set_time_scale(double p_scale);
    double get_time_scale() const;
};
SceneTree 类
C++

// scene/main/scene_tree.h - 场景树管理

class SceneTree : public MainLoop {
    GDCLASS(SceneTree, MainLoop);
    
    // 关键成员
    Window *root = nullptr;                 // 根窗口
    Node *current_scene = nullptr;          // 当前场景
    List<Node *> nodes_to_delete;           // 待删除节点
    
    // 处理组
    HashMap<StringName, Group> group_map;   // 节点分组
    
public:
    // 核心循环
    virtual bool process(double p_time) override;
    virtual bool physics_process(double p_time) override;
    
    // 场景管理
    Error change_scene_to_packed(const Ref<PackedScene> &p_scene);
    
    // 分组系统
    void add_to_group(const StringName &p_group, Node *p_node);
    void call_group(const StringName &p_group, const StringName &p_method, ...);
};
第三章 开发环境配置
3.1 IDE配置
Visual Studio Code（推荐）
JSON

// .vscode/settings.json
{
    "files.associations": {
        "*.h": "cpp",
        "*.hpp": "cpp",
        "*.inc": "cpp"
    },
    "C_Cpp.default.includePath": [
        "${workspaceFolder}",
        "${workspaceFolder}/core",
        "${workspaceFolder}/servers",
        "${workspaceFolder}/scene",
        "${workspaceFolder}/modules",
        "${workspaceFolder}/thirdparty"
    ],
    "C_Cpp.default.defines": [
        "TOOLS_ENABLED",
        "DEBUG_ENABLED",
        "VULKAN_ENABLED"
    ],
    "editor.formatOnSave": true,
    "C_Cpp.clang_format_fallbackStyle": "{ BasedOnStyle: LLVM, IndentWidth: 4, TabWidth: 4, UseTab: Always, ColumnLimit: 0 }"
}
JSON

// .vscode/c_cpp_properties.json
{
    "configurations": [
        {
            "name": "Godot",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "defines": [
                "TOOLS_ENABLED",
                "DEBUG_ENABLED", 
                "VULKAN_ENABLED",
                "_DEBUG"
            ],
            "compilerPath": "/usr/bin/clang++",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "linux-clang-x64"
        }
    ],
    "version": 4
}
JSON

// .vscode/tasks.json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build Editor (Debug)",
            "type": "shell",
            "command": "scons",
            "args": [
                "platform=linuxbsd",
                "target=editor",
                "dev_build=yes",
                "-j${command:cmake.buildParallelLevel}"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": ["$gcc"]
        },
        {
            "label": "Build Editor (Release)",
            "type": "shell",
            "command": "scons",
            "args": [
                "platform=linuxbsd",
                "target=editor",
                "production=yes",
                "-j${command:cmake.buildParallelLevel}"
            ],
            "group": "build",
            "problemMatcher": ["$gcc"]
        }
    ]
}
CLion配置
cmake

# CMakeLists.txt（仅用于IDE智能提示，不用于编译）
cmake_minimum_required(VERSION 3.20)
project(godot_eve)

set(CMAKE_CXX_STANDARD 17)

# 包含所有源码目录
include_directories(
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/core
    ${CMAKE_SOURCE_DIR}/servers
    ${CMAKE_SOURCE_DIR}/scene
    ${CMAKE_SOURCE_DIR}/modules
    ${CMAKE_SOURCE_DIR}/drivers
    ${CMAKE_SOURCE_DIR}/platform
    ${CMAKE_SOURCE_DIR}/thirdparty
)

# 定义编译宏
add_definitions(
    -DTOOLS_ENABLED
    -DDEBUG_ENABLED
    -DVULKAN_ENABLED
)

# 收集所有源文件（仅用于IDE）
file(GLOB_RECURSE ALL_SOURCES
    "core/*.cpp"
    "servers/*.cpp"
    "scene/*.cpp"
    "modules/*.cpp"
    "drivers/*.cpp"
    "platform/*.cpp"
    "main/*.cpp"
    "editor/*.cpp"
)

add_executable(godot_dummy ${ALL_SOURCES})
3.2 首次编译测试
Bash

# 进入源码目录
cd ~/godot-eve-project/godot

# 首次编译（Debug版本，带符号信息）
scons platform=linuxbsd target=editor dev_build=yes -j$(nproc)

# 编译成功后会生成：
# bin/godot.linuxbsd.editor.dev.x86_64

# 运行测试
./bin/godot.linuxbsd.editor.dev.x86_64

# Windows编译
scons platform=windows target=editor dev_build=yes -j%NUMBER_OF_PROCESSORS%
# 生成：bin/godot.windows.editor.dev.x86_64.exe
3.3 编译选项详解
Bash

# 常用编译选项

# 平台
platform=linuxbsd       # Linux
platform=windows        # Windows
platform=macos          # macOS

# 目标类型
target=editor           # 编辑器
target=template_debug   # 调试导出模板
target=template_release # 发布导出模板

# 优化级别
dev_build=yes           # 开发构建（带调试信息）
production=yes          # 生产构建（最大优化）
optimize=speed          # 优化速度（默认）
optimize=size           # 优化大小

# 链接时优化
lto=none               # 无LTO
lto=thin               # 轻量LTO（推荐）
lto=full               # 完整LTO（最慢但最优）

# 调试符号
debug_symbols=yes      # 包含调试符号
separate_debug_symbols=yes  # 分离调试符号

# 编译器选择
use_llvm=yes           # 使用Clang（通常更快）
linker=lld             # 使用LLD链接器（更快）

# 架构
arch=x86_64            # 64位
arch=x86_32            # 32位
arch=arm64             # ARM64

# 模块控制
module_xxx_enabled=no  # 禁用特定模块

# 自定义模块
custom_modules=../modules/eve_core,../modules/eve_network

# 并行编译
-j$(nproc)             # Linux：使用所有CPU核心
-j%NUMBER_OF_PROCESSORS%  # Windows：使用所有CPU核心
第四章 核心系统修改
4.1 引擎配置扩展
添加EVE专用配置项
文件：core/config/engine.h

C++

// 在 Engine 类中添加新成员

class Engine : public Object {
    GDCLASS(Engine, Object);
    
    // ... 原有成员 ...
    
    // ========== EVE MMO 扩展配置 ==========
private:
    // 时间膨胀（TiDi）系统
    double _tidi_factor = 1.0;              // 1.0 = 正常，0.1 = 10%速度
    double _tidi_target = 1.0;              // 目标TiDi
    double _tidi_smooth_speed = 0.5;        // TiDi平滑过渡速度
    
    // 大规模场景优化
    int _entity_process_budget_usec = 8000; // 每帧实体处理预算（微秒）
    int _network_tick_rate = 60;            // 网络同步频率
    int _interest_update_interval = 100;    // 兴趣管理更新间隔（毫秒）
    
    // 性能监控
    bool _performance_monitoring = false;
    double _last_frame_physics_time = 0.0;
    double _last_frame_render_time = 0.0;
    
public:
    // TiDi 系统
    void set_tidi_factor(double p_factor);
    double get_tidi_factor() const { return _tidi_factor; }
    void set_tidi_target(double p_target);
    double get_tidi_target() const { return _tidi_target; }
    void update_tidi(double p_delta);
    
    // 大规模优化设置
    void set_entity_process_budget_usec(int p_usec);
    int get_entity_process_budget_usec() const { return _entity_process_budget_usec; }
    
    void set_network_tick_rate(int p_rate);
    int get_network_tick_rate() const { return _network_tick_rate; }
    
    // 性能监控
    void set_performance_monitoring(bool p_enabled);
    bool is_performance_monitoring() const { return _performance_monitoring; }
    Dictionary get_performance_stats() const;
    
protected:
    static void _bind_methods();
};
文件：core/config/engine.cpp

C++

// 实现新方法

void Engine::set_tidi_factor(double p_factor) {
    // 限制范围：10% - 100%
    _tidi_factor = CLAMP(p_factor, 0.1, 1.0);
    
    // 同时调整物理步长和时间缩放
    // 这是EVE TiDi的核心：减慢所有处理
    _time_scale = _tidi_factor;
}

void Engine::set_tidi_target(double p_target) {
    _tidi_target = CLAMP(p_target, 0.1, 1.0);
}

void Engine::update_tidi(double p_delta) {
    // 平滑过渡到目标TiDi
    if (Math::abs(_tidi_factor - _tidi_target) > 0.001) {
        double direction = _tidi_target > _tidi_factor ? 1.0 : -1.0;
        _tidi_factor += direction * _tidi_smooth_speed * p_delta;
        _tidi_factor = CLAMP(_tidi_factor, 0.1, 1.0);
        
        // 同步更新时间缩放
        _time_scale = _tidi_factor;
    }
}

void Engine::set_entity_process_budget_usec(int p_usec) {
    _entity_process_budget_usec = MAX(1000, p_usec);  // 最少1ms
}

void Engine::set_network_tick_rate(int p_rate) {
    _network_tick_rate = CLAMP(p_rate, 10, 128);
}

Dictionary Engine::get_performance_stats() const {
    Dictionary stats;
    stats["tidi_factor"] = _tidi_factor;
    stats["physics_time_ms"] = _last_frame_physics_time * 1000.0;
    stats["render_time_ms"] = _last_frame_render_time * 1000.0;
    stats["fps"] = get_frames_per_second();
    stats["physics_fps"] = get_physics_frames_per_second();
    return stats;
}

void Engine::_bind_methods() {
    // ... 原有绑定 ...
    
    // TiDi 系统绑定
    ClassDB::bind_method(D_METHOD("set_tidi_factor", "factor"), &Engine::set_tidi_factor);
    ClassDB::bind_method(D_METHOD("get_tidi_factor"), &Engine::get_tidi_factor);
    ClassDB::bind_method(D_METHOD("set_tidi_target", "target"), &Engine::set_tidi_target);
    ClassDB::bind_method(D_METHOD("get_tidi_target"), &Engine::get_tidi_target);
    
    ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "tidi_factor", PROPERTY_HINT_RANGE, "0.1,1.0,0.01"),
        "set_tidi_factor", "get_tidi_factor");
    
    // 大规模优化绑定
    ClassDB::bind_method(D_METHOD("set_entity_process_budget_usec", "usec"),
        &Engine::set_entity_process_budget_usec);
    ClassDB::bind_method(D_METHOD("get_entity_process_budget_usec"),
        &Engine::get_entity_process_budget_usec);
    ClassDB::bind_method(D_METHOD("set_network_tick_rate", "rate"),
        &Engine::set_network_tick_rate);
    ClassDB::bind_method(D_METHOD("get_network_tick_rate"),
        &Engine::get_network_tick_rate);
    
    // 性能监控
    ClassDB::bind_method(D_METHOD("set_performance_monitoring", "enabled"),
        &Engine::set_performance_monitoring);
    ClassDB::bind_method(D_METHOD("get_performance_stats"),
        &Engine::get_performance_stats);
}
4.2 主循环优化
修改场景树处理逻辑
文件：scene/main/scene_tree.cpp

C++

// 找到 process 函数并修改

bool SceneTree::process(double p_time) {
    root_lock++;
    
    // ========== EVE优化：TiDi更新 ==========
    Engine::get_singleton()->update_tidi(p_time);
    
    // 应用TiDi到实际处理时间
    double tidi_factor = Engine::get_singleton()->get_tidi_factor();
    double actual_time = p_time * tidi_factor;
    
    _flush_ugc();
    _flush_transform_notifications();
    
    // ========== EVE优化：预算控制 ==========
    int budget_usec = Engine::get_singleton()->get_entity_process_budget_usec();
    uint64_t start_time = OS::get_singleton()->get_ticks_usec();
    uint64_t deadline = start_time + budget_usec;
    
    // 处理帧回调
    MainLoop::process(actual_time);
    
    // 处理进程组（带预算控制）
    if (actual_time > 0) {
        _process_group_with_budget(&default_process_group, false, deadline);
    }
    
    // ========== EVE优化：分帧处理 ==========
    // 低优先级节点可以跨帧处理
    _process_deferred_nodes();
    
    // 处理待删除节点
    _flush_delete_queue();
    
    // 性能统计
    if (Engine::get_singleton()->is_performance_monitoring()) {
        uint64_t end_time = OS::get_singleton()->get_ticks_usec();
        _last_process_time = (end_time - start_time) / 1000000.0;
    }
    
    root_lock--;
    
    return _quit;
}

// 新增：带预算控制的处理函数
void SceneTree::_process_group_with_budget(ProcessGroup *p_group, bool p_physics, uint64_t p_deadline) {
    // 保存上次未处理完的位置
    static int last_index = 0;
    
    int total = p_group->nodes.size();
    if (total == 0) return;
    
    int processed = 0;
    int start_index = last_index % total;
    
    for (int offset = 0; offset < total; offset++) {
        int i = (start_index + offset) % total;
        Node *node = p_group->nodes[i];
        
        if (!node->can_process()) continue;
        
        // 处理节点
        if (p_physics) {
            node->notification(Node::NOTIFICATION_PHYSICS_PROCESS);
        } else {
            node->notification(Node::NOTIFICATION_PROCESS);
        }
        
        processed++;
        
        // 检查预算
        if (OS::get_singleton()->get_ticks_usec() >= p_deadline) {
            // 保存位置，下帧继续
            last_index = (i + 1) % total;
            
            // 记录警告（可选）
            if (processed < total) {
                // print_verbose("Process budget exceeded, deferred " + itos(total - processed) + " nodes");
            }
            return;
        }
    }
    
    // 全部处理完毕
    last_index = 0;
}
4.3 对象池系统
创建通用对象池
新建文件：core/object/object_pool.h

C++

#ifndef OBJECT_POOL_H
#define OBJECT_POOL_H

#include "core/object/object.h"
#include "core/templates/local_vector.h"
#include "core/os/mutex.h"
#include "core/os/spin_lock.h"

// 对象池接口
class IPoolable {
public:
    virtual void pool_reset() = 0;   // 从池中取出时调用
    virtual void pool_recycle() = 0; // 放回池中时调用
    virtual ~IPoolable() = default;
};

// 线程安全的对象池
template <typename T>
class ObjectPool {
    static_assert(std::is_base_of<Object, T>::value, "T must inherit from Object");
    
private:
    LocalVector<T *> _free_list;
    LocalVector<T *> _all_objects;
    SpinLock _lock;
    
    int _initial_size;
    int _grow_size;
    int _max_size;
    int _active_count = 0;
    
    // 统计信息
    int _total_acquires = 0;
    int _total_releases = 0;
    int _grow_count = 0;
    
public:
    ObjectPool(int p_initial_size = 100, int p_grow_size = 50, int p_max_size = 10000) 
        : _initial_size(p_initial_size), 
          _grow_size(p_grow_size), 
          _max_size(p_max_size) {
        _grow(p_initial_size);
    }
    
    ~ObjectPool() {
        _lock.lock();
        for (T *obj : _all_objects) {
            memdelete(obj);
        }
        _all_objects.clear();
        _free_list.clear();
        _lock.unlock();
    }
    
    // 获取对象
    T *acquire() {
        _lock.lock();
        
        if (_free_list.is_empty()) {
            if (_all_objects.size() < _max_size) {
                _grow(_grow_size);
            } else {
                _lock.unlock();
                ERR_FAIL_V_MSG(nullptr, "Object pool exhausted");
            }
        }
        
        T *obj = _free_list[_free_list.size() - 1];
        _free_list.resize(_free_list.size() - 1);
        _active_count++;
        _total_acquires++;
        
        _lock.unlock();
        
        // 重置对象状态
        if constexpr (std::is_base_of<IPoolable, T>::value) {
            static_cast<IPoolable *>(obj)->pool_reset();
        }
        
        return obj;
    }
    
    // 释放对象
    void release(T *p_object) {
        ERR_FAIL_NULL(p_object);
        
        // 回收前清理
        if constexpr (std::is_base_of<IPoolable, T>::value) {
            static_cast<IPoolable *>(p_object)->pool_recycle();
        }
        
        _lock.lock();
        
        _free_list.push_back(p_object);
        _active_count--;
        _total_releases++;
        
        _lock.unlock();
    }
    
    // 统计信息
    int get_active_count() const { return _active_count; }
    int get_pool_size() const { return _all_objects.size(); }
    int get_free_count() const { return _free_list.size(); }
    
    Dictionary get_stats() const {
        Dictionary stats;
        stats["active"] = _active_count;
        stats["pool_size"] = _all_objects.size();
        stats["free"] = _free_list.size();
        stats["total_acquires"] = _total_acquires;
        stats["total_releases"] = _total_releases;
        stats["grow_count"] = _grow_count;
        return stats;
    }
    
    // 预热池
    void warm_up(int p_count) {
        _lock.lock();
        int to_create = MIN(p_count, _max_size) - _all_objects.size();
        if (to_create > 0) {
            _grow(to_create);
        }
        _lock.unlock();
    }
    
    // 收缩池（释放空闲对象）
    void shrink(int p_keep_free = 10) {
        _lock.lock();
        
        while (_free_list.size() > p_keep_free) {
            T *obj = _free_list[_free_list.size() - 1];
            _free_list.resize(_free_list.size() - 1);
            
            // 从总列表移除
            int idx = _all_objects.find(obj);
            if (idx >= 0) {
                _all_objects.remove_at(idx);
            }
            
            memdelete(obj);
        }
        
        _lock.unlock();
    }
    
private:
    void _grow(int p_count) {
        for (int i = 0; i < p_count && _all_objects.size() < _max_size; i++) {
            T *obj = memnew(T);
            _all_objects.push_back(obj);
            _free_list.push_back(obj);
        }
        _grow_count++;
    }
};

// 全局池管理器
class PoolManager : public Object {
    GDCLASS(PoolManager, Object);
    
    static PoolManager *singleton;
    
    HashMap<StringName, void *> _pools;
    
public:
    static PoolManager *get_singleton() { return singleton; }
    
    template <typename T>
    void register_pool(const StringName &p_name, int p_initial = 100) {
        ERR_FAIL_COND(_pools.has(p_name));
        _pools[p_name] = memnew(ObjectPool<T>(p_initial));
    }
    
    template <typename T>
    ObjectPool<T> *get_pool(const StringName &p_name) {
        ERR_FAIL_COND_V(!_pools.has(p_name), nullptr);
        return static_cast<ObjectPool<T> *>(_pools[p_name]);
    }
    
    void print_all_stats() const;
    
protected:
    static void _bind_methods();
};

#endif // OBJECT_POOL_H
第五章 渲染系统优化
5.1 大规模实例渲染
MultiMesh优化
文件：servers/rendering/renderer_rd/storage_rd/mesh_storage.cpp

C++

// 找到 multimesh_allocate_data 函数并优化

void MeshStorage::multimesh_allocate_data(RID p_multimesh, int p_instances, 
    RS::MultimeshTransformFormat p_transform_format, bool p_use_colors, 
    bool p_use_custom_data) {
    
    MultiMesh *multimesh = multimesh_owner.get_or_null(p_multimesh);
    ERR_FAIL_NULL(multimesh);
    
    // ========== EVE优化：支持更大实例数 ==========
    // 原始限制通常是 16384
    // 修改为支持 65535 实例（单个MultiMesh）
    ERR_FAIL_COND_MSG(p_instances > 65535, 
        "MultiMesh instances cannot exceed 65535. Use multiple MultiMeshes for larger fleets.");
    
    // 计算步长
    int stride = 0;
    if (p_transform_format == RS::MULTIMESH_TRANSFORM_3D) {
        stride = 12;  // 3x4 矩阵 = 12 floats
    } else {
        stride = 8;   // 2x4 矩阵 = 8 floats (2D)
    }
    
    int color_offset = stride;
    if (p_use_colors) {
        stride += 4;  // RGBA
    }
    
    int custom_data_offset = stride;
    if (p_use_custom_data) {
        stride += 4;  // 自定义数据
    }
    
    // ========== EVE优化：使用 GPU 缓冲区 ==========
    // 分配 GPU 缓冲区
    uint32_t buffer_size = p_instances * stride * sizeof(float);
    
    // 使用 STORAGE_BUFFER 允许更高效的 GPU 访问
    multimesh->buffer = RD::get_singleton()->storage_buffer_create(
        buffer_size, 
        Vector<uint8_t>(),
        RD::STORAGE_BUFFER_USAGE_DISPATCH_INDIRECT  // 允许间接绘制
    );
    
    // ========== EVE优化：预分配更新缓冲区 ==========
    multimesh->data_cache.resize(p_instances * stride);
    multimesh->data_cache.fill(0.0f);
    
    // 保存配置
    multimesh->instances = p_instances;
    multimesh->stride = stride;
    multimesh->color_offset = p_use_colors ? color_offset : -1;
    multimesh->custom_data_offset = p_use_custom_data ? custom_data_offset : -1;
    multimesh->transform_format = p_transform_format;
    
    // ========== EVE优化：脏区间追踪 ==========
    // 只更新修改的部分，而不是整个缓冲区
    multimesh->dirty_regions.clear();
    multimesh->dirty_regions.resize((p_instances + 255) / 256);  // 每256个实例一个区域
    
    multimesh->dependency.changed_notify(Dependency::DEPENDENCY_CHANGED_MULTIMESH);
}

// 新增：批量更新优化
void MeshStorage::multimesh_set_buffer_region(RID p_multimesh, 
    int p_start_instance, const Vector<float> &p_buffer) {
    
    MultiMesh *multimesh = multimesh_owner.get_or_null(p_multimesh);
    ERR_FAIL_NULL(multimesh);
    
    int start_offset = p_start_instance * multimesh->stride;
    int data_size = p_buffer.size();
    
    ERR_FAIL_COND(start_offset + data_size > multimesh->data_cache.size());
    
    // 复制到缓存
    memcpy(multimesh->data_cache.ptrw() + start_offset, 
           p_buffer.ptr(), 
           data_size * sizeof(float));
    
    // 标记脏区域
    int start_region = p_start_instance / 256;
    int end_region = (p_start_instance + data_size / multimesh->stride) / 256;
    for (int i = start_region; i <= end_region && i < multimesh->dirty_regions.size(); i++) {
        multimesh->dirty_regions.write[i] = true;
    }
    
    multimesh->buffer_dirty = true;
}

// 渲染前同步脏区域到 GPU
void MeshStorage::_multimesh_update_gpu_buffer(MultiMesh *p_multimesh) {
    if (!p_multimesh->buffer_dirty) return;
    
    // 只更新脏区域
    for (int i = 0; i < p_multimesh->dirty_regions.size(); i++) {
        if (!p_multimesh->dirty_regions[i]) continue;
        
        int start = i * 256 * p_multimesh->stride;
        int end = MIN((i + 1) * 256, p_multimesh->instances) * p_multimesh->stride;
        int size = (end - start) * sizeof(float);
        
        RD::get_singleton()->buffer_update(
            p_multimesh->buffer,
            start * sizeof(float),
            size,
            p_multimesh->data_cache.ptr() + start
        );
        
        p_multimesh->dirty_regions.write[i] = false;
    }
    
    p_multimesh->buffer_dirty = false;
}
5.2 视锥剔除优化
文件：servers/rendering/renderer_rd/renderer_scene_cull.cpp

C++

// 优化大规模场景的剔除

void RendererSceneCull::_scene_cull(CullData &cull_data, InstanceCullResult &cull_result, 
    uint64_t p_from, uint64_t p_to) {
    
    // ========== EVE优化：SIMD加速视锥剔除 ==========
    
    const Frustum &frustum = cull_data.frustum;
    Vector3 camera_position = cull_data.camera_transform.origin;
    
    // 预计算视锥平面的 SIMD 数据
    float plane_nx[6], plane_ny[6], plane_nz[6], plane_d[6];
    for (int i = 0; i < 6; i++) {
        plane_nx[i] = frustum.planes[i].normal.x;
        plane_ny[i] = frustum.planes[i].normal.y;
        plane_nz[i] = frustum.planes[i].normal.z;
        plane_d[i] = frustum.planes[i].d;
    }
    
    // 批量处理
    constexpr int BATCH_SIZE = 128;
    
    for (uint64_t i = p_from; i < p_to; i += BATCH_SIZE) {
        uint64_t batch_end = MIN(i + BATCH_SIZE, p_to);
        
        // 收集这一批的位置和半径
        float positions_x[BATCH_SIZE];
        float positions_y[BATCH_SIZE];
        float positions_z[BATCH_SIZE];
        float radii[BATCH_SIZE];
        
        for (uint64_t j = i; j < batch_end; j++) {
            Instance *instance = cull_data.instances[j];
            AABB aabb = instance->transformed_aabb;
            Vector3 center = aabb.get_center();
            
            int idx = j - i;
            positions_x[idx] = center.x;
            positions_y[idx] = center.y;
            positions_z[idx] = center.z;
            radii[idx] = aabb.get_longest_axis_size() * 0.5f;
        }
        
        // SIMD 视锥测试
        bool visible[BATCH_SIZE];
        _frustum_cull_batch_simd(
            plane_nx, plane_ny, plane_nz, plane_d,
            positions_x, positions_y, positions_z, radii,
            visible, batch_end - i
        );
        
        // 处理可见实例
        for (uint64_t j = i; j < batch_end; j++) {
            if (!visible[j - i]) continue;
            
            Instance *instance = cull_data.instances[j];
            
            // ========== EVE优化：距离LOD ==========
            float distance = camera_position.distance_to(instance->transformed_aabb.get_center());
            int lod_level = _calculate_lod_level(distance, instance->transformed_aabb.get_longest_axis_size());
            
            // 超远距离的小物体直接跳过
            if (lod_level > 3 && instance->transformed_aabb.get_longest_axis_size() < 500.0f) {
                continue;
            }
            
            // 添加到渲染列表
            cull_result.geometry_instances.push_back(instance);
            instance->last_lod_level = lod_level;
        }
    }
}

// SIMD 批量视锥剔除
void RendererSceneCull::_frustum_cull_batch_simd(
    const float *plane_nx, const float *plane_ny, const float *plane_nz, const float *plane_d,
    const float *pos_x, const float *pos_y, const float *pos_z, const float *radii,
    bool *visible, int count) {
    
    // 使用 SSE/AVX 进行批量测试
    #if defined(__SSE__) || defined(_M_X64)
    
    for (int i = 0; i < count; i += 4) {
        __m128 px = _mm_loadu_ps(&pos_x[i]);
        __m128 py = _mm_loadu_ps(&pos_y[i]);
        __m128 pz = _mm_loadu_ps(&pos_z[i]);
        __m128 r = _mm_loadu_ps(&radii[i]);
        
        __m128 result = _mm_set1_ps(1.0f);  // 假设全部可见
        
        // 测试6个平面
        for (int p = 0; p < 6; p++) {
            __m128 nx = _mm_set1_ps(plane_nx[p]);
            __m128 ny = _mm_set1_ps(plane_ny[p]);
            __m128 nz = _mm_set1_ps(plane_nz[p]);
            __m128 d = _mm_set1_ps(plane_d[p]);
            
            // 计算距离：dot(normal, position) + d
            __m128 dist = _mm_add_ps(
                _mm_add_ps(
                    _mm_mul_ps(nx, px),
                    _mm_mul_ps(ny, py)
                ),
                _mm_add_ps(
                    _mm_mul_ps(nz, pz),
                    d
                )
            );
            
            // 如果距离 < -radius，则在平面外
            __m128 outside = _mm_cmplt_ps(dist, _mm_sub_ps(_mm_setzero_ps(), r));
            result = _mm_andnot_ps(outside, result);
        }
        
        // 提取结果
        float result_f[4];
        _mm_storeu_ps(result_f, result);
        
        for (int j = 0; j < 4 && (i + j) < count; j++) {
            visible[i + j] = (result_f[j] != 0.0f);
        }
    }
    
    #else
    // 非 SIMD 回退
    for (int i = 0; i < count; i++) {
        visible[i] = true;
        Vector3 pos(pos_x[i], pos_y[i], pos_z[i]);
        
        for (int p = 0; p < 6; p++) {
            Vector3 normal(plane_nx[p], plane_ny[p], plane_nz[p]);
            float dist = normal.dot(pos) + plane_d[p];
            if (dist < -radii[i]) {
                visible[i] = false;
                break;
            }
        }
    }
    #endif
}

// EVE风格的LOD计算
int RendererSceneCull::_calculate_lod_level(float distance, float size) {
    // 基于屏幕空间大小的LOD
    float screen_size = size / MAX(distance, 1.0f);
    
    // LOD 0: 高细节（近距离或大物体）
    if (screen_size > 0.1f) return 0;
    
    // LOD 1: 中等细节
    if (screen_size > 0.02f) return 1;
    
    // LOD 2: 低细节
    if (screen_size > 0.005f) return 2;
    
    // LOD 3: 极简（可能是 imposter 或点）
    if (screen_size > 0.001f) return 3;
    
    // LOD 4: 不渲染
    return 4;
}
5.3 自定义着色器注入
文件：servers/rendering/renderer_rd/shaders/scene_forward_clustered.glsl

在着色器文件开头添加EVE专用函数：

glsl

// ========== EVE MMO 专用着色器函数 ==========

// 太空雾效（增加深度感）
vec3 eve_space_fog(vec3 color, float distance, vec3 fog_color, float density) {
    float fog_factor = 1.0 - exp(-distance * density);
    fog_factor = clamp(fog_factor, 0.0, 0.8);  // 最大80%雾效
    return mix(color, fog_color, fog_factor);
}

// 护盾气泡效果
vec4 eve_shield_effect(vec3 local_pos, vec3 hit_point, float shield_radius, 
                        float hit_time, vec3 shield_color) {
    float dist_from_center = length(local_pos);
    float dist_from_hit = length(local_pos - hit_point);
    
    // 边缘发光
    float edge = smoothstep(shield_radius - 10.0, shield_radius, dist_from_center);
    
    // 受击波纹
    float ripple_dist = length(local_pos.xz - hit_point.xz);
    float ripple_time = hit_time * 50.0;
    float ripple = sin((ripple_dist - ripple_time) * 0.5) * 
                   exp(-abs(ripple_dist - ripple_time) * 0.02);
    ripple = max(0.0, ripple) * exp(-hit_time * 2.0);
    
    // 六边形图案
    vec2 hex_uv = local_pos.xz * 0.1;
    float hex = eve_hexagon_pattern(hex_uv);
    
    float alpha = edge * 0.3 + ripple * 0.5 + hex * edge * 0.2;
    return vec4(shield_color, alpha);
}

// 六边形图案
float eve_hexagon_pattern(vec2 uv) {
    vec2 r = vec2(1.0, 1.732);
    vec2 h = r * 0.5;
    vec2 a = mod(uv, r) - h;
    vec2 b = mod(uv - h, r) - h;
    
    float d = min(dot(a, a), dot(b, b));
    return smoothstep(0.1, 0.15, sqrt(d));
}

// 引擎尾焰
vec3 eve_engine_trail(vec2 uv, float intensity, float time) {
    float noise = fract(sin(dot(uv, vec2(12.9898, 78.233))) * 43758.5453);
    
    float trail = smoothstep(1.0, 0.0, uv.x);
    trail *= intensity;
    trail *= 1.0 + noise * 0.3;
    trail *= 1.0 + sin(time * 15.0 + uv.x * 10.0) * 0.15;
    
    // 颜色渐变：白 -> 蓝 -> 暗蓝
    vec3 color_hot = vec3(0.9, 0.95, 1.0);
    vec3 color_mid = vec3(0.3, 0.6, 1.0);
    vec3 color_cool = vec3(0.1, 0.2, 0.5);
    
    vec3 color = mix(color_hot, color_mid, uv.x);
    color = mix(color, color_cool, uv.x * uv.x);
    
    return color * trail;
}

// 跃迁隧道效果
vec3 eve_warp_tunnel(vec2 uv, float time, float intensity) {
    vec2 center = uv - 0.5;
    float dist = length(center);
    float angle = atan(center.y, center.x);
    
    // 隧道扭曲
    float warp = sin(dist * 20.0 - time * 5.0 + angle * 3.0);
    warp *= exp(-dist * 3.0);
    
    // 速度线
    float lines = sin(angle * 30.0 + time * 10.0) * 0.5 + 0.5;
    lines *= smoothstep(0.5, 0.2, dist);
    
    vec3 color = vec3(0.2, 0.5, 1.0) * (warp * 0.5 + lines);
    return color * intensity;
}

// 爆炸效果
vec4 eve_explosion(vec3 local_pos, float explosion_time, float explosion_radius) {
    float dist = length(local_pos);
    float normalized_time = clamp(explosion_time, 0.0, 1.0);
    
    // 扩展的火球
    float fireball_radius = explosion_radius * normalized_time;
    float fireball = 1.0 - smoothstep(fireball_radius * 0.8, fireball_radius, dist);
    
    // 颜色演变：白 -> 黄 -> 橙 -> 暗红
    vec3 color_early = vec3(1.0, 0.95, 0.8);
    vec3 color_mid = vec3(1.0, 0.6, 0.2);
    vec3 color_late = vec3(0.5, 0.1, 0.05);
    
    vec3 color = mix(color_early, color_mid, normalized_time);
    color = mix(color, color_late, normalized_time * normalized_time);
    
    // 透明度衰减
    float alpha = fireball * (1.0 - normalized_time * normalized_time);
    
    return vec4(color, alpha);
}
第六章 网络系统优化
6.1 ENet配置优化
文件：modules/enet/enet_multiplayer_peer.cpp

C++

// 优化 ENet 配置以支持大规模连接

Error ENetMultiplayerPeer::create_server(int p_port, int p_max_clients, 
    int p_max_channels, int p_in_bandwidth, int p_out_bandwidth) {
    
    ERR_FAIL_COND_V_MSG(active, ERR_ALREADY_IN_USE, "Server already active");
    ERR_FAIL_COND_V_MSG(p_port < 0 || p_port > 65535, ERR_INVALID_PARAMETER, 
        "Invalid port");
    
    // ========== EVE优化：支持更多客户端 ==========
    // 原始限制通常是 4095
    ERR_FAIL_COND_V_MSG(p_max_clients > 10000, ERR_INVALID_PARAMETER,
        "Max clients cannot exceed 10000 per ENet host");
    
    ENetAddress address;
    memset(&address, 0, sizeof(address));
    address.host = ENET_HOST_ANY;
    address.port = p_port;
    
    // ========== EVE优化：调整ENet参数 ==========
    host = enet_host_create(
        &address,
        p_max_clients,
        p_max_channels > 0 ? p_max_channels : SYSCH_MAX,
        p_in_bandwidth > 0 ? p_in_bandwidth : 0,   // 0 = 无限制
        p_out_bandwidth > 0 ? p_out_bandwidth : 0  // 0 = 无限制
    );
    
    ERR_FAIL_NULL_V_MSG(host, ERR_CANT_CREATE, "Failed to create ENet host");
    
    // ========== EVE优化：启用压缩 ==========
    enet_host_compress_with_range_coder(host);
    
    // ========== EVE优化：调整超时和重传 ==========
    // 默认超时可能太激进，调整为更适合MMO的值
    // 这些值会应用到新连接的peer
    _default_peer_timeout = 30000;           // 30秒超时
    _default_peer_timeout_min = 5000;        // 最小5秒
    _default_peer_timeout_max = 60000;       // 最大60秒
    
    active = true;
    unique_id = 1;
    server = true;
    refuse_new_connections = false;
    
    return OK;
}

// 新增：配置单个peer的网络参数
void ENetMultiplayerPeer::configure_peer(int p_peer_id, int p_timeout, 
    int p_timeout_min, int p_timeout_max) {
    
    ERR_FAIL_COND(!is_server());
    ERR_FAIL_COND(!peers.has(p_peer_id));
    
    ENetPeer *peer = peers[p_peer_id];
    enet_peer_timeout(peer, p_timeout_min, p_timeout, p_timeout_max);
}

// 新增：获取网络统计
Dictionary ENetMultiplayerPeer::get_peer_stats(int p_peer_id) const {
    Dictionary stats;
    
    ERR_FAIL_COND_V(!peers.has(p_peer_id), stats);
    
    ENetPeer *peer = peers[p_peer_id];
    
    stats["round_trip_time"] = peer->roundTripTime;
    stats["round_trip_time_variance"] = peer->roundTripTimeVariance;
    stats["packets_sent"] = peer->packetsSent;
    stats["packets_lost"] = peer->packetsLost;
    stats["packet_loss"] = peer->packetLoss / (float)ENET_PEER_PACKET_LOSS_SCALE;
    stats["incoming_bandwidth"] = peer->incomingBandwidth;
    stats["outgoing_bandwidth"] = peer->outgoingBandwidth;
    stats["state"] = (int)peer->state;
    
    return stats;
}
6.2 兴趣管理系统
新建文件：modules/eve_network/eve_interest_manager.h

C++

#ifndef EVE_INTEREST_MANAGER_H
#define EVE_INTEREST_MANAGER_H

#include "core/object/ref_counted.h"
#include "core/math/vector3.h"
#include "core/templates/hash_map.h"
#include "core/templates/hash_set.h"
#include "core/variant/dictionary.h"
#include "core/os/rw_lock.h"

class EveInterestManager : public RefCounted {
    GDCLASS(EveInterestManager, RefCounted);
    
public:
    // 实体类型（影响可见距离）
    enum EntityType {
        ENTITY_SHIP_FRIGATE,      // 护卫舰：小信号
        ENTITY_SHIP_CRUISER,      // 巡洋舰：中等信号
        ENTITY_SHIP_BATTLESHIP,   // 战列舰：大信号
        ENTITY_SHIP_CAPITAL,      // 旗舰：巨大信号
        ENTITY_STRUCTURE,         // 建筑：固定信号
        ENTITY_CELESTIAL,         // 天体：始终可见
        ENTITY_DRONE,             // 无人机：很小信号
        ENTITY_MISSILE,           // 导弹：小信号
        ENTITY_WRECK,             // 残骸：小信号
    };
    
private:
    // 配置
    float _grid_size = 50000.0f;  // 50km网格
    float _base_interest_radius = 150000.0f;  // 150km基础可见距离
    
    // 实体类型对应的信号半径（影响可见距离）
    HashMap<EntityType, float> _signature_radii;
    
    // 玩家数据
    struct PlayerData {
        Vector3 position;
        float interest_radius;
        uint64_t last_update_tick;
        HashSet<int32_t> visible_entities;  // 当前可见的实体
        HashSet<int32_t> previous_visible;  // 上一帧可见的实体
    };
    HashMap<int32_t, PlayerData> _players;
    
    // 实体数据
    struct EntityData {
        Vector3 position;
        EntityType type;
        float signature_radius;
        uint64_t last_update_tick;
        HashSet<int32_t> observers;  // 能看到这个实体的玩家
    };
    HashMap<int32_t, EntityData> _entities;
    
    // 空间哈希网格
    HashMap<uint64_t, HashSet<int32_t>> _player_grid;
    HashMap<uint64_t, HashSet<int32_t>> _entity_grid;
    
    // 线程安全
    mutable RWLock _lock;
    
    // 更新追踪
    uint64_t _current_tick = 0;
    
public:
    EveInterestManager();
    ~EveInterestManager();
    
    // 配置
    void set_grid_size(float p_size);
    float get_grid_size() const { return _grid_size; }
    void set_base_interest_radius(float p_radius);
    void set_entity_type_signature(EntityType p_type, float p_radius);
    
    // 玩家管理
    void add_player(int32_t p_player_id, const Vector3 &p_position);
    void remove_player(int32_t p_player_id);
    void update_player_position(int32_t p_player_id, const Vector3 &p_position);
    void set_player_interest_radius(int32_t p_player_id, float p_radius);
    
    // 实体管理
    void add_entity(int32_t p_entity_id, const Vector3 &p_position, EntityType p_type);
    void remove_entity(int32_t p_entity_id);
    void update_entity_position(int32_t p_entity_id, const Vector3 &p_position);
    void update_entity_type(int32_t p_entity_id, EntityType p_type);
    
    // 批量更新（高性能）
    void batch_update_entities(const PackedInt32Array &p_ids, 
        const PackedVector3Array &p_positions);
    
    // 查询
    PackedInt32Array get_visible_entities(int32_t p_player_id) const;
    PackedInt32Array get_entity_observers(int32_t p_entity_id) const;
    
    // 增量更新（返回进入/离开视野的实体）
    Dictionary get_visibility_changes(int32_t p_player_id);
    
    // 兴趣管理更新（每帧调用一次）
    void tick();
    
    // 统计
    Dictionary get_stats() const;
    
private:
    uint64_t _hash_position(const Vector3 &p_pos) const;
    void _update_player_grid(int32_t p_player_id, const Vector3 &p_old_pos, 
        const Vector3 &p_new_pos);
    void _update_entity_grid(int32_t p_entity_id, const Vector3 &p_old_pos, 
        const Vector3 &p_new_pos);
    void _recalculate_player_visibility(int32_t p_player_id);
    float _calculate_visibility_range(float p_player_range, float p_signature_radius) const;
    
protected:
    static void _bind_methods();
};

VARIANT_ENUM_CAST(EveInterestManager::EntityType);

#endif // EVE_INTEREST_MANAGER_H
新建文件：modules/eve_network/eve_interest_manager.cpp

C++

#include "eve_interest_manager.h"
#include "core/os/os.h"

EveInterestManager::EveInterestManager() {
    // 默认信号半径
    _signature_radii[ENTITY_SHIP_FRIGATE] = 35.0f;
    _signature_radii[ENTITY_SHIP_CRUISER] = 150.0f;
    _signature_radii[ENTITY_SHIP_BATTLESHIP] = 400.0f;
    _signature_radii[ENTITY_SHIP_CAPITAL] = 2000.0f;
    _signature_radii[ENTITY_STRUCTURE] = 10000.0f;
    _signature_radii[ENTITY_CELESTIAL] = 1000000.0f;  // 始终可见
    _signature_radii[ENTITY_DRONE] = 25.0f;
    _signature_radii[ENTITY_MISSILE] = 20.0f;
    _signature_radii[ENTITY_WRECK] = 100.0f;
}

EveInterestManager::~EveInterestManager() {
    _players.clear();
    _entities.clear();
    _player_grid.clear();
    _entity_grid.clear();
}

uint64_t EveInterestManager::_hash_position(const Vector3 &p_pos) const {
    int32_t x = (int32_t)Math::floor(p_pos.x / _grid_size);
    int32_t y = (int32_t)Math::floor(p_pos.y / _grid_size);
    int32_t z = (int32_t)Math::floor(p_pos.z / _grid_size);
    
    // 64位哈希：20位x + 20位y + 20位z
    uint64_t hash = 0;
    hash |= ((uint64_t)(x + 0x80000) & 0xFFFFF) << 40;
    hash |= ((uint64_t)(y + 0x80000) & 0xFFFFF) << 20;
    hash |= ((uint64_t)(z + 0x80000) & 0xFFFFF);
    
    return hash;
}

void EveInterestManager::add_player(int32_t p_player_id, const Vector3 &p_position) {
    RWLockWrite lock(_lock);
    
    ERR_FAIL_COND(_players.has(p_player_id));
    
    PlayerData data;
    data.position = p_position;
    data.interest_radius = _base_interest_radius;
    data.last_update_tick = _current_tick;
    
    _players[p_player_id] = data;
    
    // 添加到网格
    uint64_t hash = _hash_position(p_position);
    _player_grid[hash].insert(p_player_id);
    
    // 计算初始可见性
    _recalculate_player_visibility(p_player_id);
}

void EveInterestManager::remove_player(int32_t p_player_id) {
    RWLockWrite lock(_lock);
    
    ERR_FAIL_COND(!_players.has(p_player_id));
    
    PlayerData &data = _players[p_player_id];
    
    // 从网格移除
    uint64_t hash = _hash_position(data.position);
    if (_player_grid.has(hash)) {
        _player_grid[hash].erase(p_player_id);
        if (_player_grid[hash].is_empty()) {
            _player_grid.erase(hash);
        }
    }
    
    // 从所有实体的观察者列表移除
    for (int32_t entity_id : data.visible_entities) {
        if (_entities.has(entity_id)) {
            _entities[entity_id].observers.erase(p_player_id);
        }
    }
    
    _players.erase(p_player_id);
}

void EveInterestManager::update_player_position(int32_t p_player_id, const Vector3 &p_position) {
    RWLockWrite lock(_lock);
    
    ERR_FAIL_COND(!_players.has(p_player_id));
    
    PlayerData &data = _players[p_player_id];
    Vector3 old_position = data.position;
    data.position = p_position;
    data.last_update_tick = _current_tick;
    
    // 更新网格
    _update_player_grid(p_player_id, old_position, p_position);
    
    // 重新计算可见性
    _recalculate_player_visibility(p_player_id);
}

void EveInterestManager::add_entity(int32_t p_entity_id, const Vector3 &p_position, 
    EntityType p_type) {
    
    RWLockWrite lock(_lock);
    
    ERR_FAIL_COND(_entities.has(p_entity_id));
    
    EntityData data;
    data.position = p_position;
    data.type = p_type;
    data.signature_radius = _signature_radii.get(p_type, 100.0f);
    data.last_update_tick = _current_tick;
    
    _entities[p_entity_id] = data;
    
    // 添加到网格
    uint64_t hash = _hash_position(p_position);
    _entity_grid[hash].insert(p_entity_id);
}

void EveInterestManager::batch_update_entities(const PackedInt32Array &p_ids, 
    const PackedVector3Array &p_positions) {
    
    ERR_FAIL_COND(p_ids.size() != p_positions.size());
    
    RWLockWrite lock(_lock);
    
    for (int i = 0; i < p_ids.size(); i++) {
        int32_t id = p_ids[i];
        
        if (!_entities.has(id)) continue;
        
        EntityData &data = _entities[id];
        Vector3 old_pos = data.position;
        data.position = p_positions[i];
        data.last_update_tick = _current_tick;
        
        _update_entity_grid(id, old_pos, p_positions[i]);
    }
}

void EveInterestManager::_recalculate_player_visibility(int32_t p_player_id) {
    // 假设已经持有写锁
    
    ERR_FAIL_COND(!_players.has(p_player_id));
    
    PlayerData &player = _players[p_player_id];
    
    // 保存上一帧的可见实体
    player.previous_visible = player.visible_entities;
    player.visible_entities.clear();
    
    // 计算需要检查的网格范围
    int cell_range = (int)Math::ceil(player.interest_radius / _grid_size) + 1;
    
    int32_t cx = (int32_t)Math::floor(player.position.x / _grid_size);
    int32_t cy = (int32_t)Math::floor(player.position.y / _grid_size);
    int32_t cz = (int32_t)Math::floor(player.position.z / _grid_size);
    
    // 遍历周围网格
    for (int dx = -cell_range; dx <= cell_range; dx++) {
        for (int dy = -cell_range; dy <= cell_range; dy++) {
            for (int dz = -cell_range; dz <= cell_range; dz++) {
                int32_t gx = cx + dx;
                int32_t gy = cy + dy;
                int32_t gz = cz + dz;
                
                uint64_t hash = 0;
                hash |= ((uint64_t)(gx + 0x80000) & 0xFFFFF) << 40;
                hash |= ((uint64_t)(gy + 0x80000) & 0xFFFFF) << 20;
                hash |= ((uint64_t)(gz + 0x80000) & 0xFFFFF);
                
                if (!_entity_grid.has(hash)) continue;
                
                for (int32_t entity_id : _entity_grid[hash]) {
                    if (!_entities.has(entity_id)) continue;
                    
                    EntityData &entity = _entities[entity_id];
                    
                    // 计算可见距离
                    float vis_range = _calculate_visibility_range(
                        player.interest_radius, entity.signature_radius);
                    
                    // 距离检查
                    float distance = player.position.distance_to(entity.position);
                    if (distance <= vis_range) {
                        player.visible_entities.insert(entity_id);
                        entity.observers.insert(p_player_id);
                    } else {
                        entity.observers.erase(p_player_id);
                    }
                }
            }
        }
    }
}

float EveInterestManager::_calculate_visibility_range(float p_player_range, 
    float p_signature_radius) const {
    
    // EVE风格：可见距离 = 基础距离 * (1 + log10(信号半径 / 基准))
    // 基准信号半径 = 100m
    const float BASE_SIGNATURE = 100.0f;
    
    float modifier = 1.0f + Math::log(MAX(p_signature_radius / BASE_SIGNATURE, 0.1f)) * 0.5f;
    modifier = CLAMP(modifier, 0.5f, 10.0f);
    
    return p_player_range * modifier;
}

Dictionary EveInterestManager::get_visibility_changes(int32_t p_player_id) {
    RWLockRead lock(_lock);
    
    Dictionary result;
    result["entered"] = PackedInt32Array();
    result["exited"] = PackedInt32Array();
    
    ERR_FAIL_COND_V(!_players.has(p_player_id), result);
    
    PlayerData &player = _players[p_player_id];
    
    PackedInt32Array entered;
    PackedInt32Array exited;
    
    // 找出新进入视野的实体
    for (int32_t entity_id : player.visible_entities) {
        if (!player.previous_visible.has(entity_id)) {
            entered.push_back(entity_id);
        }
    }
    
    // 找出离开视野的实体
    for (int32_t entity_id : player.previous_visible) {
        if (!player.visible_entities.has(entity_id)) {
            exited.push_back(entity_id);
        }
    }
    
    result["entered"] = entered;
    result["exited"] = exited;
    
    return result;
}

PackedInt32Array EveInterestManager::get_visible_entities(int32_t p_player_id) const {
    RWLockRead lock(_lock);
    
    PackedInt32Array result;
    
    ERR_FAIL_COND_V(!_players.has(p_player_id), result);
    
    const PlayerData &player = _players[p_player_id];
    
    for (int32_t entity_id : player.visible_entities) {
        result.push_back(entity_id);
    }
    
    return result;
}

void EveInterestManager::tick() {
    RWLockWrite lock(_lock);
    _current_tick++;
    
    // 可以在这里进行定期的可见性重计算
    // 对于大规模场景，可以分帧处理不同的玩家
}

Dictionary EveInterestManager::get_stats() const {
    RWLockRead lock(_lock);
    
    Dictionary stats;
    stats["player_count"] = _players.size();
    stats["entity_count"] = _entities.size();
    stats["player_grid_cells"] = _player_grid.size();
    stats["entity_grid_cells"] = _entity_grid.size();
    stats["current_tick"] = _current_tick;
    stats["grid_size"] = _grid_size;
    
    // 计算平均可见实体数
    int total_visible = 0;
    for (const auto &pair : _players) {
        total_visible += pair.second.visible_entities.size();
    }
    stats["avg_visible_entities"] = _players.size() > 0 ? 
        (float)total_visible / _players.size() : 0.0f;
    
    return stats;
}

void EveInterestManager::_bind_methods() {
    // 枚举绑定
    BIND_ENUM_CONSTANT(ENTITY_SHIP_FRIGATE);
    BIND_ENUM_CONSTANT(ENTITY_SHIP_CRUISER);
    BIND_ENUM_CONSTANT(ENTITY_SHIP_BATTLESHIP);
    BIND_ENUM_CONSTANT(ENTITY_SHIP_CAPITAL);
    BIND_ENUM_CONSTANT(ENTITY_STRUCTURE);
    BIND_ENUM_CONSTANT(ENTITY_CELESTIAL);
    BIND_ENUM_CONSTANT(ENTITY_DRONE);
    BIND_ENUM_CONSTANT(ENTITY_MISSILE);
    BIND_ENUM_CONSTANT(ENTITY_WRECK);
    
    // 方法绑定
    ClassDB::bind_method(D_METHOD("set_grid_size", "size"), 
        &EveInterestManager::set_grid_size);
    ClassDB::bind_method(D_METHOD("get_grid_size"), 
        &EveInterestManager::get_grid_size);
    ClassDB::bind_method(D_METHOD("set_base_interest_radius", "radius"),
        &EveInterestManager::set_base_interest_radius);
    
    ClassDB::bind_method(D_METHOD("add_player", "player_id", "position"),
        &EveInterestManager::add_player);
    ClassDB::bind_method(D_METHOD("remove_player", "player_id"),
        &EveInterestManager::remove_player);
    ClassDB::bind_method(D_METHOD("update_player_position", "player_id", "position"),
        &EveInterestManager::update_player_position);
    
    ClassDB::bind_method(D_METHOD("add_entity", "entity_id", "position", "type"),
        &EveInterestManager::add_entity);
    ClassDB::bind_method(D_METHOD("remove_entity", "entity_id"),
        &EveInterestManager::remove_entity);
    ClassDB::bind_method(D_METHOD("update_entity_position", "entity_id", "position"),
        &EveInterestManager::update_entity_position);
    ClassDB::bind_method(D_METHOD("batch_update_entities", "ids", "positions"),
        &EveInterestManager::batch_update_entities);
    
    ClassDB::bind_method(D_METHOD("get_visible_entities", "player_id"),
        &EveInterestManager::get_visible_entities);
    ClassDB::bind_method(D_METHOD("get_visibility_changes", "player_id"),
        &EveInterestManager::get_visibility_changes);
    
    ClassDB::bind_method(D_METHOD("tick"), &EveInterestManager::tick);
    ClassDB::bind_method(D_METHOD("get_stats"), &EveInterestManager::get_stats);
}
第七章 物理系统优化
7.1 太空物理系统
新建文件：modules/eve_physics/eve_space_physics.h

C++

#ifndef EVE_SPACE_PHYSICS_H
#define EVE_SPACE_PHYSICS_H

#include "core/object/ref_counted.h"
#include "core/math/vector3.h"
#include "core/math/quaternion.h"
#include "core/templates/local_vector.h"
#include "core/templates/hash_map.h"
#include "core/os/spin_lock.h"

class EveSpacePhysics : public RefCounted {
    GDCLASS(EveSpacePhysics, RefCounted);
    
public:
    // 舰船属性
    struct ShipPhysics {
        int32_t id = -1;
        bool active = true;
        
        // 基础物理
        Vector3 position;
        Vector3 velocity;
        Vector3 acceleration;
        Quaternion rotation;
        Vector3 angular_velocity;
        
        // EVE属性
        float mass = 10000.0f;          // 质量（kg）
        float max_velocity = 300.0f;     // 最大速度（m/s）
        float agility = 5.0f;            // 灵活性（惯性修正）
        float warp_speed = 3.0f;         // 跃迁速度（AU/s）
        
        // 碰撞
        float collision_radius = 50.0f;
        bool check_collision = true;
        
        // 目标追踪（用于自动飞行）
        bool has_target = false;
        Vector3 target_position;
        float approach_distance = 0.0f;
        
        // 状态
        enum State {
            STATE_IDLE,
            STATE_MOVING,
            STATE_ORBITING,
            STATE_WARPING,
            STATE_ALIGNING
        };
        State state = STATE_IDLE;
    };
    
private:
    LocalVector<ShipPhysics> _ships;
    HashMap<int32_t, int> _id_to_index;
    LocalVector<int> _free_indices;
    
    // 物理配置
    float _space_drag = 0.002f;          // 太空阻力系数
    float _tick_rate = 60.0f;            // 物理tick频率
    float _collision_cell_size = 10000.0f;  // 碰撞检测网格大小
    
    // 碰撞检测
    HashMap<uint64_t, LocalVector<int>> _collision_grid;
    LocalVector<std::pair<int, int>> _collision_pairs;
    
    // 多线程
    SpinLock _lock;
    
public:
    EveSpacePhysics();
    ~EveSpacePhysics();
    
    // 舰船管理
    int32_t create_ship(const Vector3 &p_position, float p_mass, 
        float p_max_velocity, float p_agility);
    void destroy_ship(int32_t p_id);
    void set_ship_active(int32_t p_id, bool p_active);
    
    // 舰船属性
    void set_ship_position(int32_t p_id, const Vector3 &p_position);
    Vector3 get_ship_position(int32_t p_id) const;
    void set_ship_velocity(int32_t p_id, const Vector3 &p_velocity);
    Vector3 get_ship_velocity(int32_t p_id) const;
    void set_ship_rotation(int32_t p_id, const Quaternion &p_rotation);
    Quaternion get_ship_rotation(int32_t p_id) const;
    
    // EVE风格控制
    void apply_thrust(int32_t p_id, const Vector3 &p_direction, float p_throttle);
    void set_target_position(int32_t p_id, const Vector3 &p_target, float p_approach_dist);
    void clear_target(int32_t p_id);
    void start_orbit(int32_t p_id, const Vector3 &p_center, float p_radius);
    void stop_ship(int32_t p_id);
    void align_to(int32_t p_id, const Vector3 &p_direction);
    
    // 跃迁
    bool can_warp(int32_t p_id) const;  // 速度>75%且对准
    void start_warp(int32_t p_id, const Vector3 &p_destination);
    
    // 物理更新
    void step(float p_delta);
    
    // 批量获取（高性能）
    PackedVector3Array get_all_positions() const;
    PackedVector3Array get_all_velocities() const;
    Dictionary get_ship_state(int32_t p_id) const;
    
    // 范围查询
    PackedInt32Array query_sphere(const Vector3 &p_center, float p_radius) const;
    
    // 配置
    void set_space_drag(float p_drag);
    void set_collision_cell_size(float p_size);
    
    // 统计
    Dictionary get_stats() const;
    
private:
    int _get_ship_index(int32_t p_id) const;
    void _update_ship_physics(ShipPhysics &ship, float p_delta);
    void _rebuild_collision_grid();
    void _detect_collisions();
    uint64_t _hash_position(const Vector3 &p_pos) const;
    
protected:
    static void _bind_methods();
};

#endif // EVE_SPACE_PHYSICS_H
新建文件：modules/eve_physics/eve_space_physics.cpp

C++

#include "eve_space_physics.h"
#include "core/os/os.h"

EveSpacePhysics::EveSpacePhysics() {
    _ships.reserve(10000);
}

EveSpacePhysics::~EveSpacePhysics() {
    _ships.clear();
    _id_to_index.clear();
}

int32_t EveSpacePhysics::create_ship(const Vector3 &p_position, float p_mass,
    float p_max_velocity, float p_agility) {
    
    _lock.lock();
    
    static int32_t next_id = 1;
    int32_t id = next_id++;
    
    int index;
    if (!_free_indices.is_empty()) {
        index = _free_indices[_free_indices.size() - 1];
        _free_indices.resize(_free_indices.size() - 1);
    } else {
        index = _ships.size();
        _ships.resize(index + 1);
    }
    
    ShipPhysics &ship = _ships[index];
    ship.id = id;
    ship.active = true;
    ship.position = p_position;
    ship.velocity = Vector3();
    ship.acceleration = Vector3();
    ship.rotation = Quaternion();
    ship.mass = MAX(p_mass, 1.0f);
    ship.max_velocity = MAX(p_max_velocity, 1.0f);
    ship.agility = MAX(p_agility, 0.1f);
    ship.state = ShipPhysics::STATE_IDLE;
    
    _id_to_index[id] = index;
    
    _lock.unlock();
    
    return id;
}

void EveSpacePhysics::destroy_ship(int32_t p_id) {
    _lock.lock();
    
    if (!_id_to_index.has(p_id)) {
        _lock.unlock();
        return;
    }
    
    int index = _id_to_index[p_id];
    _ships[index].active = false;
    _ships[index].id = -1;
    _free_indices.push_back(index);
    _id_to_index.erase(p_id);
    
    _lock.unlock();
}

void EveSpacePhysics::apply_thrust(int32_t p_id, const Vector3 &p_direction, float p_throttle) {
    int index = _get_ship_index(p_id);
    if (index < 0) return;
    
    ShipPhysics &ship = _ships[index];
    
    // EVE风格推力计算
    // 加速度 = (最大速度 * 节流阀) / (质量 / 500000 / 灵活性)
    // 简化版：加速度 = 灵活性 * 节流阀 * 归一化后的推力
    
    p_throttle = CLAMP(p_throttle, 0.0f, 1.0f);
    
    Vector3 thrust_dir = p_direction.normalized();
    float acceleration_magnitude = ship.agility * p_throttle * 10.0f;  // 基础加速度系数
    
    ship.acceleration = thrust_dir * acceleration_magnitude;
    ship.state = ShipPhysics::STATE_MOVING;
}

void EveSpacePhysics::set_target_position(int32_t p_id, const Vector3 &p_target, 
    float p_approach_dist) {
    
    int index = _get_ship_index(p_id);
    if (index < 0) return;
    
    ShipPhysics &ship = _ships[index];
    ship.has_target = true;
    ship.target_position = p_target;
    ship.approach_distance = MAX(p_approach_dist, 0.0f);
    ship.state = ShipPhysics::STATE_MOVING;
}

void EveSpacePhysics::start_orbit(int32_t p_id, const Vector3 &p_center, float p_radius) {
    int index = _get_ship_index(p_id);
    if (index < 0) return;
    
    ShipPhysics &ship = _ships[index];
    ship.has_target = true;
    ship.target_position = p_center;
    ship.approach_distance = p_radius;
    ship.state = ShipPhysics::STATE_ORBITING;
}

void EveSpacePhysics::stop_ship(int32_t p_id) {
    int index = _get_ship_index(p_id);
    if (index < 0) return;
    
    ShipPhysics &ship = _ships[index];
    ship.has_target = false;
    ship.acceleration = Vector3();
    ship.state = ShipPhysics::STATE_IDLE;
}

void EveSpacePhysics::align_to(int32_t p_id, const Vector3 &p_direction) {
    int index = _get_ship_index(p_id);
    if (index < 0) return;
    
    ShipPhysics &ship = _ships[index];
    ship.has_target = true;
    ship.target_position = ship.position + p_direction.normalized() * 1000000.0f;
    ship.state = ShipPhysics::STATE_ALIGNING;
}

bool EveSpacePhysics::can_warp(int32_t p_id) const {
    int index = _get_ship_index(p_id);
    if (index < 0) return false;
    
    const ShipPhysics &ship = _ships[index];
    
    // 需要达到75%最大速度
    float speed = ship.velocity.length();
    if (speed < ship.max_velocity * 0.75f) return false;
    
    // 需要对准目标方向（角度差<5度）
    if (!ship.has_target) return false;
    
    Vector3 to_target = (ship.target_position - ship.position).normalized();
    Vector3 velocity_dir = ship.velocity.normalized();
    float dot = to_target.dot(velocity_dir);
    
    return dot > 0.996f;  // cos(5°) ≈ 0.996
}

void EveSpacePhysics::start_warp(int32_t p_id, const Vector3 &p_destination) {
    int index = _get_ship_index(p_id);
    if (index < 0) return;
    
    ShipPhysics &ship = _ships[index];
    ship.target_position = p_destination;
    ship.has_target = true;
    ship.state = ShipPhysics::STATE_WARPING;
}

void EveSpacePhysics::step(float p_delta) {
    _lock.lock();
    
    // 更新所有活跃舰船
    for (int i = 0; i < _ships.size(); i++) {
        if (!_ships[i].active) continue;
        _update_ship_physics(_ships[i], p_delta);
    }
    
    // 碰撞检测（可选）
    _rebuild_collision_grid();
    _detect_collisions();
    
    _lock.unlock();
}

void EveSpacePhysics::_update_ship_physics(ShipPhysics &ship, float p_delta) {
    switch (ship.state) {
        case ShipPhysics::STATE_IDLE:
            // 应用阻力减速
            ship.velocity *= (1.0f - _space_drag);
            if (ship.velocity.length_squared() < 0.01f) {
                ship.velocity = Vector3();
            }
            break;
            
        case ShipPhysics::STATE_MOVING:
        case ShipPhysics::STATE_ALIGNING: {
            // 自动飞向目标
            if (ship.has_target) {
                Vector3 to_target = ship.target_position - ship.position;
                float distance = to_target.length();
                
                if (distance > ship.approach_distance + 10.0f) {
                    Vector3 desired_dir = to_target.normalized();
                    float accel = ship.agility * 10.0f;
                    ship.acceleration = desired_dir * accel;
                } else {
                    ship.acceleration = Vector3();
                    if (ship.state == ShipPhysics::STATE_MOVING) {
                        ship.state = ShipPhysics::STATE_IDLE;
                    }
                }
            }
            
            // 应用加速度
            ship.velocity += ship.acceleration * p_delta;
            
            // 限制最大速度
            float speed = ship.velocity.length();
            if (speed > ship.max_velocity) {
                ship.velocity = ship.velocity.normalized() * ship.max_velocity;
            }
            
            // 应用阻力
            ship.velocity *= (1.0f - _space_drag);
            break;
        }
        
        case ShipPhysics::STATE_ORBITING: {
            if (!ship.has_target) {
                ship.state = ShipPhysics::STATE_IDLE;
                break;
            }
            
            Vector3 to_center = ship.target_position - ship.position;
            float distance = to_center.length();
            Vector3 radial = to_center.normalized();
            
            // 计算切向方向（垂直于径向）
            Vector3 tangent = radial.cross(Vector3(0, 1, 0)).normalized();
            if (tangent.length_squared() < 0.1f) {
                tangent = radial.cross(Vector3(1, 0, 0)).normalized();
            }
            
            // 调整到目标轨道半径
            float radius_error = distance - ship.approach_distance;
            Vector3 radial_correction = radial * radius_error * 0.1f;
            
            // 轨道速度
            float orbit_speed = MIN(ship.max_velocity, 
                Math::sqrt(ship.agility * 1000.0f / MAX(ship.approach_distance, 100.0f)) * 100.0f);
            
            ship.velocity = tangent * orbit_speed + radial_correction;
            break;
        }
        
        case ShipPhysics::STATE_WARPING: {
            if (!ship.has_target) {
                ship.state = ShipPhysics::STATE_IDLE;
                break;
            }
            
            Vector3 to_dest = ship.target_position - ship.position;
            float distance = to_dest.length();
            
            // 跃迁速度：AU/s，1 AU ≈ 150,000,000 km
            float warp_speed_m = ship.warp_speed * 149597870700.0f;
            
            if (distance < warp_speed_m * p_delta * 2.0f) {
                // 到达目的地
                ship.position = ship.target_position;
                ship.velocity = to_dest.normalized() * ship.max_velocity * 0.5f;
                ship.state = ShipPhysics::STATE_IDLE;
                ship.has_target = false;
            } else {
                // 跃迁中
                ship.velocity = to_dest.normalized() * warp_speed_m;
            }
            break;
        }
    }
    
    // 更新位置
    ship.position += ship.velocity * p_delta;
    
    // 更新朝向（面向速度方向）
    if (ship.velocity.length_squared() > 1.0f) {
        Vector3 forward = ship.velocity.normalized();
        Vector3 up = Vector3(0, 1, 0);
        Vector3 right = up.cross(forward).normalized();
        up = forward.cross(right);
        
        Basis basis(right, up, forward);
        Quaternion target_rot(basis);
        
        // 平滑旋转
        ship.rotation = ship.rotation.slerp(target_rot, p_delta * ship.agility);
    }
}

int EveSpacePhysics::_get_ship_index(int32_t p_id) const {
    if (!_id_to_index.has(p_id)) return -1;
    return _id_to_index[p_id];
}

uint64_t EveSpacePhysics::_hash_position(const Vector3 &p_pos) const {
    int32_t x = (int32_t)Math::floor(p_pos.x / _collision_cell_size);
    int32_t y = (int32_t)Math::floor(p_pos.y / _collision_cell_size);
    int32_t z = (int32_t)Math::floor(p_pos.z / _collision_cell_size);
    
    uint64_t hash = 0;
    hash |= ((uint64_t)(x + 0x80000) & 0xFFFFF) << 40;
    hash |= ((uint64_t)(y + 0x80000) & 0xFFFFF) << 20;
    hash |= ((uint64_t)(z + 0x80000) & 0xFFFFF);
    
    return hash;
}

void EveSpacePhysics::_rebuild_collision_grid() {
    _collision_grid.clear();
    
    for (int i = 0; i < _ships.size(); i++) {
        if (!_ships[i].active || !_ships[i].check_collision) continue;
        
        uint64_t hash = _hash_position(_ships[i].position);
        _collision_grid[hash].push_back(i);
    }
}

void EveSpacePhysics::_detect_collisions() {
    _collision_pairs.clear();
    
    for (auto &pair : _collision_grid) {
        LocalVector<int> &cell = pair.second;
        
        // 检查同一格子内的碰撞
        for (int i = 0; i < cell.size(); i++) {
            for (int j = i + 1; j < cell.size(); j++) {
                ShipPhysics &a = _ships[cell[i]];
                ShipPhysics &b = _ships[cell[j]];
                
                float dist = a.position.distance_to(b.position);
                float min_dist = a.collision_radius + b.collision_radius;
                
                if (dist < min_dist) {
                    _collision_pairs.push_back({cell[i], cell[j]});
                }
            }
        }
    }
}

PackedVector3Array EveSpacePhysics::get_all_positions() const {
    PackedVector3Array result;
    result.resize(_ships.size());
    
    for (int i = 0; i < _ships.size(); i++) {
        result.write[i] = _ships[i].position;
    }
    
    return result;
}

Dictionary EveSpacePhysics::get_stats() const {
    Dictionary stats;
    
    int active_count = 0;
    for (int i = 0; i < _ships.size(); i++) {
        if (_ships[i].active) active_count++;
    }
    
    stats["total_ships"] = _ships.size();
    stats["active_ships"] = active_count;
    stats["collision_cells"] = _collision_grid.size();
    stats["collision_pairs"] = _collision_pairs.size();
    
    return stats;
}

void EveSpacePhysics::_bind_methods() {
    ClassDB::bind_method(D_METHOD("create_ship", "position", "mass", "max_velocity", "agility"),
        &EveSpacePhysics::create_ship);
    ClassDB::bind_method(D_METHOD("destroy_ship", "id"), &EveSpacePhysics::destroy_ship);
    ClassDB::bind_method(D_METHOD("set_ship_active", "id", "active"), 
        &EveSpacePhysics::set_ship_active);
    
    ClassDB::bind_method(D_METHOD("set_ship_position", "id", "position"),
        &EveSpacePhysics::set_ship_position);
    ClassDB::bind_method(D_METHOD("get_ship_position", "id"), 
        &EveSpacePhysics::get_ship_position);
    ClassDB::bind_method(D_METHOD("set_ship_velocity", "id", "velocity"),
        &EveSpacePhysics::set_ship_velocity);
    ClassDB::bind_method(D_METHOD("get_ship_velocity", "id"),
        &EveSpacePhysics::get_ship_velocity);
    
    ClassDB::bind_method(D_METHOD("apply_thrust", "id", "direction", "throttle"),
        &EveSpacePhysics::apply_thrust);
    ClassDB::bind_method(D_METHOD("set_target_position", "id", "target", "approach_dist"),
        &EveSpacePhysics::set_target_position);
    ClassDB::bind_method(D_METHOD("start_orbit", "id", "center", "radius"),
        &EveSpacePhysics::start_orbit);
    ClassDB::bind_method(D_METHOD("stop_ship", "id"), &EveSpacePhysics::stop_ship);
    ClassDB::bind_method(D_METHOD("align_to", "id", "direction"), &EveSpacePhysics::align_to);
    
    ClassDB::bind_method(D_METHOD("can_warp", "id"), &EveSpacePhysics::can_warp);
    ClassDB::bind_method(D_METHOD("start_warp", "id", "destination"), 
        &EveSpacePhysics::start_warp);
    
    ClassDB::bind_method(D_METHOD("step", "delta"), &EveSpacePhysics::step);
    ClassDB::bind_method(D_METHOD("get_all_positions"), &EveSpacePhysics::get_all_positions);
    ClassDB::bind_method(D_METHOD("get_ship_state", "id"), &EveSpacePhysics::get_ship_state);
    ClassDB::bind_method(D_METHOD("query_sphere", "center", "radius"), 
        &EveSpacePhysics::query_sphere);
    ClassDB::bind_method(D_METHOD("get_stats"), &EveSpacePhysics::get_stats);
}
7.2 补全方法实现
C++

// 在 modules/eve_physics/eve_space_physics.cpp 中补全缺失方法

Dictionary EveSpacePhysics::get_ship_state(int32_t p_id) const {
    Dictionary state;
    int index = _get_ship_index(p_id);
    if (index < 0) return state;
    const ShipPhysics &ship = _ships[index];
    state["id"] = ship.id;
    state["active"] = ship.active;
    state["position"] = ship.position;
    state["velocity"] = ship.velocity;
    state["rotation"] = ship.rotation;
    state["state"] = (int)ship.state;
    state["has_target"] = ship.has_target;
    state["target_position"] = ship.target_position;
    state["approach_distance"] = ship.approach_distance;
    return state;
}

PackedInt32Array EveSpacePhysics::query_sphere(const Vector3 &p_center, float p_radius) const {
    PackedInt32Array result;
    float r2 = p_radius * p_radius;
    for (int i = 0; i < _ships.size(); i++) {
        const ShipPhysics &ship = _ships[i];
        if (!ship.active) continue;
        if (ship.position.distance_squared_to(p_center) <= r2) {
            result.push_back(ship.id);
        }
    }
    return result;
}

void EveSpacePhysics::set_space_drag(float p_drag) {
    _space_drag = CLAMP(p_drag, 0.0f, 0.1f);
}

void EveSpacePhysics::set_collision_cell_size(float p_size) {
    _collision_cell_size = MAX(p_size, 100.0f);
}

7.3 集成与使用
text

在游戏逻辑中集成 `EveSpacePhysics`（以GDScript为例）：

gdscript

var physics := EveSpacePhysics.new()

func _ready():
    for i in range(1000):
        physics.create_ship(Vector3(randf()*10000.0, 0, randf()*10000.0), 10000.0, 300.0, 5.0)

func _physics_process(delta):
    physics.step(delta)
    var ids_in_area := physics.query_sphere(Vector3.ZERO, 5000.0)

第八章 自定义模块开发
8.1 模块结构
text

modules/
├── eve_core/
│   ├── SCsub
│   ├── register_types.cpp
│   └── register_types.h
├── eve_network/
│   ├── SCsub
│   ├── register_types.cpp
│   └── eve_interest_manager.*
└── eve_physics/
    ├── SCsub
    ├── register_types.cpp
    └── eve_space_physics.*

8.2 SCsub 示例
Python

Import('env')

module_env = env.Clone()

module_env.add_source_files(env.modules_sources, [
    'eve_space_physics.cpp',
])

// eve_network/SCsub 示例
Import('env')
module_env = env.Clone()
module_env.add_source_files(env.modules_sources, [
    'eve_interest_manager.cpp',
])

// eve_core/SCsub 示例（若需要公共工具或绑定）
Import('env')
module_env = env.Clone()
module_env.add_source_files(env.modules_sources, [
    'register_types.cpp',
])

8.3 注册类型
C++

#include "register_types.h"
#include "core/object/class_db.h"
#include "eve_space_physics.h"

void initialize_eve_physics_module(ModuleInitializationLevel p_level) {
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) return;
    ClassDB::register_class<EveSpacePhysics>();
}

void uninitialize_eve_physics_module(ModuleInitializationLevel p_level) {}

// register_types.h 示例
C++

#ifndef EVE_PHYSICS_REGISTER_TYPES_H
#define EVE_PHYSICS_REGISTER_TYPES_H

#include "core/config/engine.h"

void initialize_eve_physics_module(ModuleInitializationLevel p_level);
void uninitialize_eve_physics_module(ModuleInitializationLevel p_level);

#endif

// eve_network/register_types.cpp 注册 EveInterestManager
C++

#include "register_types.h"
#include "core/object/class_db.h"
#include "eve_interest_manager.h"

void initialize_eve_network_module(ModuleInitializationLevel p_level) {
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) return;
    ClassDB::register_class<EveInterestManager>();
}

void uninitialize_eve_network_module(ModuleInitializationLevel p_level) {}

第九章 编译与发布
9.1 启用自定义模块
Bash

scons platform=windows target=editor dev_build=yes \
    custom_modules=modules/eve_core,modules/eve_network,modules/eve_physics \
    use_llvm=yes linker=lld lto=thin -j%NUMBER_OF_PROCESSORS%

提示：Windows 下需安装 VS2022（含 C++ 桌面开发组件）与 Python/SCons，Linux 下建议使用 clang+lld 与 `-j$(nproc)` 并行编译。

9.2 发布模板
Bash

scons platform=windows target=template_release production=yes \
    custom_modules=modules/eve_core,modules/eve_network,modules/eve_physics \
    lto=thin separate_debug_symbols=yes -j%NUMBER_OF_PROCESSORS%

9.3 多平台示例
Bash

# Linux/clang/LLD，启用优化与 LTO
scons platform=linuxbsd target=editor production=yes use_llvm=yes linker=lld \
    lto=thin custom_modules=modules/eve_core,modules/eve_network,modules/eve_physics \
    -j$(nproc)

# macOS（需安装 Vulkan 头与 MoltenVK）
scons platform=macos target=editor production=yes \
    custom_modules=modules/eve_core,modules/eve_network,modules/eve_physics \
    -j$(sysctl -n hw.ncpu)

第十章 调试与性能分析
10.1 引擎统计
text

- 使用 `Engine.get_singleton().get_performance_stats()` 获取帧时长、TiDi 等数据
- 在 Editor 中打开性能监视器观察物理与渲染用时

示例（GDScript）：

gdscript

func _process(delta):
    var stats = Engine.get_singleton().get_performance_stats()
    if stats.has("tidi_factor"):
        $Label.text = "FPS:%d TiDi:%.2f Render:%.2fms Physics:%.2fms" % [
            stats.get("fps", 0),
            stats.get("tidi_factor", 1.0),
            stats.get("render_time_ms", 0.0),
            stats.get("physics_time_ms", 0.0),
        ]

10.2 RenderDoc/Tracy
text

- Vulkan: 使用 RenderDoc 捕获帧，检查 MultiMesh 更新与脏区同步
- 性能采样：集成 Tracy 或使用平台性能分析器定位热点

Tracy 集成要点：
- 在自定义模块中加入 `TRACY_ENABLE` 编译宏并在热点处插入 `ZoneScoped` 标记
- 以外部进程运行 Tracy server，采集 Godot 引擎与模块数据

RenderDoc 抓帧步骤：
- 以 Vulkan 后端运行编辑器或导出模板，使用 RenderDoc 附加进程
- 触发帧捕获，查看 `MultiMesh` 相关缓冲区更新、绘制调用与带宽占用

第十一章 最佳实践
text

- TiDi：在拥挤场景中将 `tidi_factor` 平滑下调，避免跳变
- 预算：设置 `entity_process_budget_usec` 控制每帧处理量，确保帧稳定
- 兴趣管理：根据场景规模调整 `grid_size` 与 `base_interest_radius`
- 渲染：使用 MultiMesh 批量渲染，避免过多单体绘制调用
- 物理：远距离对象简化为轨道/参数化运动，减少刚体计算

参数建议：
- `tidi_factor`：0.3–1.0；在战斗峰值降低至 0.5 左右
- `entity_process_budget_usec`：4000–12000；根据目标帧时动态调节
- `grid_size`：20–100km；星系尺度较大可用 50km 起步
- `network_tick_rate`：30–60；战斗时降低到 30 减少网络压力

附录：常见问题
text

- ENet 大规模连接：确保 `p_max_clients`、带宽与压缩正确配置
- GPU 缓冲区更新：启用分区脏更新，避免全量复制导致卡顿
- 多线程：谨慎使用锁，读多写少场景采用读写锁降低争用

补充示例
6.3 ENet 使用示例（GDScript）
gdscript

var peer := ENetMultiplayerPeer.new()
var ok := peer.create_server(34567, 2000, 2, 0, 0)
if ok == OK:
    Multiplayer.multiplayer_peer = peer
    # 配置超时（需要在 C++ 侧暴露 configure_peer 或统一默认值）
    # 遍历连接的 peer 并查询统计
    for id in Multiplayer.get_peers():
        var stats := peer.get_peer_stats(id)
        print("Peer", id, stats)

func _process(delta):
    # 网络 tick 频率控制，结合 Engine 的 network_tick_rate
    pass

5.4 MultiMesh 使用示例（GDScript）
gdscript

var mm := MultiMesh.new()
mm.transform_format = MultiMesh.TRANSFORM_3D
mm.instance_count = 10000
var mi := MultiMeshInstance3D.new()
mi.multimesh = mm
add_child(mi)

for i in range(mm.instance_count):
    var t := Transform3D(Basis(), Vector3(randf()*10000, 0, randf()*10000))
    mm.set_instance_transform(i, t)

# 批量更新时优先局部更新而非每帧全量写入

6.4 兴趣管理集成示例（GDScript）
gdscript

var im := EveInterestManager.new()

func _ready():
    im.set_grid_size(50000.0)
    im.set_base_interest_radius(150000.0)
    im.add_player(1, Vector3.ZERO)
    for i in range(50000):
        im.add_entity(100000+i, Vector3(randf()*1e6, 0, randf()*1e6), im.ENTITY_SHIP_FRIGATE)

func _physics_process(delta):
    im.tick()
    var changes := im.get_visibility_changes(1)
    # 将 entered/exited 作为网络增量同步的来源
