# 父子组件间通信 #
## 创建vue实例 ##
```js
import Vue from 'vue'

const bus = new Vue();

export default bus;
```

## 通过这个vue实例进行组件间通信 ##

### 父组件 在创建的时候绑定aaaa ###

```js
bus.$on("aaaa",msg=>{console.log(msg)})
```

### 子组件 ###
```js
fn(item){
    bus.$emit("aaaa",item)
}
```
这样 item这个值 就从子组件传递到父组件里面去了

# 兄弟组件之间通信  #
页面展示

```html
    <div v-for='(item,index) in 4' :key='index'>
        <div @click="dan(item)">halo</div>
    </div>
```
## 通过vue-router

### params方式
注意这里需要使用name关联
- 传参数：
```js
this.$router.push({name:'HelloWorld',params:{name:item}})
```
- 接收参数：
```js
this.$route.params.name
```js

- 此时链接为：http://localhost:8080/#/

### query方式

- 传参数：
```js
this.$router.push({path:'/',query:{name:item}})
```
- 接收参数：
```js
this.$route.query.name
```
- 此时链接为：http://localhost:8080/#/?name=3