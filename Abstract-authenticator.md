The [standard login form](http://symfony.com/doc/current/security/form_login_setup.html), created via `form_login` firewall parameter, is quick and simple to implement but has its own drawbacks. If you need to replace it with a [Guard](http://symfony.com/doc/current/security/guard_authentication.html) implementation, the bundle provides an abstract authenticator to extend. There are two abstract functions that you have to implement:

- `getLoginUrl` – should return URL to the login page for specified firewall,
- `getDefaultUrl` – should return URL to the default (landing) page for specified firewall.

```php
use Pignus\Authenticator\AbstractAuthenticator;
use Symfony\Component\Routing\RouterInterface;

class GenericAuthenticator extends AbstractAuthenticator
{
    /**
     * {@inheritdoc}
     */
    protected function getLoginUrl(RouterInterface $router, string $firewall): string
    {
        return $router->generate('login_route');
    }

    /**
     * {@inheritdoc}
     */
    protected function getDefaultUrl(RouterInterface $router, string $firewall): string
    {
        return $router->generate('homepage');
    }
}
```

Now you can register your authenticator using abstract service definition:

```yaml
services:
    authenticator.generic:
        parent: pignus.authenticator.abstract
        class: AppBundle\Security\GenericAuthenticator
```

And use it in your Security configuration:

```yaml
security:
    firewalls:
        main:
            anonymous: ~
            logout:    ~
            guard:
                authenticators:
                    - authenticator.generic
```
