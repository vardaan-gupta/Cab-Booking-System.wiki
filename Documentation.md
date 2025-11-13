# Nitro Cab Booking System - Technical Documentation

## Overview

### Purpose
The Nitro Cab Booking System is a Java-based application designed to manage and optimize cab booking operations. The system intelligently allocates cabs to customer requests based on profitability calculations, availability constraints, and location proximity. It simulates a real-world cab dispatch system that maximizes revenue while ensuring customer service standards.

### Key Functionality
- **Dynamic Cab Management**: Add and track multiple cabs in the fleet
- **Intelligent Cab Allocation**: Automatically selects the most profitable available cab for each request
- **Profit Optimization**: Calculates profit margins considering travel distance, fuel costs, and fare collection
- **Availability Tracking**: Monitors cab availability based on current assignments and travel times
- **Location-Based Routing**: Tracks cab positions and calculates optimal dispatch decisions

---

## System Architecture

### Architectural Pattern
The system follows a **service-oriented architecture** with clear separation of concerns:
- **Interface Layer**: Defines contracts for cab booking operations
- **Business Logic Layer**: Implements core booking algorithms and profit calculations
- **Domain Model Layer**: Represents entities (Cab, CabRequest) and their behaviors
- **Configuration Layer**: Manages system-wide constants and parameters

### Technology Stack
- **Language**: Java 7
- **Build Tool**: Maven 3.3
- **Testing Framework**: JUnit 4.12
- **Design Patterns**: Strategy Pattern, Interface-based design

---

## Main Components

### 1. ICabBookingSystem (Interface)
**Location**: `src/main/java/com/sapient/nitrocab/ICabBookingSystem.java`

**Purpose**: Defines the contract for cab booking operations

**Key Methods**:
- `addCab(Cab cab)`: Registers a new cab in the system
- `requestForCab(CabRequest request)`: Processes booking requests and returns assigned cab ID
- `getNumofCabsRunning()`: Returns the count of available cabs

---

### 2. CabBookingSystemImpl (Core Service)
**Location**: `src/main/java/com/sapient/nitrocab/CabBookingSystemImpl.java`

**Purpose**: Implements the main booking logic and cab allocation algorithm

**Responsibilities**:
- Maintains a pool of available cabs using a HashSet for efficient lookups
- Evaluates all available cabs for each request
- Selects the most profitable cab that meets timing constraints
- Updates cab availability after assignment

**Key Algorithm**:
1. Iterates through all available cabs
2. Checks if each cab can reach the pickup location in time
3. Calculates potential profit for each eligible cab
4. Selects cab with highest profit (minimum threshold: 20% profit margin)
5. Throws `CabNotAvailableException` if no suitable cab is found

---

### 3. Cab (Domain Entity)
**Location**: `src/main/java/com/sapient/nitrocab/Cab.java`

**Purpose**: Represents an individual cab with location tracking and scheduling capabilities

**Key Attributes**:
- `id`: Unique identifier for the cab
- `location`: Current location code
- `availableFrom`: Timestamp when cab becomes available after current journey
- `requests`: History of served requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Determines if cab can reach pickup with 15-minute buffer
- `getProfit(CabRequest)`: Calculates profit percentage for a potential journey
- `addJourney(CabRequest)`: Updates cab state after assignment
- `getTimeToReach(CabRequest)`: Calculates travel time to pickup location
- `getTimeForDrive(CabRequest)`: Calculates journey duration from pickup to drop

**Business Logic**:
- Profit = ((Fare - Total Cost) / Total Cost) × 100
- Total Cost = (Empty ride distance + Journey distance) × Company cost per km
- Minimum spare time before pickup: 15 minutes

---

### 4. CabRequest (Value Object)
**Location**: `src/main/java/com/sapient/nitrocab/CabRequest.java`

**Purpose**: Encapsulates customer booking request details

**Attributes**:
- `bookingId`: Unique booking identifier
- `pickupCode`: Pickup location code (integer)
- `dropCode`: Drop-off location code (integer)
- `pickupTime`: Scheduled pickup timestamp

**Design**: Immutable object with defensive copies for date fields

---

### 5. CabSystemConstants (Configuration)
**Location**: `src/main/java/com/sapient/nitrocab/CabSystemConstants.java`

**Purpose**: Centralized configuration for system parameters

**Constants**:
- `COMPANY_COST`: 5.0 (cost per km for the company)
- `FARE`: 10.0 (fare charged per km to customer)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km (distance between consecutive location codes)
- `TIME_FOR_KM`: 2 minutes (time required to travel 1 km)

---

### 6. CabNotAvailableException (Exception Handling)
**Location**: `src/main/java/com/sapient/nitrocab/CabNotAvailableException.java`

**Purpose**: Custom exception thrown when no cab meets the requirements for a request

---

## System Interaction Flow

### Cab Registration Flow
```
Client → ICabBookingSystem.addCab()
  ↓
CabBookingSystemImpl adds Cab to availableCabs Set
  ↓
Cab is ready to receive requests
```

### Booking Request Flow
```
1. Client submits CabRequest via requestForCab()
   ↓
2. CabBookingSystemImpl iterates through availableCabs
   ↓
3. For each Cab:
   a. Cab.gotTimeToServeThis() checks timing feasibility
      - Calculates travel time to pickup location
      - Verifies 15-minute buffer before pickup time
   b. Cab.getProfit() calculates profit margin
      - Considers empty ride cost + journey cost vs. fare
   ↓
4. System selects Cab with highest profit (>20% threshold)
   ↓
5. If suitable cab found:
   a. Cab.addJourney() updates cab state
      - Updates availableFrom timestamp
      - Updates current location to drop point
      - Adds request to journey history
   b. Returns Cab ID to client
   ↓
6. If no suitable cab found:
   - Throws CabNotAvailableException
```

### Profit Calculation Flow
```
Distance Calculation:
  Empty ride distance = |Cab location - Pickup location| × 2 km
  Journey distance = |Pickup location - Drop location| × 2 km

Cost Calculation:
  Total cost = (Empty ride + Journey) × $5/km

Revenue Calculation:
  Revenue = Journey distance × $10/km

Profit Percentage:
  Profit = ((Revenue - Cost) / Cost) × 100
```

---

## Key Design Decisions

### 1. Profit-Based Allocation
- Maximizes company revenue by selecting most profitable cab
- Ensures minimum 20% profit margin for sustainability
- Balances customer service with business viability

### 2. Time Buffer Requirement
- 15-minute buffer ensures reliable service
- Accounts for traffic variations and contingencies
- Prevents booking conflicts and customer dissatisfaction

### 3. Location Code System
- Simplified grid-based location representation
- Fixed 2 km distance between consecutive codes
- Enables quick distance and time calculations

### 4. Immutable Request Objects
- Prevents accidental modification of booking details
- Ensures data integrity throughout request lifecycle
- Defensive copying of Date objects prevents external mutations

### 5. HashSet for Cab Storage
- Efficient O(1) lookups by cab ID
- Prevents duplicate cab registrations
- Optimized for frequent availability checks

---

## Assumptions and Constraints

### Temporal Assumptions
- Cab requests are ordered chronologically (request at t2 comes after t1 where t1 < t2)
- All time calculations are deterministic (no traffic variations)
- Travel speed is constant at 2 minutes per km

### Business Constraints
- Minimum profit margin: 20%
- Minimum buffer time before pickup: 15 minutes
- Fixed pricing: $10/km fare, $5/km company cost

### System Limitations
- No concurrent request handling (single-threaded design)
- No persistence layer (in-memory storage only)
- No real-time cab tracking integration
- Location represented as integer codes (simplified model)

---

## Testing

The system includes comprehensive unit tests:
- **CabBookingTest**: Tests booking system integration
- **CabTest**: Tests individual cab operations and calculations
- **CabRequestTest**: Tests request object creation and validation

Run tests using Maven:
```bash
mvn test
```

---

## Future Enhancements

Potential areas for system evolution:
1. **Concurrency Support**: Handle multiple simultaneous booking requests
2. **Persistence Layer**: Database integration for cab and booking history
3. **Real-time Tracking**: GPS integration for accurate location tracking
4. **Dynamic Pricing**: Surge pricing based on demand
5. **Customer Preferences**: Support for cab types, driver ratings
6. **Advanced Routing**: Integration with mapping APIs for realistic travel times
7. **Notification System**: Real-time updates to customers and drivers
