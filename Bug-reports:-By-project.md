`GET /bug-reports/{organization}/{project}/`

Retrieves a list of all bug reports in a specific project.

**Accessible to**

* all project members

**Parameters**

TBD

**Result**

```
200 OK

[{
  url: "http://breakpoint.leerbedrijflisa.nl/lola/stacktrace/41",
  title: "Stack can have negative height",
  reported: "2015-09-18T13:15:30Z",
  project: {
    url: "http://breakpoint.leerbedrijflisa.nl/lola/stacktrace/",
    name: "Excelsis"
  },
  stepByStep: "Create a new stack and fill in -1 for height.",
  expectation: "You get an error message: height must be positive.",
  whatHappened: "The stack gets created with a height of 4294967294",
  reporter: {
    userName: "onikonelly",
    fullName: "Onik Onelly"
  },
  status: "open",
  priority: "beforeRelease",
  assignedTo: "testers"
}, ...]
```

* `assignedTo` can either be a string with the name of the group or an object describing a specific project member.
* `comments` are limited to the newest twenty. You can retrieve the other comments at `/comments/{organization}/{project}/{bug-report}/`.