# Nitro Cab Booking System - Technical Documentation

## Table of Contents
- [System Overview](#system-overview)
- [Purpose and Functionality](#purpose-and-functionality)
- [System Architecture](#system-architecture)
- [Main Components](#main-components)
- [Component Interactions](#component-interactions)
- [Business Logic](#business-logic)
- [System Constants](#system-constants)

---

## System Overview

The Nitro Cab Booking System is a profit-optimized cab dispatching and booking management system built in Java. The system intelligently matches customer ride requests with available cabs based on profitability, availability, and time constraints, ensuring efficient resource allocation while maximizing company revenue.

## Purpose and Functionality

### Core Purpose
This system serves as a backend solution for managing a fleet of cabs and processing ride requests. It implements intelligent cab allocation logic that considers:
- **Cab Availability**: Ensuring cabs have sufficient time to reach pickup locations
- **Profit Optimization**: Selecting cabs that maximize profit margins for each ride
- **Location Management**: Tracking cab positions and calculating travel distances
- **Time Management**: Managing cab schedules and availability windows

### Key Functionalities
1. **Cab Fleet Management**: Add and track multiple cabs in the system
2. **Request Processing**: Handle incoming ride requests with pickup/drop locations and times
3. **Smart Allocation**: Match requests with the most profitable available cab
4. **Journey Tracking**: Maintain history of rides served by each cab
5. **Availability Calculation**: Compute cab availability based on current location and ongoing trips

---

## System Architecture

### Architecture Pattern
The system follows a **Service-Oriented Architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                  ICabBookingSystem (Interface)          │
│              - addCab()                                 │
│              - requestForCab()                          │
│              - getNumofCabsRunning()                    │
└────────────────────────┬────────────────────────────────┘
                         │
                         │ implements
                         ▼
┌─────────────────────────────────────────────────────────┐
│           CabBookingSystemImpl (Core Engine)            │
│   - Maintains pool of available cabs                    │
│   - Implements profit-based cab selection algorithm     │
│   - Handles cab allocation and exception management     │
└─────────────┬───────────────────────────────────────────┘
              │
              │ manages
              ▼
┌─────────────────────────────────────────────────────────┐
│                    Cab (Entity)                         │
│   - Tracks location, availability, and journey history  │
│   - Calculates profit, travel time, and feasibility     │
│   - Updates state after accepting rides                 │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack
- **Language**: Java 7+
- **Build Tool**: Maven
- **Testing Framework**: JUnit 4.12
- **Architecture Style**: Object-Oriented with Interface-based design

---

## Main Components

### 1. ICabBookingSystem (Interface)
**Location**: `com.sapient.nitrocab.ICabBookingSystem`

The main service interface that defines the contract for the cab booking system.

**Methods**:
- `void addCab(Cab cab)` - Registers a new cab in the system
- `String requestForCab(CabRequest request)` - Processes a ride request and returns assigned cab ID
- `int getNumofCabsRunning()` - Returns the total number of cabs in the fleet

### 2. CabBookingSystemImpl (Core Service)
**Location**: `com.sapient.nitrocab.CabBookingSystemImpl`

The primary implementation class that orchestrates cab allocation logic.

**Responsibilities**:
- Maintains a `Set<Cab>` of available cabs
- Iterates through available cabs to find the best match for each request
- Applies profit threshold (minimum 20% profit margin required)
- Selects the cab with maximum profit among eligible candidates
- Throws `CabNotAvailableException` when no suitable cab is found

**Key Algorithm**:
```
FOR each cab in availableCabs:
    IF cab can reach pickup location on time (15+ minutes spare):
        Calculate profit percentage
        IF profit > 20% AND profit > maxProfit:
            Select this cab as candidate
            Update maxProfit
RETURN selected cab OR throw exception
```

### 3. Cab (Entity Class)
**Location**: `com.sapient.nitrocab.Cab`

Represents an individual cab with state management and business logic.

**Attributes**:
- `id` - Unique identifier for the cab
- `location` - Current location code (integer-based grid system)
- `availableFrom` - Timestamp when the cab becomes free
- `requests` - List of all served ride requests (history)

**Key Methods**:
- `gotTimeToServeThis(CabRequest)` - Checks if cab can reach pickup with 15+ minutes buffer
- `getProfit(CabRequest)` - Calculates profit percentage for a potential ride
- `addJourney(CabRequest)` - Updates cab state after accepting a ride
- `getTimeToReach(CabRequest)` - Calculates travel time to pickup location
- `getTimeForDrive(CabRequest)` - Calculates ride duration from pickup to drop

### 4. CabRequest (Data Transfer Object)
**Location**: `com.sapient.nitrocab.CabRequest`

Encapsulates customer ride request information.

**Attributes**:
- `bookingId` - Unique identifier for the booking
- `pickupCode` - Location code for pickup point
- `dropCode` - Location code for drop-off point
- `pickupTime` - Scheduled pickup timestamp

### 5. CabSystemConstants (Configuration)
**Location**: `com.sapient.nitrocab.CabSystemConstants`

Defines system-wide constants for calculations.

**Constants**:
- `COMPANY_COST = 5.0` - Cost per km for the company
- `FARE = 10.0` - Fare charged to customer per km
- `DISTANCE_BETWEEN_LOCATIONS = 2` - Distance in km between location codes
- `TIME_FOR_KM = 2` - Time in minutes to travel 1 km

### 6. CabNotAvailableException
**Location**: `com.sapient.nitrocab.CabNotAvailableException`

Custom exception thrown when no suitable cab is available for a request.

---

## Component Interactions

### Request Flow Sequence

```
Customer Request → CabBookingSystemImpl → Cab Pool → Selected Cab → Updated State
```

**Detailed Flow**:

1. **Request Initiation**
   - Client creates a `CabRequest` with pickup/drop locations and time
   - Calls `requestForCab()` on `CabBookingSystemImpl`

2. **Cab Evaluation Phase**
   - System iterates through all cabs in `availableCabs` set
   - For each cab:
     - Calls `gotTimeToServeThis()` to check time feasibility
     - If feasible, calls `getProfit()` to calculate profit percentage
     - Compares profit against threshold (20%) and current maximum

3. **Selection Decision**
   - System selects the cab with highest profit above threshold
   - If no cab meets criteria, throws `CabNotAvailableException`

4. **State Update**
   - Selected cab's `addJourney()` method is invoked
   - Cab updates:
     - Current location → drop location
     - Available time → pickup time + travel duration
     - Journey history with the new request

5. **Response**
   - System returns the selected cab's ID to the client

### Profit Calculation Logic

**Formula**:
```
Total Cost = (Distance to Pickup × COMPANY_COST) + (Ride Distance × COMPANY_COST)
Total Revenue = Ride Distance × FARE
Profit % = ((Revenue - Cost) / Cost) × 100
```

### Time Feasibility Check

**Conditions**:
1. Calculate time needed to reach pickup: `Distance × TIME_FOR_KM`
2. Add travel time to cab's `availableFrom` timestamp
3. Compare with request's `pickupTime`
4. Spare time must be ≥ 15 minutes for cab to be eligible

---

## Business Logic

### Profit Optimization Strategy
The system prioritizes **maximum profit** over proximity or availability time. This ensures:
- Higher revenue per trip
- Better resource utilization
- Sustainable business operations

### Constraints and Rules
1. **Minimum Profit Threshold**: 20% profit margin required
2. **Time Buffer**: Cabs must have 15+ minutes spare time before pickup
3. **FIFO Assumption**: Requests are processed in chronological order
4. **Single Assignment**: Each request is assigned to exactly one cab

### Location Grid System
- Locations are represented as integer codes
- Distance between consecutive codes = 2 km
- Travel time = Distance × 2 minutes/km

---

## System Constants

| Constant | Value | Unit | Purpose |
|----------|-------|------|---------|
| COMPANY_COST | 5.0 | ₹/km | Operational cost per kilometer |
| FARE | 10.0 | ₹/km | Customer charge per kilometer |
| DISTANCE_BETWEEN_LOCATIONS | 2 | km | Grid spacing between location codes |
| TIME_FOR_KM | 2 | minutes | Travel time per kilometer |

**Derived Calculations**:
- **Base Profit Margin**: (10 - 5) / 5 × 100 = 100% (for ride-only distance)
- **Minimum Accepted Profit**: 20%
- **Travel Speed**: 30 km/hour (implied from 2 min/km)

---

## Assumptions
- Cab requests are ordered by time: Request at time t₂ comes after request at time t₁ provided t₁ < t₂
- All locations are on a linear grid system with uniform spacing
- Cabs travel at constant speed
- No traffic delays or route variations
- Single-threaded operation (no concurrent request handling)

---

**Version**: 1.0  
**Last Updated**: 2025  
**License**: MIT License
