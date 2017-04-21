The bundle contains a basic implementation of a user provider class, which loads users from your database. You only have to do make some preparation to use it as described further.

### User Repository

The bundle doesn't know what is your `username` property, so first of all you have to create a custom repository for your `User` entity, which implements the `Pignus\Model\UserRepositoryInterface`. The interface defines just one function which finds a user by specified username. For example, if you use email as a user login, then such repository could look as following:

```php
use Doctrine\ORM\EntityRepository;
use Pignus\Model\UserRepositoryInterface;

class UserRepository extends EntityRepository implements UserRepositoryInterface
{
    /**
     * {@inheritdoc}
     */
    public function findOneByUsername(string $username)
    {
        return $this->findOneBy([
            'email' => $username,
        ]);
    }
}
```

Don't forget to register this repository as a service, so you may inject it into the users provider class later:

```yaml
services:
    repository.user:
        class: Doctrine\ORM\EntityRepository
        public: false
        factory: [ '@doctrine.orm.default_entity_manager', 'getRepository' ]
        arguments: [ AppBundle\Entity\User ]
```

### User Provider

Now you have to declare your users provider class using existing abstract definition:

```yaml
services:
    provider.generic:
        parent: pignus.provider.abstract
        arguments:
            - '@repository.user'
```

All done – you are ready to use the provider in your security configuration:

```yaml
security:
    ...
    providers:
        my_provider:
            id: provider.generic
```
