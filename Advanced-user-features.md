The `AdvancedUserInterface` provides few extra features, which are optional to use. If you would like to use some of these features, the bundle contains a default implementation for them.

### Account status

One of the `AdvancedUserInterface` functions is `isEnabled` which lets you disable and enable accounts. By default the [`user entity trait`](User-entity) contains implementation which always returns `true` in this function. If you need the _**account status**_ feature, you can append the `DisableAccountTrait` to your user entity – this trait adds required database fields and modifies the `isEnabled` function implemetation:

```php
use Doctrine\ORM\Mapping as ORM;
use Pignus\Model\DisableAccountTrait;
use Pignus\Model\UserTrait;
use Symfony\Component\Security\Core\User\AdvancedUserInterface;

/**
 * @ORM\Entity
 */
class User implements AdvancedUserInterface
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
