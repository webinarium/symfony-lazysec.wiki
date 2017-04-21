Similar to [FOSUserBundle](https://github.com/FriendsOfSymfony/FOSUserBundle/) the PignusBundle provides a ready-to-use implementation of a login page. To enable this implementation please add the following lines to your `routing.yml`:

```yaml
pignus_login:
    resource: '@PignusBundle/Resources/routing/login.yml'
```

This will provide you with two extra routes:
- `pignus.login` – a route to the login page
- `pignus.logout` – a route to logout

It lets you keep your security configuration as simple as this:

```yaml
security:
    encoders:
        ...
    providers:
        ...
    firewalls:
        main:
            anonymous:  ~
            form_login: ~
            logout:     ~
```

And it's still very flexible, for example you can use [Guard authenticators](Abstract-authenticator) instead of `form_login`, or import the routes multiple times with different prefixes to be used in different firewalls. Finally, you can copy the `@PignusBundle/Resources/routing/login.yml` into your `routing.yml` instead of importing it, and alter the routes for your needs.

The bundle's controller renders the `PignusBundle::login.html.twig` view, which you can either style or completely overload.

Please note that the controller throws a `UserAuthenticatedException` (extends the `AccessDeniedException`) if user, who is opening the login page, is already authenticated.
