# Movie Recommendations with SVD

Applied Linear Algebra (MATH252) lab at Kyiv School of Economics. I implemented the singular value decomposition through the eigendecomposition of AᵀA in NumPy and used it to build a simple movie recommender on the MovieLens dataset.

| | |
| --- | --- |
| **Data** | MovieLens (small): 100,836 ratings from 610 users on 9,724 movies, 98.3% of the user–movie matrix empty |
| **Method** | Mean-centred ratings matrix → truncated SVD → latent "taste" space for users and movies |
| **Output** | Similar movies by cosine similarity and top-10 recommendations per user |
| **Stack** | Python, NumPy, pandas, SciPy, Matplotlib, Jupyter |

## What's inside

1. **SVD from AᵀA** (Task 1): right singular vectors and singular values from the eigenvectors and eigenvalues of AᵀA, left singular vectors from Avᵢ / σᵢ, checked on test matrices (U Σ Vᵀ = A, orthonormal U and V).
2. **Taste space** (Task 2, part 1): filter users with fewer than 200 ratings and movies with fewer than 50, fill gaps with each user's mean, subtract that mean, keep k = 3 components and plot users and movies in 3D.
3. **Similar movies:** cosine similarity between movie vectors. For *Toy Story* the closest titles are *The Wizard of Oz*, *Mary Poppins* and *E.T.*; for *Star Wars: Episode IV* they include *The Empire Strikes Back* and *The Princess Bride*.
4. **Filling strategy:** compares filling empty cells with 0, 3, 10 and the user's mean, and shows why the mean works best (otherwise the first components describe how generous a user is, not what they like).
5. **Recommendations** (Task 2, part 2): lighter filtering (users and movies with at least 20 ratings), reconstruction for k = 1…500, and the 10 highest predicted ratings among movies each user has not rated yet.

## Results

Average error on the ratings that exist, by number of components k:

| k | 1 | 5 | 10 | 20 | 50 | 100 |
| --- | --- | --- | --- | --- | --- | --- |
| Error (stars) | 0.66 | 0.62 | 0.59 | 0.54 | 0.42 | 0.29 |

The error keeps falling as k grows because it is measured on the same ratings the model was built from, so it shows how much of the matrix each rank explains, not how well unseen ratings are predicted. I used k = 20 for recommendations: enough detail to separate tastes without simply copying back the known ratings.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook lab.ipynb
```

`ratings.csv` and `movies.csv` are in the repository; the task description is `ALA_Lab3_SVD..pdf`.

## Data

MovieLens latest-small dataset by [GroupLens Research](https://grouplens.org/datasets/movielens/), University of Minnesota. F. Maxwell Harper and Joseph A. Konstan. 2015. The MovieLens Datasets: History and Context. ACM Transactions on Interactive Intelligent Systems 5, 4.
