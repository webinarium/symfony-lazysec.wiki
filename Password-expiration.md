One of the `AdvancedUserInterface` functions is `isCredentialsNonExpired` which lets you mark any password as expired. By default the [`user entity trait`](User-entity) contains implementation which always returns `true` in this function. If you need the _**password expiration**_ feature, you can append the `ExpirePasswordTrait` to your user entity – this trait adds required database fields and modifies the `isCredentialsNonExpired` function implemetation:

```php
use Doctrine\ORM\Mapping as ORM;
use LazySec\Entity\ExpirePasswordTrait;
use LazySec\Entity\UserTrait;
use Symfony\Component\Security\Core\User\AdvancedUserInterface;

/**
 * @ORM\Entity
 */
class User implements AdvancedUserInterface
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
