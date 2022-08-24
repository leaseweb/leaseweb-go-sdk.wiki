Manage your dedicated racks with this API.


## List dedicated racks
**Return:** [`*DedicatedRacks`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_rack.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |
| `privateNetworkCapable`    | `string`   | `false`    |
| `privateNetworkEnabled`    | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.List()
    if err == nil {
        fmt.Println(result.PrivateRacks, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.DedicatedRackApi{}.List(offset, limit)
    if err == nil {
        fmt.Println(result.PrivateRacks, result.Metadata)
    }
}
```

## Get a dedicated rack
**Return:** [`*DedicatedRack`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_rack.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.Get("private rack id")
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
| `privateRackId`            | `string`   | `true`     |
| `reference`                | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/put/privateRacks/{privateRackId}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedRackApi{}.Update("12345", "database-server")
    if err == nil {
        fmt.Println("Done!")
    }
}
```