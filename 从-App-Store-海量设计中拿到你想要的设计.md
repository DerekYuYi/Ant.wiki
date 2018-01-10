### <font color=gray, size=1>     App Store 中有许多设计精美的应用，作为不会专业设计的个人开发者，能拿到他们的图标对我来说是一个福音。当然，产品经理和设计师，都会对好的设计感冒。提倡参考，杜绝搬抄。 </font>

##     **iOS** 应用 分为 **iTunes AppStore** 应用和 **Mac AppStore**, 接下来我们分别谈谈怎么简单的从这个两个 **AppStore** 中拿到你所心仪的 **App** 设计图。

### 从 Mac AppStore 中应用取资源

  以“微信”为例。Mac AppStore 中为 Mac 上的应用提供下载源。首先在 Mac AppStore 中搜索并安装“微信”。在 finder 应用程序中找到该软件，右键显示包内容 -> Contents -> Resources, Resources 包里面就是该应用里所有的图标素材。
   - Note: 不要直接在源 Resources 下面操作，拷贝 Resoources, 使用拷贝操作。

### 从 iTunes AppStore 中应用取资源

  以“喜马拉雅“为例（图标更加丰富点）。iTunes AppStore 为 iPhone, iPad, 和 iPod touch 提供下载源。比如说 iPhone 手机里有的 apps 在 Mac AppStore 上面不一定搜得到。步骤如下：
  1. 在 Mac 电脑上打开 iTunes, 并且登录 开发者账号（Apple ID）   
     [iTunes 登录截图](https://github.com/DerekYuYi/Ant/blob/master/Images/iTunes_Login.png)
  2. 登录之后在 App Store 中搜索 “喜马拉雅”，下载  
  3. 在 `资料库` 中可看到下载完成的应用，右击在 Finder 中显示，可看到以 `喜马拉雅FM 6.3.54.ipa`应用包（以下载的具体版本为主），拷贝此应用包到桌面，并改后缀名`.ipa` 为 `.zip`，生成 `喜马拉雅FM 6.3.54.zip`  
     [iTunes .ipa 截图](https://github.com/DerekYuYi/Ant/blob/master/Images/iTunes_ipa.png)

  4. 解压 `喜马拉雅FM 6.3.54.zip`，生成 `喜马拉雅FM 6.3.54` 文件夹，打开文件夹中的 `Payload`， 显示 `ting`，右键显示`包内容`，图片资源都可以看到   
    [iTunes Payload 截图](https://github.com/DerekYuYi/Ant/blob/master/Images/iTunes_Payload.png)    
    [iTunes Resources 截图](https://github.com/DerekYuYi/Ant/blob/master/Images/iTunes_resources.png)


 
    



