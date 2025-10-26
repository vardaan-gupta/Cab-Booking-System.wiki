# Nitro Cab Booking System - Technical Documentation

## Repository Overview

The Nitro Cab Booking System is a Java-based cab dispatch and management system designed to efficiently allocate available cabs to customer booking requests. The system implements a profit-optimized cab allocation algorithm that ensures both customer satisfaction and business profitability by considering factors such as cab availability, distance, travel time, and profit margins.

### Purpose
This repository provides a foundational framework for managing a fleet of cabs and processing customer booking requests in real-time. It handles cab registration, availability tracking, distance calculations, time management, and intelligent cab-to-customer matching based on profitability and service feasibility.

### Key Functionality
- **Fleet Management**: Register and track multiple cabs with their locations and availability status
- **Request Processing**: Handle customer cab requests with pickup and drop-off locations and times
- **Smart Allocation**: Assign cabs to requests based on profit optimization (minimum 20% profit margin required)
- **Availability Tracking**: Monitor each cab's availability based on current location and scheduled journeys
- **Time Management**: Calculate travel times, ensure sufficient buffer time (15 minutes), and update cab availability

---

## System Architecture

The system follows a layered architecture pattern with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│         ICabBookingSystem Interface              │
│         (Service Contract Layer)                 │
└─────────────────┬───────────────────────────────┘
                  │
                  ↓
┌─────────────────────────────────────────────────┐
│      CabBookingSystemImpl                        │
│      (Core Business Logic Layer)                 │
│  - Cab allocation algorithm                      │
│  - Profit calculation                            │
│  - Availability management                       │
└──────┬──────────────────────────────┬───────────┘
       │                              │
       ↓                              ↓
┌─────────────┐              ┌───────────────┐
│    Cab      │              │  CabRequest   │
│  (Entity)   │              │   (Entity)    │
└─────────────┘              └───────────────┘
       │                              │
       └──────────────┬───────────────┘
                      ↓
           ┌──────────────────────┐
           │ CabSystemConstants   │
           │ (Configuration)      │
           └──────────────────────┘
```

### Architecture Layers

1. **Interface Layer** (`ICabBookingSystem`)
   - Defines the contract for cab booking operations
   - Provides abstraction for different implementations
   - Enables loose coupling and testability

2. **Business Logic Layer** (`CabBookingSystemImpl`)
   - Implements the core cab allocation algorithm
   - Manages the fleet of available cabs
   - Processes booking requests and assigns optimal cabs

3. **Entity Layer** (`Cab`, `CabRequest`)
   - Represents domain objects
   - Encapsulates state and behavior
   - Maintains data integrity

4. **Configuration Layer** (`CabSystemConstants`)
   - Defines system-wide constants
   - Centralizes business rules and parameters

5. **Exception Handling** (`CabNotAvailableException`)
   - Manages error scenarios
   - Provides clear error communication

---

## Main Components

### 1. ICabBookingSystem (Interface)
**Purpose**: Defines the contract for cab booking system operations

**Key Methods**:
- `addCab(Cab cab)`: Register a new cab in the system
- `requestForCab(CabRequest request)`: Process a cab booking request and return assigned cab ID
- `getNumofCabsRunning()`: Get the count of available cabs

### 2. CabBookingSystemImpl (Core Implementation)
**Purpose**: Implements the cab allocation logic with profit optimization

**Key Responsibilities**:
- Maintains a set of available cabs
- Iterates through available cabs to find the best match
- Applies business rules (minimum 20% profit margin)
- Selects cab with maximum profit among eligible cabs
- Throws exception when no suitable cab is available

**Algorithm**:
1. Evaluate all available cabs for the given request
2. Check if each cab can reach pickup location with 15-minute buffer
3. Calculate profit percentage for eligible cabs
4. Filter cabs with profit > 20%
5. Select cab with maximum profit
6. Update selected cab's journey and availability

### 3. Cab (Entity)
**Purpose**: Represents a cab with its state, location, and journey history

**Key Attributes**:
- `id`: Unique identifier for the cab
- `location`: Current location code
- `availableFrom`: Timestamp when cab becomes available
- `requests`: List of served booking requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Checks if cab can reach pickup location with 15-minute spare time
- `getProfit(CabRequest)`: Calculates profit percentage for a potential journey
- `addJourney(CabRequest)`: Updates cab state after accepting a booking
- `getTimeToReach(CabRequest)`: Calculates travel time from current location to pickup point

### 4. CabRequest (Entity)
**Purpose**: Encapsulates customer booking request details

**Key Attributes**:
- `bookingId`: Unique booking identifier
- `pickupCode`: Pickup location code
- `dropCode`: Drop-off location code
- `pickupTime`: Scheduled pickup time

### 5. CabSystemConstants (Configuration)
**Purpose**: Centralizes system configuration and business parameters

**Constants**:
- `COMPANY_COST`: 5.0 (cost per km for company)
- `FARE`: 10.0 (fare charged to customer per km)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km (distance between consecutive location codes)
- `TIME_FOR_KM`: 2 minutes (time required to travel 1 km)

### 6. CabNotAvailableException
**Purpose**: Custom exception thrown when no cab can serve a request

---

## System Interactions

### Workflow: Processing a Cab Booking Request

```
Customer Request
       ↓
CabBookingSystemImpl.requestForCab(CabRequest)
       ↓
For each Cab in availableCabs:
       ↓
Cab.gotTimeToServeThis(request)
       ↓
├─ Calculate distance from cab to pickup
├─ Calculate time to reach pickup
├─ Check if arrival time + 15 min buffer ≤ pickup time
       ↓
Cab.getProfit(request)
       ↓
├─ Calculate cost (distance to pickup + trip distance) × COMPANY_COST
├─ Calculate revenue (trip distance × FARE)
├─ Return profit percentage
       ↓
Filter cabs with profit > 20%
       ↓
Select cab with maximum profit
       ↓
SelectedCab.addJourney(request)
       ↓
├─ Update cab's availableFrom time
├─ Update cab's location to drop-off point
├─ Add request to cab's journey history
       ↓
Return Cab ID to customer
```

### Component Interactions

1. **System Initialization**:
   - `CabBookingSystemImpl` instance is created
   - Cabs are added via `addCab()` method
   - Each cab maintains its initial location and availability

2. **Request Processing**:
   - Customer submits `CabRequest` with pickup/drop locations and time
   - `CabBookingSystemImpl` queries all available cabs
   - Each `Cab` evaluates feasibility and profit
   - System uses `CabSystemConstants` for calculations
   - Best cab is selected and its state is updated

3. **State Management**:
   - `Cab` objects maintain their own state (location, availability, journey history)
   - After accepting a request, cab's location updates to drop-off point
   - Availability time updates based on journey completion time
   - Cab remains in the available pool for future requests

4. **Error Handling**:
   - If no cab meets criteria (time constraints or profit margin), `CabNotAvailableException` is thrown
   - Client code must handle this exception appropriately

---

## Business Rules

1. **Time Buffer**: Cabs must arrive at least 15 minutes before scheduled pickup time
2. **Profit Margin**: Only allocate cabs if profit exceeds 20%
3. **Optimal Selection**: Among eligible cabs, select the one with highest profit
4. **Sequential Requests**: System assumes requests are ordered chronologically
5. **Distance Calculation**: Distance between location codes = (code difference) × 2 km
6. **Time Calculation**: Travel time = distance × 2 minutes/km

---

## Technology Stack

- **Language**: Java 1.7+
- **Build Tool**: Apache Maven
- **Testing Framework**: JUnit 4.12
- **Architecture Pattern**: Interface-based design with separation of concerns
