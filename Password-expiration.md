**NOTE.** This page is for Symfony 4.1 and above. If you're using Symfony 4.0 or below please check [this version](//github.com/webinarium/symfony-lazysec/wiki/Password-expiration/71d3155909d58147e0a7ed8d7cb3654b2292f907) of the page.

***

One of the `AdvancedUserInterface` functions was `isCredentialsNonExpired` which let you mark any password as expired. If you need the _**password expiration**_ feature, you can append the `ExpirePasswordTrait` to your user entity – this trait adds required database fields and the `isCredentialsNonExpired` function implemetation (see also [User checker](User-checker)):

```php
use Doctrine\ORM\Mapping as ORM;
use LazySec\Entity\ExpirePasswordTrait;
use LazySec\Entity\UserTrait;
use Symfony\Component\Security\Core\User\UserInterface;

/**
 * @ORM\Entity
 */
class User implements UserInterface
{
    use UserTrait;
    use ExpirePasswordTrait;

    ...
}
```

Also, the trait adds three new functions as following:

```php
expirePasswordAt(DateTime $time = null)
```

This function makes password to expire at specified moment of time. To mark password as not expiring, pass `NULL` in the parameter.

```php
expirePasswordIn(DateInterval $interval)
```

This function makes password to expire in specified period of time.

```php
canPasswordBeExpired(): bool
```

If some of your accounts are from external sources (e.g. OAuth2 or LDAP), you may want to disable this feature for them. The function tells whether a password can be expired. By default this function returns `true` – feel free to overload it if needed.
