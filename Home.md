## LightSpeed Project Wiki

#### Overview
*LightSpeed* is a platform designed to assist users in planning urban and intercity travel around Prague based on personal preferences, real-time data, and sustainable options.
The system integrates multiple modes of transportation (bus, tram, metro, bicycle, walking, etc.) and leverages real-world data sources to provide optimized travel alternatives.

The goal is to combine user needs, transportation availability, and environmental considerations into a seamless route planning experience. <br>

#### Main Concepts
 - **Traveler** <br>
     _A user of the platform who plans and executes travel routes_
 - **LightSpeed Platform** <br>
     _The backend system responsible for managing travelers, travel searches, alternatives, vehicle updates, and stop data_
 - **External Transportation System** <br>
     _Third-party real-world systems (e.g., city transit providers or taxi companies) that supply vehicle and delay updates_
 - **Vehicle** <br>
     _Actual transportation vehicles (buses, trams, metros) serving stops_
 - **Stops and Locations** <br>
     _Physical points in space where vehicles stop, or locations that travelers can visit_
 - **Personal Statistics** <br>
    _Reports generated for travelers regarding their travel emissions and expenditures_
 - **Seasonal Trend Reports** <br>
    _Aggregated reports produced by data analysts, based on travel patterns observed over time_

#### Core Features
 - **Personalized Route Search** <br>
   _Based on user preferences like speed, cost, environmental impact, and transportation modes_
 - **Multi-modal Travel Alternatives** <br>
    _Routes combining different types of transportation, optimized for user's criteria_
 - **Real-time Adaptation** <br>
   _Updates travel plans based on live vehicle data_
 - **Accessibility Filters** <br>
    _Route searches can consider wheelchair accessibility and other mobility constraints_
 - **Carbon Tracking** <br>
    _Measures and reports on emissions saved based on transportation choices_
 - **Analytics Platform** <br>
    _Allows Data Analysts to view seasonal and demographic travel trends_

#### Important Extensions
 - Dynamic ticket purchasing and reservation system
 - Advanced predictive travel time estimation using machine learning

#### Domain Model
![LS domain model](https://github.com/aliekins/Lightspeed_LS/blob/main/domainDiagram/svg/Domain_model_final.svg)