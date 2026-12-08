# ACP 裸金属业务集群：安装、加 Worker、升级

按架构分目录，每个目录下的 README 写清楚改哪个文件、哪个参数，再按步骤执行。文件名前面的数字就是该 README 里的步骤号。

```text
arm/                              # ARM64 + Alauda OS KU
├── install/                      # 1. 安装业务集群（ACP 4.5.0）
├── workers/                      # 2. 装好以后：加 Worker 组、扩缩容
└── upgrade/                      # 3. 升级业务集群（4.5.0 → 4.5.1）
x86/                              # 待补
├── install/
└── upgrade/
```

## 从哪开始

| 要做什么 | 看哪里 |
|---|---|
| 装一套 3 Master + 3 Worker | `arm/install/README.md` 场景 A |
| 只装 3 个 Master，以后再加 Worker | `arm/install/README.md` 场景 B，加 Worker 时看 `arm/workers/README.md` |
| 给已有集群加 Worker、扩容、缩容 | `arm/workers/README.md` |
| 升级业务集群（global 已升级） | `arm/upgrade/README.md` |

`ac` 在 `install/08-cluster-*/` 下生成的 `manifests/`、`logs/` 已在 `.gitignore` 里忽略：`manifests/` 含集群加密密钥，不要提交。
