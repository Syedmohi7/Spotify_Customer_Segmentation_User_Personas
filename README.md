**🎧 Spotify Customer Segmentation & User Persona Analysis
From listening behaviour to actionable user personas — using Python, Machine Learning, and Databricks.**

🌟 Project Overview
This project explores how Spotify users interact with a music-streaming platform and groups them into meaningful behavioural segments. It identifies patterns in listening intensity, session habits, engagement, skips, likes, and ad interactions.

The goal is to turn user-level behavioural data into four interpretable listener personas, then connect each persona to potential product, engagement, retention, and monetisation strategies.

The workflow covers data validation, exploratory data analysis, distribution and skewness analysis, feature preparation, clustering experiments, cluster profiling, and business interpretation.

🎯 Objectives
- Validate the structure and quality of user behaviour and demographic data.
- Understand feature distributions, skewness, outliers, and scale differences.
- Identify meaningful behavioural dimensions for segmentation.
- Compare clustering algorithms and feature-preparation methods.
- Build four user clusters and interpret them as listener personas.
- Profile clusters using demographic and device attributes.
- Translate analytical findings into product and growth recommendations.
- 
📊 Dataset
The project uses two Databricks tables:
Dataset	Shape	Description
spotify_user_behavior	108,000 rows × 26 columns	Listening habits, engagement, and audio-preference metrics
spotify_user_demo	108,000 rows × 6 columns	Demographics, location tier, device, and subscription tenure
Both tables are designed at one row per user_id and are joined using that key.

Data validation documented in the report:
- 108,000 users in each table.
- No duplicate user_id values in either table.
- No unmatched user IDs between the tables.
- 0% missing values across all 32 columns in the validation report.
- Rule-based checks for valid ranges and bounded metrics.
The source tables are stored in the Databricks workspace and are not included in this repository. Access to the tables or an equivalent dataset is required to reproduce the workflow.

🧠 Clustering Features
The modelling workflow focuses on seven behavioural features:
Feature	Behavioural dimension
daily_listening_minutes	Listening intensity
sessions_per_day	Listening frequency
days_active_last_30	Consistency
avg_session_minutes	Session depth
skip_rate	Content friction
liked_songs_pct	Positive engagement
ads_skipped_pct	Ad tolerance / monetisation friction
user_id is retained for identification and joining, but is not used as a clustering feature. Rows with missing values in the selected features are dropped by the experiment runner.

🔍 Exploratory Data Analysis
Data quality and structure
- Table dimensions and schema checks.
- Primary-key uniqueness and join coverage.
- Missing-value and fill-rate analysis.
- Descriptive statistics and domain-based range validation.
- 
Distribution and skewness
- Summary statistics, including mean and median comparisons.
- Histograms for heavily skewed behavioural counts.
- Boxplots to inspect potential outliers.
- Separate inspection of bounded 0–1 engagement-rate features.
- Feature-scale comparisons to identify variables that could dominate distance calculations.
The analysis identifies right-skewed behavioural counts and time-based variables, while percentage/rate features are bounded between 0 and 1. This makes scaling and transformation important considerations for distance-based clustering.

⚙️ Modelling Approach
The experiment runner evaluates combinations of clustering algorithms and feature-preparation methods, using four clusters (K = 4) and a fixed random seed of 42.
Algorithms evaluated
- K-Means
- Gaussian Mixture Model (GMM) — Full covariance
- GMM — Tied covariance
- GMM — Diagonal covariance
- GMM — Spherical covariance
- 
Scaling and transformation methods evaluated
- Unscaled features
- StandardScaler
- MinMaxScaler
- RobustScaler
- PowerTransformer — Yeo-Johnson
- PowerTransformer — Box-Cox (skipped when values do not meet its strictly-positive requirement)
- Quantile binning with 3 bins
- Quantile binning with 5 bins
Evaluation metrics

The experiment summary records:
- Silhouette score
- Cluster-wise user counts
- K-Means inertia
- GMM log-likelihood, AIC, and BIC where applicable
- Notes for transformations that cannot be applied
- 
The master experiment script sets BEST_ITERATION_NUMBER = 3 and reruns that configuration to generate the best_cluster assignments. Based on the experiment-grid ordering in the script, iteration 3 corresponds to K-Means with MinMax-scaled features.
Reproducibility note: The supplied code contains the selected iteration setting, but the exported materials do not include a complete, verifiable experiment-results table or final numeric silhouette score. Exact clustering scores and cluster sizes are therefore not claimed here. Re-run the experiment in Databricks to capture the metrics produced by your data and environment.

👥 The Four Listener Personas
The persona report interprets the four behavioural clusters using listening intensity, frequency, session depth, consistency, skip behaviour, and ad tolerance.
Cluster	Persona	Behavioural interpretation	Potential strategic focus
Cluster 0	🍃 Casual Snackers	Lower listening intensity, shorter sessions, and moderate consistency; more occasional listening behaviour.	Lightweight engagement, trending playlists, frictionless experience, and gentle premium discovery.
Cluster 1	🧭 Exploratory Samplers	Frequent content exploration, broader sampling, higher skip tendency, and lower consistency.	Personalised discovery, playlist recommendations, onboarding improvements, and re-engagement.
Cluster 2	💚 Habitual Loyalists	Consistent listening, longer sessions, and established listening routines.	Retention, loyalty initiatives, daily mixes, and relevant premium conversion campaigns.
Cluster 3	🔥 Power Streamers	Highest listening intensity, deep sessions, strong consistency, and lowest skip behaviour.	Advanced personalisation, exclusive experiences, premium-value propositions, and loyalty advocacy.
Persona names are analytical labels used to explain cluster patterns. They are not official Spotify customer categories. Strategic opportunities are recommendations, not measured business outcomes.

📈 Cluster Profiling & Visual Analysis
The profiling workflow joins the cluster output with demographic data using user_id and examines:
- Cluster size and share distribution.
- Average age and subscription tenure by cluster.
- Country, city-tier, and device-type distributions.
- Numeric profile heatmaps.
- Cluster-size charts and demographic boxplots.
- Behavioural comparisons: intensity vs. skip rate, session depth vs. frequency, and consistency vs. ad tolerance.
These views help explain what each cluster represents beyond its numeric cluster ID.

💡 Business & Product Implications
The segmentation can support product questions around:
- Retention: Which listeners may benefit from habit-building reminders or re-engagement?
- Discovery: Which users may respond to better recommendations and discovery experiences?
- Premium conversion: Which consistent, highly engaged listeners may be suitable for relevant premium offers?
- Experience design: How could the experience adapt to different session lengths and engagement patterns?
- Monetisation: How does ad interaction vary across behavioural segments?
These are opportunities suggested by the segmentation, not proof of causal impact or actual revenue uplift.

🛠️ Tech Stack
- Python — analysis and workflow development
- Apache Spark / PySpark — loading Databricks tables
- Databricks — data workspace and notebook environment
- Pandas & NumPy — data manipulation
- Matplotlib & Seaborn — exploratory and cluster visualisations
- Scikit-learn — K-Means, Gaussian Mixture Models, scaling, transformations, and silhouette evaluation
- 
🔄 End-to-End Workflow
1. Load behaviour and demographic tables from Databricks.
2. Validate table shapes, schema, keys, missingness, and value ranges.
3. Explore distributions, skewness, outliers, and feature-scale differences.
4. Select seven interpretable behavioural features.
5. Run clustering experiments across algorithms and scaling/transform methods.
6. Compare outputs using silhouette scores and model-specific diagnostics.
7. Re-run the selected configuration and append cluster labels.
8. Join cluster output with demographic data.
9. Profile the four clusters and develop listener personas.
10. Translate behavioural patterns into product and growth recommendations.
 
▶️ Reproducing the Project
1. Clone this repository.
2. Install the required Python libraries.
3. Open the notebooks in Databricks or adapt the Spark table-loading section.
4. Make the following source tables available:
   - workspace.spotify.spotify_user_behavior
   - workspace.spotify.spotify_user_demo
5. Run the data-quality and EDA steps.
6. Run the experiment grid and inspect the generated results_df.
7. Confirm or change BEST_ITERATION_NUMBER based on your evaluation.
8. Run the profiling workflow to generate cluster summaries and visualisations.
Install core dependencies:
pip install numpy pandas matplotlib seaborn scikit-learn
Use a compatible Databricks Runtime with Spark and the required Python dependencies for the Databricks workflow.

⚠️ Limitations & Responsible Interpretation
- The source data is stored in a Databricks workspace and is not bundled with this repository.
- The exported materials do not expose a complete final experiment-results table, so exact silhouette values and cluster counts are intentionally not stated.
- Cluster IDs are arbitrary labels; their numeric order is not a ranking.
- Clustering is exploratory and depends on feature selection, scaling, algorithm settings, and random initialisation.
- Persona descriptions simplify behavioural patterns and should be validated before real customer decisions.
- Recommendations are hypotheses for product experimentation, not measured improvements in retention, revenue, or customer lifetime value.
- This is an independent analytical portfolio project and is not affiliated with or endorsed by Spotify.
- 
🚀 Key Takeaway
This project demonstrates how raw listening activity can be transformed into interpretable customer segments. By combining data-quality checks, distribution analysis, systematic clustering experiments, demographic profiling, and business interpretation, it creates a foundation for more personalised listener experiences and data-informed product strategies.

👨‍💻 Author
Syed Mohiuddin Jeelani Jaffri

If you find this project interesting, feel free to ⭐ the repository!
