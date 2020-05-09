## Welcome to the AviationReportDecoder wiki!

The aim of this project is to give the user an easy way to access aviation report information.

Currently AviationReportDecoder supports the following report types.
1. Metar
2. Taf

I don't really care much for an interesting home page so I'll just jump into it.

Decoding a report is very simple.

First, make sure your including the project in your composer, and using the object.

`using ReportDecoder\ReportDecoder;`

Second, initiate the Decoder object.

`$report_decoder = new ReportDecoder();`

Finally, call your report types respective decoder function with the report.

`$decoded_report = $report_decoder->getDecodedMetar($raw_report);`

The `getDecodedMetar` function will return a `DecodedMetar` object containing the relevant information.

`DecodedMetar` extends a `DecodedReport` class which contains the following functions available to all decoded report types.

```
/*
 * Returns an array of all of the reports chunks
 * in the following format
 *
 * array(
 *     'text' => 'The raw chunk text',
 *     'tip' => 'User friendly explanation of the report chunk'
 * );
 *
 * @return Array[]
 */
public function getReportChunks();

/*
 * Gets if the decoder threw any exceptions
 *
 * @return Boolean
 */
public function isValid();

/*
 * Gets the raw report
 *
 * @return String
 */
public function getRawReport();

/*
 * Gets the report type
 * e.x. metar
 *
 * @return String
 */
public function getType();
```

There is a unique report for each report type.
// TODO