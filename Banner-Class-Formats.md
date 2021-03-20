This page details a variety of different class formats that have been encountered in Banner and how they are handled by ScheduleMaker. Each format contains an actual sample `JSON` output from Banner as reference.

# Conflicts with self
## Multiple identical meeting times

While I don't like to make assumptions when dealing with the raw data, this scenario really does look like a data entry error so I'm going to treat it as such. If there are multiple identical meeting times (start/end dates and times), the data will be cleaned up so that there is only 1 entry.

```
{
  "id": 493726,
  "term": "202003",
  "termDesc": "2020 Spring",
  "courseReferenceNumber": "38323",
  "partOfTerm": "1",
  "courseNumber": "3185",
  "subject": "RCTH",
  "subjectDescription": "Recreational Therapy",
  "sequenceNumber": "001",
  "campusDescription": "Main",
  "scheduleTypeDescription": "Internship",
  "courseTitle": "Internship I in Recreational Therapy",
  "creditHours": null,
  "maximumEnrollment": 15,
  "enrollment": 11,
  "seatsAvailable": 4,
  "waitCapacity": 0,
  "waitCount": 0,
  "waitAvailable": 0,
  "crossList": null,
  "crossListCapacity": null,
  "crossListCount": null,
  "crossListAvailable": null,
  "creditHourHigh": null,
  "creditHourLow": 3,
  "creditHourIndicator": null,
  "openSection": true,
  "linkIdentifier": null,
  "isSectionLinked": false,
  "subjectCourse": "RCTH3185",
  "faculty": [
    {
      "bannerId": "909906953",
      "category": null,
      "class": "net.hedtech.banner.student.faculty.FacultyResultDecorator",
      "courseReferenceNumber": "38323",
      "displayName": "",
      "emailAddress": "",
      "primaryIndicator": true,
      "term": "202003"
    }
  ],
  "meetingsFaculty": [
    {
      "category": "01",
      "class": "net.hedtech.banner.student.schedule.SectionSessionDecorator",
      "courseReferenceNumber": "38323",
      "faculty": [],
      "meetingTime": {
        "beginTime": "1600",
        "building": "PEARMC",
        "buildingDescription": "Pearson McGonigle Hall",
        "campus": "MN",
        "campusDescription": "Main",
        "category": "01",
        "class": "net.hedtech.banner.general.overall.MeetingTimeDecorator",
        "courseReferenceNumber": "38323",
        "creditHourSession": 3,
        "endDate": "05/06/2020",
        "endTime": "1720",
        "friday": false,
        "hoursWeek": 1.33,
        "meetingScheduleType": "INT",
        "meetingType": "CLAS",
        "meetingTypeDescription": "Class",
        "monday": false,
        "room": "P212A",
        "saturday": false,
        "startDate": "01/13/2020",
        "sunday": false,
        "term": "202003",
        "thursday": false,
        "tuesday": false,
        "wednesday": true
      },
      "term": "202003"
    },
    {
      "category": "01",
      "class": "net.hedtech.banner.student.schedule.SectionSessionDecorator",
      "courseReferenceNumber": "38323",
      "faculty": [],
      "meetingTime": {
        "beginTime": "1600",
        "building": "PEARMC",
        "buildingDescription": "Pearson McGonigle Hall",
        "campus": "MN",
        "campusDescription": "Main",
        "category": "01",
        "class": "net.hedtech.banner.general.overall.MeetingTimeDecorator",
        "courseReferenceNumber": "38323",
        "creditHourSession": 0,
        "endDate": "05/06/2020",
        "endTime": "1720",
        "friday": false,
        "hoursWeek": 1.33,
        "meetingScheduleType": "INT",
        "meetingType": "CLAS",
        "meetingTypeDescription": "Class",
        "monday": false,
        "room": "P212A",
        "saturday": false,
        "startDate": "01/13/2020",
        "sunday": false,
        "term": "202003",
        "thursday": false,
        "tuesday": false,
        "wednesday": true
      },
      "term": "202003"
    },
    {
      "category": "01",
      "class": "net.hedtech.banner.student.schedule.SectionSessionDecorator",
      "courseReferenceNumber": "38323",
      "faculty": [],
      "meetingTime": {
        "beginTime": "1600",
        "building": "PEARMC",
        "buildingDescription": "Pearson McGonigle Hall",
        "campus": "MN",
        "campusDescription": "Main",
        "category": "01",
        "class": "net.hedtech.banner.general.overall.MeetingTimeDecorator",
        "courseReferenceNumber": "38323",
        "creditHourSession": 0,
        "endDate": "05/06/2020",
        "endTime": "1720",
        "friday": false,
        "hoursWeek": 1.33,
        "meetingScheduleType": "INT",
        "meetingType": "CLAS",
        "meetingTypeDescription": "Class",
        "monday": false,
        "room": "P212A",
        "saturday": false,
        "startDate": "01/13/2020",
        "sunday": false,
        "term": "202003",
        "thursday": false,
        "tuesday": false,
        "wednesday": true
      },
      "term": "202003"
    }
  ],
  "reservedSeatSummary": null,
  "sectionAttributes": [],
  "bookstores": [
    {
      "url": "https://prd-wlssb.temple.edu/prod8/szp_reg_bookstore.p_ShowBookStoreLink_LuC?term_in=202003&amp;camp_in=MN&amp;dept_in=RCTH&amp;crse_in=3185&amp;sect_in=001",
      "label": "View Course Materials"
    }
  ],
  "feeAmount": null
}
```

## Multiple single-date meeting times on the same day and time
In this case, there are 2 exceptions (or additions?) to the normal meeting schedule of the course - both of which happen to occur on the same day of the week and time, but on different dates. In this scenario the "normal" meeting time will get chunked into 3 separate blocks with start and end dates surrounding the exception dates. In this example, we would end up with 5 meeting time blocks that would look something like this:
```
[
    {
        "startDate": "1/20/2020",
        "endDate": "2/20/2020",
        ...
    },
    {
        "startDate": "2/21/2020",
        "endDate": "2/21/2020",
        ...
    },
    {
        "startDate": "2/22/2020",
        "endDate": "3/19/2020",
        ...
    },
    {
        "startDate": "3/20/2020",
        "endDate": "3/20/2020",
        ...
    },
    {
        "startDate": "3/21/2020",
        "endDate": "4/24/2020",
        ...
    }
]

```
Using this method of "chunking" or breaking up the regions of meeting times into distinct blocks, more granular testing for conflicts can be achieved by only needing to check blocks that have overlapping dates, saving from having to check every single meeting time throughout the whole semester for conflicts.

**Original data:**
```
{
  "id": 492695,
  "term": "202003",
  "termDesc": "2020 Spring",
  "courseReferenceNumber": "37068",
  "partOfTerm": "S01",
  "courseNumber": "0842",
  "subject": "EES",
  "subjectDescription": "Earth &amp; Environmental Science",
  "sequenceNumber": "552",
  "campusDescription": "Rome",
  "scheduleTypeDescription": "Base Lecture",
  "courseTitle": "Sustainable Environments",
  "creditHours": null,
  "maximumEnrollment": 21,
  "enrollment": 20,
  "seatsAvailable": 1,
  "waitCapacity": 100,
  "waitCount": 0,
  "waitAvailable": 100,
  "crossList": "5L",
  "crossListCapacity": 33,
  "crossListCount": 31,
  "crossListAvailable": 2,
  "creditHourHigh": null,
  "creditHourLow": 3,
  "creditHourIndicator": null,
  "openSection": true,
  "linkIdentifier": null,
  "isSectionLinked": false,
  "subjectCourse": "EES0842",
  "faculty": [
    {
      "bannerId": "915602240",
      "category": null,
      "class": "net.hedtech.banner.student.faculty.FacultyResultDecorator",
      "courseReferenceNumber": "37068",
      "displayName": "",
      "emailAddress": "",
      "primaryIndicator": true,
      "term": "202003"
    }
  ],
  "meetingsFaculty": [
    {
      "category": "01",
      "class": "net.hedtech.banner.student.schedule.SectionSessionDecorator",
      "courseReferenceNumber": "37068",
      "faculty": [],
      "meetingTime": {
        "beginTime": "0830",
        "building": null,
        "buildingDescription": null,
        "campus": null,
        "campusDescription": null,
        "category": "01",
        "class": "net.hedtech.banner.general.overall.MeetingTimeDecorator",
        "courseReferenceNumber": "37068",
        "creditHourSession": 0,
        "endDate": "02/21/2020",
        "endTime": "1200",
        "friday": true,
        "hoursWeek": 3.5,
        "meetingScheduleType": "BAS",
        "meetingType": "CLAS",
        "meetingTypeDescription": "Class",
        "monday": false,
        "room": null,
        "saturday": false,
        "startDate": "02/21/2020",
        "sunday": false,
        "term": "202003",
        "thursday": false,
        "tuesday": false,
        "wednesday": false
      },
      "term": "202003"
    },
    {
      "category": "01",
      "class": "net.hedtech.banner.student.schedule.SectionSessionDecorator",
      "courseReferenceNumber": "37068",
      "faculty": [],
      "meetingTime": {
        "beginTime": "0830",
        "building": null,
        "buildingDescription": null,
        "campus": null,
        "campusDescription": null,
        "category": "01",
        "class": "net.hedtech.banner.general.overall.MeetingTimeDecorator",
        "courseReferenceNumber": "37068",
        "creditHourSession": 0,
        "endDate": "03/20/2020",
        "endTime": "1200",
        "friday": true,
        "hoursWeek": 3.5,
        "meetingScheduleType": "BAS",
        "meetingType": "CLAS",
        "meetingTypeDescription": "Class",
        "monday": false,
        "room": null,
        "saturday": false,
        "startDate": "03/20/2020",
        "sunday": false,
        "term": "202003",
        "thursday": false,
        "tuesday": false,
        "wednesday": false
      },
      "term": "202003"
    },
    {
      "category": "01",
      "class": "net.hedtech.banner.student.schedule.SectionSessionDecorator",
      "courseReferenceNumber": "37068",
      "faculty": [],
      "meetingTime": {
        "beginTime": "1540",
        "building": null,
        "buildingDescription": null,
        "campus": null,
        "campusDescription": null,
        "category": "01",
        "class": "net.hedtech.banner.general.overall.MeetingTimeDecorator",
        "courseReferenceNumber": "37068",
        "creditHourSession": 3,
        "endDate": "04/24/2020",
        "endTime": "1840",
        "friday": false,
        "hoursWeek": 3,
        "meetingScheduleType": "BAS",
        "meetingType": "CLAS",
        "meetingTypeDescription": "Class",
        "monday": false,
        "room": null,
        "saturday": false,
        "startDate": "01/20/2020",
        "sunday": false,
        "term": "202003",
        "thursday": false,
        "tuesday": false,
        "wednesday": true
      },
      "term": "202003"
    }
  ],
  "reservedSeatSummary": null,
  "sectionAttributes": [
    {
      "class": "net.hedtech.banner.student.schedule.SectionDegreeProgramAttributeDecorator",
      "code": "GS",
      "courseReferenceNumber": "37068",
      "description": "GenEd Science &amp; Technology",
      "isZTCAttribute": false,
      "termCode": "202003"
    }
  ],
  "bookstores": [
    {
      "url": "https://prd-wlssb.temple.edu/prod8/szp_reg_bookstore.p_ShowBookStoreLink_LuC?term_in=202003&amp;camp_in=ROM&amp;dept_in=EES&amp;crse_in=0842&amp;sect_in=552",
      "label": "View Course Materials"
    }
  ],
  "feeAmount": "$20.00"
}
```

# Lack of meeting times
## No meeting times (empty array)
This is a case where there are no meeting times listed in Banner for the course. In this scenario we simply use `null` for the meeting times in the database. Of note is also the fact that there is no instructor here (also set to `null`).
```
{
  "id": 548650,
  "term": "202003",
  "termDesc": "2020 Spring",
  "courseReferenceNumber": "42784",
  "partOfTerm": "1",
  "courseNumber": "3386",
  "subject": "CHP",
  "subjectDescription": "Coll Publ Health &amp; Social Work",
  "sequenceNumber": "001",
  "campusDescription": "Main",
  "scheduleTypeDescription": "Internship",
  "courseTitle": "Diamond Peer Teachers - Internship II",
  "creditHours": null,
  "maximumEnrollment": 1,
  "enrollment": 1,
  "seatsAvailable": 0,
  "waitCapacity": 0,
  "waitCount": 0,
  "waitAvailable": 0,
  "crossList": "PL",
  "crossListCapacity": 37,
  "crossListCount": 35,
  "crossListAvailable": 2,
  "creditHourHigh": null,
  "creditHourLow": 1,
  "creditHourIndicator": null,
  "openSection": false,
  "linkIdentifier": null,
  "isSectionLinked": false,
  "subjectCourse": "CHP3386",
  "faculty": [],
  "meetingsFaculty": [],
  "reservedSeatSummary": null,
  "sectionAttributes": [],
  "bookstores": [
    {
      "url": "https://prd-wlssb.temple.edu/prod8/szp_reg_bookstore.p_ShowBookStoreLink_LuC?term_in=202003&amp;camp_in=MN&amp;dept_in=CHP&amp;crse_in=3386&amp;sect_in=001",
      "label": "View Course Materials"
    }
  ],
  "feeAmount": null
}
```

## Meeting time(s) with no days or times
The difference between this scenario and the one above is that there is an entry (or entries) for meeting times for the course, but they contain all `false` or `null` for days and times. This case is treated exactly the same as above by using `null`.
```
{
  "id": 488743,
  "term": "202003",
  "termDesc": "2020 Spring",
  "courseReferenceNumber": "32051",
  "partOfTerm": "1",
  "courseNumber": "5182",
  "subject": "AS",
  "subjectDescription": "Actuarial Science",
  "sequenceNumber": "002",
  "campusDescription": "Main",
  "scheduleTypeDescription": "Independent Study",
  "courseTitle": "Independent Study",
  "creditHours": 3,
  "maximumEnrollment": 1,
  "enrollment": 0,
  "seatsAvailable": 1,
  "waitCapacity": 0,
  "waitCount": 0,
  "waitAvailable": 0,
  "crossList": null,
  "crossListCapacity": null,
  "crossListCount": null,
  "crossListAvailable": null,
  "creditHourHigh": 6,
  "creditHourLow": 1,
  "creditHourIndicator": "TO",
  "openSection": true,
  "linkIdentifier": null,
  "isSectionLinked": false,
  "subjectCourse": "AS5182",
  "faculty": [
    {
      "bannerId": "911215277",
      "category": null,
      "class": "net.hedtech.banner.student.faculty.FacultyResultDecorator",
      "courseReferenceNumber": "32051",
      "displayName": "",
      "emailAddress": "",
      "primaryIndicator": true,
      "term": "202003"
    }
  ],
  "meetingsFaculty": [
    {
      "category": "01",
      "class": "net.hedtech.banner.student.schedule.SectionSessionDecorator",
      "courseReferenceNumber": "32051",
      "faculty": [],
      "meetingTime": {
        "beginTime": null,
        "building": null,
        "buildingDescription": null,
        "campus": null,
        "campusDescription": null,
        "category": "01",
        "class": "net.hedtech.banner.general.overall.MeetingTimeDecorator",
        "courseReferenceNumber": "32051",
        "creditHourSession": 3,
        "endDate": "05/06/2020",
        "endTime": null,
        "friday": false,
        "hoursWeek": 0,
        "meetingScheduleType": "IS",
        "meetingType": "NCLS",
        "meetingTypeDescription": "Non class meeting",
        "monday": false,
        "room": null,
        "saturday": false,
        "startDate": "01/13/2020",
        "sunday": false,
        "term": "202003",
        "thursday": false,
        "tuesday": false,
        "wednesday": false
      },
      "term": "202003"
    }
  ],
  "reservedSeatSummary": null,
  "sectionAttributes": [],
  "bookstores": [
    {
      "url": "https://prd-wlssb.temple.edu/prod8/szp_reg_bookstore.p_ShowBookStoreLink_LuC?term_in=202003&amp;camp_in=MN&amp;dept_in=AS&amp;crse_in=5182&amp;sect_in=002",
      "label": "View Course Materials"
    }
  ],
  "feeAmount": null
}
```