## Get indicator
Get array of count-date pairs for indicator from Quandl, based on Quandl code.
```
[GET] http://shinigami.ijs.si:8181/api/indicator/<indicator>/<code>
```
* example:
`http://shinigami.ijs.si:8181/api/indicator/PRAGUESE/PX`
* output:
`[{"count": 962.86000000000001, "date": "2013-03-31"}, {"count": 968.01999999999998, "date": "2013-04-30"
}, {"count": 957.86000000000001, "date": "2013-05-31"}, {"count": 878.26999999999998, "date": "2013-06-30"
}, {"count": 919.40999999999997, "date": "2013-07-31"}, {"count": 945.21000000000004, "date": "2013-08-31"
}, {"count": 957.62, "date": "2013-09-30"}, {"count": 1015.12, "date": "2013-10-31"}, {"count": 1032
.26, "date": "2013-11-30"}, {"count": 989.03999999999996, "date": "2013-12-31"}, {"count": 990.61000000000001
, "date": "2014-01-31"}, {"count": 1015.11, "date": "2014-02-28"}, {"count": 1006.45, "date": "2014-03-31"
}, {"count": 1010.3099999999999, "date": "2014-04-30"}, {"count": 1027.22, "date": "2014-05-31"}, {"count"
: 1009.24, "date": "2014-06-30"}, {"count": 956.72000000000003, "date": "2014-07-31"}, {"count": 980
.00999999999999, "date": "2014-08-31"}, {"count": 991.39999999999998, "date": "2014-09-30"}, {"count"
: 981.42999999999995, "date": "2014-10-31"}, {"count": 1007.17, "date": "2014-11-30"}, {"count": 946
.71000000000004, "date": "2014-12-31"}, {"count": 955.77999999999997, "date": "2015-01-31"}, {"count"
: 1022.75, "date": "2015-02-28"}, {"count": 1033.6600000000001, "date": "2015-03-31"}, {"count": 1026
.01, "date": "2015-04-30"}, {"count": 1021.8099999999999, "date": "2015-05-31"}, {"count": 981.47000000000003
, "date": "2015-06-30"}, {"count": 1031.47, "date": "2015-07-31"}, {"count": 1024.05, "date": "2015-08-31"
}, {"count": 971.10000000000002, "date": "2015-09-30"}, {"count": 983.13999999999999, "date": "2015-10-31"
}, {"count": 974.39999999999998, "date": "2015-11-30"}, {"count": 956.33000000000004, "date": "2015-12-31"
}, {"count": 909.42999999999995, "date": "2016-01-31"}]`

## ARIMA

Get ARIMA forward chaining prediction. Input indicator, p, d, q and duration parameters.
``` 
[POST] http://shinigami.ijs.si:8181/api/arima {"data":<list of count-date pairs>, "p":1, "d":0, "q":0, "duration":24}
```
* Example input data:
``` 
{"data":[{"count":962.86,"date":"2013-03-31"},{"count":968.02,"date":"2013-04-30"},{"count":957.86,"date"
:"2013-05-31"},{"count":878.27,"date":"2013-06-30"},{"count":919.41,"date":"2013-07-31"},{"count":945
.21,"date":"2013-08-31"},{"count":957.62,"date":"2013-09-30"},{"count":1015.12,"date":"2013-10-31"},
{"count":1032.26,"date":"2013-11-30"},{"count":989.04,"date":"2013-12-31"},{"count":990.61,"date":"2014-01-31"
},{"count":1015.11,"date":"2014-02-28"},{"count":1006.45,"date":"2014-03-31"},{"count":1010.31,"date"
:"2014-04-30"},{"count":1027.22,"date":"2014-05-31"},{"count":1009.24,"date":"2014-06-30"},{"count":956
.72,"date":"2014-07-31"},{"count":980.01,"date":"2014-08-31"},{"count":991.4,"date":"2014-09-30"},{"count"
:981.43,"date":"2014-10-31"},{"count":1007.17,"date":"2014-11-30"},{"count":946.71,"date":"2014-12-31"
},{"count":955.78,"date":"2015-01-31"},{"count":1022.75,"date":"2015-02-28"},{"count":1033.66,"date"
:"2015-03-31"},{"count":1026.01,"date":"2015-04-30"},{"count":1021.81,"date":"2015-05-31"},{"count":981
.47,"date":"2015-06-30"},{"count":1031.47,"date":"2015-07-31"},{"count":1024.05,"date":"2015-08-31"}
,{"count":971.1,"date":"2015-09-30"},{"count":983.14,"date":"2015-10-31"},{"count":974.4,"date":"2015-11-30"
},{"count":956.33,"date":"2015-12-31"},{"count":909.43,"date":"2016-01-31"}],"p":1,"d":0,"q":0,"duration"
:24}
```
* Output:
```
{"input": [{"count": 962.86000000000001, "date": "2013-03-31", "i": 0}, {"count": 968.01999999999998
, "date": "2013-04-30", "i": 1}, {"count": 957.86000000000001, "date": "2013-05-31", "i": 2}, {"count"
: 878.26999999999998, "date": "2013-06-30", "i": 3}, {"count": 919.40999999999997, "date": "2013-07-31"
, "i": 4}, {"count": 945.21000000000004, "date": "2013-08-31", "i": 5}, {"count": 957.62, "date": "2013-09-30"
, "i": 6}, {"count": 1015.12, "date": "2013-10-31", "i": 7}, {"count": 1032.26, "date": "2013-11-30"
, "i": 8}, {"count": 989.03999999999996, "date": "2013-12-31", "i": 9}, {"count": 990.61000000000001
, "date": "2014-01-31", "i": 10}, {"count": 1015.11, "date": "2014-02-28", "i": 11}, {"count": 1006.45
, "date": "2014-03-31", "i": 12}, {"count": 1010.3099999999999, "date": "2014-04-30", "i": 13}, {"count"
: 1027.22, "date": "2014-05-31", "i": 14}, {"count": 1009.24, "date": "2014-06-30", "i": 15}, {"count"
: 956.72000000000003, "date": "2014-07-31", "i": 16}, {"count": 980.00999999999999, "date": "2014-08-31"
, "i": 17}, {"count": 991.39999999999998, "date": "2014-09-30", "i": 18}, {"count": 981.42999999999995
, "date": "2014-10-31", "i": 19}, {"count": 1007.17, "date": "2014-11-30", "i": 20}, {"count": 946.71000000000004
, "date": "2014-12-31", "i": 21}, {"count": 955.77999999999997, "date": "2015-01-31", "i": 22}, {"count"
: 1022.75, "date": "2015-02-28", "i": 23}, {"count": 1033.6600000000001, "date": "2015-03-31", "i": 24
}, {"count": 1026.01, "date": "2015-04-30", "i": 25}, {"count": 1021.8099999999999, "date": "2015-05-31"
, "i": 26}, {"count": 981.47000000000003, "date": "2015-06-30", "i": 27}, {"count": 1031.47, "date":
 "2015-07-31", "i": 28}, {"count": 1024.05, "date": "2015-08-31", "i": 29}, {"count": 971.10000000000002
, "date": "2015-09-30", "i": 30}, {"count": 983.13999999999999, "date": "2015-10-31", "i": 31}, {"count"
: 974.39999999999998, "date": "2015-11-30", "i": 32}, {"count": 956.33000000000004, "date": "2015-12-31"
, "i": 33}, {"count": 909.42999999999995, "date": "2016-01-31", "i": 34}], "validation": {"MSE": 895
.60938660467491, "RSS": 21494.625278512198, "NRMSD": 0.24089779959829424, "R2": 0.1057898583662068, "RMSE"
: 29.926733644096124}, "prediction": [{"count": 980.41249023114574, "date": "2014-02-28"}, {"count":
 998.36572341545991, "date": "2014-03-31"}, {"count": 994.30029337013639, "date": "2014-04-30"}, {"count"
: 998.43601757478768, "date": "2014-05-31"}, {"count": 1012.5988539023263, "date": "2014-06-30"}, {"count"
: 1000.1794033961306, "date": "2014-07-31"}, {"count": 963.73420624264531, "date": "2014-08-31"}, {"count"
: 979.17316254826915, "date": "2014-09-30"}, {"count": 986.79884069234845, "date": "2014-10-31"}, {"count"
: 980.37350565753741, "date": "2014-11-30"}, {"count": 997.47905768932048, "date": "2014-12-31"}, {"count"
: 959.42921384737224, "date": "2015-01-31"}, {"count": 964.40105148543171, "date": "2015-02-28"}, {"count"
: 1003.5599210728287, "date": "2015-03-31"}, {"count": 1012.438787331934, "date": "2015-04-30"}, {"count"
: 1009.3443808241345, "date": "2015-05-31"}, {"count": 1007.7824127026075, "date": "2015-06-30"}, {"count"
: 982.58556889240776, "date": "2015-07-31"}, {"count": 1012.9590108748077, "date": "2015-08-31"}, {"count"
: 1009.4623946941197, "date": "2015-09-30"}, {"count": 977.74215685312402, "date": "2015-10-31"}, {"count"
: 984.60563223446059, "date": "2015-11-30"}, {"count": 979.44800260887678, "date": "2015-12-31"}, {"count"
: 968.53840278333359, "date": "2016-01-31"}]}
```
## Nowcast
Nowcast values using specified indicator time series and additional timeseries data data.
Input parameters:
* `indicator (json array)` - main timeseries that is being nowcasted. E.g. `"[{count":1022.75,"date":"2015-02-28"},{"count":1033.66,"date":"2015-03-31"},{"count":1026.01,"date":"2015-04-30"}]`
* `er (json array of arrays)` - additional timeseries. E.g. `[{"count"
:957.86,"date":"2013-05-31"}...],[{"count":878.27,"date":"2013-06-30"},{"count":876.20,"date":"2013-07-30}]]"`
* `model (str)` - model to be used for nowcasting. Poisible values are: "SVM", "RF" and "NB".
* `d (int)` - perform nowcasting for last d timepoints. The parameter is optional, if it is not send or if it is equal to 0, the whole timeseries will be used for nowcasting.
* `f (json object)` - features to be used from indicator (main) timeseries:
 * `win (int)` - size of the moving time window, or number of previous data points used as features 
 * `min (true|false)` - minimum value in the sliding window
 * `max (true|false)` - maximum value in the sliding window
 * `avg (true|false)` - mean value in the sliding window (simple moving average)
* `fs (json object)` - features to be used from the additional new/social media timeseries:
 * `win (int)` - size of the moving time window, or number of previous data points used as features 
 * `min (true|false)` - minimum value in the sliding window
 * `max (true|false)` - maximum value in the sliding window
 * `avg (true|false)` - mean value in the sliding window (simple moving average)
* `rel_diff (int)` - number of differences between last and values before last. E.g. for rel_diff = 2, we get two features: f1 = (t-1) - (t-2); and f2 = (t-1) - (t-3). This value should be less than `win`.
* `consec_diff (int)` - number of consecutive differences between previous values. E.g. for consec_diff = 2, we get two features: f1 = (t-1) - (t-2); and f2 = (t-2) - (t-3). This value should be less than `win`.
{"er": list of date-count pairs list, "indicator": list of count-date pairs, "model":RF or SVM, "d":window_size}.
```
[POST] http://shinigami.ijs.si:8181/api/nc
```
* Example input:
```
{"model":"SVM","er":[[{"count":0.030179111801750223,"date":"2013-12-31"},{"count":0.5380442190779968
,"date":"2014-01-31"},{"count":0.5941359286824242,"date":"2014-02-28"},{"count":0.8452604890815408,"date"
:"2014-03-31"},{"count":0.19497832665412612,"date":"2014-04-30"},{"count":0.0306153049262561,"date":"2014-05-31"
},{"count":0.09438128731495869,"date":"2014-06-30"},{"count":0,"date":"2014-07-31"},{"count":0.23082794907445273
,"date":"2014-08-31"},{"count":0.8131866633952183,"date":"2014-09-30"},{"count":0.86547531419536,"date"
:"2014-10-31"},{"count":0.6128513399307544,"date":"2014-11-30"},{"count":0.8431749407049971,"date":"2014-12-31"
},{"count":0.498432430958807,"date":"2015-01-31"},{"count":0.5143671110384123,"date":"2015-02-28"},{"count"
:0.5153621766036913,"date":"2015-03-31"},{"count":0.4699708295847987,"date":"2015-04-30"},{"count":0
.29577983152040566,"date":"2015-05-31"},{"count":0.21198985850985524,"date":"2015-06-30"},{"count":0
.2902592622883782,"date":"2015-07-31"},{"count":0.10842125350999154,"date":"2015-08-31"},{"count":0.6410266895668058
,"date":"2015-09-30"},{"count":0.734794580300428,"date":"2015-10-31"},{"count":0.5388893432567269,"date"
:"2015-11-30"},{"count":0.7189553174668084,"date":"2015-12-31"},{"count":0.9370655107548868,"date":"2016-01-31"
},{"count":1,"date":"2016-02-29"},{"count":0.9763910471361196,"date":"2016-03-31"}]],"indicator":[{"count"
:957.86,"date":"2013-05-31"},{"count":878.27,"date":"2013-06-30"},{"count":919.41,"date":"2013-07-31"
},{"count":945.21,"date":"2013-08-31"},{"count":957.62,"date":"2013-09-30"},{"count":1015.12,"date":"2013-10-31"
},{"count":1032.26,"date":"2013-11-30"},{"count":989.04,"date":"2013-12-31"},{"count":990.61,"date":"2014-01-31"
},{"count":1015.11,"date":"2014-02-28"},{"count":1006.45,"date":"2014-03-31"},{"count":1010.31,"date"
:"2014-04-30"},{"count":1027.22,"date":"2014-05-31"},{"count":1009.24,"date":"2014-06-30"},{"count":956
.72,"date":"2014-07-31"},{"count":980.01,"date":"2014-08-31"},{"count":991.4,"date":"2014-09-30"},{"count"
:981.43,"date":"2014-10-31"},{"count":1007.17,"date":"2014-11-30"},{"count":946.71,"date":"2014-12-31"
},{"count":955.78,"date":"2015-01-31"},{"count":1022.75,"date":"2015-02-28"},{"count":1033.66,"date"
:"2015-03-31"},{"count":1026.01,"date":"2015-04-30"},{"count":1021.81,"date":"2015-05-31"},{"count":981
.47,"date":"2015-06-30"},{"count":1031.47,"date":"2015-07-31"},{"count":1024.05,"date":"2015-08-31"}
,{"count":971.1,"date":"2015-09-30"},{"count":983.14,"date":"2015-10-31"},{"count":974.4,"date":"2015-11-30"
},{"count":956.33,"date":"2015-12-31"},{"count":921.07,"date":"2016-01-31"},{"count":857.61,"date":"2016-02-29"
},{"count":888.93,"date":"2016-03-31"}],"d":"24","f":{"win":4,"max":false,"min":false,"avg":false,"rel_diff"
:0,"consec_diff":0},"fs":{"win":4,"max":false,"min":false,"avg":false,"rel_diff":0,"consec_diff":0}}
```
* Output:
```
{"validation": {"MSE": 1377.2083739130433, "RSS": 31675.792599999997, "NRMSD": 0.21079669523668554, "R2"
: 0.32284825080680968, "RMSE": 37.1107581964185}, "prediction": [{"count": 1010.3099999999999, "date"
: "2014-04-30"}, {"count": 1027.22, "date": "2014-05-31"}, {"count": 1009.24, "date": "2014-06-30"},
 {"count": 956.72000000000003, "date": "2014-07-31"}, {"count": 1006.45, "date": "2014-08-31"}, {"count"
: 1006.45, "date": "2014-09-30"}, {"count": 1010.3099999999999, "date": "2014-10-31"}, {"count": 1010
.3099999999999, "date": "2014-11-30"}, {"count": 980.00999999999999, "date": "2014-12-31"}, {"count"
: 991.39999999999998, "date": "2015-01-31"}, {"count": 981.42999999999995, "date": "2015-02-28"}, {"count"
: 1010.3099999999999, "date": "2015-03-31"}, {"count": 1027.22, "date": "2015-04-30"}, {"count": 956
.72000000000003, "date": "2015-05-31"}, {"count": 980.00999999999999, "date": "2015-06-30"}, {"count"
: 1009.24, "date": "2015-07-31"}, {"count": 1009.24, "date": "2015-08-31"}, {"count": 980.00999999999999
, "date": "2015-09-30"}, {"count": 991.39999999999998, "date": "2015-10-31"}, {"count": 981.42999999999995
, "date": "2015-11-30"}, {"count": 1007.17, "date": "2015-12-31"}, {"count": 921.07000000000005, "date"
: "2016-01-31"}, {"count": 857.61000000000001, "date": "2016-02-29"}]}
```