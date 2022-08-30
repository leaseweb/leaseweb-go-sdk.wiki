View your account information and manage your contacts. 

## Get a customer account

**Return:** [`*CustomerAccount`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/account-details-get
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.CustomerAccountApi{}.Get()
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a customer account

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name      | Type       | Required  |
|-----------|------------|-----------|
| `address` | [`CustomerAccountAddress`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L22)  | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/account-details-update-put
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.CustomerAccountApi{}.Update(LSW.CustomerAccountAddress{"City": "Amsterdam"})
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## List customer contacts

**Return:** [`*CustomerAccountContacts`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L32), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)


**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `offset`       | `int`      | `false`   |
| `limit`        | `int`      | `false`   |
| `primaryRoles` | `[]string` | `false`   |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-list-get
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.CustomerAccountApi{}.ListContacts()
    if err == nil {
        fmt.Println(result.Contacts, result.Metadata)
    }
}

func example2() {
    result, err := LSW.CustomerAccountApi{}.ListContacts(1, 10, []string{"TECHNICAL"})
    if err == nil {
        fmt.Println(result.Contacts, result.Metadata)
    }
}
```

## Create a customer contact

**Return:** [`*CustomerAccountContact`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L37), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)


**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `contact`      | [`CustomerAccountContact`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L37)      | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-create-post
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    newContact := LSW.CustomerAccountContact{
        Description: "Mr.",
	    Email:       "john@doe.com",
	    FirstName:   "John",
	    LastName:    "Doe",
	    Roles:       []string{"GENERAL", "TECHNICAL", "BILLING"},
	    Mobile:      LSW.CustomerAccountPhone{CountryCode: "NL", Number: "682212341"},
	    Phone:       LSW.CustomerAccountPhone{CountryCode: "NL", Number: "682212342"},
    }
    result, err := LSW.CustomerAccountApi{}.CreateContact(newContact)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Remove a customer contact

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)


**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `contactId`    | `string`   | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-delete
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.CustomerAccountApi{}.DeleteContact("contact id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a customer contact

**Return:** [`*CustomerAccountContact`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L37), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)


**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `contactId`    | `string`   | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-get
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.CustomerAccountApi{}.GetContact("contact id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a customer contact

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `contactId`    | `string`   | `true`    |
| `phone`        | [`CustomerAccountPhone`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L49)   | `true`    |
| `roles`    | `[]string`   | `true`    |
| `mobile`    | [`CustomerAccountPhone`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L49)   | `false`    |
| `description`    | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-update-put
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.CustomerAccountApi{}.UpdateContact(
        "contact id",
        LSW.CustomerAccountPhone{CountryCode: "NL", Number: "653388213"},
	    []string{"GENERAL", "TECHNICAL"},
	    LSW.CustomerAccountPhone{CountryCode: "NL", Number: "653388214"},
	    "Description"
    )
    if err == nil {
        fmt.Println("Done!")
    }
}
```


## Assign primary roles to contact

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `contactId`    | `string`   | `true`    |
| `roles`        | `[]string` | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-assign-primary-roles-post
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    roles := []string{"GENERAL", "TECHNICAL"}
    err := LSW.CustomerAccountApi{}.AssignPrimaryRolesToContact("contact id", roles)
    if err == nil {
        fmt.Println("Done!")
    }
}
```