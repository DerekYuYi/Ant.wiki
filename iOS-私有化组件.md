# iOS 私有化组件的具体步骤

## cocoaPods 的下载和安装，如有下载，可跳过这一步

下载 cocoaPods 并且注册。查看cocoaPods 是否安装或者版本号是否大于 0.33，   

``
	pod --version
``
		
如没有下载，下载 cocoaPods   

``
sudo gem install cocoapods
``   

升级到指定版本：

``
sudo gem install cocoapods -v “version number”
``
	
安装号 cocoapods 之后，初始化 pod

``
pod setup
``
	
查看是否注册 cocoaPods

``
pod trunk me
``

如没有注册，请注册 cocoaPods

``
pod trunk register example@example.com 'username' --verbose
``

填写用于注册的邮箱和用户名即可.
	

## 在 bitbucket 或者 gitlab 上创建私有仓库 （github 也可以，但是创建私有仓库需要7美金每个月，这里以 bitbucket 为例）
首先创建两个私有仓库 `PrivatePodspecs` 和 `Modules`. 可以分别建立 README.md 用以初始化两个仓库.  
		`PrivatePodspecs`: 作用类似于 **CocoaPods** 的官方 **spec repo**, 用来专门存放 **.podspecs** 文件  
		`Modules`: 作为私有库的源码 **Git** 版本控制地址，用来保存组件的源代码, 在这个仓库下进行组件的更新维护  
	
克隆仓库 `Modules` 到本地. 仓库对应的地址有 SSH 和 HTTPS 两种路径方式，这里以 SSH 为例（需要提前配置 SSH Key, 以bitbucket, gitlab 或者 github 的配置教程为准，这里不做叙述），假设 `PrivatePodspecs` 对应的 SSH 地址为 **privatePodspecsURL**, `Modules` 对应的 SSH 地址为 **modulesURL**

``
git clone modulesURL
`` 

本地生成仓库目录 modules.

## 编辑仓库，生成私有组件
**1.** 为仓库添加 **LICENSE** 文件. 在 modules 目录下直接创建 LICENSE 文件, type 为 MIT. 内容如下
	
	MIT License

	Copyright (c) 2017 Software (https://yuyi@bitbucket.org/mobile/modules.git) by geetest inc.
	
	Permission is hereby granted, free of charge, to any person obtaining a copy
	of this software and associated documentation files (the "Software"), to deal
	in the Software without restriction, including without limitation the rights
	to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
	copies of the Software, and to permit persons to whom the Software is
	furnished to do so, subject to the following conditions:
	
	The above copyright notice and this permission notice shall be included in all
	copies or substantial portions of the Software.
	
	THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
	IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
	FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
	AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
	LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
	OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
	SOFTWARE. 
	
文件中地址填写仓库地址即可，注意使用 HTTPS

**2.** 为仓库创建 **Pod** 文件. **这里增加这一步是为了保持 CocoaPods 的规范**. 在 modules 文件夹下新建 Pod 文件夹，Pod 文件夹中存放 **Assets** 文件夹 和 **Classes** 文件夹, Assets 下存放组件需要的图片资源，Classes 下存放子类组件，本例中的组件是 SessionManager 和 NetworkReachabilityManager，可分别创建 SessionManager 文件夹和 NetworkReachabilityManager 文件夹，然后在这两个文件夹下放入对应的源代码即可.

**3.** 为仓库创建 **.podspec** 文件. 这是最重要的一步. 依然在 modules 文件下，执行命令:  

``
pod spec create Modules
``

可以看到目录下生成 **Modules.podspec** 文件，打开文件可以看到里面有众多的配置项，其中必要的配置有：

```
	Pod::Spec.new do |s|
	
	  s.name         = "Modules"
	  s.version      = "0.1.0"
	  s.summary      = "All rights reserved by Derek."
	  s.homepage     = "http://www.geetest.com"
	  s.license      = { :type => "MIT", :file => "LICENSE" }
	  s.author       = "Geetest"
	  s.platform     = :ios, "7.0"
	  s.source       = { :git => "https://yuyi@bitbucket.org/mobile/modules.git", :tag => "#{s.version}" }
	  s.default_subspec = 'GTSessionManager'
	  s.source_files  = "Pod", "Pod/**/*.{h,m}"
	  # s.exclude_files = "Classes/Exclude"
	  # s.public_header_files = "Classes/**/*.h"
	  # s.resource  = "icon.png"
	  # s.resources = "Resources/*.png"
	  
	  s.subspec 'SessionManager' do |ss|
	  	ss.source_files = "Pod/Classes/SessionManager/**/*.{h,m,mm,c}"
	  end
	  
	  s.subspec 'NetworkReachabilityManager' do |ss|
	  	ss.source_files = "Pod/Classes/NetworkReachabilityManager/**/*.{h,m,mm,c}"
	  end
	
	  # s.subspec 'CrashReporter' do |ss|
	  #	ss.source_files = "Pod/Classes/CrashReporter/**/*.{h,m,mm,c}"
	  #	ss.dependency 'PLCrashReporter', '~> 1.4.1'
	  # end
	
	end
```	   

**name**: 必须与 Modules.podspec 的 Modules 保持一致，`pod search Modules` 将会以此 name 进行搜索  

**version**: 组件库的版本号，也可以说是该 .podspec 的版本号，在 `pod search Modules` 搜索出结果后，会显示 Modules 的版本号 
 
**source**: 指定该组件的源代码仓库地址和对应的版本号，注意使用 https 方式指定   

default_ subspec: 指定默认的子类组件，Modules 中可以依赖管理多个子类组件  
  
**source_files**: 源代码在仓库下的路径地址，请存在 Pod 文件夹下，便于规范  
  
**s.subspec**: 子类组件. 这里虽然说是子类组件，但实质是并没有继承关系。准确的说是领养的关系。当项目中存在多个 targets 时，各个 targets 所需要的组件各不相同，这是每个 targets 就可以索引各自需要的组件. 看代码：  

```Ruby
target 'TargetOne' do
 #  pod ‘Modules’, ’~> 0.1.0’ # install all submodules
end

target 'TargetTwo' do
  pod 'Modules/SessionManager', '~> 0.1.0'
end

target 'TargetThree' do
  pod 'Modules/NetworkReachabilityManager', '~> 0.1.0'
end
```

- Note: 关于 .podspec 语法, 可以参考 [Podspec Syntax](https://guides.cocoapods.org/syntax/podspec.html)

**4.** 核心文件 .Modules.podspec 已经创建完毕，接下来是验证其合法性。执行

```
pod spec lint #如有报错，可以追加参数， --verbose 查看检验详情
```
如验证合法，会提示 `Modules.podspec passed validation.`

**5.** 把 私有 repo 添加到本地 cocoaPods 库中.

```
# pod repo add "Repo_Name" "Source_Url"
pod repo add Modules 
```
为了确保添加成功，执行查看命令：

``
pod repo list
``
添加成功至少有两个 repo，如下：

	Modules
	- Type: git (master)
	- URL:  仓库 PrivatePodspecs's https source url
	- Path: /Users/geetest/.cocoapods/repos/Modules
	
	master
	- Type: git (master)
	- URL:  https://github.com/CocoaPods/Specs.git
	- Path: /Users/geetest/.cocoapods/repos/master

**6.** 提交 .podspec 到远端存放 .podspec 的仓库：PrivatePodspecs. 在.podspec 文件所在目录执行：

``
pod repo push Modules Modules.podspec
``

执行 `pod repo push` 会验证 .podspec, 所以提前执行 `pod spec lint` 是有必要的。该命令会提交 .podspec 到本地私有库，并自动推送本地私有库内容到远程仓库 PrivatePodspecs

**7.** 到这步本地创建工作已经完成。提交仓库 Modules 本地修改到远端. （此处略）

**8.** 将此次修改打成 Tag: CocoaPods 是依赖 tag 进行版本管理的，所以必须打 tag. 以后再次更新都只需要把你的项目打一个 tag, 然后修改 .podspec 文件中的版本tag.

	git tag -a "0.1.0" -m 'v0.1.0' HEAD
	git push origin tag 0.1.0

- Note: .podspec 中的 version 需要与这里的版本号对应上（这里是指能索引上对应的 tag number）

## 使用组件

`pod search Modules` 检查是否能找到对应的组件

使用私有库，测试是否成功：在 Xcode 中新建一个项目，并且创建 Podfile：

```Ruby
    source 'https://github.com/CocoaPods/Specs.git' #官方库地址
    source 'privatePodRepo Source URL' #私有库地址
    target 'TargetName' do 
      pod 'Modules'
    end
```

当然可以使用 subspec, 这样可以针对性的导入：

```Ruby
pod 'Modules/SessionManager', '~> 0.1.0'
pod 'Modules/NetworkReachabilityManager', '~> 0.1.0'
```

## 参考链接
[CocoaPods Private](http://guides.cocoapods.org/making/private-cocoapods.html)
