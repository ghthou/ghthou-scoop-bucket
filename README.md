# scoop bucket

## 安装

```shell
scoop bucket add ghthou https://github.com/ghthou/ghthou-scoop-bucket
scoop install ghthou/helm-schema
```

## 更新软件 manifest

```shell
# 以 powershell 运行
# 检查是否可以更新
.\bin\checkver.ps1 helm-schema
# 更新软件对应的 manifest
.\bin\checkver.ps1 helm-schema -u
```

# 软件列表

## helm-schema

用于 my-devops 项目中的 helm chart values.yaml 生成 values.schema.json
