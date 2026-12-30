# Data science notebooks

Three projects from the MIT IDSS Data Science and Machine Learning program (2024). Each notebook opens with the business question and ends with what I found and what I'd recommend.

| Notebook | Question | Methods |
|---|---|---|
| [lead_conversion.ipynb](lead_conversion.ipynb) | Which leads are likely to become paying learners, and what drives conversion? | Logistic regression, SVM, decision trees, random forests, tuned for recall |
| [recommendations.ipynb](recommendations.ipynb) | Which products should we suggest to each shopper? | Popularity baseline, user-user and item-item collaborative filtering, SVD |
| [food_delivery.ipynb](food_delivery.ipynb) | What drives order demand, ratings and delivery time for a food delivery app? | Exploratory data analysis and business recommendations |

The problems, datasets and a few helper functions came from the program. The analysis and recommendations are mine. The data files aren't included. To rerun a notebook outside Colab, put its CSV in a `data/` folder next to it.

Built with Python, pandas, scikit-learn, scikit-surprise, matplotlib and seaborn.
