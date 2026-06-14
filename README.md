# Perspective-Projection Matrices

In this notebook, I will go over how to transform a point in world space to camera space to screen space. 
I will apply these concepts to 3D rasterization, the process by which 3D objects are displayed on a 2D screen rather than the traditional pinhole camera model. 


## Section 1: World space to Camera Space
So let's say our **camera coordinate system** is defined to be: Y = up, Z = forward, X = right, and our **world coordinate system** is Z = up, Y = forward, X = right

We have $P_c$ and $P_w$, which are the same point but represented in two different coordinate systems. 

<img width="2151" height="1000" alt="IMG_ECABAD017C9F-1" src="https://github.com/user-attachments/assets/3d1c70a4-9360-4517-9346-b513a08d38cc" />


We want a 4x4 matrix that takes our point in our world space ($P_w$) and transforms it to our camera space. 


This matrix is called a **homogeneous matrix(H)**: 

$$H = \begin{bmatrix} 
R & d \\ 
0 & 1  \\ 
\end{bmatrix}$$

Where R is a **rotation matrix** that represents the rotation of our world frame with respect to our camera frame, and d is the **displacement** of $P_w$ from the camera frame center. 

<img width="2204" height="1000" alt="IMG_721F7EDCFE95-1" src="https://github.com/user-attachments/assets/fa7022ab-44cf-4d43-99b3-fde129c92381" />

Let's first construct our rotation matrix. 

We see that in our world coordinate system: 

$X_w$ points in the same direction as $X_c$ in our camera space

$$X_w = \begin{bmatrix} 1 & 0 & 0 \\ \end{bmatrix}$$

$Y_w$ points in the same direction as $Z_c$ since they are both in the forward direction

$$Y_w = \begin{bmatrix} 0 & 0 & 1 \\ \end{bmatrix}$$

$Z_w$ points in the same direction as $Y_w$

$$Z_w = \begin{bmatrix} 0 & 1 & 0 \\ \end{bmatrix}$$

So our rotation matrix is: 

$$R = \begin{bmatrix} X_w & Y_w & Z_w \\ \end{bmatrix}$$ 

$$R = \begin{bmatrix} 
1 & 0 & 0 \\ 
0 & 0 & 1 \\ 
0 & 1 & 0  \\
\end{bmatrix}$$

Now, combining this rotation matrix with the displacement of $P_w$ from the camera frame center: 

$$H = \begin{bmatrix} 
1 & 0 & 0 & -C_x \\ 
0 & 0 & 1 & -C_y \\ 
0 & 1 & 0 & -C_z \\
0 & 0 & 0 & 1 \\
\end{bmatrix}$$

## Section 2: Camera Space to NDC Space
The camera coordinate system we defined above (X: right, Y: up, Z: forward) is actually used by OpenGL. It also happens to be right-handed. 

So, how do we construct a geometry in this space that makes objects closer to the camera appear larger and objects farther away appear smaller? 

This is called our **view frustrum**. Our person can only be "seen" by the camera if it is within the bounds of this view frustrum. These bounds are highlighted in the image: where the **green plane** is called the far plane and the **yellow plane** is called the near plane or the image plane.  

<img width="1791" height="1000" alt="IMG_8A8C8928E971-1" src="https://github.com/user-attachments/assets/6dedb96a-7398-4540-b629-0980c986ce7b" />

Now, for simplicity's sake, let's assume the person is a point mass and their coordinates in our camera space are **$$(X_c, Y_c, Z_c, 1)$$**

We want to project this person's coordinates onto some 2D space. This 2D space will be our near plane. So, how do we go about doing this? 

Let's consider a side view. $$n$$ is the distance to our near plane and $$f$$ is the distance to our far plane. $\theta$ is our **vertical Field of View (FOV)**, you can think of this as looking up and down from the camera's perspective. 

<img width="1237" height="1000" alt="IMG_6D61007EC339-1" src="https://github.com/user-attachments/assets/adcc5888-0ecb-468d-b979-c2fa4ccf45fd" />

Using the property of similar triangles, we can see that: 

$$\frac{y_p}{n} = \frac{y_c}{z_c}$$

If we instead considered the X-Z plane, then $$\theta$$ would be our **horizontal Field of View (FOV)**, which you can think of as looking left to right from the camera's perspective. 
And our equation would be: 

$$\frac{x_p}{n} = \frac{x_c}{z_c}$$

Rearranging the equations, we get: 

$$y_p = n \cdot \frac{y_c}{z_c}$$

$$x_p = n \cdot \frac{x_c}{z_c}$$


### Normalize $x_c$ and $y_c$ 
Now, to normalize our x and y coordinates to a range of -1 to 1, getting them in NDC space, let's consider another view. 

Here, $x_p$ is our projected x coordinate on the near plane. $r$ and $l$ are the left and right bounds of the view frustrum.

To get the normalized x coordinate ($x_n$), let's first notice the linear relationship between $x_n$ and $x_p$.

<img width="600" height="500" alt="IMG_FD1E6B0741EC-1" src="https://github.com/user-attachments/assets/cd454fb8-4613-478f-9161-3a77efaa2ede" />

With a little bit of algebra, we see that: 

$$x_n = m \cdot x_p + b$$

We have two points (r, 1) and (l, -1). So, $$m = \frac{1 - (-1)}{r - l} = \frac{2}{r - l}$$

Therefore, $$x_n = \frac{2}{r-l} \cdot x_p + b$$

Solving for $b$, let's substitute (r, 1)

$$b = 1 - \frac{2r}{r-l} = \frac{r-l}{r-l} - \frac{2r}{r-l} = \frac{-r - l}{r-l} = -\frac{r + l}{r - l}$$ 

So, $$x_n = \frac{2}{r-l} \cdot x_p - \frac{r + l}{r - l}$$ 

We do the same thing to get $y_n$ where $t$ and $b$ are the top and bottom bounds of the view frustrum. 

$$y_n = \frac{2}{t - b} \cdot y_p - \frac{t + b}{t - b}$$ 

Now lets substitute in $x_p$ and $y_p$ to get: 

$$x_n = \frac{2n \cdot x_c}{(r - l)(z_c)} - \frac{r + l}{r - l}$$

Now, let's multiply $$\frac{r + l}{r - l}$$ by $$\frac{z_c}{z_c}$$. We will see why this becomes necessary. 

So we get: 

$$x_n = (\frac{2n \cdot x_c}{r - l} - \frac{r + l}{r - l} \cdot z_c) \cdot \frac{1}{z_c}$$

Similarly for $y_n$ we get: 

$$y_n = (\frac{2n \cdot y_c}{t - b} - \frac{t + b}{t - b} \cdot z_c) \cdot \frac{1}{z_c}$$

Now let's construct a matrix with the information we have so far: 

$$\begin{bmatrix} 
\frac{2n}{r-l} & 0 & -\frac{r + l}{r - l} & 0 \\ 
0 & \frac{2n}{t-b} & -\frac{t + b}{t - b} & 0 \\ 
0 & 0 & A & B \\
0 & 0 & 0 & 1 \\
\end{bmatrix} \times \begin{bmatrix} 
x_c \\ 
y_c \\ 
z_c \\
1 \\
\end{bmatrix} = 
\begin{bmatrix} 
z_c \cdot x_n \\ 
z_c \cdot y_n \\ 
z_c \cdot z_n \\
1 \\
\end{bmatrix}
$$

The reason why it was necessary to multiply by $z_c$ is above. At this point, the GPU will automatically perform what is called the **perspective divide**, which just means it divides by $z_c$ to get 

$$\begin{bmatrix} 
x_n \\ 
y_n \\ 
z_n \\
1 \\
\end{bmatrix}$$

And these are now our normalized coordinates in NDC space. 

But wait, we didn't address what A and B are. We still need to normalize $z_c$ to get it in a range of -1 to 1. 

### Normalize $z_c$
We see from doing matrix multiplication above that $$A \cdot z_c + B = z_c \cdot z_n$$ 

$$z_n = A + \frac{B}{z_c}$$ 

What we know is that 
<mark> when $z_c$ is at the near plane, we want **$$z_n = -1$$** </mark>
<mark> and when $z_c$ is at the far plane, we want **$$z_n = 1$$** </mark>

**NOTE**: Unreal Engine uses a special kind of perspective divide called **reversed z perspective divide** where when $z_c$ is at the near plane: $$z_n = 1$$ and when $z_c$ is at the far plane: $$z_n = 0$$ 

So we get the equations: 

$$-1 = A + \frac{B}{n}$$
$$1 = A + \frac{B}{f}$$

Solving the system of equations, we get: 

$$B = -n(1 + A)$$ 
$$1 = A + \frac{(-n)(1 + A)}{f}$$

Simplifying, we get: 

$$A = \frac{f + n}{f - n}$$

If we plug this into B, we eventually get: 

$$B = \frac{-2fn}{f - n}$$

So our final matrix is: 

$$\begin{bmatrix} 
\frac{2n}{r-l} & 0 & -\frac{r + l}{r - l} & 0 \\ 
0 & \frac{2n}{t-b} & -\frac{t + b}{t - b} & 0 \\ 
0 & 0 & \frac{f + n}{f-n} & \frac{-2fn}{f-n} \\
0 & 0 & 0 & 1 \\
\end{bmatrix} \times \begin{bmatrix} 
x_c \\ 
y_c \\ 
z_c \\
1 \\
\end{bmatrix} = 
\begin{bmatrix} 
z_c \cdot x_n \\ 
z_c \cdot y_n \\ 
z_c \cdot z_n \\
1 \\
\end{bmatrix}
$$

It's also important to see that if our view frustrum is symmetric, then $$l = -r$$ and $$b = -t$$, so our final matrix would be: 

$$\begin{bmatrix} 
\frac{n}{r} & 0 & 0 & 0 \\ 
0 & \frac{n}{t} & 0 & 0 \\ 
0 & 0 & \frac{f + n}{f-n} & \frac{-2fn}{f-n} \\
0 & 0 & 0 & 1 \\
\end{bmatrix} \times \begin{bmatrix} 
x_c \\ 
y_c \\ 
z_c \\
1 \\
\end{bmatrix} = 
\begin{bmatrix} 
z_c \cdot x_n \\ 
z_c \cdot y_n \\ 
z_c \cdot z_n \\
1 \\
\end{bmatrix}
$$


## Section 3: NDC Space to Screen Space
Going to screen space is now pretty simple. 

<img width="2087" height="1000" alt="IMG_95AD7B7B8E0B-1" src="https://github.com/user-attachments/assets/4300cc05-87ce-4577-b3f2-9e75d458c5fa" />

Currently, $x_c$ ranges from -1 to 1. In screen space, the x coordinate ranges from 0 to the Width (W). 

So all we need to do is add 1 to get the range from 0 to 2, multiply by 0.5, and then multiply by W. 

$$x_s =  0.5 \cdot (x_n + 1) \cdot W$$ 
$$y_s = 0.5 \cdot (y_n + 1) \cdot H$$ 

For $z_c$ it is important to understand the concept of a **depth buffer**. The screen space depth buffer assigns each pixel a value between 0 and 1, where 0 is closest to the camera and 1 is farthest from the camera. This depth buffer ensures that objects are accurately drawn in front of one another and that precision is concentrated near the camera. 

So in screen space, the range for z is [0, 1], so: 

$$z_s = 0.5 \cdot (z_n + 1)$$

### References
- https://www.songho.ca/opengl/gl_projectionmatrix.html
- https://www.youtube.com/watch?v=k_L6edKHKfA
- https://carmencincotti.com/2022-05-09/coordinates-from-3d-to-2d/


And that's it! Thanks for reading! If you enjoyed this article, please give it a ⭐️

