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