# DSH Version Manager 0.1.12

版本管理面板现已完成 DSH `0.3.0-rc.2` 兼容性验证，可在 `0.3.0-rc.2` 宿主中读取当前配置清单、预览更新并生成可核验快照。

- 补充 DSH `0.3.0-rc.2` 兼容范围测试，确认 `>=0.2.2-rc.1` 无需额外豁免即可在 `0.3.0-rc.2` 宿主加载。
- 保留既有宿主请求准入校验、快照哈希回读与切换标签保留批量检查进度的能力。
- 运行要求为 DSH `>=0.2.2-rc.1`、Node.js `>=22`，宿主自身的 Node.js 运行要求另行适用。

[发行版本与安装方式](https://github.com/tangyixiao/dsh-version-manager/releases/tag/v0.1.12)
