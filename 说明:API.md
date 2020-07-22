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

添加自定义API，请在app\Api下添加Controller，dcrphp通过注解生成文档，请参考现成的Controller给function添加注解，添加好后，在后台点击[系统工具/API/API文档]，更新文档，点击查看可以看文档、查看调用方式、在线测试。  

API文档的地址是:ip/api/dist  

API文档中可以直接测试API接口  