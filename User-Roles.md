# Introduction
Currently our user roles are handled by [AWS cognito's](https://aws.amazon.com/cognito/) user groups, where each group corresponded to a user role, right now we have two user groups for the expert role and the admin role. Each of the two roles has access to different part of the website via route guarding. 

# Adding more roles
We can add more roles by creating user groups and adding the user you want to have that role to the corresponding group. An admin can also change users role in the admin page.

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
Authentication is being handled by the ASP.NET back end 

# Roles
**Admin**:  Have access to all functionality of the website and the admin page where they can see all the current users and change their user roles.

**Expert**: Allows you to see the upload button. 