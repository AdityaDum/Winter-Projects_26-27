### Part A
## A1 
committed 251117_TanmayBardia_week02.npz as week 2 checkpoint
## A2
A2: number of frames of each kind:\
intact: 60\
crack-like: 116\
moisture-like: 124
## A3
![fig1](./ERT Damage Detection/Submissions/Week02/251117_TanmayBardia_week02/figures/fig1.png)
Conductivity is higher than normal in mositure-like, which makes current flow easier and decreases voltage.\
Conductivity is lower than normal in crack, which makes current flow harder, increase Voltage.

### Part B
## B1
![fig2](./ERT Damage Detection/Submissions/Week02/251117_TanmayBardia_week02/figures/fig2.png)
## B2
median peak for dist < 0.3=  0.0030421135015785694\
median peak for dist > 0.7=  0.04743584431707859\
ratio=  0.06413111319878627\
ratio(0.7/0.3) = 15.59 **~in range of 20 times told in the lecture**
number of damaged frames with peak < 3 * noise_std=  25\
current flow is strongest near the edge and it weakens towards the center.
J outer >> J center\
delta V clean is directly proportional to J defect ( from ohms law)\
so median (dv_clean) is greater when dist > 0.7

number of damaged frames with peak < 3 * noise_std=  25\
25 out of 240 frames satisfy this condition. \
we can see in figure attached, that majority of these occur very close to center.

### Part C

## C1
![fig 3](./ERT Damage Detection/Submissions/Week02/251117_TanmayBardia_week02/figures/fig3.png)

C1: features = dv \
test error at smallest lambda: 1.1804909049294345\
best test error: 0.5666738900853433\
baseline: 0.5699595887612069

The best test error is just slighlty better then baseline. Raw dv should not be better than baseline, as crack produces a positive curve and moisture produces a negative curve, and in a linear model, y hat flips its output, and hence the best result is when thetha hat approaches 0 which is baseline case.

## C2

![fig 4](./ERT Damage Detection/Submissions/Week02/251117_TanmayBardia_week02/figures/fig4.png)

C2: features = |dv|
train error at smallest lambda: 1.4237370684953949e-06\
test error at smallest lambda: 0.5127507144176182\
train error at best lambda: 0.1457203225308277\
test error at best lambda: 0.14667951261445752\
train error at largest lambda: 0.37053239002180843\
test error at largest lambda: 0.3802462373696272

## C3
- we have 208 unknowns vs 168 training frames, since the model has more freedom, it fits almost perfectly to training data.
- both curves are tending towards baseline as we increase lambda, as lambda is large, thetha hat = inv(At*A + lambda I)At*b tends to 0, which means y hat is predicted as (0,0) which is the same as baseline.
- **right side underfitting**, both training and testing errors are large 
- **left side overfitting**, very low training error, very high testing error.

## C4
committed predictions.md to my local