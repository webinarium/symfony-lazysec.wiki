Usually, when user tries to reach restricted resource being not logged in, the browser receives an HTML response with the login page and 302 (Found) status code, which may be misleading for AJAX requests. To address this issue you can enable the special listener by adding the following line in your `config.yml`:

```yaml
pignus:
    unauthorized_request: true
```

The listener needs to know your login pages, so you also have to enumerate them for all your secured firewalls. For example (a key is a firewall name, a value is a name of the route):

```yaml
pignus:
    ...
    login:
        main:  default_login_page
        admin: admin_login_page
```

The listener checks each response whether it is a redirect to the login page and, if so and if the original request is AJAX, replaces the response with `Authorization required.` string and 401 (Unauthorized) status code. This message is translated in accordance with your `locale` parameter.
