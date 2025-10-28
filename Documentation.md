# Nitro Cab Booking System Documentation

## Overview

### Purpose
The Nitro Cab Booking System is a Java-based application designed to manage and optimize cab booking operations. The system intelligently allocates cabs to customer requests based on profit maximization while ensuring service quality constraints such as minimum spare time before pickup and minimum profit thresholds.

### Key Functionality
- **Cab Fleet Management**: Register and track multiple cabs with their current locations and availability status
- **Smart Booking Allocation**: Process customer booking requests and assign the most profitable available cab
- **Profit Optimization**: Calculate and maximize profit margins considering travel costs and fare collection
- **Time-based Availability**: Track cab availability based on completed journeys and ensure adequate buffer time for pickups
- **Exception Handling**: Manage scenarios where no suitable cab is available for a request

---

## System Architecture

### High-Level Architecture
The system follows a layered architecture pattern with clear separation of concerns:

```
┌─────────────────────────────────────┐
│   ICabBookingSystem Interface       │  (Service Layer)
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│  CabBookingSystemImpl               │  (Business Logic Layer)
│  - Manages cab pool                 │
│  - Handles booking requests         │
│  - Selects optimal cab              │
└────────┬──────────────┬─────────────┘
         │              │
    ┌────▼────┐    ┌───▼─────────┐
    │   Cab   │    │ CabRequest  │     (Domain Model Layer)
    └─────────┘    └─────────────┘
         │
    ┌────▼─────────────────────┐
    │  CabSystemConstants      │       (Configuration Layer)
    └──────────────────────────┘
```

### Main Components

#### 1. **ICabBookingSystem (Interface)**
- **Purpose**: Defines the contract for cab booking operations
- **Key Methods**:
  - `addCab(Cab cab)`: Register a new cab in the system
  - `requestForCab(CabRequest request)`: Process a booking request and return assigned cab ID
  - `getNumofCabsRunning()`: Query the total number of active cabs

#### 2. **CabBookingSystemImpl (Core Service)**
- **Purpose**: Implements the booking system logic with profit-based optimization
- **Key Responsibilities**:
  - Maintains a pool of available cabs using HashSet for efficient lookup
  - Evaluates all available cabs for incoming requests
  - Selects cab with maximum profit that meets service constraints
  - Applies business rules (minimum 20% profit, 15-minute buffer time)
  - Throws `CabNotAvailableException` when no suitable cab exists

#### 3. **Cab (Entity)**
- **Purpose**: Represents a single cab with its state and journey history
- **Key Attributes**:
  - `id`: Unique identifier for the cab
  - `location`: Current location code
  - `availableFrom`: Timestamp when cab becomes available
  - `requests`: List of served booking requests
- **Key Capabilities**:
  - Calculate travel time to pickup location
  - Calculate profit margin for a potential journey
  - Validate if cab can reach pickup location with required buffer time
  - Update availability after completing a journey

#### 4. **CabRequest (Value Object)**
- **Purpose**: Encapsulates customer booking details
- **Attributes**:
  - `bookingId`: Unique booking identifier
  - `pickupCode`: Pickup location code
  - `dropCode`: Drop-off location code
  - `pickupTime`: Scheduled pickup time

#### 5. **CabSystemConstants (Configuration)**
- **Purpose**: Centralizes system configuration parameters
- **Constants**:
  - `COMPANY_COST`: 5.0 (cost per unit distance for company)
  - `FARE`: 10.0 (fare charged per unit distance)
  - `DISTANCE_BETWEEN_LOCATIONS`: 2 km (standard distance between location codes)
  - `TIME_FOR_KM`: 2 minutes (travel time per kilometer)

#### 6. **CabNotAvailableException (Exception)**
- **Purpose**: Custom exception thrown when no cab can fulfill a request
- **Use Case**: Signals that all cabs are either busy or don't meet profit/time constraints

---

## System Interactions

### Request Processing Flow

```
Customer Request
       │
       ▼
┌──────────────────────────────────────────┐
│ 1. CabBookingSystemImpl receives request │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│ 2. Iterate through all available cabs    │
└──────────────┬───────────────────────────┘
               │
               ▼
    ┌──────────────────────┐
    │ For each cab:        │
    │ ├─ Check time        │──► gotTimeToServeThis()
    │ │  availability      │    • Calculate travel time
    │ │                    │    • Verify 15-min buffer
    │ │                    │
    │ ├─ Calculate profit  │──► getProfit()
    │ │                    │    • Distance-based cost
    │ │                    │    • Fare collection
    │ │                    │    • Profit percentage
    │ │                    │
    │ └─ Select if best    │──► maxProfit comparison
    │    (profit > 20%)    │
    └──────────┬───────────┘
               │
               ▼
    ┌──────────────────────┐
    │ Cab found?           │
    └──┬───────────────┬───┘
       │ Yes           │ No
       ▼               ▼
┌──────────────┐  ┌────────────────────────┐
│ 3. Assign cab│  │ Throw                  │
│ - Update loc │  │ CabNotAvailableException│
│ - Update time│  └────────────────────────┘
│ - Log request│
└──────┬───────┘
       │
       ▼
Return Cab ID
```

### Component Interaction Details

1. **Cab Registration**:
   - System administrator calls `addCab()` with new Cab instance
   - CabBookingSystemImpl adds cab to its HashSet pool
   - Cab initializes with current time as availability

2. **Booking Request Processing**:
   - Customer submits CabRequest with pickup/drop locations and time
   - System queries each cab in the pool for eligibility
   - Each Cab evaluates:
     - Time feasibility (can reach pickup 15 minutes early)
     - Profit potential (must exceed 20% margin)
   - System selects cab with highest profit among eligible cabs
   - Selected cab updates its state (location, availability, journey log)

3. **Profit Calculation**:
   - **Company Cost**: (Distance to pickup + Journey distance) × COMPANY_COST
   - **Revenue**: Journey distance × FARE
   - **Profit %**: ((Revenue - Cost) / Cost) × 100

4. **Time Management**:
   - Current cab availability checked against pickup time
   - Travel time calculated using: Distance × TIME_FOR_KM
   - Minimum 15-minute buffer required at pickup location
   - Cab availability updated after journey based on drop-off time

---

## Design Patterns & Principles

- **Interface Segregation**: Clean separation via ICabBookingSystem interface
- **Single Responsibility**: Each class has a focused purpose
- **Immutability**: CabRequest is immutable; Cab exposes defensive copies of Date objects
- **Encapsulation**: Business logic contained within appropriate classes
- **Strategy Pattern**: Profit-based cab selection algorithm is easily replaceable

---

## Key Business Rules

1. **Minimum Profit Threshold**: Cabs are only assigned if profit exceeds 20%
2. **Buffer Time Requirement**: Cabs must reach pickup location 15 minutes before scheduled time
3. **Sequential Processing**: Requests are processed in chronological order (assumption)
4. **Profit Maximization**: Among eligible cabs, the one with highest profit margin is selected
5. **No Overbooking**: Each cab can only serve one request at a time based on availability

---

## Technology Stack

- **Language**: Java 1.7+
- **Build Tool**: Apache Maven
- **Testing Framework**: JUnit 4.12
- **Architecture**: Object-Oriented Design with Interface-based programming

---

## Assumptions

- Cab requests are ordered by time. Request at time t2 comes after request at time t1 provided t1 < t2
- All locations are represented as integer codes with fixed 2 km distance between consecutive codes
- Cabs travel at a constant speed (2 minutes per kilometer)
- Once a cab is assigned to a request, it completes the journey before becoming available again
