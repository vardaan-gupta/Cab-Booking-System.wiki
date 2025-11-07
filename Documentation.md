# Nitro Cab Booking System Documentation

## Repository Overview

The **Nitro Cab Booking System** is a Java-based cab booking and dispatch management system that optimizes cab allocation based on profit maximization. The system intelligently matches customer ride requests with available cabs while ensuring profitability and service quality constraints are met.

### Purpose
This repository implements a basic cab booking system designed to:
- Manage a fleet of cabs with real-time availability tracking
- Process customer booking requests with pickup and drop-off locations
- Allocate cabs based on profit optimization algorithms
- Track cab journeys and availability schedules
- Handle scenarios where no suitable cab is available

### Key Features
- **Profit-based allocation**: Assigns cabs that maximize profit margins (>20% profit threshold)
- **Time-aware scheduling**: Ensures cabs can reach pickup locations with adequate buffer time (15 minutes minimum)
- **Location-based routing**: Calculates distances, travel times, and costs between locations
- **Fleet management**: Tracks multiple cabs with individual schedules and locations
- **Exception handling**: Gracefully handles unavailability scenarios

---

## System Architecture

### Architectural Pattern
The system follows a **service-oriented architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────┐
│            ICabBookingSystem (Interface)            │
│  - addCab()                                         │
│  - requestForCab()                                  │
│  - getNumofCabsRunning()                            │
└─────────────────────────────────────────────────────┘
                         △
                         │
                         │ implements
                         │
┌─────────────────────────────────────────────────────┐
│         CabBookingSystemImpl (Core Service)         │
│  - Maintains pool of available cabs                 │
│  - Implements cab allocation logic                  │
│  - Manages booking requests                         │
└─────────────────────────────────────────────────────┘
                         │
                         │ manages
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
        ┌──────────┐          ┌──────────────┐
        │   Cab    │          │  CabRequest  │
        │  Entity  │          │    Entity    │
        └──────────┘          └──────────────┘
```

### Technology Stack
- **Language**: Java 7
- **Build Tool**: Maven 3.3
- **Testing Framework**: JUnit 4.12
- **License**: MIT License

---

## Main Components

### 1. ICabBookingSystem (Interface)
**Location**: `src/main/java/com/sapient/nitrocab/ICabBookingSystem.java`

Defines the contract for cab booking operations:
- `addCab(Cab cab)`: Registers a new cab in the system
- `requestForCab(CabRequest request)`: Processes a booking request and returns assigned cab ID
- `getNumofCabsRunning()`: Returns the count of available cabs

### 2. CabBookingSystemImpl (Core Implementation)
**Location**: `src/main/java/com/sapient/nitrocab/CabBookingSystemImpl.java`

The main service implementation that:
- Maintains a set of available cabs
- Evaluates all available cabs for each request
- Selects the cab with maximum profit that meets criteria
- Throws `CabNotAvailableException` when no suitable cab is found

**Allocation Algorithm**:
1. Iterate through all available cabs
2. Check if cab can reach pickup location on time
3. Calculate profit margin for the journey
4. Select cab with highest profit (must be >20%)
5. Update cab's schedule and location

### 3. Cab (Entity)
**Location**: `src/main/java/com/sapient/nitrocab/Cab.java`

Represents an individual cab with:
- **Attributes**: 
  - Unique ID
  - Current location (integer code)
  - Availability timestamp
  - Journey history
- **Key Methods**:
  - `gotTimeToServeThis()`: Validates if cab can reach pickup with 15-minute buffer
  - `getProfit()`: Calculates profit percentage for a journey
  - `addJourney()`: Updates cab state after assignment
  - `getTimeToReach()`: Computes travel time to pickup location

### 4. CabRequest (Entity)
**Location**: `src/main/java/com/sapient/nitrocab/CabRequest.java`

Encapsulates a customer booking with:
- Unique booking ID
- Pickup location code
- Drop-off location code
- Scheduled pickup time

### 5. CabSystemConstants (Configuration)
**Location**: `src/main/java/com/sapient/nitrocab/CabSystemConstants.java`

System-wide configuration parameters:
- `COMPANY_COST`: 5.0 per km (operational cost)
- `FARE`: 10.0 per km (customer charge)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km
- `TIME_FOR_KM`: 2 minutes per km

### 6. CabNotAvailableException (Exception)
**Location**: `src/main/java/com/sapient/nitrocab/CabNotAvailableException.java`

Custom exception thrown when no cab can fulfill a request.

---

## System Interactions

### Request Processing Flow

```
1. Customer submits CabRequest
   ↓
2. CabBookingSystemImpl.requestForCab() receives request
   ↓
3. System iterates through all available cabs
   ↓
4. For each cab:
   a. Cab.gotTimeToServeThis() → Check time feasibility
   b. Cab.getProfit() → Calculate profit margin
   ↓
5. Select cab with maximum profit (>20% threshold)
   ↓
6. Cab.addJourney() → Update cab schedule and location
   ↓
7. Return cab ID to customer
   OR
   Throw CabNotAvailableException
```

### Cab Selection Criteria

The system evaluates cabs based on:

1. **Time Feasibility**:
   - Calculate time for cab to reach pickup location
   - Must arrive at least 15 minutes before scheduled pickup time
   - Formula: `(pickup_time - (current_available_time + travel_time)) >= 15 minutes`

2. **Profit Calculation**:
   - Total cost = (distance_to_pickup × COMPANY_COST) + (journey_distance × COMPANY_COST)
   - Revenue = journey_distance × FARE
   - Profit % = ((Revenue - Total_Cost) / Total_Cost) × 100
   - Minimum profit threshold: 20%

3. **Optimization**:
   - Among eligible cabs, select the one with highest profit margin

### State Management

- **Cab State**: Each cab maintains its current location and next available timestamp
- **Journey Tracking**: Cabs store history of all served requests
- **Availability Updates**: After assignment, cab's location and availability are updated
- **Immutable Requests**: CabRequest objects are immutable to ensure data integrity

### Data Flow Example

```
Initial State:
- Cab1 at location 5, available at 10:00 AM

New Request:
- Pickup: location 3 at 10:30 AM
- Drop: location 8

Processing:
1. Distance to pickup = |5-3| × 2 = 4 km
2. Time to reach = 4 × 2 = 8 minutes
3. Arrival time = 10:08 AM
4. Buffer = 10:30 - 10:08 = 22 minutes ✓ (>15 min)
5. Journey distance = |8-3| × 2 = 10 km
6. Costs = (4×5) + (10×5) = 70
7. Revenue = 10 × 10 = 100
8. Profit = ((100-70)/70) × 100 = 42.86% ✓ (>20%)

Result: Cab1 assigned
Updated State:
- Cab1 at location 8, available at 10:50 AM
```

---

## Assumptions

1. **Temporal Ordering**: Cab requests are ordered by time. A request at time t2 comes after request at time t1 if t1 < t2
2. **Grid-based Locations**: Locations are represented as integer codes with uniform spacing (2 km between consecutive locations)
3. **Constant Speed**: Cabs travel at a constant rate of 2 minutes per kilometer
4. **No Cancellations**: Once assigned, journeys cannot be cancelled or modified
5. **Single Assignment**: Each request is assigned to exactly one cab
6. **Sequential Processing**: Requests are processed one at a time in chronological order
