本系统使用的是Doctrine  
默认的entity在 config.entity_dir配置下  

通过数据库生成entity(下面的app\Model\Entity为你配置的):  
vendor\bin\doctrine orm:convert-mapping annotation app\Model\Entity --from-database  
