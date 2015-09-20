`GET /bug-reports/{organization}/{project}/`

Retrieves a list of all bug reports in a specific project.

**Accessible to**

* all project members

**Parameters**

TBD

**Result**

```
HTTP/1.1 200 OK
Link: <http://breakpoint.leerbedrijflisa.nl/bug-reports/lola/stacktrace/>;rel="first"
      <http://breakpoint.leerbedrijflisa.nl/bug-reports/lola/stacktrace/?page=2>;rel="prev",
      <http://breakpoint.leerbedrijflisa.nl/bug-reports/lola/stacktrace/?page=4>;rel="next",
      <http://breakpoint.leerbedrijflisa.nl/bug-reports/lola/stacktrace/?page=7>;rel="last"

{
  "count": 30,
  "total": 204,
  "items": [{
    "href": "http://breakpoint.leerbedrijflisa.nl/bug-reports/lola/stacktrace/41",
    "title": "Stack can have negative height",
    "reported": "2015-09-18T13:15:30Z",
    "reporter": {
      "href": "http://breakpoint.leerbedrijflisa.nl/users/lola/onikonelly",
      "userName": "onikonelly",
      "fullName": "Onik Onelly"
    },
    "status": "open",
    "priority": "beforeRelease",
    "assignedTo": "testers"
  }, ...]
}
```

* `assignedTo` can either be a string with the name of the group (`manager`, `developer`, `tester`, or `follower`) or an object describing a specific project member.