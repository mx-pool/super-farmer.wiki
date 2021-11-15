## 安装和使用指南

 * 打开[下载页面](https://github.com/mx-pool/super-farmer/releases)下载程序包, Linux为super_farmer_linux.tar.gz， Windows为 super_farmer_win_64.zip。
 * 解压文件 (Linux: tar zxvf super_farmer_linux.tar.gz, Windows: 鼠标右键解压super_farmer_win_64.zip)，
 * 进入super_farmer目录（cd super_farmer)
 * 启动程序 (Linux: ./farmer, Windows: 双击或命令行启动程序farmer.exe)
 * 提示"Please add plots directory: "时, 输入plot文件目录的完整路径，回车后可以继续输入下一个目录， 直接输入回车结束。
 * 提示"Please enter FARMER_KEY: "时, 输入https://mxpool.org/uc/configuration 页面显示的FarmerKey。(需要先注册网站账号)
 * 程序开始运行

## 输入助记词

如果系统安装了chia并且已经存储助记词，则super_farmer会自动读取。 
如果系统中没有，就需要执行命令导入助记词: `​farmer.exe -add` 
目前导入助记词功能只支持Windows版本, Linux请安装chia并使用chia命令导入。


## 温馨提示
 * 运行成功后，可以在网站(mxpool.org)后台开启活关闭分叉币的耕种
 * 默认情况chia是关闭耕种的，可以手动打开耕种开关
 * 在后台开启耕种的币种，请注意不要再开启该币种的其他耕种程序，否则会视为是作弊行为，影响账号使用。