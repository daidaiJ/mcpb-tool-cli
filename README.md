# mcpb-tool-cli

MCP Registry 打包辅助 CLI：将 MCP server 二进制打包为 `.mcpb` bundle 并生成 `server.json`，用于发布到官方 [MCP Registry](https://registry.modelcontextprotocol.io)。

零依赖（纯 Go 标准库），替代 shell/jq 手写打包逻辑，消除 `${__dirname}` 转义、平台映射、sha256 提取等脆弱点。

## 安装

```bash
go install github.com/daidaiJ/mcpb-tool-cli@latest
```

## 用法

### mcpb pack — 打包 .mcpb bundle

生成 `<name>-<os>-<arch>.mcpb`（zip：manifest.json + server/<binary>）及 `.sha256` 校验文件。

```bash
mcpb pack \
  --binary dist/my-server-linux-amd64 \
  --name my-server \
  --display "My MCP Server" \
  --version v1.0.0 \
  --description "One-sentence description (≤100 chars)" \
  --author yourname \
  --os linux \
  --arch amd64 \
  --out dist
```

- `--version` 自动去 `v` 前缀（registry 版本号不带 v）
- `--os` 接受 `linux`/`windows`/`darwin`，自动映射 registry 平台（windows → win32）
- 打包后自动自检：zip 可读 + manifest.json 与 server/<binary> 条目齐全

### mcpb serverjson — 生成 server.json

从 `.mcpb` 目录生成发布元数据（packages 数组，每平台一条）。

```bash
mcpb serverjson \
  --dir mcpb-assets \
  --name io.github.owner/my-server \
  --title "My MCP Server" \
  --description "One-sentence description (≤100 chars)" \
  --version 1.0.0 \
  --repo-url https://github.com/owner/my-server \
  --base-tag v1.0.0 \
  --expect-packages 6 \
  --out server.json
```

- `--description` >100 字符直接报错（registry API 硬限制，超长 422）
- `--expect-packages` 防平台缺失（如 6 平台只找到 5 个 .mcpb 即失败）
- `--repo-url` 自动推断 `source`（github/gitlab）

## GitHub Actions 集成

配合 `-registry` 后缀 tag 显式触发发布（普通 tag 只构建 release，`v1.0.0-registry` 才发布到官方 registry）。完整 workflow 模板见 [mcp-registry-publish skill](https://github.com/daidaiJ/my-skills)（dev-tools/mcp-registry-publish）。

```yaml
# build job 内打包
- name: Package MCPB bundle
  run: |
    go install github.com/daidaiJ/mcpb-tool-cli@latest
    mcpb pack --binary "dist/my-server-${{ matrix.goos }}-${{ matrix.arch }}${{ matrix.ext }}" \
      --name my-server --display "My MCP Server" \
      --version "${{ github.ref_name }}" \
      --description "..." --author owner \
      --os "${{ matrix.goos }}" --arch "${{ matrix.arch }}" --out dist

# publish-registry job 内生成 server.json
- name: Generate server.json
  run: |
    go install github.com/daidaiJ/mcpb-tool-cli@latest
    mcpb serverjson --dir mcpb-assets \
      --name io.github.owner/my-server --title "My MCP Server" \
      --description "..." --version "$VERSION" \
      --repo-url https://github.com/owner/my-server \
      --base-tag "$BASE_TAG" --expect-packages 6 --out server.json
```

## 发布流程速查

```bash
git tag -a v1.0.0 -m "release notes" && git push origin v1.0.0   # 构建 release（含 .mcpb）
git tag -a v1.0.0-registry -m "Publish to MCP Registry" && git push origin v1.0.0-registry  # 发布
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=my-server"  # 验证
```

## License

MIT