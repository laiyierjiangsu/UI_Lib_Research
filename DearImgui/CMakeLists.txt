cmake_minimum_required(VERSION 3.20)
project(DearImgui)

# 设置C++标准
set(CMAKE_CXX_STANDARD 17)

# 引入FetchContent模块
include(FetchContent)

# 声明要获取的ImGui仓库信息
FetchContent_Declare(
  imgui
  GIT_REPOSITORY https://github.com/ocornut/imgui.git
  GIT_TAG        v1.92.2b-docking # 使用docking分支以获得停靠功能
)

# 确保内容被获取并可用
FetchContent_MakeAvailable(imgui)

# 查找GLFW（如果系统没有安装，也可以使用FetchContent获取）
find_package(glfw3 QUIET)
if(NOT glfw3_FOUND)
    message(STATUS "GLFW not found, fetching from GitHub...")
    FetchContent_Declare(
        glfw
        GIT_REPOSITORY https://github.com/glfw/glfw.git
        GIT_TAG        3.3.8
    )
    FetchContent_MakeAvailable(glfw)
    set(GLFW_LIB glfw)
else()
    set(GLFW_LIB glfw3)
endif()

# 查找OpenGL
find_package(OpenGL REQUIRED)

# 创建你的可执行文件
add_executable(DearImgui main.cpp)

# 包含ImGui头文件目录
target_include_directories(DearImgui PRIVATE
    ${imgui_SOURCE_DIR}
    ${imgui_SOURCE_DIR}/backends
)

# 添加后端源文件
target_sources(DearImgui PRIVATE
    ${imgui_SOURCE_DIR}/backends/imgui_impl_glfw.cpp
    ${imgui_SOURCE_DIR}/backends/imgui_impl_opengl3.cpp
    ${imgui_SOURCE_DIR}/imgui.cpp
    ${imgui_SOURCE_DIR}/imgui_demo.cpp
    ${imgui_SOURCE_DIR}/imgui_draw.cpp
    ${imgui_SOURCE_DIR}/imgui_tables.cpp
    ${imgui_SOURCE_DIR}/imgui_widgets.cpp
)

# 链接库
target_link_libraries(DearImgui PRIVATE
    ${GLFW_LIB}
    OpenGL::GL
)

# 在Windows上需要额外链接一些库
if(WIN32)
    target_link_libraries(DearImgui PRIVATE opengl32.lib)
endif()