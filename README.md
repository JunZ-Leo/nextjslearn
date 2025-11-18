# nextjslearn

这是包含示例 Next.js 仪表盘代码的仓库。

包含文件和说明：
- 项目主体：`nextjs-dashboard/`（参见 [nextjs-dashboard/README.md](nextjs-dashboard/README.md)）
- 忽略文件：根目录 [.gitignore](.gitignore) 和子目录 [nextjs-dashboard/.gitignore](nextjs-dashboard/.gitignore)

快速开始（在克隆后的机器上）：

1. 克隆仓库并进入目录
   git clone <你的仓库地址>
   cd nextjslearn

2. 进入示例项目并安装依赖（推荐 pnpm）
   cd nextjs-dashboard
   pnpm install
   # 或者使用 npm: npm install

3. 复制环境变量示例并填写
   cp .env.example .env.local   # Windows: copy .env.example .env.local
   # 编辑 .env.local，设置数据库等变量

4. 启动开发服务器
   pnpm run dev   # 或 npm run dev

常见文件：
- nextjs-dashboard/package.json：项目启动脚本与依赖
- nextjs-dashboard/pnpm-lock.yaml：锁定的依赖版本