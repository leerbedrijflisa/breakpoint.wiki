`GET /organizations/`

Retrieves a list of all organizations.

*Accessible to*
* administrators

Parameters
==========
None.

Result
======
```
200 OK

[{
  url: "http://breakpoint.leerbedrijflisa.nl/organizations/davinci/",
  name: "Da Vinci College",
  members: [{
    role: "manager",
    userName: "joostronkesagerbeek",
    fullName: "Joost Ronkes Agerbeek"
  }, ...],
  projects: [{
    url: "http://breakpoint.leerbedrijflisa.nl/projects/davinci/excelsis/",
    name: "Excelsis"
  }, ...]
}, ...]
```