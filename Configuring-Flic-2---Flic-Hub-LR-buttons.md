To configure a Flic 2, add an Internet Request with the following values for each event:

* URL: `http://<homebridge>:<port>/uri`
* Method: `POST`
* Content Type: `application/x-www-form-encoded`
* Body: `event=click` (Or `double-click` or `hold`)
