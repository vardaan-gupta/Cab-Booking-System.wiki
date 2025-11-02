# Nitro Cab Booking System - Technical Documentation

## Overview

### Repository Purpose
The Nitro Cab Booking System is a Java-based application that simulates an intelligent cab booking and allocation system. It provides a profit-optimized algorithm for matching customer ride requests with available cabs in a fleet. The system considers factors such as cab availability, location proximity, time constraints, and profitability to make optimal cab assignment decisions.

### Core Functionality
- **Fleet Management**: Add and manage multiple cabs in the system
- **Intelligent Cab Allocation**: Match ride requests with the most profitable available cab
- **Time-based Scheduling**: Ensure cabs can reach pickup locations with minimum 15-minute buffer time
- **Profit Optimization**: Select cabs that maximize profit percentage while ensuring minimum profit threshold
- **Journey Tracking**: Maintain history of all rides served by each cab

---

## System Architecture

### Architecture Style
The system follows a **layered architecture** with clear separation between interfaces, business logic, and data models:

```
┌─────────────────────────────────────────┐
│     ICabBookingSystem Interface         │
│  (Public API for cab booking operations)│
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│    CabBookingSystemImpl                 │
│  (Business Logic & Orchestration)       │
│  - Cab allocation algorithm             │
│  - Profit calculation & optimization    │
└────────┬────────────────────────────────┘
         │
         ├────────────────┬────────────────┐
         ▼                ▼                ▼
    ┌────────┐      ┌──────────┐    ┌──────────────┐
    │  Cab   │      │CabRequest│    │CabSystem     │
    │        │      │          │    │Constants     │
    └────────┘      └──────────┘    └──────────────┘
```

### Technology Stack
- **Language**: Java 7
- **Build Tool**: Maven
- **Testing Framework**: JUnit 4.12
- **Design Pattern**: Strategy pattern for cab selection algorithm

---

## Main Components

### 1. ICabBookingSystem (Interface)
**Purpose**: Defines the contract for the cab booking system operations.

**Key Methods**:
- `addCab(Cab cab)`: Register a new cab in the system
- `requestForCab(CabRequest request)`: Process a booking request and return assigned cab ID
- `getNumofCabsRunning()`: Get count of available cabs in the fleet

### 2. CabBookingSystemImpl (Core Implementation)
**Purpose**: Implements the booking system's business logic and cab allocation algorithm.

**Key Responsibilities**:
- Maintains a pool of available cabs using HashSet
- Implements profit-based cab selection algorithm
- Validates cab availability and time constraints
- Throws CabNotAvailableException when no suitable cab is found

**Allocation Algorithm**:
1. Iterates through all available cabs
2. Checks if cab can reach pickup location on time (15-min buffer required)
3. Calculates profit percentage for each eligible cab
4. Selects cab with highest profit above 20% threshold
5. Updates selected cab's location and availability time

### 3. Cab (Entity Class)
**Purpose**: Represents an individual cab with its state and capabilities.

**Attributes**:
- `id`: Unique identifier for the cab
- `location`: Current location code
- `availableFrom`: Timestamp when cab will be free
- `requests`: History of all served ride requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Checks if cab can reach pickup location 15 minutes before pickup time
- `getProfit(CabRequest)`: Calculates profit percentage based on travel costs and fare
- `addJourney(CabRequest)`: Updates cab state after accepting a ride
- `getTimeToReach(CabRequest)`: Calculates travel time from current location to pickup point

**Business Logic**:
- Profit calculation considers both empty travel (to pickup) and passenger travel costs
- Location updates automatically after completing a journey
- Availability time calculated based on journey duration

### 4. CabRequest (Value Object)
**Purpose**: Represents a customer's ride request with immutable data.

**Attributes**:
- `bookingId`: Unique identifier for the booking
- `pickupCode`: Location code for pickup point
- `dropCode`: Location code for drop-off point
- `pickupTime`: Scheduled pickup time

**Design Notes**: All fields are final, ensuring immutability. Dates are cloned to prevent external modification.

### 5. CabSystemConstants (Configuration)
**Purpose**: Centralized configuration for system parameters.

**Constants**:
- `COMPANY_COST`: 5.0 (cost per km for company)
- `FARE`: 10.0 (fare charged to customer per km)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km (distance unit between location codes)
- `TIME_FOR_KM`: 2 minutes (time to travel 1 km)

### 6. CabNotAvailableException (Exception)
**Purpose**: Custom exception thrown when no suitable cab can be allocated for a request.

---

## System Interactions

### Booking Request Flow

```
Customer Request
      │
      ▼
[CabBookingSystemImpl.requestForCab()]
      │
      ├──> For each Cab in availableCabs
      │         │
      │         ├──> Cab.gotTimeToServeThis()
      │         │         │
      │         │         ├──> Calculate time to reach pickup
      │         │         └──> Check 15-min buffer constraint
      │         │
      │         └──> Cab.getProfit()
      │                   │
      │                   ├──> Calculate empty travel cost
      │                   ├──> Calculate passenger travel cost
      │                   └──> Return profit percentage
      │
      ├──> Select cab with max profit > 20%
      │
      ├──> Cab.addJourney()
      │         │
      │         ├──> Update cab location
      │         ├──> Update availability time
      │         └──> Store request in history
      │
      └──> Return Cab ID or throw CabNotAvailableException
```

### Component Interaction Details

1. **System Initialization**:
   - CabBookingSystemImpl instance created
   - Cabs registered via `addCab()` method
   - Each cab initialized with ID and starting location

2. **Request Processing**:
   - CabRequest object created with booking details
   - System receives request via `requestForCab()`
   - System queries each cab's availability and profitability

3. **Cab Selection Logic**:
   - Each cab calculates if it has sufficient time to reach pickup location
   - Time calculation includes current location, availability, and travel speed
   - Profit calculation factors in empty miles and revenue miles
   - System selects cab maximizing profit above minimum threshold

4. **State Updates**:
   - Selected cab's location updated to drop-off point
   - Cab's availability time updated based on journey duration
   - Request added to cab's journey history
   - Cab ID returned to caller

5. **Error Handling**:
   - If no cabs meet time constraints: Exception thrown
   - If no cabs meet profit threshold (>20%): Exception thrown
   - System maintains consistency by not modifying state on failure

### Data Flow
- **Immutable Data**: CabRequest objects never change after creation
- **Mutable State**: Cab location and availability updated after each journey
- **Thread Safety**: Current implementation not thread-safe (HashSet used without synchronization)

### Assumptions
- Cab requests are ordered by time (request at t2 comes after t1 where t1 < t2)
- Locations represented as integer codes with fixed 2 km distance between consecutive codes
- Cabs travel at constant speed (2 minutes per km)
- Minimum 15-minute buffer required between cab arrival and scheduled pickup
- Minimum 20% profit required for cab assignment
