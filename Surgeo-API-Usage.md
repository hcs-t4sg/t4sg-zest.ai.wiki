## Inputs
The surgeo API in the backend takes in two strings as args, referred to as "surname" and "zipcode" (using the GET method). These arguments are retrieved using `surname = request.args.get('surname')` and `zipcode = request.args.get('zipcode')`. (If we wanted the user to be able to submit multiple surnames and zipcodes, that can be done as well, but this currently only works for single inputs.)

## Outputs
The API returns a JSON object from the backend. It comes in the form of 
`{"zcta5":{"0": [entered zipcode as a string]}, "name":{"0": [entered surname as a string]}, "white":{"0": [some long decimal as a number, not a string, e.g. 0.2646798521 -> 26.47% probability]}, "black":{"0": [decimal]}, "api":{"0": [decimal]}, "native":{"0": [decimal]}, "multiple":{"0": [decimal]}, "hispanic":{"0": [decimal]}}`.