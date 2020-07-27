只要配置好基本配置，就可以直接管理或扩展某个表。  

## 案例1：
以编辑zq_user表的mobile为例  
1、配置参考:[系统配置>>单表管理]里的条目zq_user_mobile  
2、列表里，编辑、删除、字段、信息，其中[编辑]主要是编辑单表的一些基本配置。[字段]主要是配置单表的字段的基本情况，比如你可以决定某字段是否能被[搜索、添加、编辑、列表页展示等]。  
3、添加到菜单栏中:app\Admin\Config\Menu.php  
本系统的案例，请在app\Admin\Config\Menu.php给$menu['user']['sub']加上:  
array( 'url' => '/admin/tools/table-edit-list-view/zq_user_mobile', 'title' => '用户手机号', ),  
点菜单[会员管理>>用户手机号]看案例效果  

## 案例2:  
以编辑zq_config_table_edit_item表为例  
1、配置参考:[系统配置>>单表管理]里的条目zq_config_table_edit_item  
2、额外的配置页面请看app\Admin\Config\TableEdit\zq_config_table_edit_item,如果想在delete action或edit/add action有额外的操作，可以加delete.php或edit.php文件  
3、额外的按钮，额外的html请看条目zq_config_table_edit_item的编辑配置

## 案例3:  
1、已经有现成的表，请在[系统配置->单表管理->自动生成]里填写表的相关信息自动生成，然后再编辑相关的配置  

附:  
数据类型:支持的类型有:string(单文本),text(多行文本),select,radio,checkbox

## 零代码添加单表管理:  
1、在插件中使用数据库管理新建表(插件请看[说明:插件])，注意:记得勾选表后面的[自动生成单表管理]  