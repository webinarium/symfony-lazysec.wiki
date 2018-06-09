The library contains a basic implementation of a user checker class, which can be used to enable such features as:

* [Account status](Account-status)
* [Account lock](Account-lock)
* [Account expiration](Account-expiration)
* [Password expiration](Password-expiration)

All you need to do is to register the user checker class which provided by this library:

```yaml
services:
    _defaults:
        autowire:      true
        autoconfigure: true
        public:        false

    LazySec\Checker\GenericUserChecker: ~
```

All done – you are ready to use the checker in your security configuration:

```yaml
security:
    ...
    firewalls:
        main:
            user_checker: LazySec\Checker\GenericUserChecker
```
