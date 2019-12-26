(*) scope - (P) property / (M) Method

## Address
the number of a building and the name of the street, city, etc. where it is


| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| string |  P  | **State**           | State name        |
| string |  P  | **StateAbbr**       | State abbreviation| 
| string |  P  | **ZipCode**         | Zip Code          |
| string |  P  | **BuildingNumber**  | Number            |
| string |  P  | **Location**        | Location          |


## Bank
a place where you can keep or borrow money

| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| string |  P  | **CardNumber**           | CardNumber        |
| string |  P  | **CardExpiryDate**       | State abbreviation| 
| string |  P  | **CardType**         | Zip Code          |
| string |  M  | **Iban**  | Number            |

## Company
an organization that sells things or services

| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| string |  P  | **CompanyName**           | Company Name        |


## Conference
a large meeting, often lasting a few days, where people talk about a subject

| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| string |  P  | **Title**           | Conference Title  |

## Country
an area of land that has its own government, army, etc.

| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| string |  P  | **Name**           | Country Name  |
| string |  P  | **Code**           | Country Code  |

## Gender
the state of being...

| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| string |  P  | **Random**          | male, female, non-binary, agender, androgyne, bi-gender and pan-gender"  |
| string |  P  | **Binary**          | male female  |

## Geolocation
technology that shows the place where you are when using the internet or a mobile phone

| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| double |  P  | **Latitude**        | Latitude  |
| double |  P  | **Longitude**       | Longitude  |

## Identification
an official document that shows or proves who you are

| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| string |  P  | **DriversLicense**        | Drivers License  |
| string |  P  | **Ssn**       |  SSN  |
| string |  P  | **Ethnicity**       | Ethnicity  |

## Internet
a system that connects computers around the world so you can share information with other people

| Type   |  S* | Field               | Description       |
|--------|-----|---------------------|-------------------|
| string |  P  | **HttpUri**        | Http Uri  |
| string |  P  | **DomainName**       |  Domain Name  |
| string |  P  | **IpV4**       | IPV4  |
| string |  M  | **Uri(string protocol)**       |   |
| string |  M  | **Email(string name)**       |    |
| string |  P  | **DisposableEmail(string name)**       |    |

References:
https://dictionary.cambridge.org/
