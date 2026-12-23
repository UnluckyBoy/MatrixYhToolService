# MatrixYhToolService

# 打包IIS步骤
# 1、先去 Programs.cs 把 app.Urls.Add("http://*:8023");// 监听HTTP IP端口 注释掉 ；在右侧的解决方案资源管理器中，找到你的项目名称（比如 MatrixYhToolService）。
# 2、右键点击该项目，选择 “发布(B)...”。
# 3、在弹出的发布窗口中，目标选择 “文件夹”（Folder）。
# 4、点击下一步，选择一个发布输出目录（比如 D:\publish\MatrixApi）。
# 5、点击“完成”后，在发布面板中点击 “发布” 按钮。
# 6、发布完成后，去到那个输出目录，你会看到：
# 7、一堆 .dll 文件（包括你的 MatrixYhToolService.dll）
# 8、依赖文件（如 Microsoft.AspNetCore...）
# 9、非常重要：一个 web.config 文件