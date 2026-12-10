# Overview

Saki West is characterised by several rural settlements located within close proximity to Nigeria's international boundary with the Republic of Benin. The presence of these villages, together with local markets, road networks, and informal crossing points, creates a complex environment for cross-border movement and economic activities. While these interactions support local livelihoods and trade, they may also expose surrounding communities to smuggling-related activities.

Understanding how these settlements are spatially connected to major transportation corridors and market locations is important for identifying areas that may be more exposed to such activities. This study therefore applies Geographic Information Systems (GIS) and Remote Sensing techniques to examine the spatial distribution of potential smuggling routes, assess the relationship between nearby villages and market-linked road networks, and highlight locations that may require greater attention in border surveillance and security planning.

# Study Area

Saki West Local Government Area (LGA) is a border region located in Oyo State, southwestern Nigeria. It shares an international boundary with the Republic of Benin, making it an important area for cross-border interactions, trade, and security monitoring. The region serves as a corridor for both legal and illegal trade activities, with smuggling presenting a significant socio-economic and security challenge.
The terrain of Saki West is characterised by undulating hills, dense vegetation, and river networks, including the Okpara River, which forms part of the natural boundary with the Republic of Benin. These geographical features, combined with a network of official and unofficial border crossings, influence the movement of people and goods and can make border surveillance and law enforcement challenging.

 <img width="5846" height="3796" alt="study_area 2" src="https://github.com/user-attachments/assets/85877126-9e44-411c-8c84-cf2d765df229" />


# Objectives

- To identify and map major potential smuggling routes within the Saki West corridor, particularly along the Okerete–Saki Town axis, using GIS and Remote Sensing techniques.
- To assess the spatial coverage of existing border security measures and identify potential gaps in surveillance and enforcement.

# Proximity-Based Risk Mapping of Villages

This analysis was conducted to identify villages in Saki West that may be more exposed to smuggling-related activities based on their spatial relationship with market-linked transportation corridors.

First, a 4 km buffer was generated around major markets to establish the surrounding areas potentially connected to market activities. Within this buffer, a 2 km corridor was created along road segments that intersected or provided access to the market areas.

To further refine the assessment, a 500 m buffer was applied around the identified villages. Settlements located within this 500 m buffer and also falling inside the 2 km market-linked corridor were classified as **high-risk (red)**. Their proximity to accessible road networks and market connections suggests that they may have greater exposure to potential smuggling-related movements.

Conversely, villages located within the 4 km market buffer but outside the 2 km corridor were classified as **lower-risk (green)**, indicating a less direct spatial connection to the identified market-linked transportation routes.

This classification provides a spatial indication of relative exposure rather than confirmation of actual smuggling activities. It helps highlight settlements that may require further investigation and consideration in border security planning.

<img width="11575" height="8185" alt="market2" src="https://github.com/user-attachments/assets/cf0fa501-73ab-4953-bcd9-bb87e000704c" />
