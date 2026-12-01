# AI Use-Case Brief: Predicting Household Water Shortages

## The problem
- Many communities in Kenya experience recurring water shortages that disrupt households, schools, businesses, and healthcare facilities.
- Residents, especially low-income households and people in drought-prone or rapidly growing areas, are affected most.
- The challenge is to identify neighbourhoods likely to experience shortages before they occur.

## The prediction
- The AI system would predict whether a neighbourhood is likely to experience a water shortage in the next 7 days.
- It could also estimate the expected severity, such as low, moderate, or severe shortage.
- Utilities could use the prediction to plan tanker deliveries, repair work, and public notifications.

## The data
- Historical water supply volumes, delivery schedules, outages, and maintenance records.
- Rainfall, river levels, reservoir levels, temperature, and seasonal weather forecasts.
- Neighbourhood population, housing density, water prices, and recent service complaints.
- This data could come from county water utilities, Kenya Meteorological Department, community reporting apps, and national open-data sources.

## The paradigm
- This is primarily **supervised classification** because the system would learn from historical neighbourhoods labelled as having or not having a shortage.
- A model that predicts shortage severity could use **regression or multiclass classification**.
- Supervised learning is appropriate because past observations and shortage outcomes can provide labelled training examples.

## Risks
- If historic service records favour wealthier or better-monitored areas, the model could allocate tanker water unfairly and neglect underserved communities.
- Shortage predictions should be reviewed by water operators and used alongside local reporting rather than as the only decision-maker.
