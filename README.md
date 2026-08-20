# 查询期刊文章信息：WOS、ISSN、eISSN、封面与目录

在整理文献归档、项目材料或论文附件时，经常需要同时提供期刊文章的 WOS 入藏号、ISSN、eISSN、期刊封面和当期目录。本教程汇总了 Web of Science、IEEE、MDPI、Springer Nature 和中国知网中的查询方法。

## 一、查询 WOS、ISSN 和 eISSN

1. 登录 [Web of Science](https://www.webofscience.com/)，使用论文标题或 DOI 搜索目标文章。
2. 打开论文详情页并向下滚动。
3. 找到“查看更多数据字段”或类似入口。
4. 在完整记录中查看以下字段：
   - **入藏号（Accession Number）**：通常以 `WOS:` 开头。
   - **ISSN**：纸质版期刊的国际标准连续出版物号。
   - **eISSN**：电子版期刊的国际标准连续出版物号。

![Web of Science 论文详情页](assets/figure-01.webp)

![WOS、ISSN 与 eISSN 字段](assets/figure-02.webp)

> 期刊论文通常具备以上字段；会议论文或早期文献可能缺少其中一项，应以数据库实际记录为准。

## 二、查询英文期刊封面和目录

### 1. IEEE 收录文章

1. 在 Web of Science 中打开目标文章。
2. 点击“在出版商处查看原文”，进入 IEEE Xplore。
3. 在文章页面找到所属卷（Volume）和期（Issue）。
4. 点击卷期链接进入该期目录页。
5. 保存该期封面，并在目录中确认文章标题和页码。

![从 Web of Science 前往出版商页面](assets/figure-03.webp)

![IEEE 文章卷期信息](assets/figure-04.webp)

![IEEE 期刊封面与目录](assets/figure-05.webp)

IEEE 的卷期页面通常同时提供较规范的封面和目录，适合直接用于归档。

### 2. MDPI 收录文章

1. 在 MDPI 官网搜索目标文章。
2. 打开文章详情页。
3. 选择下载带封面的 PDF。

![MDPI 下载入口](assets/figure-06.webp)

MDPI 文章 PDF 通常包含文章封面，但不一定提供传统意义上的整期目录。

### 3. Springer Nature 收录文章

Springer Nature 提供了 [Cover Search](https://covers.springernature.com/search/CoverSearch.html) 服务，可以按照期刊、卷和期查询封面。

1. 打开文章所属期刊页面。
2. 从页面地址或期刊信息中找到 `JournalID`。
3. 确认文章所属的卷号 `Volume` 和期号 `Issue`。
4. 按照以下格式组合查询编号：

```text
JournalID_Volume_Issue
```

例如，期刊 ID 为 `11042`，需要查询 `Volume 82, Issue 19`，则输入：

```text
11042_082_019
```

![查找 Springer Nature 的 JournalID](assets/figure-07.webp)

![Springer Nature Cover Search](assets/figure-08.webp)

Springer Nature 的该入口主要用于获取封面；目录仍建议从对应期刊卷期页面核对。

## 三、查询中文期刊封面和目录

1. 在 [中国知网](https://www.cnki.net/) 搜索并打开目标文章。
2. 点击“查看该刊数据集收录来源”。
3. 选择文章对应的年份、卷和期。
4. 点击“原版目录浏览”。
5. 保存期刊封面，并在原版目录中确认文章位置。

![中国知网文章详情页](assets/figure-09.webp)

![选择期刊卷期](assets/figure-10.webp)

![浏览原版目录](assets/figure-11.webp)

## 四、整理时的核对清单

| 信息 | 推荐来源 | 注意事项 |
| --- | --- | --- |
| WOS 入藏号 | Web of Science 完整记录 | 不要把 DOI 当作 WOS 号 |
| ISSN / eISSN | Web of Science 或期刊官网 | 注意区分纸质版与电子版 |
| 卷、期、页码 | 出版商页面 | 在线优先出版文章可能暂时没有期号 |
| 英文期刊封面 | IEEE、MDPI、Springer Nature 等出版商 | 不同出版商提供形式不同 |
| 中文期刊封面与目录 | 中国知网原版目录 | 确认年份、卷和期完全一致 |

## 原文

[查询期刊文章信息方法（WOS、ISSN、eISSN、封面与目录）](https://blog.csdn.net/m0_56693980/article/details/158615432)


