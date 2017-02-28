# Structure of Social Auth modules

- `social_api` and `social_auth` -  contrib modules from Social Initiative.
- `social_auth_extra` - custom (sandbox ready), provides extra classes, interfaces, specific login/sign up flow, link/unlink functionality and sending emails after registration.
- `social_auth_facebook`, `social_auth_google`, `social_auth_twitter`, `social_auth_linkedin`- (sandbox ready) provides social auth for specific networks.
- `social_sso` - specific module for Open Social. Add permission for sitemanager role, set first name, last name and profile picture if possible after signup from social network.

# Install & Enable

**Note** It's important to install/update Open Social with composer since our modules heavily rely on libraries we can not install with the tarball.

- Make sure you install `social_api`, `social_auth`, `social_sso` and `social_auth_extra`
- Also install the network(s) of your choice. 

# Instructions how to configure modules
- [Facebook](https://drive.google.com/open?id=1zwI4oyHwMZcGgLspWOpC0v5BQOfYRMOBv_j3WQobRws)
- [Google](https://drive.google.com/open?id=1Mg-gxG-aF3lhtIlsKHKUaBRQoYd9iNsISJg_QiowGRQ)
- [LinkedIn](https://drive.google.com/open?id=19OFTK88zG9CslVFqLos7IR74d9VWKhFr8ElRsiAyTMs)
- [Twitter](https://drive.google.com/open?id=1lLa2ifP0uGG7IVP0ULL0PqHZS9O9yYz1zVT24gWgzA4)