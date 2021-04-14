### 1. maven 依赖
```
<!-- https://mvnrepository.com/artifact/net.sf.jasperreports/jasperreports -->
<dependency>
	<groupId>net.sf.jasperreports</groupId>
	<artifactId>jasperreports</artifactId>
	<version>6.16.0</version>
</dependency>
<!-- https://mvnrepository.com/artifact/net.sf.jasperreports/jasperreports-fonts -->
<dependency>
	<groupId>net.sf.jasperreports</groupId>
	<artifactId>jasperreports-fonts</artifactId>
	<version>6.16.0</version>
</dependency>
<!-- 先自行上传至nexus私服，按以下元素命名 -->
<dependency>
	<groupId>com.chok</groupId>
	<artifactId>font-msyh</artifactId>
	<version>1.0</version>
</dependency>
```

### 2. 样例代码
```
// 查询业务数据
List<Map<String, ?>> bizData = service.queryMap(params);
// 业务数据转pdf数据
List<Map<String, ?>> pdfData = new ArrayList<Map<String, ?>>();
// 1）往下标0写入空行数据（由于jasper dataset从索引1开始遍历数据，所以先插入一条空行）
pdfData.add(0, null);
// 2）从下标1开始写入数据
pdfData.addAll(bizData);
// 转换数据源
JRDataSource pdfDataSource = new JRMapCollectionDataSource(pdfData);
Map<String, Object> pdfParams = new HashMap<String, Object>();
pdfParams.put("pDatasetPlu", pdfDataSource);
// 编译报表模板
String jrxmlPath = ResourceUtils.getFile("classpath:templates/pdf/tbdictplu0a.jrxml").getAbsolutePath();
String jasperPath = ResourceUtils.getFile("classpath:templates/pdf/tbdictplu0a.jasper").getAbsolutePath();
JasperCompileManager.compileReportToFile(jrxmlPath);
 // 输出文件
File pdfFile = new File(jasperPath);
byte[] bytes = JasperRunManager.runReportToPdf(pdfFile.getPath(), pdfParams, pdfDataSource);
response.reset();// 清空输出流
String fileName = new String("藏品数据.pdf".getBytes("utf-8"), "ISO_8859_1");
response.setHeader("Content-Disposition", "attachment;filename=" + fileName);
response.setContentType("application/pdf;charset=UTF-8");
ServletOutputStream ouputStream = response.getOutputStream();
ouputStream.write(bytes, 0, bytes.length);
ouputStream.flush();
ouputStream.close();
```

### 3. jasper 报表设计