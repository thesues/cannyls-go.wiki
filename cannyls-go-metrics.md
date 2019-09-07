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

***

Browse http://localhost:8081/metrics, get something similar to this.

```
# HELP cannyls_go_GcQueueSize how many records have be put in gcqueue
# TYPE cannyls_go_GcQueueSize gauge
cannyls_go_GcQueueSize 434
# HELP cannyls_go_JournalSync how many time Journal syncs
# TYPE cannyls_go_JournalSync counter
cannyls_go_JournalSync 1
# HELP cannyls_go_JournalUsage The usage of JournalRegion, by bytes
# TYPE cannyls_go_JournalUsage gauge
cannyls_go_JournalUsage 8720
# HELP cannyls_go_Records_in_journal records put in the journal region since start
# TYPE cannyls_go_Records_in_journal counter
cannyls_go_Records_in_journal 436
```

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







***
