updatePortf() and .updatePosPL(): Interval calculation
------------------------------------------------------

The function endpoints() uses the beginning of each symbol market data. 

So, "time zero" for endpoints is always linked to the beginning of the available price time series; therefore, "endpoints" may be different for the same study depending on the loaded price data.

On one hand, this is a good approach as it relieves the user of the burden to keep an extra variable for the beginning of the time series across other functions of the QS framework.

On the other hand, one has to keep in mind another consequence: multi-instrument portfolios may have endpoints occurring on different timestamps before the first large gap in the data that is larger than the "interval" argument of updatePortf(). Then the timestamps of portfolio's instruments might get back in sync (provided they do in fact have enough overlapping market data).
