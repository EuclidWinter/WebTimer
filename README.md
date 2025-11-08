# WebTimer

轻量级网页时钟与工具面板（基于 Flask + 原生前端）。包含数字时钟、模拟指针、秒表、倒计时、简易日历与主题色切换。适合作为小工具页或前端界面原型。

## 主要文件
- `run.py` — Flask 启动脚本（根目录）。
- `templates/index.html` — 单页前端（HTML / CSS / JS）。
- `requirements.txt` — Python 依赖（可选，若不存在可生成）。
- 其它 IDE 配置文件（可忽略或加入 `.gitignore`）。

## 功能
- 实时数字时钟 + 模拟指针动画
- 秒表（开始 / 暂停 / 圈次 / 重置）
- 倒计时（分/秒输入，结束提示）
- 日历（翻页、今日高亮）
- 主题色选择并保存在 localStorage
- 响应式布局及多处动画与可访问性改进

## 环境要求
- Python 3.8+
- 推荐使用虚拟环境
- 仅依赖 Flask（若需要生产部署可选 waitress / gunicorn）

## 本地运行（Windows 示例）
1. 在项目根打开 PowerShell：
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install --upgrade pip
   pip install Flask
   ```
2. 启动应用：
   ```powershell
   python run.py
   ```
3. 浏览器访问：
   - http://127.0.0.1:5000/ 或 http://localhost:5000/

## 使用与配置
- 修改监听地址 / 端口 / debug 模式：编辑 `run.py` 中的 `app.run(...)` 参数。
- 持久化主题：主题颜色保存在 `localStorage`（键名 `themeColor`）。
- 静态资源：若需拆分 CSS/JS，可新增 `static/` 目录并在模板中引用 `/static/...`。

## 生成 requirements.txt
在虚拟环境激活后运行：
```powershell
pip freeze > requirements.txt
```

## 生产部署建议
- Windows：使用 `waitress`（示例）：
  ```powershell
  pip install waitress
  waitress-serve --listen=0.0.0.0:5000 run:app
  ```
- Linux / 容器化：使用 gunicorn 或容器化部署（Dockerfile / systemd 等）。

## 开发与调试
- 在开发中可将 `run.py` 的 `debug` 设为 `True`（注意安全）。
- 前端模板：`templates/index.html` 为单一文件，直接修改并刷新浏览器查看效果。
- 若需 JS/样式拆分，建议移动到 `static/js/` 与 `static/css/`。

## 常见问题
- 页面空白或 500 错误：检查 Flask 控制台错误，确认 `templates/index.html` 存在且无语法错误。
- 端口占用：修改 `run.py` 的 port 或停止占用进程。
- 动画不生效：系统或浏览器启用“减少动画”会禁用部分 CSS 动画。

## 贡献
欢迎提交 issue 或 PR。建议在本地分支开发并充分测试前端交互（Chrome/Edge/Firefox）。

## 许可
建议添加 LICENSE（例如 MIT）以明确使用与贡献规则。当前仓库未内置 LICENSE 时请在使用/发布前确认版权与许可。