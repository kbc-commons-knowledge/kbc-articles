# kbc-articles

金仓数据库日常使用资料沉淀，收录 KingbaseES、Kingbase FlySync 及数据库一体机相关的技术文章、实践经验和方案整理。

## 内容分类

| 文件名前缀 | 主题 |
| --- | --- |
| `kes_` | 金仓数据库 KingbaseES：产品与架构、数据库迁移、性能优化、高可用与运维等 |
| `kfs_` | 金仓数据库异构数据同步软件 Kingbase FlySync（KFS）：实时同步、数据迁移、容灾与一致性校验等 |
| `kxdata_` | 金仓数据库一体机与 KXData：架构、部署、性能与运维等 |

## 目录组织

文章按年月归档：

```text
kbc-articles/
├── 2025-09/
├── 2025-10/
├── ...
└── 2026-12/
```

文件命名格式为 `<类型>_<标题>.md`，例如：

- `2025-09/kes_金仓数据库：一场“不得不做”的技术转型.md`
- `2026-12/kfs_金仓数据库：Kingbase FlySync是什么？多线程如何实现实时数据同步.md`
- `2026-12/kxdata_金仓数据库一体机架构与性能特点解析.md`

新增资料请放入对应的 `YYYY-MM` 目录，并使用上述文件名前缀。

## 仓库地址

- GitCode：<https://gitcode.com/kbc-commons-knowledge/kbc-articles>
- Gitee：<https://gitee.com/kbc-commons-knowledge/kbc-articles>
- GitHub：<https://github.com/kbc-commons-knowledge/kbc-articles>

## 本地同步

```powershell
git add .
git commit -m "docs: add or update articles"
git push gitcode main
git push gitee main
git push github main
```
