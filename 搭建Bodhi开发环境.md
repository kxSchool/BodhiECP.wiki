* 一、安装vmware虚拟机；
* 二、安装centos；
* 三、安装宝塔运维系统，并在宝塔中安装APACHE、MYSQL、PHP;
* 四、在CENTOS中新建/data,并在data目录下执行[git clone https://gitee.com/kxschool/Bodhi.git],并通过数据库工具将目录中的database数据库导入mysql;
* 五、在宝塔中新建四个站点，PC网站：www.bodhitest.com 手机端网站：m.bodhitest.com 服务商后台：crm.bodhitest.com 中台：admin.bodhitest.com;
* 六、通过修改本地的hosts，即可通过默认的账号登录B2B2B大电商平台。

* 买家账号：15371715719 密码：111111；服务商铺号：241 服务商账号：admin 密码：111111；中台账号：admin 密码：111111；
* 推荐采用Docker安装 docker run -d -p 3306:3306 --privileged=true -e MYSQL_ROOT_PASSWORD=123456 --name mysql mysql:5.7 docker-entrypoint.sh mysqld；
* 如需提供技术支持，请与我们的技术顾问团队合作 [jacky588@qq.com](mailto:jacky588@qq.com)。