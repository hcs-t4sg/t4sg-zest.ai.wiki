## Inputs
The surgeo API in the backend takes in two strings as args, referred to as "surname" and "zipcode" (using the GET method). These arguments are retrieved using `surname = request.args.get('surname')` and `zipcode = request.args.get('zipcode')`. (If we wanted the user to be able to submit multiple surnames and zipcodes, that can be done as well, but this currently only works for single inputs.)

## Outputs
