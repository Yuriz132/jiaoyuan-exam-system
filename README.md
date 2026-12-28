<p align="center">
  <img src="./assets/banner.svg" alt="教员刷题考试系统" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/Backend-Python%203%20Stdlib-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Deploy-Render%20%7C%20Glitch-46E3B7?style=for-the-badge" alt="Cloud Deploy" />
</p>

# 教员刷题考试系统

轻量级在线刷题与模拟考试 Web 应用：前端为单文件 HTML 页面（`教员刷题考试系统 (2).html`），后端 `app.py` 基于 Python 标准库提供静态页面托管及 `/chat/completions` 接口代理（默认转发至讯飞 MaaS API），零第三方依赖即可在本地或云端运行。

---

## 🚀 快速启动

### 本地运行

```bash
# 可选：自定义端口与上游接口地址
export PORT=8765
export XUNFEI_BASE="https://maas-coding-api.cn-huabei-1.xf-yun.com/v2"

python3 app.py
```

启动后浏览器访问 `http://localhost:8765` 即可进入刷题考试系统。

### 云端部署

仓库已内置以下平台的部署配置：
- **Render**：直接使用仓库内的 `render.yaml` 导入部署
- **Glitch**：参考 `glitch.json` 与 [`部署步骤.txt`](./部署步骤.txt) 一键导入运行

---

## 📂 文件说明

| 文件 | 说明 |
|---|---|
| `教员刷题考试系统 (2).html` | 刷题考试系统前端页面 |
| `app.py` | Python 标准库 HTTP 服务与 `/chat/completions` 代理 |
| `render.yaml` / `glitch.json` | Render / Glitch 平台部署配置 |
| `部署步骤.txt` | Glitch 云端部署图文步骤说明 |
