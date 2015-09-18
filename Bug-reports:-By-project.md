`GET /bug-reports/{organization}/{project}/`

Retrieves a list of all bug reports in a specific project.

**Accessible to**

* all project members

**Parameters**

TBD

**Result**

```
HTTP/1.1 200 OK
Link: <http://breakpoint.leerbedrijflisa.nl/lola/stacktrace/>;rel="first"
      <http://breakpoint.leerbedrijflisa.nl/lola/stacktrace/?page=2>;rel="prev",
      <http://breakpoint.leerbedrijflisa.nl/lola/stacktrace/?page=4>;rel="next",
      <http://breakpoint.leerbedrijflisa.nl/lola/stacktrace/?page=7>;rel="last"

[{
  url: "http://breakpoint.leerbedrijflisa.nl/lola/stacktrace/41",
  title: "Stack can have negative height",
  reported: "2015-09-18T13:15:30Z",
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