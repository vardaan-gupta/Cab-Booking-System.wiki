# Nitro Cab Booking System - Technical Documentation

## Repository Purpose and Functionality

The Nitro Cab Booking System is a Java-based cab booking and dispatch management system designed to optimize cab allocation based on profit maximization. The system intelligently assigns cabs to customer requests by calculating profitability, considering factors such as distance, travel time, and cab availability. It aims to maximize revenue for the cab company while ensuring efficient service delivery.

### Key Features:
- **Profit-based Cab Allocation**: Assigns cabs to requests based on maximum profit calculation
- **Real-time Availability Management**: Tracks cab locations and availability in real-time
- **Time and Distance Calculations**: Computes travel times and distances between locations
- **Exception Handling**: Manages scenarios where no cab is available for a request
- **Journey History Tracking**: Maintains records of all journeys served by each cab

---

## System Architecture

The system follows a **layered architecture** pattern with clear separation of concerns:

### Architecture Layers:

1. **Service Layer** (`ICabBookingSystem`, `CabBookingSystemImpl`)
   - Core business logic for cab booking operations
   - Manages the pool of available cabs
   - Handles cab request processing and allocation

2. **Domain Model Layer** (`Cab`, `CabRequest`)
   - Represents core business entities
   - Encapsulates domain logic and business rules
   - Manages entity state and behavior

3. **Configuration Layer** (`CabSystemConstants`)
   - Centralized configuration management
   - Defines system-wide constants for pricing and distance calculations

4. **Exception Layer** (`CabNotAvailableException`)
   - Custom exception handling for business scenarios
   - Provides meaningful error messages for failure cases

---

## Main Components

### 1. **ICabBookingSystem** (Interface)
**Purpose**: Defines the contract for cab booking operations

**Key Methods**:
- `addCab(Cab cab)`: Registers a new cab in the system
- `requestForCab(CabRequest request)`: Processes a cab booking request
- `getNumofCabsRunning()`: Returns the count of active cabs

---

### 2. **CabBookingSystemImpl** (Implementation)
**Purpose**: Core booking engine that implements the cab allocation algorithm

**Key Responsibilities**:
- Maintains a pool of available cabs using a HashSet
- Implements profit-maximization algorithm for cab selection
- Ensures minimum profit threshold (20%) before allocation
- Throws `CabNotAvailableException` when no suitable cab is found

**Allocation Algorithm**:
1. Iterates through all available cabs
2. Checks if each cab can reach pickup location in time
3. Calculates profit percentage for each eligible cab
4. Selects cab with maximum profit (if profit > 20%)
5. Updates cab's journey and location

---

### 3. **Cab** (Entity)
**Purpose**: Represents a cab with its state, location, and journey history

**Key Attributes**:
- `id`: Unique identifier for the cab
- `location`: Current location code
- `availableFrom`: Timestamp when cab becomes available
- `requests`: List of served requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Checks if cab can reach pickup location with 15-minute buffer
- `getProfit(CabRequest)`: Calculates profit percentage for a request
- `addJourney(CabRequest)`: Updates cab state after accepting a request
- `getTimeToReach(CabRequest)`: Computes travel time to pickup location

**Business Rules**:
- Requires minimum 15 minutes spare time before pickup
- Updates location to drop-off point after journey
- Tracks availability based on journey completion time

---

### 4. **CabRequest** (Entity)
**Purpose**: Represents a customer's cab booking request

**Key Attributes**:
- `bookingId`: Unique identifier for the request
- `pickupCode`: Location code for pickup
- `dropCode`: Location code for drop-off
- `pickupTime`: Scheduled pickup time

---

### 5. **CabSystemConstants** (Configuration)
**Purpose**: Centralized configuration for system parameters

**Constants**:
- `COMPANY_COST`: 5.0 (cost per unit distance)
- `FARE`: 10.0 (fare charged per unit distance)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km
- `TIME_FOR_KM`: 2 minutes per km

---

### 6. **CabNotAvailableException** (Exception)
**Purpose**: Custom exception thrown when no cab can serve a request

---

## Component Interactions

### Request Processing Flow:

```
[Customer] → [CabBookingSystemImpl] → [Available Cabs Pool]
                     ↓
              Profit Calculation
                     ↓
           For Each Available Cab:
              1. Check Time Availability
              2. Calculate Profit
              3. Select Best Match
                     ↓
              Update Cab State
                     ↓
           Return Cab ID / Exception
```

### Detailed Interaction Sequence:

1. **Request Initiation**:
   - `CabBookingSystemImpl.requestForCab(CabRequest)` receives a booking request

2. **Cab Evaluation**:
   - System iterates through all cabs in `availableCabs` set
   - For each cab:
     - `cab.gotTimeToServeThis(request)` checks if cab can reach in time
     - Calculates time to reach pickup location based on current location
     - Ensures 15-minute buffer before pickup time

3. **Profit Calculation**:
   - `cab.getProfit(request)` computes profit percentage:
     - **Cost Incurred** = (Distance to pickup + Travel distance) × COMPANY_COST
     - **Revenue** = Travel distance × FARE
     - **Profit %** = ((Revenue - Cost) / Cost) × 100

4. **Cab Selection**:
   - Selects cab with maximum profit (must be > 20%)
   - If multiple cabs qualify, chooses the most profitable one

5. **State Updates**:
   - `cab.addJourney(request)` updates:
     - Cab's location to drop-off point
     - Availability timestamp based on journey duration
     - Journey history for tracking

6. **Response**:
   - Returns selected cab's ID on success
   - Throws `CabNotAvailableException` if no cab qualifies

### Data Flow Example:

```
Request: Pickup at Location 5, Drop at Location 10, Time: 10:00 AM
  ↓
Cab A: Location 3, Available from 9:30 AM
  → Time to reach: 4 km × 2 min/km = 8 min
  → Arrives at: 9:38 AM (22 min before pickup) ✓
  → Profit: ((10×10) - ((4+10)×5)) / (14×5) × 100 = 42.86% ✓
  ↓
Cab B: Location 8, Available from 9:45 AM
  → Time to reach: 6 km × 2 min/km = 12 min
  → Arrives at: 9:57 AM (3 min before pickup) ✗
  ↓
Result: Cab A selected, location updated to 10, available from 10:20 AM
```

---

## System Assumptions

- Cab requests are ordered by time (chronological order)
- Request at time t2 comes after request at time t1 where t1 < t2
- All locations are represented by integer codes
- Distance between consecutive locations is constant (2 km)
- Minimum 15-minute buffer required between cab arrival and pickup time
- Minimum 20% profit margin required for cab allocation
