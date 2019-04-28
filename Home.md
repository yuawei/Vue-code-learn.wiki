判断变量是否未定义：
function isUndef(v) {
> return v === undefined || v === null;
}
判断变量是否是原始类型：
function isPrimitive (value) {
> return {
   typeof value === 'string' ||
   typeof value === 'number' ||
   typeof value === 'symbol' ||
   typeof value === 'boolean'
 }
}
区别对象和原始值
function isObject (obj) {
 return obj !== null && obj ==== 'object'
}

