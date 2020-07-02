本系统使用的是Doctrine  
默认的entity在 config.entity_dir配置下  

通过数据库生成entity(下面的app\Model\Entity为你配置的config.entity_dir):  
vendor\bin\doctrine orm:convert-mapping annotation . --from-database --force --namespace=app\Model\Entity\    
vendor\bin\doctrine orm:generate-entities . --no-backup    

使用方法:  
获取一个entity:  
$clsEntityPlugins = container('em')->find('\app\Model\Entity\Plugins', 1);  
$clsEntityPlugins = new \app\Model\Entity\Plugins();  

直接获取信息
$info = container('em')->getRepository('\app\Model\Entity\User')->findBy(array('username' => $userInfo['username']));  

更新  
container('em')->flush();  

添加  
container('em')->persist($clsEntityPlugins );  
container('em')->flush();  