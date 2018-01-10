The library contains a basic implementation of a user provider class, which loads users from specified repository. You only have to make some preparation to use it as described further.

### User Repository

The library doesn't know what is your `username` property, so first of all you have to create a custom repository for your `User` entity, which implements the `LazySec\Repository\UserRepositoryInterface`. The interface defines just one function which finds a user by specified username. For example, if you use email as a user login, then such repository could look as following:

```php
namespace App\Repository;

use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use LazySec\Repository\UserRepositoryInterface;

class UserRepository extends ServiceEntityRepository implements UserRepositoryInterface
{
    /**
     * {@inheritdoc}
     */
    public function __construct(RegistryInterface $registry)
    {
        parent::__construct($registry, User::class);
    }

    /**
     * {@inheritdoc}
     */
    public function findOneByUsername(string $username): ?UserInterface
    {
        return $this->findOneBy([
            'email' => $username,
        ]);
    }
}
```

Don't forget to register a service alias for this repository, so it may be autowired into the users provider class:

```yaml
services:
    _defaults:
        autowire:      true
        autoconfigure: true
        public:        false

    LazySec\Repository\UserRepositoryInterface: '@App\Repository\UserRepository'
```

### User Provider

Now you have to register user provider class:

```yaml
services:
    _defaults:
        autowire:      true
        autoconfigure: true
        public:        false

    LazySec\Provider\GenericUserProvider: ~
```

All done – you are ready to use the provider in your security configuration:

```yaml
security:
    ...
    providers:
        my_provider:
            id: LazySec\Provider\GenericUserProvider
```
