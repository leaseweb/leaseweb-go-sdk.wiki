Process your abuse reports with the Abuse API.

## List reports
**Return:** [`*AbuseReports`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/abuse.go#L45), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type     | Required |
|----------|----------|----------|
| `offset` | `int`    | `false`  |
| `limit`  | `int`    | `false`  |
| `status` | `string` | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/abuse_v1.html#tag/Abuse-reports
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/AbuseApi"

func example1() {
    lswAbuseApi := AbuseApi{}
    result, err := lswAbuseApi.ListAbuseReports()
    if err == nil {
        fmt.Println(result.AbuseReports, result.Metadata)
    }
}

func example2() {
    lswAbuseApi := AbuseApi{}
    offset, limit := 1, 20
    result, err := lswAbuseApi.ListAbuseReports(offset, limit)
    if err == nil {
        fmt.Println(result.AbuseReports, result.Metadata)
    }
}
```

## Get a report
**Return:** [`*AbuseReport`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/abuse.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name        | Type     | Required |
|-------------|----------|----------|
| `reportId`  | `string` | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/abuse_v1.html#operation/get/reports/{reportId}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/AbuseApi"

func example1() {
    lswAbuseApi := AbuseApi{}
    result, err := lswAbuseApi.GetAbuseReport("report id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List abuse report messages
**Return:** [`*AbuseMessages`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/abuse.go#L57), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type     | Required |
|----------|----------|----------|
| `reportId` | `string` | `true`  |
| `offset` | `int`    | `false`  |
| `limit`  | `int`    | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/abuse_v1.html#operation/get/reports/{reportId}/messages
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/AbuseApi"

func example1() {
    lswAbuseApi := AbuseApi{}
    result, err := lswAbuseApi.GetAbuseReportMessages("report id")
    if err == nil {
        fmt.Println(result.Messages, result.Metadata)
    }
}

func example2() {
    lswAbuseApi := AbuseApi{}
    offset, limit := 1, 20
    result, err := lswAbuseApi.GetAbuseReportMessages("report id", offset, limit)
    if err == nil {
        fmt.Println(result.Messages, result.Metadata)
    }
}
```

## Create an abuse report message
**Return:** `[]string`, [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name        | Type     | Required |
|-------------|----------|----------|
| `reportId`  | `string` | `true`   |
| `body`      | `string` | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/abuse_v1.html#operation/post/reports/{reportId}/messages
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/AbuseApi"

func example1() {
    lswAbuseApi := AbuseApi{}
    result, err := lswAbuseApi.CreateNewAbuseReportMessage("report id", "message body")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List of resolution options
**Return:** [`*Resolutions`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/abuse.go#L67), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name       | Type     | Required |
|------------|----------|----------|
| `reportId` | `string` | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/abuse_v1.html#operation/get/reports/{reportId}/resolutions
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/AbuseApi"

func example1() {
    lswAbuseApi := AbuseApi{}
    result, err := lswAbuseApi.ListResolutionOptions("report id")
    if err == nil {
        fmt.Println(result.Resolutions, result.Metadata)
    }
}
```

## Resolution abuse report
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name       | Type     | Required |
|------------|----------|----------|
| `reportId` | `string` | `true`   |
| `resolutions ` | `[]string` | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/abuse_v1.html#operation/post/reports/{reportId}/resolve
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/AbuseApi"

func example1() {
    lswAbuseApi := AbuseApi{}
    err := lswAbuseApi.ResolveAbuseReport("report id", [2]string{"CONTENT_REMOVED", "SUSPENDED"})
    if err == nil {
        fmt.Println("Done!")
    }
}
```