API规范:  
成功:  
ack=1;   
data=array(); 数据  

失败:
ack=0;  
error_id=1000;  失败码  
msg=;  错误原因  

如果想添加自定义API，请在app\Api下添加controller，添加好后，在后台点击[系统工具/API刷新]，刷新了文档，可以点击查看。    
API文档用的是swagger,dcrphp已经集成好了，你要做的，只是在API中添加controller，然后刷新文档就可以了。  
API的token请在系统配置里修改。  

API文档的地址是:ip/api/dist