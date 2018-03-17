For http://davidbau.com/conformal/#z  

The syntax I will use here is that for  
```
object:{
	stuff
	more stuff
}
```
   
object can be equal to anything inside the bracer   
Eg:
```
object = stuff
object = more stuff
```
This can be applied recursively such as
```
object:{
	object + stuff
	stuff
object = stuff
object = object + stuff
object = stuff + stuff
```
A and B are isolated functions that can be input verbatim into the grapher   
such as `z` `log(z)` `(z + z^2 - atan(z))` `im(z) - re(z)`

To graph a transformation of the output plane from z to f(z):  
let A = z and B = f(z)
To graph a transformation of the input plane from z to f(z):  
let A = z and B = F(z) where F(z) is the inverse function of f(z) 
   
To obtain interpolations between A and B:   

q moves such that it begins at 0 and passes through 1 at an easily identifiable point.   
(such as 0.25, 0.5, 0.75, or 1 on the slider)
```
q:{
	t
	r
	(s/2+1/2)
	(u/2+1/2)
	(n/59-1/59)
}
```
p can be any combination of t,r,s,u,n   
t linearly moves from 0 to 1,   
r moves by sine from 0 to 1 to 0,  
s moves by sine from 0 to 1 to 0 to -1 to 0,   
u moves from 1 to i to -1 to -i to 1 around the unit circle   
n moves from 1 to 60 in integer steps   

R and K can be any functions such that   
R=0 for p=0 and R=1 for q=1   
K=1 for p=0 and K=0 for q=1   
R and K can be applied recursively, let R = q for initial calculation   
```
R:{
	R
	(1-K)
	sin(Rpi/2)
	cos(Kpi/2)
}
```
```
K:{
	K
	(1-R)
	sin(Kpi/2)
	cos(Rpi/2)
}
```
T is an operation such that T=A for q=0, and T=B for q=1  
T can be applied recursively,   
let T be some T that does not already include T for initial calculation   
```
T:{
	A*K+B*R
	A^K*B^R
	e^(log(A)log(B)/log(T))
}
```
An example of an interpolation being constructed:  
```
T = e^(log(A)log(B)/log(T))
e^(log(A)log(B)/log(T))
T = A^K*B^R
e^(log(A)log(B)/log(A^K*B^R))
K = (1-R)
e^(log(A)log(B)/log(A^(1-R)*B^R))
R = sin(Rpi/2)
e^(log(A)log(B)/log(A^(1-sin(Rpi/2))*B^sin(Rpi/2)))
R = q
e^(log(A)log(B)/log(A^(1-sin(qpi/2))*B^sin(qpi/2)))
q = (u/2+1/2)
e^(log(A)log(B)/log(A^(1-sin((u/2+1/2)pi/2))*B^sin((u/2+1/2)pi/2)))
A = z, B = sqrt(z)
e^(log(z)log(sqrt(z))/log(z^(1-sin((u/2+1/2)pi/2))*(sqrt(z))^sin((u/2+1/2)pi/2)))    
```
Copy the line above and it will be a valid input into the grapher

That will result in 
http://davidbau.com/conformal/#e%5E(log(z)log(sqrt(z))%2Flog(z%5E(1-sin((u%2F2%2B1%2F2)pi%2F2))*(sqrt(z))%5Esin((u%2F2%2B1%2F2)pi%2F2)))

This interpolation rests on z more than it does sqrt(z) because of the R expression I chose.