# Airborne failures training function
By Scooby

## Description:
This script is designed to be used in a trigger for helicopter failure / damage practice 

## Syntax: 
1. Create a trigger area.
1. Call the function by inserting the following code in the trigger's condition.... `("Air" countType thislist > 0)`

1. On Activation add the following code.... `_nil = [(thisList select 0),true] spawn SOR_fnc_airtraining;`

You can overrule the random failure selection by choosing one of the three failure types and executing the global    variable.... 

`FAILURE = "<failure type>";`

Example:

`FAILURE = "Rotor";`
Will fail the tail rotor on 100% of attempts.

Options are:
* `FAILURE = "Rotor";`
* `FAILURE = "Fuel";`
* `FAILURE = "Engine";`
