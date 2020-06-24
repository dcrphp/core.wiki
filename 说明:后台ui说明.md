命名方式是用linux c方式，即age_min,user_age这样的  

1、表单ajax提交:  
```
<form action="/admin/user/add-role-ajax" method="post" class="form form-horizontal" id="form">
```  
则js为:  
```<script type="text/javascript">
    $(function () {
        $("#form").validate({
            rules: {
                name: {
                    required: true
                },
            },
            onkeyup: false,
            focusCleanup: true,
            success: "valid",
            submitHandler: function (form) {
                $(form).ajaxSubmit({
                    success: function (data) {
                        data = $.parseJSON(data);
                        if (1 == data.ack) {
                            //刷新页面
                            var index = parent.layer.getFrameIndex(window.name);
                            parent.window.location=parent.window.location;
                            parent.layer.close(index);
                            //弹出框
                            layer.msg('已完成!', {icon: 1, time: 1000});
                            
                        }else{
                            layer.alert(data.msg, {icon: 2});
                        }
                    },
                    error: function (data) {
                        //console.log(data);
                    }
                });
            }
        });
    });
</script>```

2、提示说明:  
<div class='Huialert Huialert-info'><i class='Hui-iconfont'>&#xe6a6;</i>本如果是系统自带不让操作</div>  

3、弹出输入框:  
```
        layer.open({
            id:1,
            type: 1,
            title:'请输入问题',
            style: 'width:80%;height:auto;',
            content: "<div style='display:flex;justify-content:center;'><textarea id='area' style='width:100%;height:135px;'></textarea></div>",
            btn:['保存','取消'],
            yes:function (index,layero) {
                //获取输入框里面的值
                var closeContent = top.$("#area").val() || $("#area").val();
                if(closeContent){
                    console.log(closeContent);
                }
                layer.close(index);
                // 在这里提交数据
            },
            no:function (index,layero) {
                layer.close(index);
            }
        });
```
4、确认后操作:  
```
        layer.confirm('确定要安装吗？', function (index) {
            $.ajax({
                type: 'POST',
                url: '/admin/tools/plugin-install-ajax',
                dataType: 'json',
                data: "name=" + name + "&source=" + source,
                success: function (result) {
                    if( result.ack )
                    {
                        window.location='/admin/tools/plugins-installed-view';
                    }else{
                        layer.msg('安装失败!' . result.msg, {icon: 2, time: 1000});
                    }
                },
                error: function (data) {
                    //layer.alert(data.msg, {icon: 2});
                },
            });
        });
```
5、ajax提交:
ajax(url, data, method, success_callback, failed_callback, error_callback)  
其中method默认值是POST,success_callback,failed_callback,error_callback都有默认的处理function  

案例:  
```
           ajax('/admin/user/start-ajax',"id=" + id,'POST',
                function(result){
                    $(obj).parents("tr").find(".td-manage").prepend('<a style=\'text-decoration:none\' onClick="user_stop(this,' + id + ')" href="javascript:;" title="停用"><i class="Hui-iconfont">&#xe631;</i></a>');
                    $(obj).parents("tr").find(".td-status").html('<span class="label label-success radius">已启用</span>');
                    $(obj).remove();
                    layer.msg('已启用!', {icon: 6, time: 1000});
                }
            )
```

6、成功失败提示框:
```
                    if( result.ack )
                    {
                        $(obj).parents("tr").remove();
                        layer.msg('已删除!', {icon: 1, time: 1000});
                    }else{
                        layer.alert(result.msg, {icon: 2, time: 3000});
                    }
```
7、弹出指定url的窗体  
open_iframe('添加角色','/admin/user/add-role-view','500px','300px')  

8、日期控制必加:autocomplete="off"  

9、弹出iframe:  
```
open_iframe('添加/编辑产品','/admin/model/edit-view/{{model_name}}/add','95%','95%')
```