`GET /bug-reports/{organization}/{project}/`

Retrieves a list of all bug reports in a specific project.

**Accessible to**

* all organization members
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
    "title": "Stack height crashes on string value",
    "reported": "2015-09-18T13:15:30Z",
    "reporter": {
      "href": "http://breakpoint.leerbedrijflisa.nl/project-members/lola/stacktrace/onikonelly",
      "user": {
        "href": "http://breakpoint.leerbedrijflisa.nl/users/lola/onikonelly",
        "fullName": "Onik Onelly"
      }
    },
    "status": "open",
    "priority": "beforeRelease",
    "assignedTo": {
      "href": "http://breakpoint.leerbedrijflisa.nl/project-members/lola/stracktrace/meriformvalislava",
      "role": "developer",
      "user": {
        "href": "http://breakpoint.leerbedrijflisa.nl/users/lola/meriformvalislava",
        "fullName": "Meriform Valislava"
      }
    },
    "comments": {
      "href": "http://breakpoint.leerbedrijflisa.nl/comments/lola/stacktrace/",
      "count": 5,
      "total": 7,
      "items": [{
        "href": "http://breakpoint.leerbedrijflisa.nl/comments/lola/stacktrace/9475",
        "posted": "2015-09-18T14:07:21Z",
        "author": {
          "href": "http://breakpoint.leerbedrijflisa.nl/project-members/lola/stacktrace/onikonelly",
          "role": "tester",
          "user": {
            "href": "http://breakpoint.leerbedrijflisa.nl/users/lola/onikonelly",
            "fullName": "Onik Onelly"
          }
        },
        "text": "Normal text now gives the correct error message, but if you have a ; in your text, you still get a Server Error."
      }, ...]
    }
  }, ...]
}
```

* `assignedTo` can either be a string with the name of the group (`manager`, `developer`, `tester`, or `follower`) or an object describing a specific project member. Note that the names of these groups are singular, because this makes it easier to compare them to the role of a member.
* The list of comments is limited to the fifteen most recent comments. Use the `href` of the list to retrieve the other comments as necessary.
* The role of a member doesn't change after the fact. For example, if Onik reports a bug as a tester and later becomes a programmer on the project, his role in the bug report will still be that of tester. This also goes for the role a member has when posting a comment.