1.终端进入项目目录 <br>
2.运行指令pod init<br>
3.打开Podfile 添加引用，格式如下: <br>
         target 'VicrabTest' do<br>
            pod  'Vicrab','~>0.2.0'<br>
          end<br>
4.运行  pod update <br>
5.启动时添加如下代码  ：
 NSError *error = nil;<br>
    VicrabClient *client = [[VicrabClient alloc] <br>initWithDsn:@"https://77084c41edd50ce5becd091109dcf6ac:23463f16ea3b8fe0b6df44725f29beff@c.vicrab.com/18002" didFailWithError:&error];<br>
    VicrabClient.sharedClient = client;<br>
    [VicrabClient.sharedClient startCrashHandlerWithError:&error];<br>