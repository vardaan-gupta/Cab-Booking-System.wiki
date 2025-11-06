# Nitro Cab Booking System - Technical Documentation

## Overview

### Purpose
The Nitro Cab Booking System is a Java-based intelligent cab dispatch and booking management system designed to optimize cab allocation based on profitability while ensuring efficient service delivery. The system handles multiple cabs, processes booking requests, and automatically assigns the most profitable available cab to each customer request.

### Key Functionality
- **Dynamic Cab Management**: Add and track multiple cabs with real-time availability status
- **Intelligent Cab Allocation**: Automatically selects the optimal cab based on profit maximization algorithm
- **Time-Based Scheduling**: Manages cab availability considering pickup times, travel times, and buffer periods
- **Profitability Analysis**: Calculates profit margins considering company costs and fare collection
- **Exception Handling**: Gracefully handles scenarios when no suitable cab is available

---

## System Architecture

### Architecture Pattern
The system follows a **layered architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────┐
│         Client Layer                     │
│   (External Systems/Test Cases)         │
└──────────────────┬──────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│      Service Layer (Interface)          │
│      ICabBookingSystem                   │
└──────────────────┬──────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│   Business Logic Layer                  │
│   CabBookingSystemImpl                   │
│   - Cab allocation algorithm             │
│   - Profitability calculations          │
└──────────────────┬──────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│      Domain Model Layer                 │
│   Cab | CabRequest | Constants          │
└─────────────────────────────────────────┘
```

### Technology Stack
- **Language**: Java 7+
- **Build Tool**: Maven
- **Testing Framework**: JUnit 4.12
- **Design Paradigm**: Object-Oriented Programming (OOP)

---

## Main Components

### 1. ICabBookingSystem (Interface)
**Location**: `com.sapient.nitrocab.ICabBookingSystem`

**Purpose**: Defines the contract for cab booking operations

**Key Methods**:
- `addCab(Cab cab)`: Register a new cab in the system
- `requestForCab(CabRequest request)`: Process a cab booking request
- `getNumofCabsRunning()`: Retrieve the count of active cabs

### 2. CabBookingSystemImpl (Core Engine)
**Location**: `com.sapient.nitrocab.CabBookingSystemImpl`

**Purpose**: Implements the business logic for cab allocation and management

**Key Responsibilities**:
- Maintains a collection of available cabs
- Implements profit-maximization algorithm for cab selection
- Validates cab availability against time constraints
- Ensures minimum profit threshold (20% profit margin)

**Cab Selection Algorithm**:
1. Iterates through all available cabs
2. Checks if each cab can reach the pickup location in time
3. Calculates profit percentage for each viable cab
4. Selects the cab with maximum profit (must exceed 20% threshold)
5. Updates cab state with the new journey

### 3. Cab (Entity)
**Location**: `com.sapient.nitrocab.Cab`

**Purpose**: Represents individual cab entities with state and behavior

**Key Attributes**:
- `id`: Unique cab identifier
- `location`: Current location code
- `availableFrom`: Timestamp when cab becomes available
- `requests`: History of served cab requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Validates if cab can serve request (requires 15-minute buffer)
- `getProfit(CabRequest)`: Calculates profit percentage considering travel costs
- `addJourney(CabRequest)`: Updates cab state after assignment
- `getTimeToReach(CabRequest)`: Calculates travel time to pickup location
- `getTimeForDrive(CabRequest)`: Calculates journey duration

### 4. CabRequest (Value Object)
**Location**: `com.sapient.nitrocab.CabRequest`

**Purpose**: Encapsulates customer booking request information

**Attributes**:
- `bookingId`: Unique booking identifier
- `pickupCode`: Pickup location code
- `dropCode`: Drop-off location code
- `pickupTime`: Scheduled pickup timestamp

### 5. CabSystemConstants (Configuration)
**Location**: `com.sapient.nitrocab.CabSystemConstants`

**Purpose**: Centralizes system-wide configuration values

**Constants**:
- `COMPANY_COST`: 5.0 (cost per km for company)
- `FARE`: 10.0 (fare charged per km to customer)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km (standard distance unit)
- `TIME_FOR_KM`: 2 minutes (travel time per km)

### 6. CabNotAvailableException
**Location**: `com.sapient.nitrocab.CabNotAvailableException`

**Purpose**: Custom exception thrown when no suitable cab can be allocated

---

## System Interactions

### Booking Request Flow

```
1. Client submits CabRequest
         ↓
2. CabBookingSystemImpl receives request
         ↓
3. System iterates through available cabs
         ↓
4. For each cab:
   - Check time availability (gotTimeToServeThis)
   - Calculate profit (getProfit)
   - Track maximum profit cab
         ↓
5. Decision Point:
   - If profitable cab found (profit > 20%):
     → Assign cab (addJourney)
     → Update cab location and availability
     → Return cab ID
   - If no suitable cab:
     → Throw CabNotAvailableException
```

### Cab Assignment Logic

**Step 1: Time Validation**
- Calculate time for cab to reach pickup location
- Add time to current availability timestamp
- Verify at least 15-minute buffer before pickup time

**Step 2: Profit Calculation**
```
Profit = ((Collected Fare - Total Cost) / Total Cost) × 100

Where:
- Collected Fare = Travel Distance × FARE
- Total Cost = (Reach Distance + Travel Distance) × COMPANY_COST
- Reach Distance = |Cab Location - Pickup Location| × DISTANCE_BETWEEN_LOCATIONS
- Travel Distance = |Pickup Location - Drop Location| × DISTANCE_BETWEEN_LOCATIONS
```

**Step 3: Selection**
- Only consider cabs with profit > 20%
- Select cab with maximum profit percentage
- Update cab state with journey details

### State Management

**Cab State Lifecycle**:
1. **Initial State**: Cab registered with starting location and current time
2. **Available State**: Cab available for assignment
3. **Assigned State**: Cab allocated to request, availability updated
4. **Post-Journey State**: Cab location updated to drop location, ready for next assignment

**Location System**:
- Locations represented as integer codes
- Distance calculated as absolute difference × DISTANCE_BETWEEN_LOCATIONS
- Travel time = Distance × TIME_FOR_KM

### Component Dependencies

```
CabBookingSystemImpl
    ├── depends on → Cab (manages collection)
    ├── depends on → CabRequest (processes requests)
    ├── depends on → CabSystemConstants (uses constants)
    └── throws → CabNotAvailableException

Cab
    ├── depends on → CabRequest (stores journey history)
    └── depends on → CabSystemConstants (calculations)

CabRequest
    └── (no dependencies - pure data object)
```

---

## Key Design Decisions

### 1. Profit-Based Allocation
- Maximizes company revenue by selecting most profitable routes
- Ensures minimum 20% profit margin threshold
- Balances customer service with business viability

### 2. Time Buffer Management
- Enforces 15-minute buffer before pickup time
- Prevents cab assignments that cannot be fulfilled
- Accounts for traffic and operational delays

### 3. Immutable Request Objects
- CabRequest designed as immutable value object
- Ensures request integrity throughout processing
- Defensive copying of Date objects prevents external modification

### 4. Location Code System
- Abstract location representation using integer codes
- Simplifies distance and time calculations
- Flexible for different geographic implementations

---

## Assumptions and Constraints

### System Assumptions
1. **Ordered Requests**: Cab requests arrive in chronological order (request at time t2 comes after request at time t1 if t1 < t2)
2. **Linear Travel**: Direct route assumed between locations
3. **Constant Speed**: Travel speed uniform across all routes
4. **Fixed Costs**: Company costs and fares remain constant

### Operational Constraints
- Minimum 15-minute buffer required before pickup
- Minimum 20% profit margin required for allocation
- Cabs cannot be double-booked
- Location codes must be positive integers

---

## Extension Points

The system is designed for extensibility:

1. **Custom Allocation Strategies**: Implement ICabBookingSystem with different algorithms
2. **Dynamic Pricing**: Modify CabSystemConstants for surge pricing
3. **Priority Booking**: Extend CabRequest with priority levels
4. **Multi-criteria Selection**: Enhance selection algorithm beyond profit
5. **Real-time Tracking**: Add GPS integration to Cab entity
