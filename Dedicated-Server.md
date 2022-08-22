Fully manage your dedicated servers.

## List ranges
**Return:** [`*DedicatedServers`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-list), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name               | Type       | Required   |
|--------------------|------------|------------|
| `offset`           | `int`      | `false`    |
| `limit`            | `int`      | `false`    |
| `ip `              | `string`   | `false`    |
| `macAddress `      | `string`   | `false`    |
| `macAddress `      | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.List()
    if err == nil {
        fmt.Println(result.Servers, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.List(offset, limit)
    if err == nil {
        fmt.Println(result.Servers, result.Metadata)
    }
}
```