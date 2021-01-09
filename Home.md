# How the parser works

# Features

This library is intended to read fit files and convert them into native swift structure (it can be used in objective c as well). It will breakdown the Fit types into 3 categories: 

- number as `Double` or `Double` with a unit as `String`, 
- enumeration, which will be converted to a `String` based on the fit type definition
- dates as `Date`

Each message will be converted to a Swift FitMessage object that contains dictionaries keyed on the field name to the FitFieldValue

Each Fit field corresponding to a type in the Profiles.xlsx file from the sdk will be interpreted as per the definition. Fields for which the type is dependent on a reference field will be also properly interpreted. For example in the `file_id` message, `product` will become either `garmin_product` or `tavern_product` depending on the value in `manufacturer`.

Developer fields will be converted into fields with prefix `developer_` added to the name of the field in the field definition to avoid collisions with regular fields. 

# Parsing Methodology

The library has two main mode of parsing FitFiles:

- fast: This mode parses the files for predefined set of message and fields, it ignores any not known messages or fields. It is fastest because the compile knows in advanced all the fields definition
- generic: This mode parse the files and interprets dynamically all the messages and fields as they come. For the known messages and fields in 
Profiles.xlsx the value will be converted as they would be in the f

## Fast



