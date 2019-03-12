## 用于url传入的对象转成url传入字符串 ##

- example
```js
const params = { a:"aaa", b:"bbb" }
```
 

```
const queryString = params => Object.keys(params).map(item => item + "=" + params[item]).join("&")
```

```
queryString(params)
```