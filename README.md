<div align="center">
  <img src="./images/logo.png" height="128" alt="Logo"/>
  <h1 align="center">Animanga Recommendation System</h1>

  <div align="center">
    <a href="https://github.com/u-Kuro/Kanshi-Anime-Recommender/releases/latest/download/Kanshi-alpha.apk">
      <img src="./images/android-download-alpha.svg" alt="Download Alpha (Machine Learning)"/>
    </a>
    <a href="https://kanshi-alpha.vercel.app">
      <img src="./images/web-visit-alpha.svg" alt="Visit Alpha (Machine Learning)"/>
    </a>
  </div>
  <br/>
  <div align="center">
    <a href="https://github.com/u-Kuro/Kanshi-Anime-Recommender/releases/latest/download/Kanshi.apk">
      <img src="./images/android-download.svg" alt="Download"/>
    </a>
    <a href="https://kanshi.vercel.app">
      <img src="./images/web-visit.svg" alt="Website"/>
    </a>
  </div>
  <hr/>
  <div align="center">
    <img src="./images/desktop-preview-1.png" width="97.75%;"/>
    <img src="./images/android-preview-1.png" style="width:23.85%;">
    <img src="./images/android-preview-2.png" style="width:23.85%;">
    <img src="./images/android-preview-3.png" style="width:23.85%;">
    <img src="./images/android-preview-4.png" style="width:23.85%;">
  </div>
</div>

# What Is It
A system that connects to a user's anime tracking account, studies everything they've seen, and produces a personalized ranked list of what to see next across thousands of titles.

---

# What the System Does

The user enters their username from AniList (a popular anime and manga tracking site). It pulls their entire history of rated titles, cross-references it against a built-in catalogue of thousands of anime, manga, and novels, and runs a scoring algorithm trained on their personal taste. The result is a recommendation list ranked from most to least likely to match what they enjoy. The list updates automatically whenever AniList detects a change in the database or user's account.

---

# Data Sources

| Source                        | What Is Pulled                                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------------------------|
| **Built-in catalogue**        | Full details on thousands of anime, manga, and novels: titles, genres, descriptive tags, production studios, community ratings, popularity counts, release dates, and franchise relationships between titles.                            |
| **User's AniList account**    | Everything the user has tracked: what they've watched or read, whether they completed it, their personal rating, and how many episodes or chapters they've gotten through.                                                           |
| **AniList (timestamp check)** | A single timestamp of when the user's account last changed. Checked every time the system opens to decide whether a fresh sync is needed.                                                                                               |

---

# What Is Collected Per Title

Every title in the catalogue carries these fields, all of which are used in ranking and filtering:

| Data Point              | What It Represents                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| Genres                  | Broad content categories: Action, Romance, Horror, etc.                                                |
| Descriptive tags        | Granular descriptors, each with a relevance percentage specific to that title (e.g. "Time Skip: 78%")  |
| Tag groupings           | Higher-level categories above individual tags (e.g. "Setting," "Demographic")                          |
| Production studio       | Who made it, flagged as primary or supporting                                                          |
| Community rating        | Average score given by all AniList users (0–100)                                                       |
| Tracking count          | How many AniList users have added it to their list                                                     |
| Favorites count         | How many users have marked it as a favorite                                                            |
| Trending rank           | Current trending position on AniList                                                                   |
| Release status          | Finished airing · Currently airing · Not yet released · Cancelled                                      |
| Format                  | TV series · Movie · OVA · Manga · One-shot · Light novel                                               |
| Season and year         | Example: Fall 2023                                                                                     |
| Country of origin       | Japan, South Korea, China, Taiwan, etc.                                                                |
| Franchise links         | Whether this title is a sequel, prequel, adaptation, spin-off, or alternative version of another title |
| Episode / chapter count | Total and how far the user has gotten                                                                  |
| Next episode air date   | Exact timestamp of the upcoming episode for currently airing titles                                    |

---

# How the Recommendation Algorithm Works

A machine learning model (**XGBoost**, gradient-boosted decision trees) is trained on the user's own ratings, then predicts a score for every title in the catalogue. Training and scoring both run on the user's device, in a background web worker.

## Step 1: Choose the ratings to learn from

Rated titles are sorted by the user's score, then by popularity. Working down that order, every title that is kept causes its directly related titles to be skipped (source, adaptation, prequel, sequel, parent, side story, summary, compilation, alternative, spin-off). This stops one franchise from being counted many times.

At least **22 rated titles** must remain. Otherwise, the [general ranking](#without-enough-ratings) is used.

The user's rating scale (out of 3, 5, 10, or 100) is detected from the highest score they have given.

## Step 2: Find natural groups in the numbers

For each numeric field (popularity, episode count, release year, and so on), the algorithm looks across the whole catalogue for break points and sorts titles into groups. It does this in two ways:

- **Density**: splits at the sparse gaps between crowded ranges of values
- **Degree**: groups neighbouring values by how often they occur

## Step 3: Measure the user's affinity for each attribute

For every genre, tag, studio, format, season, country, number group, and similar attribute, two questions are asked:

- **Does the user seek it out?** How often it appears on their list (rated or not), compared with what would be expected from the popularity of those titles alone.
- **Does the user like it?** How many of the rated titles that have it scored at least 70% of the user's scale. Attributes with few ratings are pulled toward the average, so a single score cannot dominate.

The two answers are combined by rank into one affinity value between 0 and 1. Tags are measured separately for titles where the tag is prominent (relevance above that tag's median) and where it is minor.

## Step 4: Describe each title as a set of features

| Feature group  | Contents                                                                                                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Numbers**    | Community score, popularity, favorites-to-popularity ratio, episodes, chapters, volumes, duration, release date, and counts of tags, genres, studios, relations, and source material |
| **Attributes** | Media type, format, season, country, release status, genres, tags (with relevance percentage), relation types, source material, and number groups                                    |
| **Affinities** | The values from Step 3, summarized (average, lowest, highest) per attribute, per theme (content, production, length, etc.), and overall                                              |

Missing values are left blank, which XGBoost handles on its own.

## Step 5: Train the model

XGBoost learns to predict the user's own score from these features. It builds 327 small trees (maximum depth 5) with a low learning rate, using random samples of titles and features along with regularization to limit overfitting.

If the model cannot find any pattern to split on, the general ranking is used instead.

## Step 6: Score every title in the catalogue

The trained model predicts a score for every title, which produces two values:

| Value              | What It Is                                                                                                                                                                              |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Score**          | The model's prediction                                                                                                                                                                  |
| **Weighted score** | The prediction, reduced proportionally if the title's popularity is below average for its type (anime, manga, or novel) or its community rating is below the catalogue average. This is the default sort order. |

Both are then fitted within the user's rating scale.

## Step 7: Classify each title into a tier

Tiers are based on the unweighted score.

| Tier                  | Condition                                                                                    | Meaning                                       |
| --------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 🟢 **Strong match**   | Above the average predicted score of titles the user rated higher than their personal average | Closest to the user's favorites               |
| 🟠 **Possible match** | Above the average predicted score of all catalogue titles                                    | Moderate signal                               |
| 🟣 **Weak match**     | Everything else                                                                              | Little evidence this would appeal to the user |

## Step 8: Highlight what drives the match

Each title's genres, tags, and main studios are marked as **favorite**, **disliked**, or **other**, based on how often the user picks and likes them. These marks are used for display and filtering, and do not change the score.

## Step 9: Report how accurate the algorithm is

The algorithm compares its predictions with the user's actual ratings and shows the average gap as a percentage of the rating scale (lower is better). This is measured on the same titles the model learned from, so the error on unseen titles is likely to be higher.

## Without Enough Ratings

With too few ratings to train a model, titles are ranked by general appeal instead:

**Score = (favorites ÷ popularity) × community score**

The same low-popularity and low-rating adjustment produces the weighted score. No accuracy figure is shown. **Strong match** is measured against the titles the user has rated, so it is empty if they have rated none.
