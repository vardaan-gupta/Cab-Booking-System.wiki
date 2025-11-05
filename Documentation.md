# Nitro Cab Booking System Documentation

## Overview

### Repository Purpose
The Nitro Cab Booking System is a Java-based application designed to efficiently manage cab bookings and optimize cab allocation based on profitability. The system implements an intelligent booking algorithm that assigns cabs to customer requests by maximizing profit margins while ensuring timely service delivery.

### Key Functionality
- **Dynamic Cab Management**: Add and manage multiple cabs within the system
- **Intelligent Booking Algorithm**: Automatically selects the most profitable cab for each request
- **Availability Tracking**: Real-time tracking of cab availability and location
- **Profit Optimization**: Ensures minimum 20% profit margin on all bookings
- **Time-based Scheduling**: Considers travel time, pickup time, and cab availability for efficient routing

---

## System Architecture

### Architecture Pattern
The system follows a **service-oriented architecture** with a clear separation of concerns:

```
┌─────────────────────────────────────────┐
│   ICabBookingSystem (Interface)         │
│   - addCab()                            │
│   - requestForCab()                     │
│   - getNumofCabsRunning()               │
└─────────────┬───────────────────────────┘
              │ implements
              ▼
┌─────────────────────────────────────────┐
│   CabBookingSystemImpl                  │
│   - availableCabs: Set<Cab>            │
│   - Profit maximization logic          │
└─────────┬───────────────────────────────┘
          │ manages
          ▼
┌─────────────────────────────────────────┐
│   Cab (Entity)                          │
│   - id, location, availableFrom         │
│   - requests: List<CabRequest>          │
│   - Profit calculation                  │
│   - Journey management                  │
└─────────┬───────────────────────────────┘
          │ processes
          ▼
┌─────────────────────────────────────────┐
│   CabRequest (Value Object)             │
│   - bookingId, pickupCode, dropCode     │
│   - pickupTime                          │
└─────────────────────────────────────────┘
```

---

## Main Components

### 1. ICabBookingSystem (Interface)
**Purpose**: Defines the contract for cab booking operations

**Key Methods**:
- `addCab(Cab cab)`: Register a new cab in the system
- `requestForCab(CabRequest request)`: Process a booking request and return assigned cab ID
- `getNumofCabsRunning()`: Get total count of available cabs

### 2. CabBookingSystemImpl (Core Service)
**Purpose**: Implements the booking logic and manages cab fleet

**Responsibilities**:
- Maintains a collection of available cabs
- Implements profit-maximization algorithm for cab selection
- Validates cab availability and profitability constraints
- Throws `CabNotAvailableException` when no suitable cab is found

**Selection Algorithm**:
1. Iterates through all available cabs
2. Checks if cab can reach pickup location in time
3. Calculates profit margin for each eligible cab
4. Selects cab with highest profit (must be >20%)
5. Updates cab's journey schedule

### 3. Cab (Entity)
**Purpose**: Represents individual cab with state and behavior

**Attributes**:
- `id`: Unique cab identifier
- `location`: Current location code
- `availableFrom`: Next available time after current bookings
- `requests`: History of served requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Checks if cab can reach pickup 15 minutes before scheduled time
- `getProfit(CabRequest)`: Calculates profit percentage considering travel costs and fare
- `addJourney(CabRequest)`: Updates cab state after booking assignment
- `getTimeToReach(CabRequest)`: Calculates time to reach pickup location
- `getTimeForDrive(CabRequest)`: Calculates journey duration

### 4. CabRequest (Value Object)
**Purpose**: Encapsulates customer booking information

**Attributes**:
- `bookingId`: Unique booking identifier
- `pickupCode`: Pickup location code
- `dropCode`: Drop-off location code
- `pickupTime`: Scheduled pickup time

### 5. CabSystemConstants (Configuration)
**Purpose**: Defines system-wide constants

**Constants**:
- `COMPANY_COST`: 5.0 (cost per km for the company)
- `FARE`: 10.0 (fare charged per km)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km
- `TIME_FOR_KM`: 2 minutes per km

### 6. CabNotAvailableException
**Purpose**: Custom exception thrown when no cab meets the booking criteria

---

## System Interaction Flow

### Booking Request Flow
```
1. Customer Request Arrives
   ↓
2. CabBookingSystemImpl.requestForCab(CabRequest)
   ↓
3. For Each Available Cab:
   a. Check availability: cab.gotTimeToServeThis(request)
      - Calculate time to reach pickup
      - Ensure 15-minute buffer before pickup time
   b. Calculate profit: cab.getProfit(request)
      - Consider travel costs and fare collection
      - Verify profit > 20%
   ↓
4. Select Cab with Maximum Profit
   ↓
5. Update Cab State: selectedCab.addJourney(request)
   - Update availableFrom time
   - Update cab location
   - Add request to history
   ↓
6. Return Cab ID to Customer
   OR
   Throw CabNotAvailableException
```

### Profit Calculation Logic
```
1. Cost Calculation:
   - Empty run cost = distance_to_pickup × COMPANY_COST
   - Ride cost = ride_distance × COMPANY_COST
   - Total cost = empty_run_cost + ride_cost

2. Revenue Calculation:
   - Revenue = ride_distance × FARE

3. Profit Percentage:
   - Profit % = ((Revenue - Total Cost) / Total Cost) × 100
```

### Time Management
```
1. Current Time: When cab will be free (availableFrom)
2. Travel Time: distance_to_pickup × TIME_FOR_KM
3. Arrival Time: Current Time + Travel Time
4. Buffer Check: pickup_time - arrival_time >= 15 minutes
```

---

## Design Patterns Used

1. **Strategy Pattern**: Cab selection algorithm can be easily modified
2. **Repository Pattern**: CabBookingSystemImpl manages cab collection
3. **Value Object Pattern**: CabRequest is immutable
4. **Service Layer Pattern**: Clear separation between service and domain logic

---

## Key Assumptions
- Cab requests are ordered by time (request at t2 comes after t1 if t1 < t2)
- All locations are represented by integer codes
- Fixed distance of 2 km between adjacent location codes
- Minimum 15-minute buffer required before pickup time
- Minimum 20% profit margin required for booking acceptance
- Cabs travel at constant speed (2 minutes per km)
