Manage your domain DNS records and e-mail addresses, aliases and more.


## List Domains

**Return:** [`*HostingDomains`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `offset`            | `int`          | `false`             |
| `limit`             | `int`          | `false`             |
| `type`              | `string`       | `false`             |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListDomains()
    if err == nil {
        fmt.Println(result.Domains, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.Hosting{}.ListDomains(offset, limit)
    if err == nil {
        fmt.Println(result.Domains, result.Metadata)
    }
}
```

## Get Domain

**Return:** [`*HostingDomain`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L19), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.GetDomain("domain name")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get Availability

**Return:** [`*HostingDomainAvailability`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L51), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/available
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.GetAvailability("domain name")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List Nameservers

**Return:** [`*HostingNameservers`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L57), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `offset`            | `int`          | `false`             |
| `limit`             | `int`          | `false`             |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/nameservers
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListNameservers("domain name")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    offset, limit := 1, 15
    result, err := LSW.Hosting{}.ListNameservers("domain name", offset, limit)
    if err == nil {
        fmt.Println(result)
    }
}
```


## Update Nameservers

**Return:** [`*HostingNameservers`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L57), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `nameservers`       | `[]string`     | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/nameservers
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.UpdateNameservers("domain name", []string{"ns1.example.com", "ns2.example.com"})
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get Dns Security

**Return:** [`*HostingDnsSecurity`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L68), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/dnssec
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.GetDnsSecurity("domain name")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update Dns Security

**Return:** [`*HostingInfoMessageResponse`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L85), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/dnssec
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.UpdateDnsSecurity("domain name", map[string]interface{}{"status":"ENABLED"})
    if err == nil {
        fmt.Println(result)
    }
}
```

