**NOTE.** This page is for Symfony 4.1 and above. If you're using Symfony 4.0 or below please check [this version](//github.com/webinarium/symfony-lazysec/wiki/Account-lock/71d3155909d58147e0a7ed8d7cb3654b2292f907) of the page.

***

One of the `AdvancedUserInterface` functions was `isAccountNonLocked` which let you to lock accounts. If you need the _**account lock**_ feature, you can append the `LockAccountTrait` to your user entity – this trait adds required database fields and the `isAccountNonLocked` function implemetation (see also [User checker](User-checker)):

```php
use Doctrine\ORM\Mapping as ORM;
use LazySec\Entity\LockAccountTrait;
use LazySec\Entity\UserTrait;
use Symfony\Component\Security\Core\User\UserInterface;

/**
 * @ORM\Entity
 */
class User implements UserInterface
{
    use UserTrait;
    use LockAccountTrait;

    ...
}
```

Also, the trait adds three new functions as following:

```php
lockAccount(DateTime $time = null)
```

This function locks an account until specified moment of time. For permanent lock pass NULL in the parameter.

```php
unlockAccount()
```

The function unlocks an account.

```php
canAccountBeLocked(): bool
```

If some of your accounts are from external sources (e.g. OAuth2 or LDAP), you may want to disable this feature for them. The function tells whether an account can be locked. By default this function returns `true` – feel free to overload it if needed.
