# Dynamic Mode Decomposition

An assignment from OE5510, Machine Learning for Ocean Engineers, which I took at IIT Madras in my final year (fall 2024). I loved the course, and DMD is something you rarely find covered online, so I'm putting this up.

The notebook takes snapshots of flow past a cylinder and breaks them into a few dominant patterns using the SVD. It then fits a linear model for how those patterns evolve, and uses it to predict the flow forward from a single starting snapshot. The questions it answers are in `Problem Statement.pdf`.

![Predicted x velocity](Animations/x_vel_using_regression.gif)

## Running it

The data is `CYLINDER_ALL.mat` from the DATA.zip on [DMDbook.com](http://DMDbook.com). Put it next to `Solution.ipynb`, install the requirements with `pip install -r requirements.txt`, and run the notebook. The animation lines are commented out because they're slow.
