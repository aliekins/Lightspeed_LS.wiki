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
 - **User Settings** <br>
     _Configuration for a traveler's preferred mode of travel (fast, cheap, green) and preferred transportation types (bus, tram, metro, etc.)_
 - **LightSpeed Platform** <br>
     _The backend system responsible for managing travelers, their settings, travel searches, proposed travel alternatives, vehicle location updates, and stop information (it also generates seasonal trend reports for analytical purposes)_
 - **External Transportation System** <br>
     _Third-party real-world systems (e.g., city transit providers or taxi companies) that operate vehicles and supply live location and delay updates to the platform_
 - **Vehicle** <br>
     _Actual transportation vehicles (buses, trams, metros) serving stops_
 - **Stops and Locations** <br>
     _Physical points in space where vehicles stop, end, or board travelers; general physical coordinates/locations serve as a base type for stops_
 - **Travel Search** <br>
    _Represents a traveler's initiated search for available travel alternatives, including the desired departure or arrival time and applicable route filters_
 - **Travel Alternative**
    _A proposed complete travel route for a traveler, made up of one or more travel segments, optimized according to traveler's criteria_
 - **Travel Segment** <br>
    _A piece of a Travel Alternative representing travel between two stops using a specific transportation mode_
 - **Personal Statistics** <br>
    _Reports generated for travelers regarding their travel emissions and expenditures_
 - **Seasonal Trend Reports** <br>
    _Aggregated reports produced by data analysts, based on travel patterns observed over time_
 - **Data Analyst** <br>
    _Users who interact with the LightSpeed platform to analyze seasonal trend reports and demographic travel behaviors_
 - **Vehicle Locaion Update** <br>
    _Real-time delay and timing updates for vehicles, influencing available travel alternatives and journey times_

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
_Can be found inside domainDiagram/svg file_