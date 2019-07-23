### 1. 钥匙串访问->证书助理—>从证书颁发机构请求证书：

【用户电子邮件地址】：epo_2013@126.com

【常用名称】：epo

【请求是】：存储到磁盘

### 2. 申请发布证书Certificates

a) 登录https://developer.apple.com

b) 进入【Certificates,Identifiers & Profiles】

c) 选【Certificates】，创建TYPE为iOS Distribution的证书（需上传第一步下载到本地的CertificateSigningRequest.certSigningRequest文件）

d) 点【Generate】后，下载到本地

### 3. 申请应用的APP ID

a) 进入【Identifiers】，并按流程创建（注意：Bundle ID 必须跟XCODE中应用的Bundle ID一致，否则到时打包失败）。

b) App ID主要有以下两种： 

	Explicit App ID：唯一的App ID，这种App ID用于唯一标识一个应用程序，例如com.ABC.demo1，标识Bundle ID为com.ABC.demo1的程序。

	Wildcard App ID：通配符App ID，用于标识一组应用程序。例如*可以表示所有应用程序，而com.ABC.*可以表示以com.ABC开头的所有应用程序。

### 4. 申请应用的Profiles

a) 进入【Profiles】

b) 选【Distribution】【In House】，Continue

c) 【App ID】选 第三步创建的APP ID

d) 点【Generate】后，下载到本地

### 5. 进行XCODE打包发布

a) open 应用源码

b) 双击下载至本地的*.mobileprovision

c) 配置【General】.【Bundle Identifier】和 【Build Settings】.【Code Singing】


