本系统使用的是Doctrine  
默认的entity在 config.entity_dir配置下  

通过数据库生成entity(下面的app\Model\Entity为你配置的config.entity_dir):  
vendor\bin\doctrine orm:convert-mapping annotation . --from-database --force --namespace=app\Model\Entity\Base\    
vendor\bin\doctrine orm:generate-entities . --no-backup    

使用方法:  
获取一个entity:  
$entityPlugins = container('em')->find('\app\Model\Entity\Plugins', 1);  