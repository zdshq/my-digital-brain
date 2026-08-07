# compare 项目 common 数据处理流程

这份文档聚焦 `src/common/data.py` 这条统一数据处理主线，梳理它如何把原始高光谱数据加工成训练集、测试集和 `DataLoader`。

核心入口：

- `src/common/data.py`
- `openset_dataset.py`
- `mymodel_shared.py`
- `mymodel_components.py`

## 主流程图

```mermaid
flowchart TD
    A["模型侧入口
    src/*/data.py
    构造 SharedDataConfig"] --> B["build_shared_data_bundle(config)"]

    B --> C["normalize_dataset_name
    统一数据集名字"]
    C --> D["读取 DATASET_CONFIG
    补齐 patch_size
    samples_per_class
    unknown_classes"]

    D --> E["创建 OpenSetDatasetManager"]

    subgraph M1["OpenSetDatasetManager 初始化"]
        E --> F["_load_data
        resolve_dataset_paths
        read_mat_array"]
        F --> G["_normalize
        全图 Z-Score 标准化"]
        G --> H["_split_known_unknown
        划分已知类/未知类"]
        H --> I["_create_pixel_pools
        按类别收集像素与坐标"]
        I --> J{"samples_per_class
        是否存在?"}
        J -- 是 --> K["_create_controlled_datasets
        每类抽样训练像素"]
        J -- 否 --> L["直接使用全部像素池"]
    end

    K --> N["get_test_data(include_unknown=True)
    输出 raw_data + 重编码标签"]
    L --> N

    K --> O["get_train_pixel_mask(controlled=True)
    训练像素布尔掩码"]
    L --> O

    N --> P["processed_data = raw_data"]
    O --> Q{"pca_components
    是否启用?"}
    P --> Q
    Q -- 否 --> R["保持原始谱维"]
    Q -- 是 --> S["apply_pca
    仅用 train_mask 对应像素拟合 PCA
    再变换整幅图"]

    R --> T["构建训练数据集
    PCADataset"]
    S --> T
    R --> U["构建测试数据集
    EvalPCADataset"]
    S --> U

    T --> V["SharedDataBundle
    train_dataset
    test_dataset
    raw/processed_data
    info"]
    U --> V

    V --> W["build_data_loaders(bundle, ...)
    固定随机种子"]
    W --> X["train_loader
    shuffle=True"]
    W --> Y["test_loader
    shuffle=False"]
```

## 关键节点说明

### 1. 统一配置入口

`build_shared_data_bundle` 会先把外部传入的配置统一成 `SharedDataConfig`，再根据 `DATASET_CONFIG` 补齐默认值：

- `patch_size`
- `samples_per_class`
- `unknown_classes`

也就是说，模型侧 `src/repnet/data.py`、`src/sslr/data.py`、`src/ssftt/data.py`、`src/ssmlp_rpl/data.py` 只是传参数，真正的共享数据协议都收口在这里。

### 2. 数据集管理器负责“协议化”

`OpenSetDatasetManager` 初始化时完成了最核心的数据协议处理：

- 读取 `.mat` 原始数据和标签
- 对整幅高光谱图做 Z-Score 标准化
- 按已知类/未知类划分标签集合
- 建立 `all / known / unknown` 三类像素池和坐标池
- 如果设置了 `samples_per_class`，再做每类训练样本数控制

这里产出的不是直接给模型的 patch，而是“像素级协议数据”。

### 3. 训练标签与测试标签是两套语义

`get_test_data(include_unknown=True)` 会把原始标签重编码成测试协议标签：

- 已知类：映射为 `0..K-1`
- 未知类：映射为 `-1`
- 未标注区域：映射为 `-2`

`get_train_pixel_mask(controlled=True)` 只标出被选中的已知类训练像素，用来：

- 限定训练样本来源
- 在启用 PCA 时只使用训练像素去拟合 PCA

### 4. PCA 的拟合范围很关键

如果 `pca_components` 被设置，`apply_pca` 的处理逻辑是：

1. 用 `train_mask` 选出的训练像素拟合 PCA
2. 再把这个 PCA 变换应用到整幅图像

这意味着：

- PCA 不会看到测试集未知像素去参与拟合
- 但训练集和测试集最终都落到同一套 PCA 空间里

### 5. Patch 数据集在最后一步生成

`PCADataset` 和 `EvalPCADataset` 才真正把像素坐标切成 patch：

- 先对整幅图做 `reflect` padding
- 以像素为中心裁出 `patch_size x patch_size`
- 输出张量格式为 `C x H x W`

二者区别：

- `PCADataset`
  - 只使用受控后的已知类训练坐标
  - 标签一定是已知类索引
- `EvalPCADataset`
  - 使用 `(~train_mask) & (gt != -2)` 作为评估区域
  - 会同时包含已知类测试样本和未知类样本

### 6. DataLoader 只是最后的装配层

`build_data_loaders` 不再改动数据语义，只负责：

- 固定 `torch.Generator` 种子
- 构建 `train_loader`
- 构建 `test_loader`
- 控制 `batch_size / num_workers / pin_memory / drop_last`

## 一个更紧凑的视角

```mermaid
flowchart LR
    A["原始 .mat 数据"] --> B["OpenSetDatasetManager"]
    B --> C["标准化 + 已知/未知划分 + 控制采样"]
    C --> D["测试标签重编码"]
    C --> E["训练像素掩码"]
    D --> F["可选 PCA
    训练像素拟合
    全图变换"]
    E --> F
    F --> G["PCADataset
    训练 patch"]
    F --> H["EvalPCADataset
    测试 patch"]
    G --> I["train_loader"]
    H --> J["test_loader"]
```

## 代码定位

- 主入口：`src/common/data.py`
- 数据集协议：`openset_dataset.py`
- PCA：`mymodel_shared.py`
- Patch 数据集：`mymodel_components.py`

## 结论

`common` 这一层本质上做了三件事：

1. 统一不同模型的数据配置入口
2. 把原始高光谱图加工成开放集协议下的训练/测试语义
3. 在最后一步把像素级协议数据转成 patch 级 `Dataset` 与 `DataLoader`

所以它不是单纯“读数据”，而是整个项目里最核心的数据协议收口层。
