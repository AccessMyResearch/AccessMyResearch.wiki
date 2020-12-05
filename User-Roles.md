# Introduction
Currently our user roles are handled by [AWS cognito's](https://aws.amazon.com/cognito/) user groups, where each group corresponded to a user role, right now we have two user groups for the expert role and the admin role. Each of the two roles has access to different part of the website via route guarding. 

# Adding more roles
We can add more roles by creating user groups and adding the user you want to have that role to the corresponding group. An admin can also change users role in the admin page.

Then in the auth-helper.js add the new role to both GroupToRoles and RolesToGroups, near the top. Then add the new user role in userRoles object under AuthHelperRoles and you can also add a new 'isNewRole' function after that based on this example.
```
  isExpert: async function (user) {
        let roles = await AuthHelperRoles.getUserRoles(user);
        return roles.includes("Expert");
    }
```

# Route Guarding
Route Guarding allows users different functionalities based on their role. This is all being handled in the routes.js file, this is all done before the page load by the beforeEnter function.

Expert role example
```
    beforeEnter: async function(to, from, next){
      try{
        let user = await Auth.currentAuthenticatedUser()
        let isExpert = await AuthHelperRoles.isExpert(user);
        if(isExpert){
          next();
        }else{
          next({name: 'Home'});
        }
      }catch(e){
        next({ name: 'login' });
      }
    },
```

This function is placed before the children section of each paths. The function checks whether or not the user is and expert or not if yes then it doesn't do anything and allow you to go to the page you want, if no it changes your next to home and sent you back to the home page. The catch checks for any error, in this case not login error and sent the user back to the login page if the error occur.

 


More information: [Vue Navigation Guarding](https://router.vuejs.org/guide/advanced/navigation-guards.html#global-before-guards)
# Authentication
**Roles authentication** can be done by importing these:
```
import { AuthHelperRoles } from "@/util/auth-helper.js";
import { Auth } from "aws-amplify";
``` 

and then adding these line of codes:
```
let user = await Auth.currentAuthenticatedUser()
let isExpert = await AuthHelperRoles.isExpert(user);
```
if you need to verify the user's role before an action is perform, like in the admin page, that is done mostly by the ASP.NET backed.

For more information refer to the [ASP.NET backend](https://github.com/AccessMyResearch/aspnetcore-api/wiki/Authentication-and-Authorization) page

# Roles
**Admin**:  Have access to all functionality of the website and the admin page where they can see all the current users and change their user roles.

**Expert**: Allows you to see the upload button. 