* Two different ways

```javascript
{
      'id': 'urn:ngsi-ld:T:' + new Date().getTime(),
      'type': 'T',
      'P1': {
        'type': 'Property',
        'value': {
          '@type': 'DateTime',
          '@value': '2018-12-04T12:00:00'
        }
      }
    };
}
```