PhP_SDK  demo操作步骤：

**方法一：**

1.下载phpsdk：https://github.com/qcloudsms/qcloudsms_php 到本地目录上；

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image1.png)

2.下载完成后打开demo，找到readme.md，阅读使用步骤；

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image2.png)

3.如果没有安装composer，可以到官网下载安装，地址如下： https://getcomposer.org/download/
安装好后输入： composer -V  显示具体版本号代表安装成功。

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image3.png)

4.在demo这个目录下运行cmd；

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image4.png)

5.在cmd中运行composer install 等待安装完成。

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image5.png)

6.安装完成会自动加载vendor核心内容；

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image6.png)

7.打开app.php,修改以下参数，填入您的参数，参数从腾讯云短信控制台可以获得；

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image7.png)

8.配置填好后，选择您需要的模板，修改模板参数；

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image8.png)

9.配置好后在该目录下运行cmd，输入php  app.php，或者通过浏览器请求访问也可以；

![](https://github.com/qcloudsms/qcloudsms_php/blob/master/docs/images/image9.png)

10.result结果为0就是发送成功，请查看您要发送的手机是否收到有短信，到此demo案例就成功，其他模板请参照对应的案例即可（如出现其他错误代码请看官方错误代码表）。


11.如需直接放到项目中，请在项目的composer.json添加如下：

Composer
qcloudsms_php采用composer进行安装，要使用qcloudsms功能，只需要在composer.json中添加如下依赖：
{
  "require": {
    "qcloudsms/qcloudsms_php": "4.7.*"
  }
}

然后运行composer update就可以下载下来了，根据您项目的需求进行更改app.php文件。




**方法二：**

如果不想使用命名空间直接使用sdk文件的话可以采用以下方法

1.核心内容是src的php文件，如使用// 指定模板ID群发功能。

2.注释掉app.php的命令空间：

//require __DIR__ . "/vendor/autoload.php";

//use Qcloud\Sms\SmsSingleSender;

//use Qcloud\Sms\SmsMultiSender;

//use Qcloud\Sms\SmsVoiceVerifyCodeSender;

//use Qcloud\Sms\SmsVoicePromptSender;

//use Qcloud\Sms\SmsStatusPuller;

//use Qcloud\Sms\SmsMobileStatusPuller;


3.添加include，模板群发的核心文件为SmsMultiSender.php（注释掉命名空间）。

4.添加include，底层核心文件为SmsSenderUtil.php（注释掉命名空间）。

5.修改指定参数，然后模拟发送请求或者打开浏览器请求。

6.其他模式同理，只需要注释掉命名空间然后放到项目中使用即可。


