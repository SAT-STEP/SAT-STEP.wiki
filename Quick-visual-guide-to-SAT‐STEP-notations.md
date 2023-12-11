
# Constraint list

## Underlined variables
The variables of a constraint that are <ins>underlined</ins> are _satisfied_, meaning that they hold true in the solution.
![underlined constraints](https://github.com/SAT-STEP/SAT-STEP/assets/94612974/9eba7ff1-1ee3-4605-8454-cb68a386ace1)

## Red and grey variables
#### In _decimal-based encoding_
The red variables are negations. A red 9(9,9) means that the cell (9,9) does not have the number 9 in the solution. A grey 9(9,9) means that the cell (9,9) has the number 9.

![image](https://github.com/SAT-STEP/SAT-STEP/assets/94612974/c49faed3-276f-4e51-a3e3-c45d65589672)

### In _binary-based encoding_
Red means 0, and grey means 1. A red B0(9,9) means that the first bit (bit number 0) of the binary number of cell (9,9) is 0, and a grey conversely means that the first bit is 1.

![image](https://github.com/SAT-STEP/SAT-STEP/assets/94612974/8846a190-b68f-4b43-9af4-60cda731ce00)

For _equality constraints_, grey means that the bits are the same, and red means that they're _not_ the same.

# Learned constraints mode
When the learned constraints mode is on:

![toggle_constr](https://github.com/SAT-STEP/SAT-STEP/assets/94612974/f76fb4f7-bed4-4602-99da-db133eaa826d)

## Little number colors
Red, negative little numbers are correspond to red, negated variables. Blue correspond to non-negated variables.

![image](https://github.com/SAT-STEP/SAT-STEP/assets/94612974/432b33ee-a1ff-455a-96c5-a4358dc7766b)

In _binary-based encoding_, there are no negated little numbers. Here little numbers denote all the numbers that are possible given the information we have on which bits of the number are 0 or 1. The "negated" variables are not really negations here, but only mean that the bit in question is 0.

The letters correspond to equality constraints, linking two cells together with one letter.

![image](https://github.com/SAT-STEP/SAT-STEP/assets/94612974/ac198104-4e8d-4ccf-9fad-0255b93e25d1)

## Underlined little numbers and letters
<ins>Underlined</ins> little numbers and letters are satisfied, and correspond to the satisfied variables of the constraint list on the left.

# Trail and conflict mode
When the trail and conflict mode is on:

![toggle_trail](https://github.com/SAT-STEP/SAT-STEP/assets/94612974/3a10888d-63ff-46f0-945a-f81fc032ce3c)

## Constraint list
The constraint list is exactly the same as in the learned constraints mode.

## Little numbers
The little numbers are the trail of constraints thus far learned. The <ins>underlined</ins> little numbers are in conflict, and the conflicting cells have a highlighted border.

![image](https://github.com/SAT-STEP/SAT-STEP/assets/94612974/047b1e16-a29f-4b8c-ac41-3427ea6f4cdf)
