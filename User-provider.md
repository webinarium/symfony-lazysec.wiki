The bundle contains a basic implementation of user provider class, which loads users from your database. The corresponding class is abstract, so you have to do some work to use it.

### User Repository

The bundle doesn't know what is your `username` property, so first of all you have to create a custom repository for your `User` entity, which implements the `Pignus\Model\UserRepositoryInterface` interface. The interface defines just one function which finds a user by specified username. For example, if you use email as a user login, then such repository could look as following:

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

Don't forget to register this repository as a service, so you may inject it into your users provider class later:

```yaml
services:
    repository.user:
        class: Doctrine\ORM\EntityRepository
        public: false
        factory: [ '@doctrine.orm.default_entity_manager', 'getRepository' ]
        arguments: [ AppBundle\Entity\User ]
```

### User Provider

Now you can create your users provider by extending the provided abstract class:

```php
use AppBundle\Entity\User;
use Pignus\Provider\AbstractUserProvider;

class GenericUserProvider extends AbstractUserProvider
{
    /**
     * {@inheritdoc}
     */
    public function supportsClass($class)
    {
        return $class === User::class;
    }
}
```

As you can see, the only thing you have to implement there is the `supportsClass` function (since the bundle doesn't know your actual `User` entity class). Register the provider as a service and you are ready to use it in your security configuration:

```yaml
services:
    provider.generic:
        class: AppBundle\Security\GenericUserProvider
        public: false
        arguments:
            - '@repository.user'
```
