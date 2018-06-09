**NOTE.** This page is for Symfony 4.1 and above. If you're using Symfony 4.0 or below please check [this version](//github.com/webinarium/symfony-lazysec/wiki/Account-status/71d3155909d58147e0a7ed8d7cb3654b2292f907) of the page.

***

One of the `AdvancedUserInterface` functions was `isEnabled` which let you disable and enable accounts. If you need the _**account status**_ feature, you can append the `DisableAccountTrait` to your user entity – this trait adds required database fields and the `isEnabled` function implemetation (see also [User checker](User-checker)):

```php
use Doctrine\ORM\Mapping as ORM;
use LazySec\Entity\DisableAccountTrait;
use LazySec\Entity\UserTrait;
use Symfony\Component\Security\Core\User\UserInterface;

/**
 * @ORM\Entity
 */
class User implements UserInterface
{
    use UserTrait;
    use DisableAccountTrait;

    ...
}
```

Also, the trait adds two new functions as following:

```php
setEnabled(bool $isEnabled)
```

This function can be called to disable or enable an account.

```php
canAccountBeDisabled(): bool
```

If some of your accounts are from external sources (e.g. OAuth2 or LDAP), you may want to disable this feature for them. This function tells whether an account can be disabled/enabled, or not. By default this function returns `true` – feel free to overload this function if required.
