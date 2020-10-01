API规范:  
成功:  
ack=1;   
data=array(); //数据  

失败:
ack=0;  
error_id=1000;//错误码  
msg=;//错误原因  

错误码说明  
1000:请在后台[系统配置/基础配置]里配置好token  
1001:token错误  
1002:返回有异常  

添加自定义API，请在app\Api下添加Controller。  
NOTICE:  
1、DCRPHP通过注解生成文档，请参考现成的Controller给function添加注解。  
2、注解里path的定义请为:api/ControllerClass名/function名  
3、添加好后，在后台点击[系统工具/API/API文档]，更新文档，点击查看可以看文档、查看调用方式、在线测试。  

API文档的地址是:ip/api/dist  

API文档中可以直接测试API接口  

这里特别提一个通用且强大的api(以最新文档为准):  
ip/api/data/get-data:  
这个api有table,where,field,order四个参数，你可以通过这个api获取任意表的数据，但前提是在[系统工具/API/Data权限]配置好对表及字段的读取权限  