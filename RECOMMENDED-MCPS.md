# Recommended MCP Servers

Danh sách các MCP servers được khuyến nghị sử dụng với Cursor IDE, phân loại theo chức năng.

---

## Đã cài đặt trong dự án

Những MCP servers đã được cấu hình sẵn tại `.cursor/mcp.json`:

| MCP Server | Lệnh | Chức năng |
|-----------|-------|-----------|
| **mcp-server-git** | `uvx` | Git: status, diff, commit, branch, log, merge |
| **@anthropic/mcp-docker** | `npx` | Docker: quản lý containers, images, compose |
| **@anthropic/mcp-filesystem** | `npx` | Filesystem: đọc/ghi file, tìm kiếm, listing |
| **mcp-server-fetch** | `uvx` | Fetch: lấy nội dung web và API |
| **@anthropic/mcp-sequential-thinking** | `npx` | Tư duy tuần tự: chia nhỏ bài toán phức tạp |

---

## Khuyến nghị thêm

### Development & Code Quality

| MCP Server | Install | Chức năng | Khi nào cần |
|-----------|---------|-----------|-------------|
| **@anthropic/mcp-eslint** | `npx -y @anthropic/mcp-eslint` | Lint và auto-fix code | Khi muốn AI tự check linting |
| **mcp-server-prettier** | `npx -y mcp-server-prettier` | Format code tự động | Khi muốn AI format code |
| **@anthropic/mcp-typescript** | `npx -y @anthropic/mcp-typescript` | TypeScript: type-check, diagnostics | Khi cần AI hiểu types sâu hơn |

### Database

| MCP Server | Install | Chức năng | Khi nào cần |
|-----------|---------|-----------|-------------|
| **mcp-server-postgres** | `uvx mcp-server-postgres` | PostgreSQL: query, schema, migrations | Khi dùng PostgreSQL |
| **mcp-server-mongodb** | `npx -y mcp-server-mongodb` | MongoDB: CRUD, aggregation | Khi dùng MongoDB |
| **mcp-server-sqlite** | `uvx mcp-server-sqlite` | SQLite: lightweight DB operations | Khi dùng SQLite |
| **@anthropic/mcp-prisma** | `npx -y @anthropic/mcp-prisma` | Prisma ORM integration | Khi dùng Prisma |

### Cloud & DevOps

| MCP Server | Install | Chức năng | Khi nào cần |
|-----------|---------|-----------|-------------|
| **mcp-server-aws** | `uvx mcp-server-aws` | AWS services management | Khi deploy lên AWS |
| **@anthropic/mcp-kubernetes** | `npx -y @anthropic/mcp-kubernetes` | Kubernetes cluster management | Khi dùng K8s |
| **mcp-server-cloudflare** | `npx -y mcp-server-cloudflare` | Cloudflare: DNS, Workers, Pages | Khi dùng Cloudflare |

### Testing & Monitoring

| MCP Server | Install | Chức năng | Khi nào cần |
|-----------|---------|-----------|-------------|
| **@anthropic/mcp-playwright** | `npx -y @anthropic/mcp-playwright` | E2E testing với Playwright | Khi cần test UI tự động |
| **mcp-server-sentry** | `npx -y mcp-server-sentry` | Error tracking & monitoring | Khi dùng Sentry |

### API & Communication

| MCP Server | Install | Chức năng | Khi nào cần |
|-----------|---------|-----------|-------------|
| **mcp-server-github** | `uvx mcp-server-github` | GitHub: issues, PRs, repos, actions | Khi làm việc với GitHub |
| **mcp-server-slack** | `npx -y mcp-server-slack` | Slack: messages, channels | Khi tích hợp Slack |
| **mcp-server-notion** | `npx -y mcp-server-notion` | Notion: pages, databases | Khi dùng Notion |

### Search & Knowledge

| MCP Server | Install | Chức năng | Khi nào cần |
|-----------|---------|-----------|-------------|
| **mcp-server-brave-search** | `uvx mcp-server-brave-search` | Web search qua Brave | Khi cần AI tìm kiếm web |
| **mcp-server-memory** | `npx -y @anthropic/mcp-memory` | Persistent memory / knowledge graph | Khi muốn AI nhớ context dài hạn |

---

## Cách thêm MCP Server mới

Chỉnh sửa file `.cursor/mcp.json`, thêm entry mới vào `mcpServers`:

```json
{
  "mcpServers": {
    "tên-server": {
      "command": "npx hoặc uvx",
      "args": ["-y", "tên-package", ...args],
      "description": "Mô tả chức năng"
    }
  }
}
```

Sau khi chỉnh sửa, restart Cursor hoặc vào Settings > MCP để reload.

---

## Lưu ý

1. **uvx** cần cài Python + uv (`pip install uv` hoặc xem [uv docs](https://docs.astral.sh/uv/))
2. **npx** chỉ cần Node.js >= 18
3. Một số MCP servers cần **API keys** (GitHub, Slack, AWS, etc.) — xem docs riêng của từng server
4. Chỉ bật những MCP servers bạn thực sự cần, tránh overhead không cần thiết
5. Kiểm tra tính tương thích trên [MCP Registry](https://github.com/modelcontextprotocol/servers) trước khi cài
