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

如果想添加自定义API，请在app\Api下添加controller，添加好后，在后台点击[系统工具/API/API文档]，更新文档，可以点击查看。  

API文档的地址是:ip/api/dist  

API文档中可以直接测试API接口  