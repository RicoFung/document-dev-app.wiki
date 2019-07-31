# 一. 安装Composer（Windows）
[网上参考](https://www.jianshu.com/p/5b697ccf80fc)

# 二. 集成gelf-php插件
[插件地址](https://github.com/bzikarsky/gelf-php) 
## 2.1. 安装
### 2.1.1 执行命令安装
```
composer require graylog2/gelf-php
```
### 2.1.2 手动配置composer.json，然后通过命令`php composer.phar install`或`composer install`安装
```
{
    "require": {
	"graylog2/gelf-php": "^1.6"
    }
}
```
### 2.1.3 install后，当前目录会生成名为vendor的文件夹，结构如下：
```
|--vendor/
   |--composer/
   |--graylog2/
   |--monolog/
   |--paragonie/
   |--psr/
   |--autoload.php
```
vendor可以直接copy到任意环境（Windows/Linux）路径下，通过`require`或`require_once`进行引用

## 2.2. 使用gelf-php
### 2.2.1 新建graylog_config.php，并定义类GraylogConfig
```
<?php
require_once 'vendor/autoload.php';

class GraylogConfig {

	private $graylog_ip;
	private $graylog_port;
	private $graylog_facility;
	private $graylog_application;
	private $graylog_environment;
	private $transport;
	private $message;
	private $publisher;

	// 静态成员变量，保存全局实列
	private static $_instance = NULL;

	// 通过单例模式获取实例
	public static function getInstance() {
		if (is_null(self::$_instance)) {
			self::$_instance = new GraylogConfig();
		}
		return self::$_instance;
	}

	// 私有化默认构造函数，保证外界无法直接实例化
	private function __construct() {
                // 以下变量从配置文件中赋值
		$this->graylog_ip = CTX()->graylog_ip; 
		$this->graylog_port = CTX()->graylog_port;
		$this->graylog_facility = CTX()->graylog_facility;
		$this->graylog_application = CTX()->graylog_application;
		$this->graylog_environment = CTX()->graylog_environment;

		$this->transport = new Gelf\Transport\UdpTransport($this->graylog_ip, $this->graylog_port, Gelf\Transport\UdpTransport::CHUNK_SIZE_LAN);
		$this->message = new Gelf\Message();
		$this->publisher = new Gelf\Publisher();
		
	} 
	
	// 析构函数
	function __destruct() {}

	public function send_test_log($data) {
		$this->message->setShortMessage($data)
			->setLevel(\Psr\Log\LogLevel::INFO)
			->setFullMessage($data)
			->setFacility($this->graylog_facility)
		    ->setAdditional("application", $this->graylog_application)
			->setAdditional("environment", $this->graylog_environment)
		;

		$this->publisher->addTransport($this->transport);
		$this->publisher->publish($this->message);
	}
}
?>
```

### 2.2.2 新建文件test.php，调用GraylogConfig
```
<?php 
require_once 'graylog_config.php';

$graylogConfig= GraylogConfig::getInstance();
$graylogConfig->send_test_log("日志封装测试！！！日志封装测试！！！日志封装测试！！！！");
?> 
```