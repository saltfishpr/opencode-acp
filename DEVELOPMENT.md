# 开发

1. 把仓库放在任意目录，不要放在 `~/.config/opencode/plugins/` 下，否则会被自动发现并再加载一份。
2. 安装开发依赖：

   ```bash
   pnpm install
   ```

3. 修改全局 `~/.config/opencode/opencode.json(c)`，把插件条目指向本地仓库的绝对路径：

   ```jsonc
   {
     "plugins": ["/absolute/path/to/opencode-acp"],
   }
   ```

   如果之前用 `opencode plugin add` 安装过，删除 `plugins` 里的包条目，避免两份同时加载。

4. 启动 GUI 监听构建：

   ```bash
   pnpm dev
   ```

   - **GUI 改动**：每次重建后自动重新加载所有 Desktop 窗口和主进程里的插件界面，server 入口不会因此重启。
   - **server / RPC 改动**：保存后由 OpenCode 的配置监听重载；没有生效时执行 `opencode service restart`。
   - 修改 `src/rpc.ts` 同时影响 server 和 GUI，等两边都完成重载后再测试。

5. 开发完成后，先删掉全局配置里的本地目录条目，再改回包条目并按需更新：

   ```bash
   opencode plugin add github:saltfishpr/opencode-acp
   opencode plugin update
   ```

## 构建与发布

- 单次构建：`pnpm exec vite build`。开发时使用 `pnpm dev` 监听构建。
- `src/index.ts` 由 OpenCode 直接加载，无需预打包。
- 提交构建后的 `dist/gui-experimental.cjs`：从 Git 安装时不会执行 `vite build`。
- 发布前使用安装后的包验证，不要只测试本地目录副本。`prepublishOnly` 会自动构建。

`package.json` 不提供 `build` 脚本：OpenCode 2.4.1 安装 Git 依赖时，会把带有 `build` 等生命周期脚本的包当成需要准备，并通过自身二进制执行 npm，导致 `opencode plugin add` 失败。
