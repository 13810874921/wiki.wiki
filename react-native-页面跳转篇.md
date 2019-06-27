## 安装插件
- npm install --save react-navigation
- npm install --save react-native-gesture-handler
- react-native link react-native-gesture-handler 链接所有本机依赖项
## 安卓需以下修改
- MainActivity.java  pwd: D:\AwesomeProject\android\app\src\main\java\com\awesomeproject
```
   package com.reactnavigation.example;

   import com.facebook.react.ReactActivity;
   + import com.facebook.react.ReactActivityDelegate;
   + import com.facebook.react.ReactRootView;
   + import com.swmansion.gesturehandler.react.RNGestureHandlerEnabledRootView;

   public class MainActivity extends ReactActivity {

     @Override
     protected String getMainComponentName() {
       return "Example";
     }

   +  @Override
   +  protected ReactActivityDelegate createReactActivityDelegate() {
   +    return new ReactActivityDelegate(this, getMainComponentName()) {
   +      @Override
   +      protected ReactRootView createRootView() {
   +       return new RNGestureHandlerEnabledRootView(MainActivity.this);
   +      }
   +    };
   +  }
   }
```
## usage 
- router.js
> 引入
```js
   import { createStackNavigator, createAppContainer } from "react-navigation";
```
> 创建堆栈导航器
```js
import { createStackNavigator,createAppContainer } from 'react-navigation';
import MainSreen from './pages/MainSreen';
import DetailScreen from './pages/DetailScreen';

const RootStack = createStackNavigator(
  {
    Home: MainSreen,
    Details: DetailScreen,
  },
  {
    initialRouteName: 'Home',
  }
);

export default createAppContainer(RootStack);
```
- index.js
> 引入
```js
   import RootStack from './router';
   export default class App extends React.Component {
     render(){
        return(
            <View style={{flex:1}}>
                <RootStack />
            </View>
        )
     }
   }
```
- ./pages/page.js
> mainScreen.js
>> 传入参数方式： 
```js
this.props.navigation.push('Details',{
     text:"我来也……"
})
```
```js
import React,{Component} from 'react';
import {Button} from 'react-native';
export default class MainContainer extends Component {
    goDetail=(id)=>{
        this.props.navigation.push('Details',{
            text:"我来也……"
        })
    }
    render(){
        return(
            <Button onPress={this.goDetail} title="点我进入详情" style={{color:"lightblue"}}>

            </Button>
        )
    }
}
```

> DetailScreen.js
>> 接受参数方式：
```js
this.props.navigation.state.params;
```
```js
import React,{Component} from 'react';
import {View,Text} from 'react-native';
export default class DetailContainer extends Component{
    render(){
        const {text} = this.props.navigation.state.params;
        return(
            <View>
                <Text>DetailScreen</Text>
                <Text>{text}</Text>
            </View>
        )
    }
}
```


## 参考资料
- 插件安装：https://reactnavigation.org/docs/en/hello-react-navigation.html
- 整体配置：https://blog.csdn.net/yang1599670483/article/details/83796096