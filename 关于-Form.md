举个栗子：
>    `<form name="form" ng-submit="login()">  
    <input type="text" name="username" id="username" class="form-control" ng-model="username" required />  
    <span ng-show="form.username.$dirty && form.username.$error.required" class="help-block">Username is required</span>  
    <button type="submit" ng-disabled="form.$invalid || dataLoading" class="btn btn-danger">Login</button>  
    <img ng-if="dataLoading" src=.../>  
    </form>`

> form 是 FormController的实例，FormController里面有$dirty， $valid， $submitted， $error等 property,所以可以这么写    

[FormController的API](https://docs.angularjs.org/api/ng/type/form.FormController)

>dataLoading 是一个变量，就是在点击 submit ,即 login() 的方程里面将其赋值，然后这个dataLoading代表点击了之后正在后台选择的状态，这个时候比如添加一个动画等待效果，比如禁掉重复点击按钮都可以用dataloading来控制

>为了能美化表单和表单元素，ngModel指令会自动为元素添加以下css类：

ng-valid
ng-invalid
ng-pristine
ng-dirty
一个表单就是一个FormController的实例，表单实例可以通过name属性选择性地公开到作用域中。同样的，一个表单控件也是一个NgModelController的实例，表单控件也能同样的被公开到作用域中。这意味视图能通过绑定的基本功能获取表单或者表单控件的状态。

只有当表单发生改变时，重置按钮才会被显示出来。
只有当表单有改变并且改变的值都是合法的，保存按钮才会被显示出来。
能自定义user.email和user.agree的错误信息。