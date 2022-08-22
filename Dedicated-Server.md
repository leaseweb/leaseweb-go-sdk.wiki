Fully manage your dedicated servers.

## List servers
**Return:** [`*DedicatedServers`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |
| `ip `                      | `string`   | `false`    |
| `macAddress`               | `string`   | `false`    |
| `site`                     | `string`   | `false`    |
| `privateRackId`            | `string`   | `false`    |
| `privateNetworkCapable`    | `string`   | `false`    |
| `privateNetworkEnabled`    | `string`   | `false`    |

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

## Get a server
**Return:** [`*DedicatedServer`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.Get("12345")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a server
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `payload`                  | `map[string]interface{}`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]interface{}{"reference": "database-server"}
    err := lswDedicatedServerApi.Update("12345", params)
    if err == nil {
        fmt.Println("Done!")
    }
}
```


## Get hardware information
**Return:** [`*DedicatedServerHardware`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L68), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `payload`                  | `map[string]interface{}`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-hardwareinfo
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetHardwareInformation("12345")
    if err == nil {
        fmt.Println(result)
    }
}
```