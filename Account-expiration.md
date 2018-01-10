One of the `AdvancedUserInterface` functions is `isAccountNonExpired` which lets you mark accounts as expired. By default the [`user entity trait`](User-entity) contains implementation which always returns `true` in this function. If you need the _**account expiration**_ feature, you can append the `ExpireAccountTrait` to your user entity – this trait adds required database fields and modifies the `isAccountNonExpired` function implemetation:

```php
use Doctrine\ORM\Mapping as ORM;
use LazySec\Entity\ExpireAccountTrait;
use LazySec\Entity\UserTrait;
use Symfony\Component\Security\Core\User\AdvancedUserInterface;

/**
 * @ORM\Entity
 */
class User implements AdvancedUserInterface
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
