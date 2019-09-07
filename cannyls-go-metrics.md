## How to get the performance metrics?

Package ```github.com/thesues/cannyls-go/metrics``` exports PrometheusHandler which serves prometheus endpoints

you can register it into any golang http framework.

For example in cmd/readup/main.go

import metrics and http framework(gin)
```golang
import (
  x "github.com/thesues/cannyls-go/metrics"
  "github.com/gin-gonic/gin"
)
```

Register PrometheusHandler to endpoint "/metrics"

```
//body
r := gin.Default()
r.GET("/metrics", func(c *gin.Context) {
                x.PrometheusHandler.ServeHTTP(c.Writer, c.Request)
})
```



### journalRegionMetric

* JournalSync : how many times does the SYNC happen,  type: Counter
* GcQueueSize : journal's GC queue size, type: Gauge
* Records in journal,  type:Gauge
* JournalUsage, type:Gauge



### DataRegionMetric


## How to add a new metric?
### Define package level opencensus variables

Example:
```
type journalRegionMetric struct {
        Syncs        *stats.Int64Measure `aggr:"Counter"`
        GcQueueSize  *stats.Int64Measure `aggr:"LastValue"`
        RecordCounts *stats.Int64Measure `aggr:"Sum"`
        Capacity     *stats.Int64Measure `aggr:"LastValue""`
}
```

In opencensus, we have to declare view.View for each measurement. I have a helper function ```createAppendViews```
to convert all measurement types to ```[]*view.View```

Golang tag above in the measurement struct will help the convert function to generate aggregation type.

### Record the metric value in code

Example in region.go:

```
ostats.Record(context.Background(), x.JournalRegionMetric.GcQueueSize.M(int64(journal.gcQueue.Len())))
```






