# 🎵 Music Clustering using K-Means & PCA

##  Project Overview
The project groups songs into clusters based on their audio features using K-Means clustering. PCA is used to visualize clusters in 2D.

---

##  Objective
- Group similar songs together
- Understand patterns in music data
- Useful for recommendation systems

---

## 📊 Dataset
- ~95,000 songs
- Features include:
  - Energy
  - Tempo
  - Danceability
  - Loudness
  - Speechiness

---

## ⚙️ Steps Performed

### . Data Preprocessing
- Removed unnecessary columns
- Handled missing values

### . Feature Scaling
- Used StandardScaler

### . Optimal Clusters
- Used Elbow Method
- Selected K = 5

### . Model Building
- Applied K-Means clustering

### . Evaluation
- Used Silhouette Score

### . Visualization
- PCA used for 2D cluster visualization

---

##  Results
- Data grouped into 5 clusters
- Some overlap observed between clusters

---

##  Insights
- Cluster 1: High energy songs
- Cluster 2: High speechiness (rap/spoken)
- Cluster 3: Balanced songs
- Cluster 4: Fast tempo songs
- Cluster 5: Calm/acoustic songs

---

## Files
- `music_clustering_kmeans.ipynb`
- `clustered_songs.csv`

---

##  Conclusion
K-Means successfully grouped songs, but clusters overlap due to similar features.

---

##  Limitations
- Low silhouette score
- K-Means assumes spherical clusters