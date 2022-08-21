Get information about your assigned IPs and manage them.

## List Ips

**Return:** [`*Ips`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type                    | Required |
|--------|-------------------------|----------|
| [`params`](https://developer.leaseweb.com/api-docs/ips_v2.html#operation/get/ips) | `map[string]interface{}`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/ips_v2.html#operation/get/ips
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/IpManagementApi"

func example1() {
    lswIpManagementApi := IpManagementApi{}
    result, err := lswIpManagementApi.ListIps()
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}

func example2() {
    lswIpManagementApi := IpManagementApi{}
    params := map[string]interface{}{"limit": 10, "offset": 1}
    result, err := lswIpManagementApi.ListIps(params)
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}
```

## Get an Ip

**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type   | Required |
|--------|--------|----------|
| `ip`     | `string` | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/ips_v2.html#operation/get/ips/{ip}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/IpManagementApi"

func example1() {
    lswIpManagementApi := IpManagementApi{}
    result, err := lswIpManagementApi.GetIp("192.0.2.1")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update an Ip

**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name          | Type   | Required |
|---------------|--------|----------|
| `ip`            | `string` | `true`     |
| `reverseLookup` | `string` | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/ips_v2.html#operation/put/ips/{ip}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/IpManagementApi"

func example1() {
    lswIpManagementApi := IpManagementApi{}
    result, err := lswIpManagementApi.UpdateIp("192.0.2.1", "mydomain1.example.com")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Null route an Ip

**Return:** [`*NullRoute`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L75), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type              | Required |
|--------|-------------------|----------|
| `ip`     | `string`            | `true`     |
| `params` | `map[string]string` | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/ips_v2.html#operation/post/ips/{ip}/nullRoute
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/IpManagementApi"

func example1() {
    lswIpManagementApi := IpManagementApi{}
    result, err := lswIpManagementApi.NullRouteIp("192.0.2.1")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswIpManagementApi := IpManagementApi{}
    params := map[string]string{"comment":"this is a comment"}
    result, err := lswIpManagementApi.NullRouteIp("192.0.2.1", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Remove a null route

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type              | Required |
|--------|-------------------|----------|
| `ip`     | `string`            | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/ips_v2.html#operation/delete/ips/{ip}/nullRoute
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/IpManagementApi"

func example1() {
    lswIpManagementApi := IpManagementApi{}
    err := lswIpManagementApi.RemoveNullRouteIp("192.0.2.1")
    if err != nil {
        fmt.Println(err)
    }
}
```

## List null route history

**Return:** [`*NullRoutes`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L70), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type                    | Required |
|--------|-------------------------|----------|
| [`params`](https://developer.leaseweb.com/api-docs/ips_v2.html#operation/get/nullRoutes) | `map[string]interface{}`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/ips_v2.html#operation/get/nullRoutes
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/IpManagementApi"

func example1() {
    lswIpManagementApi := IpManagementApi{}
    result, err := lswIpManagementApi.ListNullRouteHistory()
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}

func example2() {
    lswIpManagementApi := IpManagementApi{}
    params := map[string]interface{}{"limit": 10, "offset": 1}
    result, err := lswIpManagementApi.ListNullRouteHistory(params)
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}
```

## Get null route history

**Return:** [`*NullRoute`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L75), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type    | Required |
|--------|---------|----------|
| `id`     | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/ips_v2.html#operation/get/nullRoutes/{id}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/IpManagementApi"

func example1() {
    lswIpManagementApi := IpManagementApi{}
    result, err := lswIpManagementApi.GetNullRouteHistory("12345678")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update null route history

**Return:** [`*NullRoute`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L75), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type              | Required |
|--------|-------------------|----------|
| `id`     | `string`            | `true`     |
| [`params`](https://developer.leaseweb.com/api-docs/ips_v2.html#operation/put/nullRoutes/{id}) | `map[string]string` | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/ips_v2.html#operation/put/nullRoutes/{id}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/IpManagementApi"

func example1() {
    lswIpManagementApi := IpManagementApi{}
    result, err := lswIpManagementApi.UpdateNullRouteIp("12345678")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswIpManagementApi := IpManagementApi{}
    params := map[string]string{"comment": "this is a comment"}
    result, err := lswIpManagementApi.UpdateNullRouteIp("12345678", params)
    if err == nil {
        fmt.Println(result)
    }
}
```
