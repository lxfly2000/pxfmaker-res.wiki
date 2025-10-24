使用Pixel Font Maker导出的字体文件中的字符是由数个按原始像素的位置排列的矩形图形构成的，这种方式存在较多的数据冗余，包括：
* 可以删除的相邻矩形的边界；
* 可以删除的同一条直线上的点。

同时若导出的字体字符数较多，你可能需要将字体分段导出然后再合并成一个完整的文件。

以上两种情况均需要使用[FontForge](https://fontforge.org)做进一步处理。
## 处理方法
1. 使用FontForge打开字体文件，若是分段的字体文件，需要先将字体合并到一个文件中
   * 方法一：使用复制粘贴的方法将多个字体中的字符复制到同一个字体中（必须通过已经打开的FontForge窗口打开另外的字体文件，否则无法跨文件复制）

     <img width="218" alt="打开" src="https://github.com/user-attachments/assets/dadf0eb2-6e81-4cd0-958f-20734da79f4d" /><br/>
     <img width="651" alt="复制并粘贴字符" src="https://github.com/user-attachments/assets/77c81971-e9f4-4783-adc5-6bbf73795882" />
   * 方法二：使用合并字体功能合并为一个字体（注意在选择合并字体文件时不要选择已打开的字体）

     <img width="840" alt="合并" src="https://github.com/user-attachments/assets/e04d00ee-c4ab-42d0-9a27-8407cb4f77ac" />
2. 对所有字符执行“去除重叠”，“简化”两个步骤

   <img width="506" alt="去除重叠，简化" src="https://github.com/user-attachments/assets/3cfbaf73-5e1d-4820-bb41-0c8a7406bfa8" />
3. 导出新字体（建议导出为TrueType格式）

   <img width="213" alt="生成" src="https://github.com/user-attachments/assets/00934cea-2d44-4481-a5e2-5abd69aefa73" /><br/>
   在生成字体对话框中点击“Generate”，无视所有警告即可。