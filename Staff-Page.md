**Courtney Hoffner**
  JAN 7, 2026 10:28 AM https://uclalibrary.slack.com/archives/C02A4366HDX/p1767810532080419
Hi @channel looks like the directory is not working again: https://www.library.ucla.edu/about/staff/

<img width="1115" height="799" alt="Screenshot 2026-01-07 at 10 40 22 AM" src="https://github.com/user-attachments/assets/fcb835b7-1b67-4223-a605-db8775d9631c" />

**Parinita Mulak**

I ran following queries in Kibana console.
```
GET _alias/apps-prod-current-library-website


POST /_aliases
{
  "actions": [
    {
      "remove": {
        "index": "apps-dev-parinita-local-libguides-2026-01-07t21-16-45.827z",
        "alias": "apps-prod-current-library-website"
      }
    },
    {
      "remove": {
        "index": "apps-dev-parinita-local-website-2026-01-07t21-10-21.814z",
        "alias": "apps-prod-current-library-website"
      }
    }
  ]
}

```

---

**Courtney Hoffner**
  DEC 11, 2025 12:12 PM https://uclalibrary.slack.com/archives/C02A4366HDX/p1765483977479979
:bug: Staff Directory on main site seems to be down: https://www.library.ucla.edu/about/staff/

Seems like most of the listing pages I've checked so far, the filters are gone: https://www.library.ucla.edu/about/news/, https://www.library.ucla.edu/help/services-resources/

**Parinita Mulak**
  [1:04 PM](https://uclalibrary.slack.com/archives/C02A4366HDX/p1765487082410459)
[@Courtney Hoffner](https://ucla.enterprise.slack.com/team/W01AP0JV212) The Ealstic Search has a cluster capacity we have reached , I have asked Anthony to look into it. (edited

---

**Courtney Hoffner**
  FEB 12, 2025 2:17 PM https://uclalibrary.slack.com/archives/C02A4366HDX/p1739398621530709
[@Parinita Mulak](https://ucla.enterprise.slack.com/team/W01AVUKP397) and others, can you please take a look at this ticket: https://uclalibrary.atlassian.net/browse/APPS-3172. Allison reported bugs with a few staff profiles and then I discovered that it's affecting a lot of them. Many people are not listed in the directory, especially by searching, browsing by last name, department or location, or listing in the subject librarian list.
[APPS-3172 Some staff do not appear in directory](https://uclalibrary.atlassian.net/browse/APPS-3172?atlOrigin=eyJpIjoiZTI4ZjE0NmQ0NzBhNGY4Yzk0ZmEyZGUxMjQ2NjUxZDAiLCJwIjoiamlyYS1zbGFjay1pbnQifQ)

**Parinita Mulak**
  FEB 13, 2025 8:44 AM https://uclalibrary.slack.com/archives/C02A4366HDX/p1739465049556229
Good Morning [@Courtney Hoffner](https://ucla.enterprise.slack.com/team/W01AP0JV212) , looks like it was a build issue, craft was not available during last few builds. The build that ran 8 hours ago does not have any errors and the staff profiles have been generated in the build. Please confirm if anything still missing.
