# 安装Composer（Windows）
[网上参考](https://www.jianshu.com/p/5b697ccf80fc)

# 集成gelf-php插件
[插件地址](https://github.com/bzikarsky/gelf-php) 
## 安装方法
1. 执行命令安装
```
composer require graylog2/gelf-php
```
2. 手动配置composer.json，然后通过命令`php composer.phar install`或`composer install`安装
```
{
    "require": {
	"graylog2/gelf-php": "^1.6"
    }
}
```

# 使用gelf-php
## 1. 定义graylog_config.php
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
	function __destruct() {
    }

	public function send_gelf_request_log($data) {
		$this->message->setShortMessage($data['method']."_request")
			->setLevel(\Psr\Log\LogLevel::INFO)
			->setFullMessage($data['req'])
			->setFacility($this->graylog_facility)
		    ->setAdditional("application", $this->graylog_application)
			->setAdditional("environment", $this->graylog_environment)
		;

		$this->publisher->addTransport($this->transport);
		$this->publisher->publish($this->message);
	}

	public function send_gelf_response_log($data) {
		$this->message->setShortMessage($data['method']."_response")
			->setLevel(\Psr\Log\LogLevel::INFO)
			->setFullMessage($data['resp'])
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