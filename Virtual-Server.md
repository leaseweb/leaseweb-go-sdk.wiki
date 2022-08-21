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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.ListVirtualServers()
    if err == nil {
        fmt.Println(result.VirtualServers, result.Metadata)
    }
}

func example2() {
    lswVirtualServerApi := VirtualServerApi{}
    offset, limit := 1, 20
    result, err := lswVirtualServerApi.ListVirtualServers(offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.GetVirtualServer("virtual server id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.UpdateVirtualServer("virtual server id", "new reference")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.PowerOn("virtual server id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.PowerOff("virtual server id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.Reboot("virtual server id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.Reinstall("virtual server id", "operating system id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.ListCredentials("virtual server id", "credential type")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    lswVirtualServerApi := VirtualServerApi{}
    offset, limit := 2, 10
    result, err := lswVirtualServerApi.ListCredentials("virtual server id", "credential type", offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.GetCredential("virtual server id", "username", "credential type")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.GetDataTrafficMetrics("virtual server id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.GetDataTrafficMetrics("virtual server id", "HOUR", "SUM")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/VirtualServerApi"

func example1() {
    lswVirtualServerApi := VirtualServerApi{}
    result, err := lswVirtualServerApi.ListTemplates("virtual server id")
    if err == nil {
        fmt.Println(result.Templates, result.Metadata)
    }
}

func example2() {
    lswVirtualServerApi := VirtualServerApi{}
    offset, limit := 1, 20
    result, err := lswVirtualServerApi.ListTemplates("virtual server id", offset, limit)
    if err == nil {
        fmt.Println(result.Templates, result.Metadata)
    }
}
```
