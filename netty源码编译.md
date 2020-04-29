1. github下载并解压安装包到本地目录     
（我的解压目录是：D:\idea-workspace\netty\netty-4.1）  
[https://github.com/netty/netty/tree/4.1](https://github.com/netty/netty/tree/4.1)
2. 导入到IEDA    
   File-->Open  
![11.png](https://upload-images.jianshu.io/upload_images/7310356-48d385f0506eed8b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
3. 构建项目build  
![build.png](https://upload-images.jianshu.io/upload_images/7310356-22fab5fd576c4753.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
4. kqueue项目模块报错  
![kqueue.png](https://upload-images.jianshu.io/upload_images/7310356-a63f27154b13cfac.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
5. 编译complie Common模块  
![Common.png](https://upload-images.jianshu.io/upload_images/7310356-ae9dbacb5469b134.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
6. 在netty-parent的pom.xml文件查找报错的依赖  
有两种解决方式：注释掉或添加<skip>true</skip>，  
![pom.png](https://upload-images.jianshu.io/upload_images/7310356-6a63bea2906ca559.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
7. 重新刷新maven依赖。重新build  
![刷新.png](https://upload-images.jianshu.io/upload_images/7310356-b27932adb9bb44ad.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  
在重新build之后，如果pom.cml文件还有其他报错。基本功能是没影响的，如果有强迫症的可以把报错的注释掉。
8. jdk版本  
![jdk.png](https://upload-images.jianshu.io/upload_images/7310356-d0b04c4c7feecca4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
然后就可以愉快的玩耍啦，也可以测试example实例代码
