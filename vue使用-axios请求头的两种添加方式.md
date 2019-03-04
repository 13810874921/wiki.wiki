- 方法一

在所需文件内需要引入qs，axios

```
axios.post(compsnListUrl,
qs.stringify({"compId":this.$route.query.id}),
{headers:{"Content-Type":"application/x-www-form-urlencoded; charset=utf-8"}})
.then(res=>{
        console.log(res)
      })
```

- 方法二

全局引入，在main.js内增加代码
```
//设置axios为form-data
axios.defaults.headers.post['Content-Type'] = 'application/x-www-form-urlencoded';
axios.defaults.headers.get['Content-Type'] = 'application/x-www-form-urlencoded';
axios.defaults.transformRequest = [function (data) {
    let ret = ''
    for (let it in data) {
      ret += encodeURIComponent(it) + '=' + encodeURIComponent(data[it]) + '&'
    }
    return ret
}]
```
//然后再修改原型链
```
Vue.prototype.$axios = axios
```