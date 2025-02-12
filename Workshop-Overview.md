# Databricks DBT Workshop Overview

Welcome to the Databricks DBT Workshop! In this workshop, we will explore how to perform data modeling to construct the medallion architecture in Databricks. Our goal is to transform raw data into valuable business insights and KPIs.

## Medallion Architecture

The medallion architecture consists of three layers: Bronze, Silver, and Gold. Each layer serves a specific purpose in the data processing pipeline:

![Data Product Medallion Architecture](1AD53606-7FAB-4186-8C44-89F08E922612.jpeg)

- **Bronze Layer**: This is the landing data zone where raw data is ingested. In our case, it includes data on orders, products, users, and reviews.
- **Silver Layer**: In this layer, we clean and transform the data to create a more refined dataset. This involves data cleansing, deduplication, and joining datasets.
- **Gold Layer**: The final layer where we create business-ready datasets. This is where we derive insights and KPIs such as Daily Sales and Average Product Rating.

## Data Modeling

We will perform facts and dimension modeling to organize our data effectively. This involves:

- **Fact Tables**: These tables store quantitative data for analysis. For example, a fact table for daily sales.
- **Dimension Tables**: These tables store descriptive attributes related to the fact data. For example, a dimension table for product details.

## Business Insights and KPIs

By the end of this workshop, you will be able to derive key business insights and KPIs, such as:

- Daily Sales
- Average Product Rating Daily

## Data Model

Below are the images of the data model we will be using in this workshop.

![Data Model](D8720FD5-5073-49A5-90BB-847CC8D7B588.jpeg)

## Conclusion

This workshop will equip you with the skills to transform raw data into actionable insights using the medallion architecture in Databricks. Let's get started!
