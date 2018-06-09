**NOTE.** This page is for Symfony 4.1 and above. If you're using Symfony 4.0 or below please check [this version](//github.com/webinarium/symfony-lazysec/wiki/Account-expiration/71d3155909d58147e0a7ed8d7cb3654b2292f907) of the page.

***

One of the `AdvancedUserInterface` _(deprecated in Symfony 4.1)_ functions was `isAccountNonExpired` which let you mark accounts as expired. If you need the _**account expiration**_ feature, you can append the `ExpireAccountTrait` to your user entity – this trait adds required database fields and the `isAccountNonExpired` function implemetation (see also [User checker](User-checker)):

```php
use Doctrine\ORM\Mapping as ORM;
use LazySec\Entity\ExpireAccountTrait;
use LazySec\Entity\UserTrait;
use Symfony\Component\Security\Core\User\UserInterface;

/**
 * @ORM\Entity
 */
class User implements UserInterface
{
    use UserTrait;
    use ExpireAccountTrait;

    ...
}
```

Also, the trait adds three new functions as following:

```php
expireAccountAt(DateTime $time = null)
```

This function makes account to expire at specified moment of time. To mark account as not expiring, pass `NULL` in the parameter.

```php
expireAccountIn(DateInterval $interval)
```

This function makes account to expire in specified period of time.

```php
canAccountBeExpired(): bool
```

If some of your accounts are from external sources (e.g. OAuth2 or LDAP), you may want to disable this feature for them. The function tells whether an account can be expired. By default this function returns `true` – feel free to overload it if needed.
