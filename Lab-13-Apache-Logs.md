In this lab we were able to access our Apache log files to interpret.

The website I used helped with understanding the common log format, it can be viewed [here](http://httpd.apache.org/docs/2.4/logs.html)

Successful:
| _*Field Name*_  | _*Field Value*_ |
| ---------------- | -------------- |
| IP Address       | 10.0.5.150 |
| RFC 1413 Identity | -             |
| User ID          | -              |
| Timestamp        | [28/Oct/2021:10:42:06 -0400] |
| Request Line     | “GET / HTTP/1.1” |
| Status Code      | 200            |
| Size             | 153            |
| Referrer         | "-"            |
| User Agent ID    |  “Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.54 Safari/537.36” | 

Unsuccessful:
| _*Field Name*_  | _*Field Value*_ |
| ---------------- | -------------- |
| IP Address       | 10.0.5.150 |
| RFC 1413 Identity | -             |
| User ID          | -              |
| Timestamp        | [28/Oct/2021:10:42:18 -0400] |
| Request Line     |  “GET /doesnotexist.html HTTP/1.1” |
| Status Code      | 404            |
| Size             | 215            |
| Referrer         | "-"            |
| User Agent ID    |  “Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.54 Safari/537.36” |