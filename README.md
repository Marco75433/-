# 知识产权平台 - Nuxt3 Starter

说明
- Nuxt 3（SSR）最小可运行骨架，包含：页面、Pinia、Tailwind、Prisma schema、以及简单的 server API（注册/登录/资产 CRUD 示例）。

快速开始（本地)
1. 将仓库文件保存到本地目录（例如 `ip-platform-nuxt3`）。
2. 复制 `.env.example` 为 `.env` 并填入相应值（至少设置 DATABASE_URL 与 JWT_SECRET）。
3. 安装依赖：
   - 使用 pnpm: `pnpm install`
   - 或使用 npm: `npm install`
4. 初始化 Prisma 并迁移（开发用 SQLite 也可快速测试，示例使用 PostgreSQL）：
   - `npx prisma generate`
   - `npx prisma migrate dev --name init`
5. 启动开发服务器：
   - `pnpm dev` 或 `npm run dev`
6. 打开浏览器访问：`http://localhost:3000`

打包为 ZIP（示例）
- macOS / Linux:
  - 在项目根目录执行：`zip -r ../ip-platform-nuxt3.zip .`
- Windows (PowerShell):
  - `Compress-Archive -Path * -DestinationPath ..\\ip-platform-nuxt3.zip`

文件说明
- /server/api/auth/*.post.ts : 注册与登录示例
- /server/api/assets/*.ts : 资产列表与新增示例
- /prisma/schema.prisma : 数据库模型（Prisma)
- /pages: 首页与仪表盘示例
- /composables/useAuth.ts: 客户端登录/注册调用示例
- /stores/user.ts: Pinia 用户状态管理
