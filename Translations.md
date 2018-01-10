The library contains most used authentication error messages, translated into 47 languages:

<table>
<tr valign="top">

<td width="33%">
Albanian<br>
Arabic<br>
Basque<br>
Belarusian<br>
Bosnian<br>
Bulgarian<br>
Catalan<br>
Chinese (Simplified)<br>
Chinese (Traditional)<br>
Croatian<br>
Czech<br>
Danish<br>
Dutch<br>
English<br>
Estonian<br>
Finnish<br>
French<br>
</td>

<td width="33%">
Galician<br>
Georgian<br>
German<br>
Greek<br>
Hebrew<br>
Hindi<br>
Hungarian<br>
Indonesian<br>
Italian<br>
Japanese<br>
Korean<br>
Latvian<br>
Lithuanian<br>
Macedonian<br>
Norwegian Bokmål<br>
Norwegian Nynorsk<br>
Persian (Farsi)<br>
</td>

<td width="33%">
Polish<br>
Portuguese<br>
Portuguese (Brazil)<br>
Romanian<br>
Russian<br>
Slovak<br>
Slovenian<br>
Spanish<br>
Swedish<br>
Thai<br>
Turkish<br>
Ukrainian<br>
Vietnamese<br>
<br>
<br>
<br>
<br>
</td>

</tr>
</table>

To enable these translations just append their location to your translator configuration:

```yaml
framework:
    translator:
        paths:
            - '%kernel.project_dir%/translations'
            - '%kernel.project_dir%/vendor/webinarium/symfony-lazysec/translations'
```

You can easily add more translations or replace any existing when required.
