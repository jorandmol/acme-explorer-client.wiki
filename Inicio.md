¡Bienvenido a la wiki de acme-explorer-client!

# Entrega II - Display

## Requisitos no funcionales:

- ✔ (11) The system must be available in English and Spanish. (The data themselves are not required to be available in several languages, only the messages that the system displays.)
- (12) The list of applications should be rendered in an accordion layout, and they must be somehow differentiated by their status.
- (18) Trips that start in less than one week should be highlighted in the trip list page, using a distinctive format.
- (19) Trip display pages should include a countdown timer that informs the user about the time left for the trip to start (e.g., days, hours and minutes)
- (26) Whenever a trip is displayed, a random already paid sponsorship must be selected and its banner shown, if any.
- (27) Whenever an explorer displays his or her favourite lists, the trips that are not available anymore either because they have been expired or cancelled, should been displayed as disabled. If the trip is about to take place, they must be somehow highlighted

## Requisitos funcionales

- (6) An actor who is not authenticated must be able to:
  - ✔ (6.2) **Browse the list of trips and display them**
  - (6.3) **Search for trips using a single key word that must be contained either in their tickers, titles, or descriptions**

- (8) An actor who is authenticated as a manager must be able to:
  - ✔ (8.1) Manage an arbitrary number of trips, which includes creating and **listing** them, and modifying or deleting them as long as it is at least 10 days before the starting date.
  - ✔ (8.2) Manage the applications for the trips that they manage, which includes **listing** them and changing their status from “PENDING” to “REJECTED” or “DUE”.

- (9) An actor who is authenticated as an explorer must be able to:
  - (9.2) **List the applications that he or she’s made, grouped by status**

- (10) An actor who is authenticated as an administrator must be able to:
  - (10.2) **Display a dashboard with the following information:**
    - The average, the minimum, the maximum, and the standard deviation of the number of trips managed per manager.
    - The average, the minimum, the maximum, and the standard deviation of the number of applications per trip.
    - The average, the minimum, the maximum, and the standard deviation of the price of the trips.
    - The ratio of applications grouped by status.

- (15) An actor who is authenticated as an administrator must be able to:
  - (15.1) **Display a dashboard with the following information:**
    - The average price range that explorers indicate in their finders.
    - The top 10 key words that the explorers indicate in their finders.

- (23) An actor who is authenticated as a sponsor must be able to:
  - ✔ (23.1) Manage his or her sponsorships, which includes **listing**, **displaying**, creating, modifying, and deleting them.

## Testing

A testing suite that includes at least the following functional tests:

- Trips list (we provide you with two sample test cases)
  - Create a trip with description “Jungle party”, price 1000 €, publication date 23/06/21, start date 01/07/21 and end date 06/07/21.
  - Create a trip with description “Jungle party”, price 1000 €, publication date 23/06/21, start date 01/07/21 and end date 06/02/21 (it should fail).
- Trip display
  - ✔ **Display a trip of your choice.**
- Applications list
  - **List the applications of a trip that has at least two applications.**
  - **List the applications of a trip that has no applications.**