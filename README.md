# GovDoc Writer

一个轻量的 Node.js 命令行工具：用 JSON 生成排版统一的中文 Word（`.docx`）文稿，适合通知、简报、活动方案、新闻稿等常见文字材料。

本仓库只包含通用排版能力和虚构示例，不包含任何真实活动素材、个人信息、录音、图像或内部写作口径。

## 安装

需要 Node.js 18 或更高版本。

```bash
npm install
```

## 使用

```bash
node bin/govdoc.js examples/notice.json 输出文件.docx
```

## JSON 格式

```json
{
  "title": "文稿标题",
  "blocks": [
    ["p", "普通段落，**这段文字加粗**，【方括号文字显示为灰色备注】"],
    ["h2", "一、二级标题"],
    ["table", [2, 3], [["表头一", "表头二"], ["单元格", "支持\\n换行"]]]
  ]
}
```

`table` 的第二项是各列宽度的相对比例；还支持三级标题、图片及图片占位。

## 开源许可

MIT License
