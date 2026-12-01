## Project Background:

**1. The Company**

  Cineplex Inc. (TSX:CGX) is a leading media and entertainment company. As Canada’s largest and most innovative exhibitor, it welcomes millions of guests through its circuit of 172 cinemas and location-based entertainment venues. Cineplex operates in three main sectors: Film Entertainment and Content, Amusement and Leisure, and Media. Providing even more value for its guests, Cineplex is a partner in Scene+, Canada’s largest entertainment and lifestyle loyalty program.
  
**2. The Objective**

  The objective of Cineplex is to facilitate and optimize moviegoers’ experience and entertainment, and to streamline theatre management and service. It stores a catalogue of films and theatres which are premiering and screening them, and tracks seat availability, schedule, opening hours and available concession items, rewards and discounts for each theatre. Moreover, it provides a secure ticketing and subscription platform for moviegoers and generates individualized user profiles to manage their watch history and Scene+ loyalty points. In addition, theatre staff using the website can view bookings, revenue and movie popularity data to assess business decisions, and they can update information about their cinemas, movie showtimes and customer incentives accordingly to display to customers.
  
**3. The Scope**

  The scope of the relational database schema for Cineplex will support a variety of functionalities to ensure a seamless user experience while ensuring the company is able to reliably track, store, manage, and organize operational and customer data for business-scaling. The core functionalities of the cinema will be split into two domains.
  
  First, in-person purchasing allows kiosk and box office transactions where the database will produce a list of films that details their schedule, runtime, genre, cast, showing lifetime, poster URLs, and movie type (IMAX, UltraAVX, D-BOX, Regular, or VIP). These films will be linked to specific auditoriums at specific theatres to track seating availability and ensure no overlapping selections of seats occur. 
  
  Second, the online process will essentially allow movie-goers to purchase tickets in the same way as in-person, the only difference being the requirement of creating an account with Cineplex prior to purchasing tickets. More importantly, this allows the database to store login credentials, personal information, Scene+ loyalty details (card number and points), and CineClub membership status. It also supports the online ordering of food and drink concessions while maintaining a complete transaction history for revenue tracking and user reference.
  
  As such, this tailored relational database structure will support these core functionalities and provide both moviegoers and Cineplex with a coherent, clear, and structured way to convey all required information.

## Project Setup:

This archive contains the full-resolution images for our ER Model and Relational Diagram, as well as the SQL files for deploying and querying our database.

To set up the database for the first time, run the files in the following order:

1. ```_M-T9-Cineplex-CreateTables.sql_```
2. ```_M-T9-Cineplex-InsertData.sql_```

Any subsequent re-deployment of the database will require the following order of execution:

1. ```_M-T9-Cineplex-DropTables.sql_```
2. ```_M-T9-Cineplex-CreateTables.sql_```
3. ```_M-T9-Cineplex-ResetData.sql_```
4. ```_M-T9-Cineplex-InsertData.sql_```

Finally, use ```_M-T9-Cineplex-SampleQueries.sql_``` to retrieve useful information from the database.

## Contributors:

1. [Jade](https://github.com/jusjade):

- Project Proposal
- SQL Table Creation
- Editing of Final Report
- Model Vulnerability Check
- Integrity Controls
- SQL Data Manipulation
- ER Data Model
- Structurized Final Report

2. [Minh](https://github.com/NhatMinhPhan):

- Project Proposal
- Contributed rough implementations of tables _ADMISSION_, _USER_, _SCENECARD_, _ORDER_. _PAYMENT_, _TICKET_, _CONCESSIONITEM_, _CONCESSIONORDER_
- SQL Data Entry
- SQL Data Manipulation by implementing SELECT and UPDATE queries, accounting for all kinds of manipulated data.
- Prepared a rough draft of the project final report
- Assisted in editing and finalizing the current iteration of the report

3. [Andrew](https://github.com/manseband):

- Project Proposal
- ER Data Model
- Integrity Controls
- SQL Table Creation
- SQL Data Entry
- SQL Data Manipulation
- Editing of final report
- Packaging of relevant files

4. [Lucas](https://github.com/tfishhy):

- Project Proposal
- ER Data Model
- Integrity Controls
- Relational Diagram
- SQL Table Creation
- SQL Data Entry
- Contributed to the final report

5. [Jay](https://github.com/tisjayy):

- Project Proposal
- Functional Requirements
- Business Rules and Assumption
- ER Data Model
- Logical Design
- SQL Data Entry
- SQL Data Manipulation
- Limitations
- Editing of Final Report
