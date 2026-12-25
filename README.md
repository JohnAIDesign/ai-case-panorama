# AI 落地案例全景图（加密访问）

来源：`AI落地案例全景图_2026-12-25.html`（浙江国祥 · 案例交流材料）

网页版：https://johnaidesign.github.io/ai-case-panorama/

- `index.html` — 密码入口页（客户端 AES-GCM 加密，PBKDF2-SHA256 200,000 次）
- `payload.b64` — AES-GCM 密文（iv + ciphertext，base64）
- 无密码时页面只显示输入框，正文不可读（不是简单前端隐藏）
- 如需更换密码：重新加密 payload 即可
