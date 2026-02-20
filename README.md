# Supply Chain Risk and Disruption Intelligence System

Hi, I am Prerna. This is a small vlog style write up of what I built and why I built it.

## What I was curious about
I kept asking myself one question.

If supply chain disruptions are so expensive, why do we usually notice them only after they happen

So I tried to build something that feels closer to how an operations team would monitor risk day to day.

## What I built
A Power BI control style dashboard that tracks disruption risk across suppliers and countries using engineered risk metrics.

Live dashboard link  
https://app.powerbi.com/view?r=eyJrIjoiMGNhM2Q1N2MtNTdhMC00OTkxLWIzZjktYjc3MjRhM2FjOTA5IiwidCI6Ijk2NDY0YThhLWY4ZWQtNDBiMS05OWUyLTVmNmI1MGEyMDI1MCIsImMiOjN9

## The dataset in one line
113k plus logistics records with supplier reliability, lead time, demand, inventory, delay probability, and disruption likelihood.

## My thinking process
I did not want a dashboard that only shows costs and delays.

I wanted it to answer questions like  
Which suppliers are drifting into high risk  
Which regions concentrate disruption exposure  
What happens when demand pressure meets low inventory  
Where do supplier risk and delay probability overlap

## The risk language I used
I used simple risk terms on purpose so it stays understandable.

### Overall Supply Chain Risk Score
This is a normalized score from 0 to 1.  
Closer to 1 means higher disruption risk in the network.

### Supplier Risk Score
Higher means the supplier is more likely to cause disruption due to reliability, delay probability, and lead time patterns.

### Inventory Vulnerability Score
Higher means demand pressure is high compared to available inventory, so stockout risk rises.

### Global Disruption Risk Index
A composite signal that combines operational factors into one disruption indicator.

## What the dashboard shows
KPI cards to summarize risk fast  
Risk distribution across low, moderate, and high risk  
A supplier risk versus delay probability quadrant that highlights critical disruption zones  
A world map view to see country level risk exposure  
Slicers for risk category, supplier country, and delay probability thresholds

## One insight that stood out
Risk was not random.

When delay probability and supplier risk moved together, it created dense disruption clusters, especially when the supply base depended heavily on certain regions.

## Tools I used
Python for feature engineering and risk metric creation  
Power BI Web for modeling, slicers, KPIs, and interactive visuals

## How to use this project
Open the Power BI link and try this flow.

1. Filter High Risk in the risk category slicer  
2. Choose one supplier country  
3. Move the delay probability slider to focus on high delay zones  
4. Watch how the scatter quadrant and map change together

This project is meant to show that I can take raw operational data, engineer meaningful metrics, and build an interactive decision support dashboard that is easy to interpret.

Thanks for reading.

