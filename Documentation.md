# Nitro Cab Booking System Documentation

## Repository Purpose and Functionality

The Nitro Cab Booking System is a Java-based application that provides an intelligent cab allocation and booking management system. The primary purpose of this repository is to implement a profit-optimized cab booking system that efficiently matches customer ride requests with available cabs based on location, availability, and profitability metrics.

### Key Functionality:
- **Dynamic Cab Allocation**: Automatically assigns cabs to ride requests based on optimal profit calculation
- **Availability Management**: Tracks cab locations and availability in real-time
- **Profit Optimization**: Ensures cab assignments maximize profitability (minimum 20% profit margin)
- **Time-Based Scheduling**: Manages pickup times and ensures cabs can reach customers with adequate buffer time (15 minutes minimum)
- **Journey Tracking**: Maintains complete history of trips served by each cab

## System Architecture

The system follows a **layered architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────┐
│      ICabBookingSystem (Interface)      │
│         (Business Contract)             │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│      CabBookingSystemImpl               │
│    (Core Booking Engine)                │
│  - Cab Management                       │
│  - Request Processing                   │
│  - Profit Calculation & Selection       │
└─────────────────────────────────────────┘
         ↓                      ↓
┌──────────────────┐    ┌──────────────────┐
│      Cab         │    │   CabRequest     │
│   (Entity)       │    │   (Entity)       │
│ - Location       │    │ - Pickup/Drop    │
│ - Availability   │    │ - Time           │
│ - Journey Log    │    │ - Booking ID     │
└──────────────────┘    └──────────────────┘
         ↓
┌─────────────────────────────────────────┐
│      CabSystemConstants                 │
│   (Configuration Layer)                 │
└─────────────────────────────────────────┘
```

### Main Components:

1. **ICabBookingSystem (Interface)**
   - Defines the contract for the booking system
   - Core operations: addCab(), requestForCab(), getNumofCabsRunning()

2. **CabBookingSystemImpl (Core Engine)**
   - Implements the booking logic
   - Maintains pool of available cabs
   - Executes profit-based cab selection algorithm
   - Handles cab-not-available scenarios

3. **Cab (Entity)**
   - Represents individual cab with unique ID
   - Tracks current location (location code)
   - Manages availability timeline
   - Calculates profit margins for potential trips
   - Maintains journey history

4. **CabRequest (Entity)**
   - Encapsulates customer booking details
   - Contains pickup/drop locations, time, and booking ID
   - Immutable data structure for request integrity

5. **CabSystemConstants (Configuration)**
   - Centralized system parameters:
     - COMPANY_COST: ₹5.0 per km
     - FARE: ₹10.0 per km
     - DISTANCE_BETWEEN_LOCATIONS: 2 km
     - TIME_FOR_KM: 2 minutes

6. **CabNotAvailableException**
   - Custom exception for unavailable cab scenarios

## Component Interactions

### Booking Request Flow:

```
Customer Request → CabBookingSystemImpl → Evaluate All Cabs → Select Best Cab → Assign Journey
```

**Detailed Interaction Process:**

1. **Request Initiation**
   - Client creates `CabRequest` with pickup/drop locations and time
   - Calls `requestForCab()` on `CabBookingSystemImpl`

2. **Cab Evaluation Phase**
   - System iterates through all available cabs in the pool
   - For each cab:
     - Checks time feasibility via `gotTimeToServeThis()`
       - Calculates time to reach pickup location
       - Ensures 15-minute buffer before pickup time
     - Calculates profit margin via `getProfit()`
       - Includes dead-heading cost (empty cab to pickup)
       - Includes trip revenue and operational costs
       - Computes percentage profit

3. **Selection Algorithm**
   - Filters cabs with profit > 20%
   - Selects cab with maximum profit from eligible candidates
   - Returns `CabNotAvailableException` if no eligible cab found

4. **Assignment & State Update**
   - Selected cab executes `addJourney()`
   - Updates cab location to drop-off point
   - Adjusts cab availability time (current + trip duration)
   - Logs request in cab's journey history
   - Returns cab ID to client

### Data Flow Between Components:

- **CabBookingSystemImpl ↔ Cab**: System queries cab availability and profit; cab updates its own state
- **Cab ↔ CabRequest**: Cab reads request details to compute feasibility and profitability
- **Cab ↔ CabSystemConstants**: Cab uses constants for distance, time, and cost calculations
- **CabBookingSystemImpl → CabNotAvailableException**: Thrown when no cab meets acceptance criteria

### Key Business Rules:

1. **Minimum Profit Threshold**: 20% profit margin required for acceptance
2. **Time Buffer**: 15-minute minimum buffer between cab arrival and pickup time
3. **Sequential Processing**: Requests processed in chronological order (assumption)
4. **Location Discretization**: Locations represented as integer codes with fixed 2km spacing
5. **Cost Model**: Fixed ₹5/km operational cost vs ₹10/km customer fare
