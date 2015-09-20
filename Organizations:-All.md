`GET /organizations/`

Retrieves a list of all organizations.

**Accessible to**

* administrators

**Parameters**

None.

**Result**

```
HTTP/1.1 200 OK

{
  "count": 5,
  "total": 5,
  "items": [{
    "href": "http://breakpoint.leerbedrijflisa.nl/organizations/lola/",
    "name": "Lola",
    "members": {
      "href": "http://breakpoint.leerbedrijflisa.nl/organization-members/lola/",
      "count": 9,
      "total": 9,
      "items": [{
        "role": "manager",
        "user": {
          "href": "http://breakpoint.leerbedrijflisa.nl/users/lola/petruviusfrummelsnits/",
          "userName": "petruviusfrummelsnits",
          "fullName": "petruviusfrummelsnits"
        }
      }, ...],
    },
    "projects": {
      "href": "http://breakpoint.leerbedrijflisa.nl/projects/lola/",
      "count": 2,
      "total": 2,
      "items": [{
        "href": "http://breakpoint.leerbedrijflisa.nl/projects/davinci/excelsis/",
        "name": "Excelsis"
      }, ...]
    }
  }, ...]
}
```