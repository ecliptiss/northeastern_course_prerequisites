# Northeastern Course Prerequisites

An analysis of Northeastern course prerequisites and their relationships using introductory network science techniques and metrics to assist high school students in gaining the most "academic flexibility".

## Procedure
- Scrape courses off Northeastern's Course Descriptions
- Create a graph in NetworkX with courses as nodes, prerequisite chains as directed edges
- Graph in Gephi Lite, analyze results
- Examine different metrics to determine different perspectives

## Key Findings
- First-Year Writing, Calculus 1 stands out as having high descendant count and course diversity
- Little difference between courses with high descendant count vs high course diversity
- Existence of "hubs" of tightly connected courses

## Dataset
Scraped via BeautifulSoup from Northeastern's Course Descriptions: https://catalog.northeastern.edu/course-descriptions
