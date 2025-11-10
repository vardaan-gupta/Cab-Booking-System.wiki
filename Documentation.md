# Nitro Cab Booking System - Technical Documentation

## Overview

### Purpose
The Nitro Cab Booking System is a profit-optimized cab allocation system designed to efficiently match cab requests with available vehicles. The system intelligently assigns cabs to booking requests based on availability, location proximity, and profitability calculations to maximize fleet utilization and revenue.

### Functionality
The system provides core functionality for:
- Managing a fleet of cabs with real-time location and availability tracking
- Processing cab booking requests with pickup/drop locations and time constraints
- Allocating cabs based on a profit-maximization algorithm
- Maintaining booking history and cab utilization metrics

## System Architecture

### Architecture Overview
The system follows a **service-oriented architecture** with a clean separation between interface contracts and implementation logic. It is built using Java and follows object-oriented design principles with a focus on:
- **Encapsulation**: Core entities (Cab, CabRequest) manage their own state
- **Interface-based design**: Business logic accessed through ICabBookingSystem interface
- **Single Responsibility**: Each component handles specific aspects of the booking workflow

### Technology Stack
- **Language**: Java 1.7+
- **Build Tool**: Maven 3.x
- **Testing Framework**: JUnit 4.12
- **Package Structure**: com.sapient.nitrocab

## Main Components

### 1. ICabBookingSystem (Interface)
**Purpose**: Defines the contract for the cab booking system operations.

**Key Methods**:
- `addCab(Cab cab)`: Registers a new cab in the system
- `requestForCab(CabRequest request)`: Processes a booking request and returns assigned cab ID
- `getNumofCabsRunning()`: Returns count of active cabs in the fleet

### 2. CabBookingSystemImpl (Implementation)
**Purpose**: Core business logic implementation for cab allocation.

**Key Features**:
- Maintains a pool of available cabs using HashSet for O(1) lookup
- Implements profit-based cab selection algorithm
- Enforces minimum profit threshold (20%) for trip acceptance
- Throws CabNotAvailableException when no suitable cab exists

**Algorithm**: 
- Iterates through available cabs
- Filters cabs that can reach pickup location with 15+ minutes spare time
- Calculates profit margin for each eligible cab
- Selects cab with maximum profit above 20% threshold

### 3. Cab (Entity)
**Purpose**: Represents individual cab with state management and availability calculations.

**Attributes**:
- `id`: Unique cab identifier
- `location`: Current location code
- `availableFrom`: Next available datetime
- `requests`: Historical list of served requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Validates if cab can reach pickup with 15-minute buffer
- `getProfit(CabRequest)`: Calculates profit margin percentage for the trip
- `addJourney(CabRequest)`: Updates cab state after assignment (location, availability)
- `getTimeToReach(CabRequest)`: Calculates travel time to pickup location
- `getTimeForDrive(CabRequest)`: Calculates trip duration from pickup to drop

### 4. CabRequest (Entity)
**Purpose**: Encapsulates customer booking request details.

**Attributes**:
- `bookingId`: Unique booking identifier
- `pickupCode`: Pickup location code
- `dropCode`: Drop-off location code
- `pickupTime`: Requested pickup time

**Design Note**: Immutable object with defensive copying for Date fields.

### 5. CabSystemConstants (Configuration)
**Purpose**: Centralized system-wide constants for calculations.

**Constants**:
- `COMPANY_COST`: 5.0 (cost per km for company)
- `FARE`: 10.0 (fare per km charged to customer)
- `DISTANCE_BETWEEN_LOCATIONS`: 2 km (distance unit between location codes)
- `TIME_FOR_KM`: 2 minutes (time required per km of travel)

### 6. CabNotAvailableException
**Purpose**: Custom exception thrown when no cab meets request criteria.

## System Interactions

### Booking Request Flow
```
Customer Request → CabBookingSystemImpl
                      ↓
            Iterate Available Cabs
                      ↓
            Check Availability (Cab.gotTimeToServeThis)
                      ↓
            Calculate Profit (Cab.getProfit)
                      ↓
            Select Max Profit Cab (>20%)
                      ↓
            Update Cab State (Cab.addJourney)
                      ↓
            Return Cab ID or Throw Exception
```

### Component Interaction Details

#### 1. Cab Registration Flow
- **Actor**: System Administrator/Fleet Manager
- **Entry Point**: `ICabBookingSystem.addCab()`
- **Process**: CabBookingSystemImpl adds cab to availableCabs HashSet
- **Result**: Cab becomes available for booking requests

#### 2. Booking Request Processing
- **Actor**: Customer/Booking Service
- **Entry Point**: `ICabBookingSystem.requestForCab()`
- **Process**:
  1. System iterates through available cabs
  2. Each cab validates if it can serve request (time constraint check)
  3. System calculates profit for eligible cabs using location, distance, and fare constants
  4. Cab with highest profit (>20%) is selected
  5. Selected cab's state is updated (location, availability time)
  6. Cab ID is returned to caller
- **Exception**: Throws CabNotAvailableException if no cab qualifies

#### 3. Availability Calculation
- **Components**: Cab ↔ CabRequest ↔ CabSystemConstants
- **Process**:
  1. Calculate distance from cab's current location to pickup point
  2. Convert distance to travel time using constants
  3. Add travel time to cab's availableFrom time
  4. Compare with requested pickup time
  5. Ensure 15-minute minimum buffer exists
- **Formula**: `spareTime = pickupTime - (availableFrom + travelTime) >= 15 minutes`

#### 4. Profit Calculation
- **Components**: Cab ↔ CabRequest ↔ CabSystemConstants
- **Process**:
  1. Calculate empty run cost (cab location → pickup point)
  2. Calculate trip cost (pickup → drop point)
  3. Calculate revenue (trip distance × FARE)
  4. Compute profit margin percentage
- **Formula**: `profit% = ((revenue - totalCost) / totalCost) × 100`

### Data Flow

```
┌─────────────────┐
│   CabRequest    │ (Input: Booking Details)
└────────┬────────┘
         │
         v
┌─────────────────────┐
│CabBookingSystemImpl │ (Orchestrator)
└─────────┬───────────┘
          │
          v
    ┌─────────────┐
    │  Cab Pool   │ (State Management)
    └─────┬───────┘
          │
          v
    ┌─────────────┐
    │   Cab(s)    │ (Business Logic: Availability, Profit)
    └─────┬───────┘
          │
          v
┌─────────────────────┐
│ CabSystemConstants  │ (Configuration)
└─────────────────────┘
```

## Key Design Decisions

### 1. Profit-Based Allocation
The system prioritizes profitability over simple proximity, ensuring sustainable operations by rejecting low-margin trips (<20% profit).

### 2. Time Buffer Requirement
Mandatory 15-minute buffer between cab arrival and pickup time ensures service reliability and customer satisfaction.

### 3. Location Code System
Uses integer codes for locations with fixed 2km spacing, simplifying distance and time calculations.

### 4. Sequential Request Processing
System assumes time-ordered requests (earlier requests processed first), eliminating need for complex scheduling algorithms.

## Assumptions

- Cab requests are ordered by time. Request at time t2 comes after request at time t1 provided t1 < t2
- Location codes are sequential integers with fixed 2km spacing
- All travel occurs at constant speed (2 minutes per km)
- Profit threshold of 20% is fixed for all bookings
- 15-minute buffer is mandatory for all assignments
