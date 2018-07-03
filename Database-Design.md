## Accounts
Name | Type
-----|-----
ID | Autonumber
Username | Text
Password | Text
Year | TinyInt
IsAdmin | TinyInt

## API Keys
Name | Type
-----|-----
ID | Autonumber
Username | Text
APIKey | Text

## Files
Name | Type
-----|-----
ID | Autonumber
Name | Text
AddedDate | Int
ExpiryDate | Int
Type| TinyInt
Link | Text

## Links
Name | Type
-----|-----
ID | Autonumber
Name | Text
ExpiryDate | Int
Link | Text

## Calender
Name | Type
-----|-----
ID | Autonumber
Name | Text
StartTime | Int
EndTime | Int
Notes | Text