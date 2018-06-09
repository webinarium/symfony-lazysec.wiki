**NOTE.** This page is for Symfony 4.1 and above. If you're using Symfony 4.0 or below please check [this version](//github.com/webinarium/symfony-lazysec/wiki/User-entity/71d3155909d58147e0a7ed8d7cb3654b2292f907) of the page.

***

The library doesn't force you to use any prepared entity – you are free (and actually have) to create your own class for `User` entity. What the library does provide is a trait which contains the required implementation of the `UserInterface` structure. There are only few steps you have to take on your own:

<dl>
<dt>Primary key ID</dt>
<dd>You may need an autoincrement, a GUID, or even a composite key, so the library leaves it completely up to you.</dd>

<dt>Username</dt>
<dd>Sometimes you may want to use an email as a username, so this property is not forced, too. You have to create appropriate property and implement the <tt>getUsername</tt> function.</dd>

<dt>Password</dt>
<dd>If your users will be authenticated through 3rd party server only (e.g. OAuth2 or LDAP) then you don't need to store their passwords, so it makes no sense to have a password field in the users datatable. This is why the trait doesn't contain the password field; if you still need it you have to create appropriate property and implement the <tt>getPassword</tt> function. If you don't need passwords, you may forget about the <tt>getPassword</tt> function – the trait contains default implementation which always returns <tt>NULL</tt>.</dd>

<dt>User roles</dt>
<dd>The <tt>getRoles</tt> function and corresponding property is on you, again.</dd>
</dl>

The sample minimum class may look like following:

```php
use Doctrine\ORM\Mapping as ORM;
use LazySec\Entity\UserTrait;
use Symfony\Component\Security\Core\User\UserInterface;

/**
 * @ORM\Entity
 */
class User implements UserInterface
{
    use UserTrait;

    /**
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     * @ORM\Column(name="id", type="integer")
     */
    protected $id;

    /**
     * @ORM\Column(name="username", type="string")
     */
    protected $username;

    /**
     * @ORM\Column(name="password", type="string", length=60, nullable=true)
     */
    protected $password;

    /**
     * @ORM\Column(name="roles", type="json_array", nullable=true)
     */
    protected $roles;

    /**
     * {@inheritdoc}
     */
    public function getUsername()
    {
        return $this->username;
    }

    /**
     * {@inheritdoc}
     */
    public function getPassword()
    {
        return $this->password;
    }

    /**
     * {@inheritdoc}
     */
    public function getRoles()
    {
        return $this->roles;
    }
}
```
