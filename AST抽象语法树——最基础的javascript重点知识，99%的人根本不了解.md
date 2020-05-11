[https://segmentfault.com/a/1190000016231512](https://segmentfault.com/a/1190000016231512) 
#
抽象语法树（AST），是一个非常基础而重要的知识点，但国内的文档却几乎一片空白。
本文将带大家从底层了解AST,并且通过发布一个小型前端工具，来带大家了解AST的强大功能

Javascript就像一台精妙运作的机器，我们可以用它来完成一切天马行空的构思。

我们对javascript生态了如指掌，却常忽视javascript本身。这台机器，究竟是哪些零部件在支持着它运行？

AST在日常业务中也许很难涉及到，但当你不止于想做一个工程师，而想做工程师的工程师，写出vue、react之类的大型框架，或类似webpack、vue-cli前端自动化的工具，或者有批量修改源码的工程需求，那你必须懂得AST。AST的能力十分强大，且能帮你真正吃透javascript的语言精髓。

事实上，在javascript世界中，你可以认为抽象语法树(AST)是最底层。 再往下，就是关于转换和编译的“黑魔法”领域了。
###  ###
# Babel运行原理
![Babel的运行原理](https://github.com/13810874921/wiki/blob/master/Babel%E8%BF%90%E8%A1%8C%E5%8E%9F%E7%90%86.jpg)