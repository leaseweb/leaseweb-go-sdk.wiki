Manage your domain DNS records and e-mail addresses, aliases and more.


## List domains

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

## Get domain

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


## Get availability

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

## List nameservers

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


## Update nameservers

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


## Get dns security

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

## Update dns security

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

## List resource record sets

**Return:** [`*HostingResourceRecordSets`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L89), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/resourceRecordSets
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListResourceRecordSets("domain name")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    offset, limit := 1, 15
    result, err := LSW.Hosting{}.ListResourceRecordSets("domain name", offset, limit)
    if err == nil {
        fmt.Println(result)
    }
}
```


## Create resource record set

**Return:** [`*HostingResourceRecordSet`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L96), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/post/domains/{domainName}/resourceRecordSets
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    params := map[string]interface{}{
        "name": "name",
        "type": "A",
        "content": []string{"127.0.0.1"},
        "ttl": 3600,
    }
    result, err := LSW.Hosting{}.CreateResourceRecordSet("domain name", params)
    if err == nil {
        fmt.Println(result)
    }
}
```
## Delete resource record sets

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/delete/domains/{domainName}/resourceRecordSets
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.Hosting{}.DeleteResourceRecordSets("domain name")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get resource record set

**Return:** [`*HostingResourceRecordSet`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L96), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `name`              | `string`       | `true`              |
| `type`              | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/resourceRecordSets/{name}/{type}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.GetResourceRecordSet("example.com", "example", "A")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update resource record set

**Return:** [`*HostingResourceRecordSet`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L96), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `name`              | `string`       | `true`              |
| `type`              | `string`       | `true`              |
| `content`           | `[]string`     | `true`              |
| `ttl`               | `int`          | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/resourceRecordSets/{name}/{type}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.UpdateResourceRecordSet("example.com", "example", "A", []string{"127.0.0.1"}, 3600)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete resource record set

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `name`              | `string`       | `true`              |
| `type`              | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/delete/domains/{domainName}/resourceRecordSets/{name}/{type}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.Hosting{}.DeleteResourceRecordSet("example.com", "example", "A")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Validate resource record set

**Return:** [`*HostingInfoMessageResponse`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L85), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `name`              | `string`       | `true`              |
| `type`              | `string`       | `true`              |
| `content`           | `[]string`     | `true`              |
| `ttl`               | `int`          | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/post/domains/{domainName}/resourceRecordSets/validateSet
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ValidateResourceRecordSet("example.com", "example", "A", []string{"127.0.0.1"}, 3600)
    if err == nil {
        fmt.Println(result)
    }
}
```

## List catch all

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/catchAll
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListCatchAll("example.com")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update catch all

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/catchAll
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.UpdateCatchAll("example.com", map[string]interface{}{
        destination: "dest",
        spamChecksEnabled: false,
        virusChecksEnabled: true,
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Create catch all

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/catchAll
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.CreateCatchAll("example.com", map[string]interface{}{
        destination: "dest",
        spamChecksEnabled: false,
        virusChecksEnabled: true,
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete catch all

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/delete/domains/{domainName}/catchAll
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.Hosting{}.DeleteCatchAll("domain name")
    if err == nil {
        fmt.Println("Done!")
    }
}
```



## List email aliases

**Return:** [`*HostingEmailAliases`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L105), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `offset`            | `int`          | `false`             |
| `limit`             | `int`          | `false`             |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/emailAliases
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListEmailAliases("example.com")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    offset, limit := 1, 15
    result, err := LSW.Hosting{}.ListEmailAliases("example.com", offset, limit)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get email alias

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `source`            | `string`       | `true`              |
| `destination`       | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/emailAliases/{source}/{destination}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.GetEmailAlias("example.com", "source", "destination")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Create email alias

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/post/domains/{domainName}/emailAliases
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.CreateEmailAlias("example.com", map[string]interface{}{
        destination: "dest",
        spamChecksEnabled: false,
        virusChecksEnabled: true,
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update email alias

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `source`            | `string`       | `true`              |
| `destination`       | `string`       | `true`              |
| `params`            | `map[string]bool`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/emailAliases/{source}/{destination}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.UpdateEmailAlias("example.com", "source", "destination", map[string]bool{
        spamChecksEnabled: false,
        virusChecksEnabled: true,
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete email alias

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `source`            | `string`       | `true`              |
| `destination`       | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/delete/domains/{domainName}/emailAliases/{source}/{destination}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.Hosting{}.DeleteEmailAlias("domain name", "source", "destination")
    if err == nil {
        fmt.Println("Done!")
    }
}
```


## List domain forwards

**Return:** [`*HostingEmailForwards`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L111), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `offset`            | `int`          | `false`             |
| `limit`             | `int`          | `false`             |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/forwards
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListDomainForwards("example.com")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    offset, limit := 1, 15
    result, err := LSW.Hosting{}.ListDomainForwards("example.com", offset, limit)
    if err == nil {
        fmt.Println(result)
    }
}
```




## List email mailboxes

**Return:** [`*HostingEmailMailboxes`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L117), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `offset`            | `int`          | `false`             |
| `limit`             | `int`          | `false`             |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/mailboxes
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListMailBoxes("example.com")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    offset, limit := 1, 15
    result, err := LSW.Hosting{}.ListMailBoxes("example.com", offset, limit)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get email mailbox

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/mailboxes/{emailAddress}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.GetMailBox("example.com", "email")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Create email mailbox

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/post/domains/{domainName}/mailboxes
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.CreateMailBox("example.com", map[string]interface{}{
        spamChecksEnabled: false,
        virusChecksEnabled: true,
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update email mailbox

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/mailboxes/{emailAddress}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.UpdateMailBox("example.com", "email", map[string]bool{
        spamChecksEnabled: false,
        virusChecksEnabled: true,
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete email mailbox

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/delete/domains/{domainName}/mailboxes/{emailAddress}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.Hosting{}.DeleteMailBox("domain name", "email")
    if err == nil {
        fmt.Println("Done!")
    }
}
```



## Get auto responder

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/mailboxes/{emailAddress}/autoResponder
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.GetAutoResponder("example.com", "email")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Create auto responder

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/mailboxes/{emailAddress}/autoResponder
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.CreateAutoResponder("example.com", "email", map[string]interface{}{
        subject: "Hello",
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update auto responder

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/mailboxes/{emailAddress}/autoResponder
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.UpdateAutoResponder("example.com", "email", map[string]interface{
        subject: "Hello again",
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete auto responder

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/delete/domains/{domainName}/mailboxes/{emailAddress}/autoResponder
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.Hosting{}.DeleteAutoResponder("domain name", "email")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## List forwards

**Return:** [`*HostingEmailForwards`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L111), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |
| `offset`            | `int`          | `false`             |
| `limit`             | `int`          | `false`             |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/mailboxes/{emailAddress}/forwards
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListForwards("example.com", "emailAddress")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    offset, limit := 1, 15
    result, err := LSW.Hosting{}. ListForwards("example.com", "emailAddress", offset, limit)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get forward

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains/{domainName}/mailboxes/{emailAddress}/forwards/{destination}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.GetForward("example.com", "email")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Create forward

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |
| `params`            | `map[string]interface{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/post/domains/{domainName}/mailboxes/{emailAddress}/forwards
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.CreateForward("example.com", "email", map[string]interface{}{
        spamChecksEnabled: false,
        virusChecksEnabled: true,
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update forward

**Return:** [`*HostingEmail`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L123), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |
| `destination`       | `string`       | `true`              |
| `params`            | `map[string]bool{}`       | `true`              |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/put/domains/{domainName}/mailboxes/{emailAddress}/forwards/{destination}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.UpdateForward("example.com", "email", "dest", map[string]bool{
        spamChecksEnabled: false,
        virusChecksEnabled: true,
    })
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete forward

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `domainName`        | `string`       | `true`              |
| `emailAddress`      | `string`       | `true`              |
| `destination`       | `string`       | `true`              |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/delete/domains/{domainName}/mailboxes/{emailAddress}/forwards/{destination}
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.Hosting{}.DeleteForward("domain name", "email", "destination")
    if err == nil {
        fmt.Println("Done!")
    }
}
```
