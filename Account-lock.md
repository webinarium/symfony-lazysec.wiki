One of the `AdvancedUserInterface` functions is `isAccountNonLocked` which lets you to lock accounts. By default the [`user entity trait`](User-entity) contains implementation which always returns `true` in this function. If you need the _**account lock**_ feature, you can append the `LockAccountTrait` to your user entity – this trait adds required database fields and modifies the `isAccountNonLocked` function implemetation:

```php
use Doctrine\ORM\Mapping as ORM;
use Pignus\Model\LockAccountTrait;
use Pignus\Model\UserTrait;
use Symfony\Component\Security\Core\User\AdvancedUserInterface;

/**
 * @ORM\Entity
 */
class User implements AdvancedUserInterface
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

The bundle contains an event listener which tracks failed and successful attempts to log in and automatically locks affected accounts when required. The behaviour of this listener can be configured via `config.yml`:

```yaml
pignus:
    auth_failures: 3
    lock_duration: 10
```

In the example above an account will be locked for 10 minutes after 3 sequental failed attempts to log in. If you remove the `lock_duration` parameter, accounts will be locked for permanent (thus will need manual unlock). When the `auth_failures` parameter is absent, the whole feature is disabled (no account is locked in any case).
