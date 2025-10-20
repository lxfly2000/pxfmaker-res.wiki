使用Pixel Font Maker导出的字体文件中的字符是由数个按原始像素的位置排列的矩形图形构成的，这种方式存在较多的数据冗余，包括：
* 可以删除的相邻矩形的边界；
* 可以删除的同一条直线上的点。

同时若导出的字体文件较大，那么该字体很有可能无法被Windows系统正确识别。

以上两种情况均需要使用[FontForge](https://fontforge.org)做进一步处理。
## 处理方法
1. 使用FontForge打开该文件
2. 对所有字符执行“去除重叠”，“简化”两个步骤
3. 导出新字体（建议导出为OpenType Layout, TrueType Outline格式）