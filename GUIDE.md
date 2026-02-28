# Hướng dẫn thiết lập dự án

## Cấu trúc dự án

```
testing-MCP/
├── client/          # React TypeScript (Vite)
├── server/          # Express TypeScript
├── .cursor/
│   └── mcp.json     # MCP configuration
├── docker-compose.yml
├── GUIDE.md         # File này
└── RECOMMENDED-MCPS.md
```

---

## Những việc cần làm bằng tay

### 1. Cài đặt Prerequisites

- [ ] **Node.js** >= 18 — [https://nodejs.org](https://nodejs.org)
- [ ] **Docker Desktop** — [https://docker.com/products/docker-desktop](https://docker.com/products/docker-desktop)
- [ ] **Git** — [https://git-scm.com](https://git-scm.com)
- [ ] **Python + uv** (cho một số MCP servers dùng `uvx`) — [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)

### 2. Cấu hình Git

```bash
git config user.name "Tên của bạn"
git config user.email "email@example.com"
```

### 3. Thiết lập Environment Variables

Sao chép file `.env.example` thành `.env` và chỉnh sửa:

```bash
cd server
cp .env.example .env
# Chỉnh sửa .env theo nhu cầu
```

### 4. Chạy dự án (Development)

**Client:**

```bash
cd client
npm install   # chỉ lần đầu
npm run dev   # chạy trên http://localhost:5173
```

**Server:**

```bash
cd server
npm install   # chỉ lần đầu
npm run dev   # chạy trên http://localhost:4000
```

### 5. Chạy dự án (Docker)

```bash
# Build và chạy toàn bộ
docker-compose up --build

# Chạy ở background
docker-compose up -d --build

# Dừng
docker-compose down
```

### 6. Kích hoạt MCP Servers trong Cursor

1. Mở Cursor IDE
2. Vào **Settings** > **Features** > **MCP**
3. Các MCP servers đã được cấu hình tại `.cursor/mcp.json`
4. Bật từng server bạn cần sử dụng
5. Nếu server nào báo lỗi, kiểm tra xem đã cài prerequisites chưa (xem mục 1)

**Lưu ý quan trọng:**
- MCP `git` và `fetch` dùng `uvx` → cần cài **uv** (Python package manager)
- MCP `docker`, `filesystem`, `sequential-thinking` dùng `npx` → chỉ cần **Node.js**

### 7. Thiết lập Remote Repository

```bash
# Thêm remote origin
git remote add origin <URL_REPO_CỦA_BẠN>

# Push lần đầu
git add .
git commit -m "Initial commit: React TS client + Express TS server"
git push -u origin main
```

### 8. Cấu hình thêm (tùy chọn)

- [ ] Thêm **ESLint** + **Prettier** cho cả client và server
- [ ] Cấu hình **Husky** + **lint-staged** cho pre-commit hooks
- [ ] Thêm **testing** (Vitest cho client, Jest cho server)
- [ ] Cấu hình **CI/CD** (GitHub Actions)
- [ ] Thêm **database** (PostgreSQL, MongoDB, etc.)
- [ ] Cấu hình **reverse proxy** (Nginx, Traefik) cho production

---

## Scripts có sẵn

### Client (`cd client`)

| Script | Mô tả |
|--------|--------|
| `npm run dev` | Chạy dev server (Vite) |
| `npm run build` | Build production |
| `npm run preview` | Preview production build |

### Server (`cd server`)

| Script | Mô tả |
|--------|--------|
| `npm run dev` | Chạy dev server (tsx watch, auto-reload) |
| `npm run build` | Compile TypeScript |
| `npm start` | Chạy production build |

---

## Endpoints API có sẵn

| Method | Path | Mô tả |
|--------|------|--------|
| GET | `/api` | Welcome message |
| GET | `/api/health` | Health check |
