if (method_exists($this,$f='__construct'.$i)) { 
            call_user_func_array(array($this,$f),$a); 
            if(count($a)>2)
            	exit("含1参数的构造函数终止，参数为" .implode(',',$a));
        } 





函数：method_exists(Object object,String metodname)

method_exists — 检查类的方法是否存在
说明
bool method_exists ( mixed $object , string $method_name )
检查类的方法是否存在于指定的 object中。
参数
	object
		对象示例或者类名。
	method_name
		方法名。
返回值
如果 method_name 所指的方法在 object 所指的对象类中已定义，则返回 TRUE，否则返回 FALSE。
注释
	Note:
	如果此类不是已知类，使用此函数会使用任何已注册的 autoloader。
范例
Example #1 method_exists() 例子
<?php
$directory = new Directory('.');
var_dump(method_exists($directory,'read'));
?>
以上例程会输出：
bool(true)
Example #2 Static method_exists() 例子
<?php
var_dump(method_exists('Directory','read'));
?>
以上例程会输出：
bool(true)

来自 <http://php.net/manual/zh/function.method-exists.php> 





class fuc {        //定义一个类
static function ec() {
echo '我是一个类';
}
}
$class=new ReflectionClass('fuc');    //建立 fuc这个类的反射类

echo $class; //输出这反射类
Class [ class A ] { @@ F:\phpweb\myPHP\test.php 23-30 - Constants [0] { } - Static properties [0] { } - Static methods [0] { } - Properties [0] { } - Methods [1] { Method [ public method __construct ] { @@ F:\phpweb\myPHP\test.php 26 - 29 } } }

$fuc=$class->newInstance();  //相当于实例化 fuc 类
$fuc->ec(); //执行 fuc 里的方法ec
/*最后输出:我是一个类*/
其中还有一些更高级的用法

$ec=$class->getmethod('ec');  //获取fuc 类中的ec方法
$fuc=$class->newInstance();  //实例化
$ec->invoke($fuc);      //执行ec 方法

来自 <http://blog.csdn.net/21aspnet/article/details/6952432> 






实例：
 $obj = new ReflectionClass('PrintServieImpl');
 $dorun1= $obj->getmethod('dorun1');
 $instance = $obj->newInstance();
 $dorun1->invoke($instance,'run as guomengqing!');





1. try{  
2. //如果存在控制器名字的类  
3. if(class_exists($this->getController())) {  
4. //利用反射api构造一个控制器类对应的反射类  
5. $rc = new ReflectionClass($this->getController());  
6. //如果该类实现 了IController接口  
7. if($rc->implementsInterface('IController')) {  
8. //该类拥有解析后的action字符串所指向的方法名  
9. if($rc->hasMethod($this->getAction())) {  
10. //构造一个控制器类的实例  
11. $controller = $rc->newInstance();  
12. //获取该类$action参数所指向的方法对象  
13. $method = $rc->getMethod($this->getAction());  
14. //反射类方法对象的调用方式：  
15. $method->invoke($controller);  
16. } else {  
17. //以下为可能抛出异常  
18. throw new Exception("Action");  
19. }  
20. } else {  
21. throw new Exception("Interface");  
22. }  
23. } else {  
24. throw new Exception("Controller");  
25. }  
26.     }catch(exception $e)  
27.     {  
28.         echo $e;  
29.     }  

来自 <http://blog.csdn.net/21aspnet/article/details/6952432> 

