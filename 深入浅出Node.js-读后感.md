# 深入浅出Node.js　阅读笔记

## 异步IO
```javascript
$.post('/url',{title:'xxx'},function (data){
  console.log('收到响应');
});
console.log('发送Ajax结束');
```

"收到响应"是在"发送Ajax结束"之后输出的。　异步调用中对于结果值得捕获是符合"don't call me,I will call you"的原则的，这也是注重结果，不关心过程的一种表现。