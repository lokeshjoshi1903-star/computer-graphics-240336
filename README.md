Input: Radius r and center (xc , yc)
Output: Pixels on the circumference of the circle

Algorithm

1. Initialize values

x = 0

y = r

Decision parameter:
p = 1 − r

2. Plot the initial 8 symmetric points around (xc , yc):

( xc + x , yc + y )

( xc − x , yc + y )

( xc + x , yc − y )

( xc − x , yc − y )

( xc + y , yc + x )

( xc − y , yc + x )

( xc + y , yc − x )

( xc − y , yc − x )

3. Repeat while x < y

Increment x = x + 1

If p < 0

Next point is East (E)

Update
p = p + 2x + 1

Else (p ≥ 0)

Next point is South-East (SE)`

Decrement y = y − 1

Update
p = p + 2(x − y) + 1

Plot the 8 symmetric points for the new (x , y) as in Step 2

4. Stop when x ≥ y
