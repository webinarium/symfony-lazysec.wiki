If you need to authenticate your users via OAuth2 server, the bundle contains an abstract OAuth2 Guard authenticator to extend. The implementation is based on [`league/oauth2-client`](http://oauth2-client.thephpleague.com/), which also has a lot of OAuth2 plugins:

- [Official Providers](http://oauth2-client.thephpleague.com/providers/league/)
- [Third-Party Providers](http://oauth2-client.thephpleague.com/providers/thirdparty/)

Let's assume we need to authenticate users via Google. First of all, we need to install [`league/oauth2-google`](https://github.com/thephpleague/oauth2-google):

```console
composer require league/oauth2-google
```

Then, we need to prepare a redirect URL, where Google's OAuth2 server will redirect user after the authentication. Normally the corresponding action should not be executed, so it's recommended to make a redirect there:

```php
/**
 * @Route("/oauth", name="oauth2callback")
 * @Method("GET")
 */
public function oauth2CallbackAction(): RedirectResponse
{
    return $this->redirectToRoute('homepage');
}
```

Now create your own authenticator out of the abstract one. Please note that the base abstract class requires you to implement two functions:

- `getProvider` – creates and returns OAuth2 provider,
- `getUserFromResourceOwner` – returns user entity based on specified OAuth2 account.

```php
use AppBundle\Entity\User;
use League\OAuth2\Client\Provider\Google;
use League\OAuth2\Client\Provider\ResourceOwnerInterface;
use Pignus\Authenticator\AbstractOAuth2Authenticator;
use Symfony\Component\Routing\Generator\UrlGeneratorInterface;
use Symfony\Component\Routing\RouterInterface;

class GoogleAuthenticator extends AbstractOAuth2Authenticator
{
    /**
     * {@inheritdoc}
     */
    protected function getProvider(RouterInterface $router, string $firewall)
    {
        return new Google([
            'clientId'     => '...',
            'clientSecret' => '...',
            'redirectUri'  => $router->generate('oauth2callback', [], UrlGeneratorInterface::ABSOLUTE_URL),
        ]);
    }

    /**
     * {@inheritdoc}
     *
     * @param \League\OAuth2\Client\Provider\GoogleUser $owner
     */
    protected function getUserFromResourceOwner(ResourceOwnerInterface $owner)
    {
        $user = new User();

        $user->setFirstName($owner->getFirstName());
        $user->setLastName($owner->getLastName());
        $user->setEmail($owner->getEmail());

        return $user;
    }
}
```

Finally, let's register our authenticator using abstract service definition:

```yaml
services:
    authenticator.google:
        parent: pignus.authenticator.oauth2
        class: AppBundle\Security\GoogleAuthenticator
```

### Seamless authentication

If you want your users to authenticate via OAuth2 server only, then your authenticator is ready for use in the Security configuration:

```yaml
security:
    firewalls:
        main:
            guard:
                authenticators:
                    - authenticator.google
```

This way a user will not be requested for a login page except the Google's one when required.

### Authentication from a login page

If you need to provide your users with ability to authenticate via several OAuth2 servers (maybe in addition to classic authentication via internal database), then you need to configure it a little bit further.

Let's assume you have created two OAuth2 authenticators:

```yaml
services:
    authenticator.google:
        parent: pignus.authenticator.oauth2
        class: AppBundle\Security\GoogleAuthenticator
    authenticator.facebook:
        parent: pignus.authenticator.oauth2
        class: AppBundle\Security\FacebookAuthenticator
```

You might want to add two extra buttons to your login page – one for Google and another for Facebook. Let's prepare a required action first. We will pass to the action a simplified name of required OAuth2 server – `google` or `facebook` in our case:

```php
/**
 * @Action\Route("/oauth/{id}", name="oauth2start")
 * @Action\Method("GET")
 */
public function oauth2StartAction(Request $request, string $id): Response
{
    /** @var \Pignus\Authenticator\AbstractOAuth2Authenticator $authenticator */
    $authenticator = $this->get('authenticator.' . $id);

    return $authenticator->start($request);
}
```

Now let's extend the Security configuration:

```yaml
security:
    firewalls:
        main:
            anonymous: ~
            logout:    ~
            guard:
                entry_point: authenticator.generic
                authenticators:
                    - authenticator.generic
                    - authenticator.google
                    - authenticator.facebook
    access_control:
        - { path: ^/oauth/google,   roles: IS_AUTHENTICATED_ANONYMOUSLY }
        - { path: ^/oauth/facebook, roles: IS_AUTHENTICATED_ANONYMOUSLY }
```

We enumerated all the needed authenticators above and made the generic authenticator primary as this one causes login page to appear when required. Also, we set our new `oauth2start` action available for anonymous users.

Finally, we are ready to add two extra buttons to the login page, something like following:

```php
<a href="{{ path('oauth2start', {id: 'google'})   }}">Sign in using Google</a>
<a href="{{ path('oauth2start', {id: 'facebook'}) }}">Sign in using Facebook</a>
```

That's it – users can sign in using either available authenticator.
