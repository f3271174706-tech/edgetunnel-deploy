# EdgeTunnel

Cloudflare Workers 部署的网络隧道代理服务。

## 部署

1. 安装 Wrangler CLI:
```bash
npm install -g wrangler
```

2. 登录 Cloudflare:
```bash
wrangler login
```

3. 创建 KV 命名空间:
```bash
wrangler kv:namespace create KV
```

4. 更新 `wrangler.toml` 中的 KV namespace ID

5. 部署:
```bash
wrangler deploy
```

## 环境变量

| 变量 | 说明 |
|------|------|
| `ADMIN` | 管理员密码 |
| `UUID` | 用户 UUID (可选，自动生成) |
| `KEY` | 加密密钥 |
| `PROXYIP` | 反代 IP |
| `HOST` | 自定义 Host |

## 管理面板

访问 `https://<your-worker>/login` 进入管理界面。

## 参考

[edgetunnel](https://github.com/cmliu/edgetunnel) by cmliu
