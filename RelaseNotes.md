# 2018-11-06
This release implements our four initial scores: Error, Absolute Error, Log score (single bin), and Log score (multi bin), with support for downloading as a CSV file (web app or API). In addition:

- Scoring is now at the forecast model level and not the project one.
- Added Target.is_date to flag date-related targets. Currently only non-date-related targets are used for scoring.
- Removed the CDCData.unit field from forecasts, moving that information to Target.unit. This saves space and is faster. Web app supports viewing and editing it.
- Changed CDCData.row_type to CDCData.is_point_row, which saves space and is faster.


# 2018-09-21
This release includes the following features:

- [Merge all CDC projects into one](https://github.com/reichlab/forecast-repository/issues/94)
- [Add ability to push new forecasts via API](https://github.com/reichlab/forecast-repository/issues/61)
- [Consider not storing bin rows with zero values](https://github.com/reichlab/forecast-repository/issues/84)
- Updated d3-foresight.min.js to 0.9.10, which demarks timezeros and data version dates - issue 
  [here](https://github.com/reichlab/d3-foresight/issues/57)
- Updated truth values for Impetus project for new timezero and target definitions. This required
  `validate_forecast_data()` now only validates bin subsets (some forecasts do not generate bins with values of zero).

## Details re: [Add ability to push new forecasts via API](https://github.com/reichlab/forecast-repository/issues/61)
There's a lot here. Please see the file 
[zoltar-api-demo.py](https://github.com/reichlab/forecast-repository/blob/master/utils/zoltar-api-demo.py) for example
calls from a Python app. But basically the user:

- Get a token by passing a Zoltar account's username and password (we use [JWT](https://jwt.io/) for authentication/
  authorization).
- Get the model id that you want to upload a forecast to.
- Upload a forecast `*.cdc.csv` file to that model's. This returns a serialized 
  [UploadFileJob](https://github.com/reichlab/forecast-repository/blob/master/forecast_app/models/upload_file_job.py)
  object.
- Poll the UploadFileJob URI for status (PENDING, S3_FILE_UPLOADED, QUEUED, S3_FILE_DOWNLOADED, SUCCESS, FAILED).

The implementation works like this: When the app gets the POST of the uploaded file, it creates an UploadFileJob to
track the upload, uploads the file to Amazon S3 ()which is the intermediate storage we use for the message queue when it
runs), and the enqueues the appropriate job into the [RQ](http://python-rq.org/) message queue, passing it the
UploadFileJob's PK. When a queue worker dequeues the job, it accesses the UploadFileJob entry, downloads the S3 file,
and then loads it, validating, etc. It updates the UploadFileJob's status after each step. Finally, it deletes the S3
file when done.
