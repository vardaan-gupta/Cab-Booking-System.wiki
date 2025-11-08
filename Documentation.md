# Nitro Cab Booking System - Technical Documentation

## System Overview

### Purpose
The Nitro Cab Booking System is a Java-based application designed to efficiently manage and allocate cabs to customer booking requests. The system optimizes cab assignments based on profit margins while ensuring cabs can reach pickup locations within acceptable time frames. It operates as a real-time booking management system that tracks cab availability, locations, and schedules to maximize operational efficiency.

### Functionality
The system provides the following core capabilities:
- **Cab Fleet Management**: Add and track multiple cabs with unique identifiers and current locations
- **Intelligent Booking Allocation**: Process customer booking requests and assign the most profitable available cab
- **Time-based Scheduling**: Ensure cabs can reach pickup locations at least 15 minutes before scheduled pickup time
- **Profit Optimization**: Select cabs that maximize profit margins (minimum 20% profit threshold)
- **Journey Tracking**: Maintain complete journey history for each cab including all served requests

---

## System Architecture

### Architectural Pattern
The system follows a **Service-Oriented Architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│              ICabBookingSystem Interface                 │
│                 (Service Contract)                       │
└─────────────────────┬───────────────────────────────────┘
                      │
                      │ implements
                      ▼
┌─────────────────────────────────────────────────────────┐
│          CabBookingSystemImpl                            │
│    (Core Business Logic & Orchestration)                 │
│  • Manages available cab pool                            │
│  • Implements allocation algorithm                       │
│  • Enforces business rules                               │
└──────────┬──────────────────────┬───────────────────────┘
           │                      │
           │ manages              │ uses
           ▼                      ▼
    ┌────────────┐         ┌──────────────┐
    │    Cab     │         │  CabRequest  │
    │  (Entity)  │         │   (DTO)      │
    └────────────┘         └──────────────┘
```

### Technology Stack
- **Language**: Java 7
- **Build Tool**: Maven
- **Testing Framework**: JUnit 4.12
- **Architecture Style**: Object-Oriented with Interface-based Design

---

## Main Components

### 1. ICabBookingSystem (Interface)
**Purpose**: Defines the service contract for the cab booking system

**Key Operations**:
- `addCab(Cab cab)` - Register a new cab in the system
- `requestForCab(CabRequest request)` - Process a booking request and return assigned cab ID
- `getNumofCabsRunning()` - Query the total number of registered cabs

**Role**: Provides abstraction layer enabling different implementations and facilitating testing

---

### 2. CabBookingSystemImpl (Service Layer)
**Purpose**: Core business logic implementation that orchestrates cab allocation

**Responsibilities**:
- Maintains pool of available cabs using HashSet for efficient lookups
- Implements profit-maximizing allocation algorithm
- Enforces business constraints (minimum profit threshold, time availability)
- Throws CabNotAvailableException when no suitable cab exists

**Allocation Algorithm**:
1. Iterate through all available cabs
2. Filter cabs that can reach pickup location with 15-minute buffer
3. Calculate profit percentage for each eligible cab
4. Select cab with maximum profit exceeding 20% threshold
5. Update selected cab with new journey details

---

### 3. Cab (Entity)
**Purpose**: Represents individual cab with state management and business logic

**State Attributes**:
- `id` - Unique cab identifier
- `location` - Current location code (integer representing city zones)
- `availableFrom` - Timestamp when cab becomes free after current journey
- `requests` - Historical list of all served requests

**Key Business Methods**:
- `gotTimeToServeThis()` - Validates if cab can reach pickup 15+ minutes early
- `getProfit()` - Calculates profit percentage: `((fare - costs) / costs) × 100`
- `addJourney()` - Updates cab state after assignment (location, availability, history)
- `getTimeToReach()` - Computes travel time from current location to pickup point

**Profit Calculation Logic**:
- Cost = (distance_to_pickup × COMPANY_COST) + (trip_distance × COMPANY_COST)
- Revenue = trip_distance × FARE
- Profit % = ((Revenue - Cost) / Cost) × 100

---

### 4. CabRequest (Data Transfer Object)
**Purpose**: Encapsulates customer booking request details

**Attributes**:
- `bookingId` - Unique identifier for the booking
- `pickupCode` - Location code for pickup point
- `dropCode` - Location code for drop-off destination
- `pickupTime` - Scheduled pickup timestamp

**Design Pattern**: Immutable object with all fields final, ensuring thread-safety

---

### 5. CabSystemConstants (Configuration)
**Purpose**: Centralized system-wide configuration parameters

**Constants**:
- `COMPANY_COST = 5.0` - Operational cost per unit distance (₹/km)
- `FARE = 10.0` - Customer fare per unit distance (₹/km)
- `DISTANCE_BETWEEN_LOCATIONS = 2` - Distance between adjacent location codes (km)
- `TIME_FOR_KM = 2` - Travel time per kilometer (minutes)

---

### 6. CabNotAvailableException
**Purpose**: Custom exception thrown when no cab can fulfill a request

---

## System Interactions

### Booking Request Flow

```
Customer → CabRequest → CabBookingSystemImpl
                              │
                              ├─→ For each Cab in availableCabs:
                              │     │
                              │     ├─→ cab.gotTimeToServeThis(request)
                              │     │     └─→ Calculate: arrival time + 15 min buffer
                              │     │
                              │     └─→ cab.getProfit(request)
                              │           └─→ Calculate: profit percentage
                              │
                              ├─→ Select cab with max profit > 20%
                              │
                              └─→ selectedCab.addJourney(request)
                                    ├─→ Update availableFrom timestamp
                                    ├─→ Update current location
                                    └─→ Add to journey history
```

### Component Interaction Details

**1. Request Processing**:
   - `CabBookingSystemImpl` receives `CabRequest` from client
   - Iterates through all registered `Cab` instances in the available pool

**2. Eligibility Check**:
   - For each cab, calls `gotTimeToServeThis(request)` to verify timing constraints
   - Cab calculates: current_location → pickup_location travel time
   - Validates: (pickup_time - arrival_time) ≥ 15 minutes

**3. Profit Evaluation**:
   - For eligible cabs, calls `getProfit(request)` to compute profit percentage
   - Considers both empty miles (to pickup) and loaded miles (pickup to drop)
   - Only cabs exceeding 20% profit margin are considered

**4. Allocation Decision**:
   - Selects cab with highest profit percentage among eligible candidates
   - If no cab qualifies, throws `CabNotAvailableException`

**5. State Update**:
   - Calls `addJourney(request)` on selected cab
   - Updates cab location to drop-off point
   - Recalculates availability timestamp based on journey duration
   - Appends request to cab's journey history

---

## Design Principles

### Key Constraints
- **Time Buffer**: 15-minute minimum buffer before scheduled pickup ensures reliability
- **Profit Threshold**: 20% minimum profit ensures business viability
- **Sequential Processing**: Requests processed in chronological order (t1 < t2)

### Scalability Considerations
- HashSet provides O(1) average case for cab lookups
- Current implementation is in-memory (suitable for prototype/demonstration)
- Linear search through cabs (O(n)) - acceptable for moderate fleet sizes

### Future Enhancement Opportunities
- Implement spatial indexing for faster location-based queries
- Add persistence layer for production deployment
- Introduce concurrency controls for multi-threaded request processing
- Implement real-time cab tracking and dynamic pricing
