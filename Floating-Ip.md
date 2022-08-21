Manage your Floating IPs with this API.

## List Ranges
**Return:** [`FloatingIpRanges`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/floating_ip.go#L24), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type | Required |
|--------|------|----------|
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |
| `type` | `string`  | `false`    |
| `location`  | `string`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/floatingips_v2.html#operation/get/ranges
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/FloatingIpApi"

func example1() {
    lswFloatingIpApi := FloatingIpApi{}
    result, err := lswFloatingIpApi.ListRanges()
    if err == nil {
        fmt.Println(result.Ranges, result.Metadata)
    }
}

func example2() {
    lswFloatingIpApi := FloatingIpApi{}
    offset, limit := 1, 20
    result, err := lswFloatingIpApi.ListRanges(offset, limit)
    if err == nil {
        fmt.Println(result.Ranges, result.Metadata)
    }
}
```