# Movie Recommendation System

## Project Overview

This project builds a movie recommendation system that suggests movies similar to a movie selected by the user. It uses movie genres for a content-based recommendation approach and also creates a popularity-based baseline using user ratings.

An optional item-based collaborative filtering approach is included as an additional experiment.

## Dataset

The project uses the `movies.csv` and `ratings.csv` files supplied with the Virtual Works internship task.

### Dataset details

| File | Rows | Columns |
|---|---:|---|
| movies.csv | 640 | 3 |
| ratings.csv | 41,866 | 4 |

**movies.csv columns**
- `movieId`: Unique movie identifier.
- `title`: Movie title.
- `genres`: Movie genres separated by the `|` character.

**ratings.csv columns**
- `userId`: User identifier.
- `movieId`: Movie identifier.
- `rating`: User rating.
- `timestamp`: Time when the rating was recorded.

The ratings file contains 520 unique users. The ratings range from 0.5 to 5.0.

**Dataset credit:** Dataset files were provided in the Virtual Works internship project files. The supplied files did not include a separate licence statement, so this project does not claim a MovieLens or GroupLens licence.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Project Workflow

1. Load the movie and rating CSV files.
2. Explore the datasets and check for missing values and duplicate records.
3. Convert movie genres into numerical vectors using `CountVectorizer`.
4. Calculate pairwise movie similarity using cosine similarity.
5. Create a `recommend(title, n=5)` function to return the five most similar movies.
6. Build a popularity-based baseline using average ratings and a minimum rating-count threshold.
7. Test the recommendation function with three movie titles.
8. Optionally, build item-based collaborative filtering using the user-movie ratings matrix.

## Content-Based Recommendation

The content-based model uses the `genres` column. Genres are separated using `|` and converted into numerical vectors with `CountVectorizer`. Cosine similarity is then used to measure how similar two movie genre vectors are.

The `recommend(title, n=5)` function:
- Finds the selected movie in the dataset.
- Calculates its similarity with the other movies.
- Excludes the selected movie from the results.
- Returns the five most similar movies.
- Displays a clear message if the requested title is not present in the dataset.

### Example recommendations

The following examples are based on the supplied dataset and genre similarity:

**Input: `Hidden Harbours (2011)`**
- Electric Stations 2 (2005)
- The Last Monsoon (2012)
- Wild Stations (1999)
- The Burning Echo (2013)
- The Wild Mirror (2005)

**Input: `Burning Lighthouses (2008)`**
- Gauri and the Monsoon (2025)
- The Wild Monastery (2001)
- Electric Caravans (2010)
- Radhika and the Monastery 2 (2010)
- Radhika and the Monastery (2005)

**Input: `Compass of Neelgiri (1997)`**
- Priya and the Satellite (2001)
- The Secret Tide (2012)
- The Lucky Lighthouse 2 (2006)
- Monastery of Kalindi (2000)
- Harbour of Ravipur (2011)

These recommendations are based on genre overlap, not on plot, cast, director, or user preferences.

## Popularity-Based Baseline

A popularity baseline ranks movies by their average user rating. To reduce the effect of movies with very few ratings, a minimum of **20 ratings** is required.

The threshold of 20 is a simple reliability filter: it removes movies with very limited rating evidence while retaining a substantial set of titles for comparison. It is a project choice, not a universal rule.

The top results are calculated from the supplied ratings data. The notebook prints the current top-rated movies and their average ratings and rating counts.

## Optional: Item-Based Collaborative Filtering

The optional collaborative filtering section creates a user-movie rating matrix and calculates cosine similarity between movies based on users' ratings. This approach uses rating patterns rather than only movie genres.

## Cold-Start Problem

The cold-start problem occurs when a new movie or a new user has little or no information available. A content-based system needs movie metadata such as genres, while collaborative filtering needs rating history. A popularity-based list can be used as a fallback until enough information becomes available.

## Testing

The recommendation function is tested with three movies from the dataset. The notebook also tests a title that is not in the dataset to confirm that the function returns a clear not-found message.

The example recommendations are checked to see whether the suggested movies share genres with the selected movie.

## Conclusion

This project demonstrates how a simple movie recommendation system can be built using content-based filtering and cosine similarity. A popularity-based baseline is also used for comparison, and item-based collaborative filtering is included as an optional extension.

The content-based approach recommends movies with similar genres, while the popularity baseline highlights movies with strong average ratings and a sufficient number of ratings.
