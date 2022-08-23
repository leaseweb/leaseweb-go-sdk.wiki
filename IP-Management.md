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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.IpManagementApi{}.ListIps()
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}

func example2() {
    params := map[string]interface{}{"limit": 10, "offset": 1}
    result, err := LSW.IpManagementApi{}.ListIps(params)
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.IpManagementApi{}.GetIp("192.0.2.1")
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.IpManagementApi{}.UpdateIp("192.0.2.1", "mydomain1.example.com")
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.IpManagementApi{}.NullRouteIp("192.0.2.1")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    params := map[string]string{"comment":"this is a comment"}
    result, err := LSW.IpManagementApi{}.NullRouteIp("192.0.2.1", params)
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.IpManagementApi{}.RemoveNullRouteIp("192.0.2.1")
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.IpManagementApi{}.ListNullRouteHistory()
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}

func example2() {
    params := map[string]interface{}{"limit": 10, "offset": 1}
    result, err := LSW.IpManagementApi{}.ListNullRouteHistory(params)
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.IpManagementApi{}.GetNullRouteHistory("12345678")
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.IpManagementApi{}.UpdateNullRouteIp("12345678")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    params := map[string]string{"comment": "this is a comment"}
    result, err := LSW.IpManagementApi{}.UpdateNullRouteIp("12345678", params)
    if err == nil {
        fmt.Println(result)
    }
}
```
