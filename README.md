# Dynamic Mode Decomposition

This is an assignment from OE5510, Machine Learning for Ocean Engineers, a course I took at IIT Madras in the fall of 2024, my final year. I enjoyed the whole course, and this assignment is one I kept coming back to. Dynamic Mode Decomposition doesn't get covered much online compared to other techniques, so I wanted to put a worked example out there for anyone trying to get a feel for it.

The idea behind DMD is simple. You take a series of snapshots of a system changing over time, here a fluid flowing past a cylinder, and break it into a small number of spatial patterns. Each pattern has its own way of growing, decaying or oscillating. Once you have those, you can rebuild the flow from very little information, and you can step it forward in time with nothing more than a matrix.

## The data

The dataset is the classic flow past a cylinder from the book *Data-Driven Science and Engineering* by Brunton and Kutz. You can download it from [DMDbook.com](http://DMDbook.com). The file is `CYLINDER_ALL.mat`, and it's too large to keep in this repository. It holds 151 snapshots of the x and y velocity fields (`UALL` and `VALL`) on a 199 × 449 grid. Each snapshot is flattened into one column of a matrix.

![Velocity along x](Animations/velocity_along_x.gif)

## What the notebook does

`Solution.ipynb` works through the questions in `Problem Statement.pdf`, roughly in this order:

1. It takes the SVD of the x and y velocity matrices and plots the singular values. The values fall off very quickly, which tells you most of the flow is described by a handful of patterns. The columns of U are those patterns, the "eigenflows", and the first three are animated.
2. It counts how many modes you need to keep 90%, 99% and 99.9% of the energy, then rebuilds the flow from only those modes. For the x velocity, one mode already captures about 98%, and three or four modes look almost the same as the original. The y velocity needs more, around 3, 6 and 10 modes. The notebook prints the reconstruction error for each case.
3. It keeps 10 modes and checks that a single snapshot (k = 89) can be rebuilt from the mode shapes and their amplitudes at that moment.
4. This part is the actual DMD. It fits a linear model, w(k+1) = A w(k), describing how those amplitudes change from one snapshot to the next. It solves for A with a pseudo-inverse and plots its eigenvalues in the complex plane.
5. Starting from the first snapshot alone, it applies A over and over to predict the rest of the flow, then compares the result with the real thing.

![Predicted x velocity using the fitted linear model](Animations/x_vel_using_regression.gif)

The bonus question asks at what point the prediction starts to fall apart as you train on more snapshots. In my runs, things held up to about 33 snapshots for x and 41 for y. Past that, the extra data mostly adds directions that look like noise, and the model starts fitting those instead of the real dynamics.

## Running it

You'll need Python with `numpy`, `scipy`, `matplotlib` and `Pillow`. Put `CYLINDER_ALL.mat` in the same folder as the notebook and create a `Plots` folder, since the notebook saves figures there. The animation calls are commented out because they take a while. Uncomment them if you want to make the GIFs yourself, and they'll be written to `Animations`.

## Where to go from here

If this is your first time seeing DMD, Steve Brunton's lectures on YouTube and the DMD book are the best places to start. I'd also suggest playing with the number of modes and the number of training snapshots in the notebook, because seeing how the reconstruction changes taught me more than the equations did.
