Manage your Floating IPs with this API.

## List ranges
**Return:** [`*FloatingIpRanges`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/floating_ip.go#L24), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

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

## Get a range
**Return:** [`*FloatingIpRange`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/floating_ip.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name      | Type      | Required |
|-----------|-----------|----------|
| `rangeId` | `string`  | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/floatingips_v2.html#operation/get/ranges/{rangeId}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/FloatingIpApi"

func example1() {
    lswFloatingIpApi := FloatingIpApi{}
    result, err := lswFloatingIpApi.GetRange("10.0.0.0_29")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List range definitions
**Return:** [`*FloatingIpDefinitions`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/floating_ip.go#L43), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type | Required |
|--------|------|----------|
| `rangeId` | `string`  | `true`   |
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |
| `type` | `string`  | `false`    |
| `location`  | `string`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/floatingips_v2.html#operation/get/ranges/{rangeId}/floatingIpDefinitions
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/FloatingIpApi"

func example1() {
    lswFloatingIpApi := FloatingIpApi{}
    result, err := lswFloatingIpApi.ListRangeDefinitions("10.0.0.0_29")
    if err == nil {
        fmt.Println(result.Ranges, result.Metadata)
    }
}

func example2() {
    lswFloatingIpApi := FloatingIpApi{}
    offset, limit := 1, 20
    result, err := lswFloatingIpApi.ListRangeDefinitions("10.0.0.0_29", offset, limit)
    if err == nil {
        fmt.Println(result.Ranges, result.Metadata)
    }
}
```

## Get a range definition
**Return:** [`*FloatingIpDefinition`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/floating_ip.go#L29), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name      | Type      | Required |
|-----------|-----------|----------|
| `rangeId` | `string`  | `true`   |
| `floatingIpDefinitionId ` | `string`  | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/floatingips_v2.html#operation/get/ranges/{rangeId}/floatingIpDefinitions/{floatingIpDefinitionId}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/FloatingIpApi"

func example1() {
    lswFloatingIpApi := FloatingIpApi{}
    result, err := lswFloatingIpApi.GetRangeDefinition("10.0.0.0_29", "88.17.34.108_32")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Create a range definition
**Return:** [`*FloatingIpDefinition`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/floating_ip.go#L29), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name          | Type      | Required |
|---------------|-----------|----------|
| `rangeId`     | `string`  | `true`   |
| `floatingIp ` | `string`  | `true`   |
| `anchorIp `   | `string`  | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/floatingips_v2.html#operation/post/ranges/{rangeId}/floatingIpDefinitions
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/FloatingIpApi"

func example1() {
    lswFloatingIpApi := FloatingIpApi{}
    result, err := lswFloatingIpApi.CreateRangeDefinition("10.0.0.0_29", "88.17.0.5/32", "95.10.126.1")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a range definition
**Return:** [`*FloatingIpDefinition`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/floating_ip.go#L29), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name          | Type      | Required |
|---------------|-----------|----------|
| `rangeId`     | `string`  | `true`   |
| `floatingIpDefinitionId ` | `string`  | `true`   |
| `anchorIp `   | `string`  | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/floatingips_v2.html#operation/put/ranges/{rangeId}/floatingIpDefinitions/{floatingIpDefinitionId}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/FloatingIpApi"

func example1() {
    lswFloatingIpApi := FloatingIpApi{}
    result, err := lswFloatingIpApi.UpdateRangeDefinition("10.0.0.0_29", "88.17.34.108_32", "95.10.126.1")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Remove a range definition
**Return:** [`*FloatingIpDefinition`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/floating_ip.go#L29), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name          | Type      | Required |
|---------------|-----------|----------|
| `rangeId`     | `string`  | `true`   |
| `floatingIpDefinitionId ` | `string`  | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/floatingips_v2.html#operation/delete/ranges/{rangeId}/floatingIpDefinitions/{floatingIpDefinitionId}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/FloatingIpApi"

func example1() {
    lswFloatingIpApi := FloatingIpApi{}
    result, err := lswFloatingIpApi.RemoveRangeDefinition("10.0.0.0_29", "88.17.34.108_32")
    if err == nil {
        fmt.Println(result)
    }
}
```