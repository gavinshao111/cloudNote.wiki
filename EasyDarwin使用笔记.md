参考[EasyDarwin官方文档](https://github.com/EasyDarwin/EasyDarwin/blob/master/EasyDarwin/README.md) 
编译，修改配置文件然后运行，都没问题。
然后安装vlc客户端测试，访问easyDarwin进行mp4点播，无法播放，因为测试的mp4文件需要被Hint处理过才行。
然后安装[mp4box](https://gpac.wp.mines-telecom.fr/downloads/gpac-nightly-builds/)来进行hint处理。
安装完以后运行 

`mp4box filename -hint`

然后vlc点播mp4成功。