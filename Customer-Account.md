View your account information and manage your contacts. 

## Get a customer account

**Return:** [`*CustomerAccount`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/account-details-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    result, err := lswCustomerAccountApi.GetCustomerAccount()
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
| `address` | [`Address`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L22)  | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/account-details-update-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    err := lswCustomerAccountApi.UpdateCustomerAccount(Address{"City": "Amsterdam"})
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## List customer contacts

**Return:** [`*Contacts`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L32), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)


**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `offset`       | `int`      | `false`   |
| `limit`        | `int`      | `false`   |
| `primaryRoles` | `[]string` | `false`   |


**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-list-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    result, err := lswCustomerAccountApi.ListContacts()
    if err == nil {
        fmt.Println(result.Contacts, result.Metadata)
    }
}

func example2() {
    lswCustomerAccountApi := CustomerAccountApi{}
    result, err := lswCustomerAccountApi.ListContacts(1, 10, [1]string{"TECHNICAL"})
    if err == nil {
        fmt.Println(result.Contacts, result.Metadata)
    }
}
```

## Create a customer contact

**Return:** [`*Contact`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L37), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)


**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `contact`      | [`Contact`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L37)      | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-create-post
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/Contact"
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/Phone"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    newContact := Contact{
        Description: "Mr.",
	Email:       "john@doe.com",
	FirstName:   "John",
	LastName:    "Doe",
	Roles:       []string{"GENERAL", "TECHNICAL", "BILLING"},
	Mobile:      Phone{CountryCode: "NL", Number: "682212341"},
	Phone:       Phone{CountryCode: "NL", Number: "682212342"},
    }
    result, err := lswCustomerAccountApi.CreateContact(newContact)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    err := lswCustomerAccountApi.DeleteContact("contact id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a customer contact

**Return:** [`*Contact`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L37), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)


**Arguments:**
| Name           | Type       | Required  |
|----------------|------------|-----------|
| `contactId`    | `string`   | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    result, err := lswCustomerAccountApi.GetContact("contact id")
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
| `phone`        | [`phone`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L49)   | `true`    |
| `roles`    | `[]string`   | `true`    |
| `mobile`    | [`phone`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L49)   | `false`    |
| `description`    | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/contacts-update-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    err := lswCustomerAccountApi.UpdateContact(
        "contact id",
        Phone{CountryCode: "NL", Number: "653388213"},
	[]string{"GENERAL", "TECHNICAL"},
	Phone{CountryCode: "NL", Number: "653388214"},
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    err := lswCustomerAccountApi.AssignPrimaryRolesToContact("contact id", [2]string{"GENERAL", "TECHNICAL"})
    if err == nil {
        fmt.Println("Done!")
    }
}
```