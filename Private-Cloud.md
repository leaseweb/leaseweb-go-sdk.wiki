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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.ListPrivateClouds()
    if err == nil {
        fmt.Println(result.PrivateClouds, result.Metadata)
    }
}

func example2() {
    lswPrivateCloudApi := PrivateCloudApi{}
    offset, limit := 2, 10
    result, err := lswPrivateCloudApi.ListPrivateClouds(offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetPrivateCloud("private cloud id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.ListCredentials("private cloud id", "credential type")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    lswPrivateCloudApi := PrivateCloudApi{}
    offset, limit := 2, 10
    result, err := lswPrivateCloudApi.ListCredentials("private cloud id", "credential type", offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetCredentials("private cloud id", "credential type", "user name")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetDataTrafficMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetDataTrafficMetrics("private cloud id", "HOUR", "SUM")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetBandWidthMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetBandWidthMetrics("private cloud id", "HOUR", "SUM")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetCpuMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetCpuMetrics("private cloud id", "HOUR", "SUM")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetMemoryMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetMemoryMetrics("private cloud id", "HOUR", "SUM")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateCloudApi"

func example1() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetStorageMetrics("private cloud id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswPrivateCloudApi := PrivateCloudApi{}
    result, err := lswPrivateCloudApi.GetStorageMetrics("private cloud id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```