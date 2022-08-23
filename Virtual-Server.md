Control your virtual servers with the Virtual Servers API.

## List virtual servers
**Return:** [`*VirtualServers`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/virtual_server.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type   | Required   |
|----------|--------|------------|
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/get/virtualServers
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.ListVirtualServers()
    if err == nil {
        fmt.Println(result.VirtualServers, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.VirtualServerApi{}.ListVirtualServers(offset, limit)
    if err == nil {
        fmt.Println(result.VirtualServers, result.Metadata)
    }
}
```

## Get a virtual server
**Return:** [`*VirtualServer`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/virtual_server.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name               | Type      | Required   |
|--------------------|-----------|------------|
| `virtualServerId ` | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/get/virtualServers/{id}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.GetVirtualServer("virtual server id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a virtual server
**Return:** [`*VirtualServer`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/virtual_server.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name               | Type      | Required   |
|--------------------|-----------|------------|
| `virtualServerId ` | `string`  | `true`     |
| `reference `       | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/put/virtualServers/{id}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.UpdateVirtualServer("virtual server id", "new reference")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Power on
**Return:** [`*VirtualServerResult`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/virtual_server.go#L41), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name               | Type      | Required   |
|--------------------|-----------|------------|
| `virtualServerId ` | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/post/virtualServers/{id}/powerOn
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.PowerOn("virtual server id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Power off
**Return:** [`*VirtualServerResult`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/virtual_server.go#L41), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name               | Type      | Required   |
|--------------------|-----------|------------|
| `virtualServerId ` | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/post/virtualServers/{id}/powerOff
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.PowerOff("virtual server id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Reboot
**Return:** [`*VirtualServerResult`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/virtual_server.go#L41), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name               | Type      | Required   |
|--------------------|-----------|------------|
| `virtualServerId ` | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/post/virtualServers/{id}/reboot
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.Reboot("virtual server id")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Reinstall
**Return:** [`*VirtualServerResult`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/virtual_server.go#L41), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type      | Required   |
|---------------------|-----------|------------|
| `virtualServerId`   | `string`  | `true`     |
| `operatingSystemId` | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/post/virtualServers/{id}/reinstall
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.Reinstall("virtual server id", "operating system id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List credentials

**Return:** [`*Credentials`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L3), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name               | Type     | Required |
|--------------------|----------|----------|
| `virtualServerId ` | `string` | `true`   |
| `credentialType`   | `string` | `true`   |
| `offset`           | `int`    | `false`  |
| `limit`            | `int`    | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/get/virtualServers/{id}/credentials/{credentialType}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.ListCredentials("virtual server id", "credential type")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.VirtualServerApi{}.ListCredentials("virtual server id", "credential type", offset, limit)
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}
```


## Get a credential

**Return:** [`*Credential`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L8), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name               | Type     | Required |
|--------------------|----------|----------|
| `virtualServerId ` | `string` | `true`   |
| `username`         | `string` | `true`   |
| `credentialType`   | `string` | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/get/virtualServers/{id}/credentials/{credentialType}/{username}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.GetCredential("virtual server id", "username", "credential type")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get data traffic metrics

**Return:** [`*DataTrafficMetricsV2`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L108), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `virtualServerId `| `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/get/virtualServers/{id}/metrics/datatraffic
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.GetDataTrafficMetrics("virtual server id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    result, err := LSW.VirtualServerApi{}.GetDataTrafficMetrics("virtual server id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List templates
**Return:** [`*Templates`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/virtual_server.go#L48), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type   | Required   |
|----------|--------|------------|
| `virtualServerId `| `string`   | `true` |
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/virtualservers_v2.html#operation/get-virtualServers-virtualServerId-templates
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.VirtualServerApi{}.ListTemplates("virtual server id")
    if err == nil {
        fmt.Println(result.Templates, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.VirtualServerApi{}.ListTemplates("virtual server id", offset, limit)
    if err == nil {
        fmt.Println(result.Templates, result.Metadata)
    }
}
```
