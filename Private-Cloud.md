Manage your private cloud with this API.

## List private clouds

**Return:** [`*PrivateClouds`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/private_cloud.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `offset` | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.ListPrivateClouds()
    if err == nil {
        fmt.Println(result.PrivateClouds, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.PrivateCloudApi{}.ListPrivateClouds(offset, limit)
    if err == nil {
        fmt.Println(result.PrivateClouds, result.Metadata)
    }
}
```

## Get a private cloud

**Return:** [`*PrivateCloud`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/private_cloud.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required |
|-------------------|------------|----------|
| `privateCloudId ` | `string`   | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds/{id}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.GetPrivateCloud("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List credentials

**Return:** [`*Credentials`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L3), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `privateCloudId ` | `string`   | `true`  |
| `credentialType` | `string`   | `true`  |
| `offset` | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds/{id}/credentials/{credentialType}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.ListCredentials("private cloud id", "credential type")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.PrivateCloudApi{}.ListCredentials("private cloud id", "credential type", offset, limit)
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}
```

## Get a credential

**Return:** [`*Credential`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L8), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `privateCloudId ` | `string`   | `true`  |
| `credentialType` | `string`   | `true`  |
| `username` | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds/{id}/credentials/{credentialType}/{username}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.GetCredential("private cloud id", "credential type", "user name")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}
```

## Get data traffic metrics

**Return:** [`*DataTrafficMetricsV2`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L108), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `privateCloudId ` | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds/{id}/metrics/datatraffic
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.GetDataTrafficMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    result, err := LSW.PrivateCloudApi{}.GetDataTrafficMetrics("private cloud id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get bandwidth metrics

**Return:** [`*BandWidthMetrics`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L90), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `privateCloudId ` | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds/{id}/metrics/bandwidth
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.GetBandWidthMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    result, err := LSW.PrivateCloudApi{}.GetBandWidthMetrics("private cloud id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get cpu metrics

**Return:** [`*CpuMetrics`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/private_cloud.go#L30), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `privateCloudId ` | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds/{id}/metrics/cpu
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.GetCpuMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    result, err := LSW.PrivateCloudApi{}.GetCpuMetrics("private cloud id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get memory metrics

**Return:** [`*MemoryMetrics`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/private_cloud.go#L39), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `privateCloudId ` | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds/{id}/metrics/memory
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.GetMemoryMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    result, err := LSW.PrivateCloudApi{}.GetMemoryMetrics("private cloud id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get storage metrics

**Return:** [`*StorageMetrics`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/private_cloud.go#L48), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `privateCloudId ` | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privateclouds_v2.html#operation/get/privateClouds/{id}/metrics/storage
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateCloudApi{}.GetStorageMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    result, err := LSW.PrivateCloudApi{}.GetStorageMetrics("private cloud id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```