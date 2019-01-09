## 1.安装插件
npm i vue-i18n --save

## 2.src下创建lang文件夹
     创建文件    
     1>  en.js
     2> zh.js
     3> index.js

    index.js 实例化i18n 代码见下图
![lang](https://github.com/13810874921/wiki/blob/master/vue.png?raw=true)

    en.js/zh.js

![en](https://github.com/13810874921/wiki/blob/master/en.jpg?raw=true)

## 3.main.js文件内引入实例化后的i18n
![main](https://github.com/13810874921/wiki/blob/master/main.jpg?raw=true)

## 某一个.vue使用
     <template>
          <div>  {{ $t("test.title") }}  </div>
          <button @click='handleSetLanguage('en')' v-if='zh'> 切换成英文 </button>
          <button @click='handleSetLanguage('zh')' v-else> 切换成中文 </button>
     </template>    
    <script>
          export default {
              data(){
                  return:{
                        zh:true
                     }
               },
             methods:{
                handleSetLanguage(lang){
                       this.$i18n.locale.lang
                        this.zh=!this.zh
                   }
             },
              watch:{
                   zh(newVal,oldVal){
                        console.log(newVal,oldVal)
                    }
             }
         }
     </script>
![vue](https://github.com/13810874921/wiki/blob/master/vue.jpg?raw=true)

本例中使用缓存，以确定用户的上次停留的是中文还是英文。
正常应该是有服务端cookie或者client进行提供语言版本进行控制。