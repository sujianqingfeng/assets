# Assets Gallery

这个仓库用于维护图库素材。目标不是简单堆文件，而是把图片、封面、图标和衍生资源整理成一套可持续维护、可检索、可追溯的素材库。

## 仓库目标

- 统一管理原始素材、处理后素材和缩略图
- 保持目录结构稳定，避免后期越积越乱
- 让素材来源、授权、用途和版本可追踪
- 方便后续接入前端预览页、脚本处理流程或自动化压缩

## 分类原则

图库分类优先解决两个问题：`好找` 和 `不重复`。

建议按下面顺序设计目录：

1. 先按 `素材类型` 分大类。
2. 再按 `主题 / 场景 / 业务领域` 分子类。
3. 最后按 `用途 / 尺寸 / 版本` 细分。

不要一开始就把层级做得太深。通常控制在 `2 到 3 层` 最稳妥。

## 推荐分类结构

下面是一套适合图库项目长期维护的目录结构：

```text
assets/
├── photos/                 # 实拍类图片
│   ├── people/
│   ├── products/
│   ├── places/
│   └── events/
├── illustrations/          # 插画、手绘、视觉设计稿
│   ├── flat/
│   ├── isometric/
│   └── poster/
├── icons/                  # 图标资源
│   ├── outline/
│   ├── filled/
│   └── brands/
├── covers/                 # 专题封面、列表封面、活动头图
│   ├── web/
│   ├── mobile/
│   └── social/
├── banners/                # 横幅、宣传图、运营图
├── thumbnails/             # 缩略图
├── originals/              # 未处理原始文件备份
├── optimized/              # 压缩、裁切、格式转换后的结果
└── docs/                   # 来源、授权、说明文档
```

如果你的图库更偏业务内容，也可以用业务分类做一级目录：

```text
assets/
├── ecommerce/
├── travel/
├── food/
├── education/
└── branding/
```

这两种方案都可以，用哪个取决于你后续主要是按“素材形态”找图，还是按“业务主题”找图。

## 分类规则

建议统一采用以下规则：

### 1. 一级目录只放稳定大类

一级目录不要放临时项目名，也不要放模糊命名，例如 `misc/`、`others/`、`new/`。

推荐一级目录只保留这类长期有效的大类：

- `photos`
- `illustrations`
- `icons`
- `covers`
- `banners`
- `originals`
- `optimized`
- `docs`

### 2. 二级目录表达主题或场景

二级目录负责说明图片内容属于什么主题，例如：

- `products`
- `people`
- `festival`
- `technology`
- `fashion`
- `travel`

不要同时混入尺寸、语言、渠道等不同维度，否则后面会越来越乱。

### 3. 三级目录才放用途或版本

只有在确实需要区分时，再增加三级目录，例如：

- `web`
- `mobile`
- `square`
- `hd`
- `draft`
- `final`

如果一个目录下文件还不多，不要为了“看起来整齐”强行加层级。

### 4. 原始文件和处理后文件必须分开

不要把修图后的文件直接覆盖原图。建议遵循：

- 原图进 `originals/`
- 导出图进 `optimized/`
- 小图进 `thumbnails/`

这样后面重新裁切、重新压缩、替换格式时不会丢源文件。

### 5. 统一命名，不用中文空格和随机后缀

文件名推荐使用：

```text
<category>-<subject>-<variant>-<index>.<ext>
```

例如：

- `photo-product-watch-001.jpg`
- `cover-travel-spring-hero.webp`
- `icon-payment-alipay-filled.svg`

命名建议：

- 全部小写
- 单词之间用 `-`
- 不要用空格
- 不要用 `final-final-2` 这种临时命名
- 同一组图片用统一编号，例如 `001`、`002`、`003`

## 素材管理规则

### 来源记录

有来源要求的素材，建议在 `docs/` 中记录：

- 来源链接
- 作者 / 平台
- 下载时间
- 授权方式
- 可商用范围

可以单独维护一个 `docs/assets-register.md`，按批次记录。

### 授权隔离

如果素材授权不同，建议直接分目录，不要混放。例如：

- `photos/commercial/`
- `photos/editorial/`
- `icons/open-source/`

这样能减少误用风险。

### 重复治理

同一张图不要在多个目录重复存放。确实需要多处使用时：

- 保留一个主文件
- 派生版本放到 `optimized/` 或对应用途目录
- 在文档里记录用途，而不是复制多份原图

## 推荐使用方式

### 日常入库流程

1. 先把新素材放到对应一级分类。
2. 判断是否需要建立主题子目录。
3. 原图放进 `originals/` 或对应原始目录。
4. 处理后的导出图放进 `optimized/` 或用途目录。
5. 按规则重命名文件。
6. 如果有授权信息，同步更新 `docs/`。

### 新增分类的判断标准

满足以下任一情况，再新建目录：

- 同类素材数量已经明显增加
- 后续会持续新增同类内容
- 团队成员能稳定理解这个分类
- 分类能明显提升检索效率

如果只是临时放几张图，不建议新建一堆目录。

## Git 工作流

常用命令：

```bash
git status
git add .
git commit -m "chore: organize asset library structure"
```

提交信息建议尽量表达动作和范围，例如：

- `feat: add product photos`
- `chore: reorganize icons categories`
- `docs: refine asset classification rules`

## 忽略规则

仓库已经包含 `.gitignore`，默认会忽略：

- 系统生成文件，如 `.DS_Store`、`Thumbs.db`
- 编辑器目录，如 `.vscode/`、`.idea/`
- 日志、缓存、临时目录和常见构建产物
- 常见 Node 工具链依赖和调试日志

如果后续你决定为图库增加预览站点、压缩脚本或批处理工具，再按实际技术栈继续补充忽略规则。

## 下一步建议

如果准备正式开始整理图库，建议下一步直接把基础目录建出来：

- `photos/`
- `illustrations/`
- `icons/`
- `covers/`
- `originals/`
- `optimized/`
- `thumbnails/`
- `docs/`

这样后面新增素材时就不会每次临时决定放哪。
