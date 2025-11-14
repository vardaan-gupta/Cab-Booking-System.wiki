# Nitro Cab Booking System - Documentation

## 1. Repository Overview

### Purpose
The Nitro Cab Booking System is a Java-based application that simulates an intelligent cab booking and dispatch system. The system is designed to efficiently manage cab requests by matching available cabs with customer bookings based on profitability, availability, and location optimization.

### Functionality
This system provides core functionality for:
- **Cab Fleet Management**: Register and track multiple cabs in the system
- **Dynamic Cab Allocation**: Intelligently assign cabs to customer requests based on profit optimization
- **Real-time Availability Tracking**: Monitor cab locations and availability windows
- **Profit-Based Selection**: Prioritize profitable rides while ensuring minimum profit thresholds
- **Time-Constraint Management**: Ensure cabs can reach pickup locations within required timeframes

### Key Features
- Profit maximization algorithm (minimum 20% profit margin)
- Location-based cab selection
- Time availability validation (15-minute spare time requirement)
- Journey tracking and history maintenance
- Distance and cost calculations based on configurable constants

---

## 2. System Architecture

### Architectural Pattern
The system follows a **layered architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────┐
│     Interface Layer (ICabBookingSystem) │
├─────────────────────────────────────────┤
│   Business Logic Layer                  │
│   (CabBookingSystemImpl)                │
├─────────────────────────────────────────┤
│   Domain Model Layer                    │
│   (Cab, CabRequest)                     │
├─────────────────────────────────────────┤
│   Constants & Configuration             │
│   (CabSystemConstants)                  │
└─────────────────────────────────────────┘
```

### Technology Stack
- **Language**: Java 7+
- **Build Tool**: Maven
- **Testing Framework**: JUnit 4.12
- **Design Pattern**: Repository pattern with interface-based design

---

## 3. Main Components

### 3.1 ICabBookingSystem (Interface)
**Package**: `com.sapient.nitrocab`

**Purpose**: Defines the contract for the cab booking system

**Key Methods**:
- `addCab(Cab cab)`: Register a new cab in the system
- `requestForCab(CabRequest request)`: Process a cab booking request
- `getNumofCabsRunning()`: Retrieve the count of active cabs

### 3.2 CabBookingSystemImpl (Core Business Logic)
**Package**: `com.sapient.nitrocab`

**Purpose**: Implements the cab booking system with intelligent allocation logic

**Key Responsibilities**:
- Maintains a pool of available cabs using `HashSet<Cab>`
- Implements profit-maximization algorithm for cab selection
- Validates cab availability based on time and location constraints
- Handles exceptions when no suitable cab is available

**Allocation Algorithm**:
1. Iterates through all available cabs
2. Checks if cab can reach pickup location in time
3. Calculates profit for each eligible cab
4. Selects cab with maximum profit (>20% threshold)
5. Assigns journey to selected cab or throws exception

### 3.3 Cab (Domain Entity)
**Package**: `com.sapient.nitrocab`

**Purpose**: Represents a cab with its state, location, and journey history

**Key Attributes**:
- `id`: Unique cab identifier
- `location`: Current location code
- `availableFrom`: Next available timestamp
- `requests`: History of served requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Validates if cab can serve request (15-min buffer)
- `getProfit(CabRequest)`: Calculates profit percentage for the journey
- `addJourney(CabRequest)`: Updates cab state after assignment
- `getTimeToReach(CabRequest)`: Calculates travel time to pickup location

**Business Rules**:
- Requires minimum 15-minute spare time before pickup
- Tracks availability based on journey completion times
- Updates location after each journey

### 3.4 CabRequest (Data Transfer Object)
**Package**: `com.sapient.nitrocab`

**Purpose**: Encapsulates customer booking request details

**Key Attributes**:
- `bookingId`: Unique booking identifier
- `pickupCode`: Pickup location code
- `dropCode`: Drop-off location code
- `pickupTime`: Requested pickup timestamp

**Immutability**: All fields are final, ensuring request data integrity

### 3.5 CabSystemConstants (Configuration)
**Package**: `com.sapient.nitrocab`

**Purpose**: Centralized system configuration constants

**Constants**:
- `COMPANY_COST`: 5.0 (cost per unit distance)
- `FARE`: 10.0 (customer fare per unit distance)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km (distance unit)
- `TIME_FOR_KM`: 2 minutes (travel time per km)

### 3.6 CabNotAvailableException
**Package**: `com.sapient.nitrocab`

**Purpose**: Custom exception thrown when no cab can fulfill a request

---

## 4. System Interactions

### 4.1 Cab Registration Flow
```
Client → ICabBookingSystem.addCab()
         ↓
    CabBookingSystemImpl.addCab()
         ↓
    Add to availableCabs HashSet
```

### 4.2 Cab Request Processing Flow
```
Client → ICabBookingSystem.requestForCab(CabRequest)
         ↓
    CabBookingSystemImpl.requestForCab()
         ↓
    ┌─────────────────────────────────┐
    │ For each cab in availableCabs:  │
    │  1. cab.gotTimeToServeThis()    │
    │     ├─ Calculate time to reach  │
    │     └─ Validate 15-min buffer   │
    │  2. cab.getProfit()             │
    │     ├─ Calculate distances      │
    │     ├─ Calculate costs           │
    │     └─ Calculate profit %        │
    │  3. Select max profit cab       │
    └─────────────────────────────────┘
         ↓
    selectedCab.addJourney(request)
         ├─ Update cab location
         ├─ Update availableFrom time
         └─ Add request to history
         ↓
    Return cab.getId() to client
```

### 4.3 Profit Calculation Logic
```
Cab.getProfit(CabRequest)
    ↓
Calculate empty run distance (cab location → pickup location)
    ↓
Calculate ride distance (pickup → drop)
    ↓
Total cost = (empty run + ride) × COMPANY_COST
    ↓
Revenue = ride distance × FARE
    ↓
Profit % = ((Revenue - Cost) / Cost) × 100
    ↓
Return profit percentage
```

### 4.4 Time Validation Logic
```
Cab.gotTimeToServeThis(CabRequest)
    ↓
Calculate time to reach pickup = distance × TIME_FOR_KM
    ↓
Current availability + time to reach = arrival time
    ↓
Spare time = pickup time - arrival time
    ↓
Return (spare time >= 15 minutes)
```

### 4.5 Component Interaction Diagram
```
┌──────────┐
│  Client  │
└────┬─────┘
     │ addCab() / requestForCab()
     ↓
┌────────────────────────┐
│ CabBookingSystemImpl   │
│ - availableCabs: Set   │
└────────┬───────────────┘
         │ manages
         ↓
    ┌────────────┐         ┌──────────────┐
    │    Cab     │←───────→│ CabRequest   │
    │ - id       │  serves │ - bookingId  │
    │ - location │         │ - pickupCode │
    │ - requests │         │ - dropCode   │
    └─────┬──────┘         └──────────────┘
          │ uses
          ↓
    ┌─────────────────────┐
    │ CabSystemConstants  │
    │ - FARE              │
    │ - COMPANY_COST      │
    │ - DISTANCE_BETWEEN  │
    │ - TIME_FOR_KM       │
    └─────────────────────┘
```

---

## 5. Assumptions and Constraints

### Assumptions
- Cab requests are ordered by time (request at time t2 comes after request at time t1 where t1 < t2)
- Location codes are numeric and sequential
- All cabs have uniform characteristics (speed, capacity)
- Distances between consecutive location codes are uniform (2 km)

### Business Constraints
- Minimum profit threshold: 20%
- Minimum spare time before pickup: 15 minutes
- Fixed pricing: ₹10 per unit distance (fare), ₹5 per unit distance (cost)

### Technical Constraints
- Thread safety not guaranteed (single-threaded operations assumed)
- No persistence layer (in-memory storage only)
- Cab capacity not considered (single passenger assumed)

---

## 6. Building and Testing

### Build Commands
```bash
mvn clean compile    # Compile the project
mvn test            # Run unit tests
mvn package         # Create JAR package
```

### Test Coverage
The system includes comprehensive unit tests for:
- `CabBookingTest`: End-to-end booking scenarios
- `CabRequestTest`: Request validation
- `CabTest`: Individual cab operations and calculations
