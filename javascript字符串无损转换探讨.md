先看一个例子:
```js
var s = '\ud800'; 
var b64 = Buffer.from(s).toString('base64'); 
var _s = Buffer.from(b64, 'base64').toString();
console.log(s === _s); //false
```
本来Base64编码只是3字节数据换成4字节存储,应该是一个无损转换, 但为什么最后是`false`?  
其实此问题和Base64无关;  
因为字符串Base64编码之前要先转成字节数组, 字节数组再进行Base64编码, 解码反之; 我们一般都用 ’utf8’ 编码字符串;

先看 `U+d800` 它是一个空Unicode码; 从`utf16`角度看,`d800`处于代理区, 是四字节字符前两个字节, 它不应该单独存在; 而javascript是`ucs2`编码, '\ud800'可以单独存在javascript字符串中;

现在的JS引擎为了支持4字节字符, 会把四字节字符按`utf16`编码拆成两个代理区空码字符存入字符串; 所以现在都误以为javascript字符串编码是`utf16`;  
再看'Buffer' 默认也是以’utf8’编码字符串 , 所以过程是这样 `字符串` > `Unicode` > `utf8` > `base64`;  
`字符串` > `Unicode` 过程会按`UTF16`的规则,而对于空码, 会替换成了一个占位符 ‘�’;  
所以在 `字符串` > `Unicode` 就己经出问题了, 之后的转换过程就跟着错了, 当然还原不了;

## 怎么解决:
方案1:  
直接用`ucs2`编码; 没有了 `字符串` > `Unicode` 的过程, 自然不会出问题;
```
var s = '\ud800'; 
var b64 = Buffer.from(s,'ucs2').toString('base64'); 
var _s = Buffer.from(b64, 'base64').toString('ucs2');
console.log(s == _s); //true
```
注意: 上面代码里的 ‘ucs2’ 其实是 ‘utf16le’ 的别名.
但有几个问题:
1. 当字符串中 英文居多时,编码后的Base64会比用 “utf8” 的情况长很多;
2. 跨项目传输时, 人家项目可能是用`utf8`可能会造成不必要的麻烦;

方案2:  
还是用'utf8'编码字符串, 但忽略4字节字符的问题
```js
// code to utf8 array
function toUtf8(codePoint){
	if (codePoint < 0x80) return [codePoint];
	let n = 11;
	while (codePoint >= 2 ** n) {
		n += 5;
	}
	let length = Math.ceil(n / 6);
	let u8 = new Array(length);
	let i = 0;
	u8[0] = (0xff ^ (2 ** (8 - length) - 1)) | (codePoint >> (6 * (length - 1)));
	while (i < length - 1) {
		u8[length - 1 - i] = 0x80 | ((codePoint >> (i * 6)) & 0x3f);
		i++;
	}
	return u8;
}
function UTF8ArrToStr (aBytes) {
  var sView = "";

  for (var nPart, nLen = aBytes.length, nIdx = 0; nIdx < nLen; nIdx++) {
    nPart = aBytes[nIdx];
    sView += String.fromCharCode(
      nPart > 251 && nPart < 254 && nIdx + 5 < nLen ? /* six bytes */
        /* (nPart - 252 << 30) may be not so safe in ECMAScript! So...: */
        (nPart - 252) * 1073741824 + (aBytes[++nIdx] - 128 << 24) + (aBytes[++nIdx] - 128 << 18) + (aBytes[++nIdx] - 128 << 12) + (aBytes[++nIdx] - 128 << 6) + aBytes[++nIdx] - 128
      : nPart > 247 && nPart < 252 && nIdx + 4 < nLen ? /* five bytes */
        (nPart - 248 << 24) + (aBytes[++nIdx] - 128 << 18) + (aBytes[++nIdx] - 128 << 12) + (aBytes[++nIdx] - 128 << 6) + aBytes[++nIdx] - 128
      : nPart > 239 && nPart < 248 && nIdx + 3 < nLen ? /* four bytes */
        (nPart - 240 << 18) + (aBytes[++nIdx] - 128 << 12) + (aBytes[++nIdx] - 128 << 6) + aBytes[++nIdx] - 128
      : nPart > 223 && nPart < 240 && nIdx + 2 < nLen ? /* three bytes */
        (nPart - 224 << 12) + (aBytes[++nIdx] - 128 << 6) + aBytes[++nIdx] - 128
      : nPart > 191 && nPart < 224 && nIdx + 1 < nLen ? /* two bytes */
        (nPart - 192 << 6) + aBytes[++nIdx] - 128
      : /* nPart < 127 ? */ /* one byte */
        nPart
    );
  }
  return sView;
}
var s = '\ud800';
var utf8Array = [];
s.split('').forEach(code=>{
    utf8Bytes.push.apply(utf8Bytes,toUtf8(code.charCodeAt(0)));
});
var b64 = Buffer.from(utf8Array).toString('base64');
var _s = UTF8ArrToStr(Buffer.from(b64, 'base64'));
console.log(s == _s); //true
```
这个方案虽然解决了上个方案的长度问题, 
跨项目传输时,对方的解码程序得做好处理才行

方案3:  
重写`字符串>Unicode`的算法, 不把空码替换, 解码也一样, 这样也可以保证字符串的一至性;
这是本库使用的方案;

没有类似'\d800'的情况和普通的base64编码解码一至, 只有就算碰到特殊字符, 还是可以无损转换;