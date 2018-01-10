Reset a forgotten password is a popular feature. You can easily add required functionality with `ResetPasswordTrait`:

```php
use Doctrine\ORM\Mapping as ORM;
use LazySec\Entity\ResetPasswordTrait;
use LazySec\Entity\UserTrait;
use Symfony\Component\Security\Core\User\UserInterface;

/**
 * @ORM\Entity
 */
class User implements UserInterface
{
    use UserTrait;
    use ResetPasswordTrait;

    ...
}
```

The trait adds two extra columns to your database table - `reset_token` and `reset_token_expires_at` (both are nullable). You may ignore these columns - all the required functionality is already in the trait, that provides three new functions as following:

```php
generateResetToken(DateInterval $interval)
```

This function generates new reset token which expires in specified period of time.

```php
clearResetToken()
```

The function clears current reset token. Usually it's a good idea to call it each time a user sets the password.

```php
isResetTokenValid(string $token): bool
```

The function checks whether specified reset token is valid, i.e. exists and not expired.
