When you create a content type with bookable resource timeslots then you are presented with a field entitled 'URL for additional reserved slots'.
This means that not reserved slots don't always have to be created in the content type but could represent regularly unavailable slots or slots booked in a different way.

## Use cases
1. When booking appointments, block out regularly unavailable times such as lunch breaks and regular meetings.
2. When booking vehicles, block out regular maintenance slots.
3. When booking rooms, block out times for cleaning.

## Feed Format
The feed is expecting start and end times in a format that will parse into a date object.  For more information on possible formats, see the [guidance on the FullCalendar website](https://fullcalendar.io/docs/events-json-feed#dates).
An example is included below.
```
[
  {
    "start": "2022-03-11T15:00:00Z",
    "end": "2022-03-12T23:00:00Z",
    "display": "background"
  },
  {
    "start": "2021-12-19T19:00:00Z",
    "end": "2021-12-20T00:00:00Z",
    "display": "background"
  }
]
```