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