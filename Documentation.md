# Nitro Cab Booking System - Technical Documentation

## Repository Purpose and Functionality

The Nitro Cab Booking System is a Java-based application designed to simulate an intelligent cab dispatching and booking platform. The system optimizes cab allocation based on profit maximization while ensuring service quality constraints. It manages multiple cabs, processes booking requests, and assigns the most profitable available cab to each request while maintaining minimum service standards.

### Key Features
- **Dynamic Cab Management**: Add and track multiple cabs in the fleet
- **Intelligent Cab Assignment**: Profit-based optimization for cab allocation
- **Time-based Availability Tracking**: Monitors cab availability based on journey completion times
- **Service Quality Constraints**: Ensures cabs can reach pickup locations with adequate buffer time (minimum 15 minutes spare time)
- **Profitability Threshold**: Only assigns cabs when profit margin exceeds 20%

## System Architecture

The system follows a service-oriented architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────┐
│          ICabBookingSystem (Interface)              │
│  - addCab()                                         │
│  - requestForCab()                                  │
│  - getNumofCabsRunning()                            │
└──────────────────┬──────────────────────────────────┘
                   │
                   │ implements
                   │
┌──────────────────▼──────────────────────────────────┐
│       CabBookingSystemImpl (Core Service)           │
│  - Manages available cabs collection               │
│  - Processes booking requests                       │
│  - Selects optimal cab based on profit             │
└─────────────────┬───────────────────────────────────┘
                  │
                  │ uses
                  │
┌─────────────────▼───────────────────────────────────┐
│              Cab (Entity)                           │
│  - Tracks location and availability                 │
│  - Calculates profit and travel times               │
│  - Maintains journey history                        │
└─────────────────┬───────────────────────────────────┘
                  │
                  │ processes
                  │
┌─────────────────▼───────────────────────────────────┐
│          CabRequest (Data Model)                    │
│  - Contains booking details                         │
│  - Pickup/drop locations                            │
│  - Pickup time                                      │
└─────────────────────────────────────────────────────┘
```

## Main Components

### 1. ICabBookingSystem (Interface)
**Purpose**: Defines the contract for the cab booking system operations.

**Methods**:
- `addCab(Cab cab)`: Registers a new cab to the fleet
- `requestForCab(CabRequest request)`: Processes a booking request and returns assigned cab ID
- `getNumofCabsRunning()`: Returns the count of available cabs in the system

### 2. CabBookingSystemImpl (Core Service)
**Purpose**: Implements the booking logic and cab allocation algorithm.

**Key Responsibilities**:
- Maintains a collection of available cabs using a HashSet
- Iterates through available cabs to find the most profitable option
- Applies business rules (minimum profit threshold of 20%)
- Throws `CabNotAvailableException` when no suitable cab is found

**Algorithm**:
1. For each available cab, check if it can reach pickup location in time
2. Calculate profit percentage for the journey
3. Select cab with maximum profit that exceeds 20% threshold
4. Assign journey to selected cab and return its ID

### 3. Cab (Entity)
**Purpose**: Represents individual cab with its state and capabilities.

**Attributes**:
- `id`: Unique identifier for the cab
- `location`: Current location code (integer-based grid system)
- `availableFrom`: Timestamp when cab becomes available after current journey
- `requests`: History of all served requests

**Key Methods**:
- `gotTimeToServeThis()`: Checks if cab can reach pickup location with 15-minute buffer
- `getProfit()`: Calculates profit percentage based on fare vs. cost
- `addJourney()`: Updates cab state after assignment (location, availability time, request history)
- `getTimeToReach()`: Calculates travel time from current location to pickup point
- `getTimeForDrive()`: Calculates journey duration from pickup to drop location

**Profit Calculation**:
```
Profit % = ((Collected Fare - Total Cost) / Total Cost) × 100

Where:
- Total Cost = (Distance to Pickup + Journey Distance) × Company Cost per unit
- Collected Fare = Journey Distance × Fare per unit
```

### 4. CabRequest (Data Model)
**Purpose**: Encapsulates booking request information.

**Attributes**:
- `bookingId`: Unique booking identifier
- `pickupCode`: Pickup location code
- `dropCode`: Destination location code
- `pickupTime`: Requested pickup timestamp

### 5. CabSystemConstants (Configuration)
**Purpose**: Centralizes system-wide constants.

**Constants**:
- `COMPANY_COST = 5.0`: Cost per distance unit for company
- `FARE = 10.0`: Fare charged per distance unit to customer
- `DISTANCE_BETWEEN_LOCATIONS = 2`: Distance units between location codes
- `TIME_FOR_KM = 2`: Time units required per kilometer

### 6. CabNotAvailableException (Exception)
**Purpose**: Custom exception thrown when no cab can fulfill a request.

## System Interaction Flow

### Cab Registration Flow
```
User → addCab() → CabBookingSystemImpl → availableCabs.add(cab)
```

### Booking Request Flow
```
1. User submits CabRequest
   ↓
2. CabBookingSystemImpl.requestForCab() invoked
   ↓
3. System iterates through availableCabs
   ↓
4. For each cab:
   - Cab.gotTimeToServeThis() checks timing feasibility
   - Cab.getProfit() calculates profit percentage
   - Track cab with maximum profit > 20%
   ↓
5. If suitable cab found:
   - Cab.addJourney() updates cab state
   - Return cab ID to user
   Else:
   - Throw CabNotAvailableException
```

### Cab Selection Logic
The system evaluates each cab based on:

1. **Time Feasibility**: 
   - Calculate time for cab to reach pickup location from current position
   - Add this time to cab's availability time
   - Ensure arrival is at least 15 minutes before requested pickup time

2. **Profit Optimization**:
   - Calculate profit percentage considering:
     * Distance from cab's current location to pickup
     * Journey distance from pickup to drop
     * Company costs for both segments
     * Fare collected from customer
   - Only consider cabs with profit > 20%

3. **Selection**:
   - Among all feasible cabs meeting profit threshold, select the one with maximum profit percentage

### State Management
- **Cab Location**: Updated to drop location after each journey assignment
- **Cab Availability**: Updated based on pickup time + journey duration
- **Request History**: Each cab maintains a list of all served requests

## Design Patterns and Principles

1. **Interface Segregation**: `ICabBookingSystem` defines a clear contract
2. **Single Responsibility**: Each class has a distinct purpose
3. **Encapsulation**: Cab state is managed internally with controlled access
4. **Immutability**: `CabRequest` fields are final; dates are cloned to prevent external modification
5. **Strategy Pattern**: Profit calculation and cab selection can be easily modified

## Key Business Rules

1. **Minimum Spare Time**: Cab must reach pickup location at least 15 minutes before requested time
2. **Minimum Profit**: Only accept requests with profit margin > 20%
3. **Profit Maximization**: Among eligible cabs, select the one with highest profit percentage
4. **Time Ordering**: Cab requests are processed in chronological order
5. **Location Grid System**: Locations represented as integer codes with fixed distances between them

## Technical Assumptions

- Cab requests are ordered by time (request at time t2 comes after request at time t1 when t1 < t2)
- Location codes are integers representing points on a grid
- Distance between consecutive location codes is uniform (2 km)
- Travel time is deterministic based on distance
- Cabs cannot be interrupted once assigned to a journey
- All cabs have identical characteristics (speed, capacity, etc.)
