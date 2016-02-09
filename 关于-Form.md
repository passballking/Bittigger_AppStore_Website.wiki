举个栗子：
>`<form name="form" ng-submit="login()">  
<input type="text" name="username" id="username" class="form-control" ng-model="username" required />
   <span ng-show="form.username.$dirty && form.username.$error.required" class="help-block">Username is required</span>
</form>`

> form 是 FormController的实例，FormController里面有$dirty， $valid， $submitted， $error等 property,所以可以这么 写    

[FormController的API](https://docs.angularjs.org/api/ng/type/form.FormController)