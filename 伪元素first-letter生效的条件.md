1. 首先，元素的display计算值必须是 block, inline-block, table-cell, list-item或者table-caption，其他所有display计算值都没有用，包括display:table以及display:flex等。
2. 对常见标点符号不生效，这是因为常见的标点符号，各类括号和引号在::first-letter伪元素眼中全部都是“辅助类”字符，有点京东买东西送的赠品的感觉，但是赠品本身却不能购买，这里的问号（？）就属于赠品。
3. 最后，字符前面不能有图片或者inline-table之类的元素存在