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


## List Ips
**Return:** [`*Ips`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |
| `networkType`              | `string`   | `false`    |
| `version`                  | `string`   | `false`    |
| `nullRouted`               | `string`   | `false`    |
| `ips`                      | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/ips
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.ListIps("private rack id")
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.DedicatedRackApi{}.ListIps("private rack id", offset, limit)
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}
```


## Get an Ip
**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `ip`                       | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/ips/{ip}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.GetIp("private rack id", "127.0.0.1")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Update an Ip
**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `ip`                       | `string`   | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/put/privateRacks/{privateRackId}/ips/{ip})    | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/put/privateRacks/{privateRackId}/ips/{ip}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    params := map[string]string{"detectionProfile":"ADVANCED_LOW_UDP", "reverseLookup":"domain.example.com"}
    result, err := LSW.DedicatedRackApi{}.UpdateIp("private rack id", "127.0.0.1", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Null route an Ip
**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `ip`                       | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/post/privateRacks/{privateRackId}/ips/{ip}/null
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.NullRouteAnIp("private rack id", "127.0.0.1")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Remove null route an Ip
**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `ip`                       | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/post/privateRacks/{privateRackId}/ips/{ip}/unnull
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.RemoveNullRouteAnIp("private rack id", "127.0.0.1")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List null route history
**Return:** [`*NullRoutes`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L70), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/nullRouteHistory
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.ListNullRouteHistory("private rack id")
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.DedicatedRackApi{}.ListNullRouteHistory("private rack id", offset, limit)
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}
```


## List credentials

**Return:** [`*Credentials`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L3), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name           | Type       | Required    |
|----------------|------------|-------------|
| `privateRackId`| `string`   | `true`      |
| `offset`       | `int`      | `false`     |
| `limit`        | `int`      | `false`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/credentials
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.ListCredentials("private rack id")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.DedicatedRackApi{}.ListCredentials("private rack id", offset, limit)
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}
```

## Create a credential

**Return:** [`*Credential`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L8), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `privateRackId` | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |
| `password`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/post/privateRacks/{privateRackId}/credentials
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.CreateCredential("private rack id", "OPERATING_SYSTEM", "admin", "admin pass")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List credentials by type

**Return:** [`*Credentials`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L3), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `privateRackId`|  `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `offset`  | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/credentials/{type}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.ListCredentialsByType("private rack id", "OPERATING_SYSTEM")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.DedicatedRackApi{}.ListCredentialsByType("private rack id", "OPERATING_SYSTEM", offset, limit)
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}
```

## Delete a credential

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `privateRackId` | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/delete/privateRacks/{privateRackId}/credentials/{type}/{username}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedRackApi{}.DeleteCredential("network equipment id", "OPERATING_SYSTEM", "admin")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a credential

**Return:** [`*Credential`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L8), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `privateRackId` | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/credentials/{type}/{username}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.GetCredential("network equipment id", "OPERATING_SYSTEM", "admin")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a credential

**Return:** [`*Credential`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L8), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `privateRackId` | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |
| `password`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/put/privateRacks/{privateRackId}/credentials/{type}/{username}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.UpdateCredential("private rack id", "OPERATING_SYSTEM", "admin", "new pass")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get data traffic metrics

**Return:** [`*DataTrafficMetricsV1`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L100), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `privateRackId`   | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/metrics/datatraffic
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.GetDataTrafficMetrics("private rack id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    result, err := LSW.DedicatedRackApi{}.GetDataTrafficMetrics("private rack id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get bandwidth metrics

**Return:** [`*BandWidthMetric`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L95), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `privateRackId`   | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/metrics/bandwidth
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.GetBandWidthMetrics("private rack id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    result, err := LSW.DedicatedRackApi{}.GetBandWidthMetrics("private rack id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get DDOS notification settings
**Return:** [`*DdosNotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L209), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/notificationSettings/ddos
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.GetDdosNotificationSetting("private rack id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update DDOS notification settings
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ddosnotificationsettings-put)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/put/privateRacks/{privateRackId}/notificationSettings/ddos
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    params := map[string]string{"nulling": "ENABLED"}
    err := LSW.DedicatedRackApi{}.UpdateDdosNotificationSetting("private rack id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```


## List bandwidth notification settings
**Return:** [`*BandWidthNotificationSettings`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L214), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/notificationSettings/bandwidth
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.ListBandWidthNotificationSettings("private rack id")
    if err == nil {
        fmt.Println(result.Settings, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.DedicatedRackApi{}.ListBandWidthNotificationSettings("private rack id", offset, limit)
    if err == nil {
        fmt.Println(result.Settings, result.Metadata)
    }
}
```

## Create a bandwidth notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `frequency`                | `string`   | `true`     |
| `threshold`                | `string`   | `true`     |
| `unit`                     | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/post/privateRacks/{privateRackId}/notificationSettings/bandwidth
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.CreateBandWidthNotificationSetting("private rack id", "DAILY", "1", "Gbps")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete a bandwidth notification setting
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/delete/privateRacks/{privateRackId}/notificationSettings/bandwidth/{notificationId}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedRackApi{}.DeleteBandWidthNotificationSetting("private rack id", "notification id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a bandwidth notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/notificationSettings/bandwidth/{notificationId}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.GetBandWidthNotificationSetting("private rack id", "notification id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a bandwidth notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-bandwidth-put)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/put/privateRacks/{privateRackId}/notificationSettings/bandwidth/{notificationId}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    params := map[string]string{"frequency": "WEEKLY"}
    result, err := LSW.DedicatedRackApi{}.UpdateBandWidthNotificationSetting("private rack id", "notification id", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## List datatrrafic notification settings
**Return:** [`*DataTrafficNotificationSettings`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L219), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/notificationSettings/datatraffic
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.ListDataTrafficNotificationSettings("private rack id")
    if err == nil {
        fmt.Println(result.Settings, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.DedicatedRackApi{}.ListDataTrafficNotificationSettings("private rack id", offset, limit)
    if err == nil {
        fmt.Println(result.Settings, result.Metadata)
    }
}
```

## Create a datatrrafic notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `frequency`                | `string`   | `true`     |
| `threshold`                | `string`   | `true`     |
| `unit`                     | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/post/privateRacks/{privateRackId}/notificationSettings/datatraffic
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.CreateDataTrafficNotificationSetting("private rack id", "DAILY", "1", "Gbps")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete a datatrrafic notification setting
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/delete/privateRacks/{privateRackId}/notificationSettings/datatraffic/{notificationId}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedRackApi{}.DeleteDataTrafficNotificationSetting("private rack id", "notification id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a datatrrafic notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/get/privateRacks/{privateRackId}/notificationSettings/datatraffic/{notificationId}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedRackApi{}.GetDataTrafficNotificationSetting("private rack id", "notification id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a datatrrafic notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `privateRackId`            | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/put/privateRacks/{privateRackId}/notificationSettings/datatraffic/{notificationId})   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedRacks_v2.html#operation/put/privateRacks/{privateRackId}/notificationSettings/datatraffic/{notificationId}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    params := map[string]string{"frequency": "WEEKLY"}
    result, err := LSW.DedicatedRackApi{}.UpdateDataTrafficNotificationSetting("private rack id", "notification id", params)
    if err == nil {
        fmt.Println(result)
    }
}
```