```* 1. Welcome to the ssm-example wiki!```
### # 1.spring applicationContex 与 beanFactory的区别？
      1)spring容器最基本的接口beanFacotry,BeanFactory负责配置、创建、管理Bean,原始的BeanFactory就无法支持AOP、Web应用等许多插件
      2)ApplicationContext是beanFactory的子接口，也被称为Spring上下文（老外喜欢用这个），提供了BeanFactory的所有功能，包括一些额外的功能
      3)beanFactory 是延迟加载,ApplicationContext是一启动就加载。
    