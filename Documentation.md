# Nitro Cab Booking System - Technical Documentation

## Overview

The Nitro Cab Booking System is a Java-based application designed to manage and optimize cab booking operations. The system implements an intelligent cab allocation algorithm that maximizes profitability while ensuring efficient service delivery. It handles multiple cab requests, tracks cab availability, and assigns cabs based on location proximity, time availability, and profit optimization criteria.

## Purpose and Functionality

The primary purpose of this system is to:

- **Manage Cab Fleet**: Register and track multiple cabs within the system, maintaining their current locations and availability status
- **Process Booking Requests**: Accept customer booking requests with pickup and drop-off locations and scheduled pickup times
- **Optimize Cab Allocation**: Intelligently assign cabs to requests based on profitability, availability, and time constraints
- **Enforce Business Rules**: Ensure minimum profit margins (20% threshold) and adequate response times (15-minute minimum preparation time)
- **Track Journey History**: Maintain records of all journeys served by each cab for reporting and analysis

The system operates under the assumption that cab requests are ordered chronologically, with requests at time t2 arriving after requests at time t1 when t1 < t2.

## System Architecture

### High-Level Architecture

The system follows a layered architecture pattern with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│         Client/Application Layer                │
│    (Test Classes & External Integrations)       │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│         Service Layer (Business Logic)          │
│                                                  │
│  ┌────────────────────────────────────────┐    │
│  │  ICabBookingSystem Interface           │    │
│  │                                         │    │
│  │  ┌──────────────────────────────────┐  │    │
│  │  │ CabBookingSystemImpl             │  │    │
│  │  │  - Cab allocation algorithm      │  │    │
│  │  │  - Profit optimization           │  │    │
│  │  │  - Availability management       │  │    │
│  │  └──────────────────────────────────┘  │    │
│  └────────────────────────────────────────┘    │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│         Domain Model Layer                      │
│                                                  │
│  ┌────────────┐  ┌──────────────┐              │
│  │   Cab      │  │ CabRequest   │              │
│  │  Entity    │  │   Entity     │              │
│  └────────────┘  └──────────────┘              │
│                                                  │
│  ┌─────────────────────────────────────┐       │
│  │  CabSystemConstants                 │       │
│  │  (Configuration & Business Rules)   │       │
│  └─────────────────────────────────────┘       │
│                                                  │
│  ┌─────────────────────────────────────┐       │
│  │  CabNotAvailableException           │       │
│  │  (Exception Handling)               │       │
│  └─────────────────────────────────────┘       │
└─────────────────────────────────────────────────┘
```

## Main Components

### 1. ICabBookingSystem (Interface)

The core interface defining the contract for the cab booking system. It exposes three primary operations:

- `addCab(Cab cab)`: Registers a new cab in the system
- `requestForCab(CabRequest request)`: Processes a booking request and returns the assigned cab ID
- `getNumofCabsRunning()`: Returns the total number of cabs currently in the system

### 2. CabBookingSystemImpl (Service Implementation)

The main business logic implementation that orchestrates cab allocation. Key responsibilities include:

- **Cab Pool Management**: Maintains a HashSet of available cabs for efficient lookup and iteration
- **Intelligent Allocation Algorithm**: 
  - Evaluates all available cabs for each request
  - Checks time availability (cab must reach pickup location at least 15 minutes before scheduled pickup)
  - Calculates profit margins for eligible cabs
  - Selects the cab with maximum profit above the 20% threshold
- **Exception Handling**: Throws `CabNotAvailableException` when no suitable cab is found

### 3. Cab (Domain Entity)

Represents an individual cab in the system with the following characteristics:

- **Attributes**:
  - `id`: Unique identifier for the cab
  - `location`: Current location code (integer-based grid system)
  - `availableFrom`: Timestamp indicating when the cab becomes available
  - `requests`: Historical list of all served requests
  
- **Key Methods**:
  - `gotTimeToServeThis(CabRequest)`: Validates if the cab can reach the pickup location on time
  - `getProfit(CabRequest)`: Calculates profit percentage for a potential journey
  - `addJourney(CabRequest)`: Updates cab state after journey assignment
  - `getTimeToReach(CabRequest)`: Computes travel time to pickup location
  - `getTimeForDrive(CabRequest)`: Computes journey duration from pickup to drop-off

### 4. CabRequest (Domain Entity)

Encapsulates customer booking requests with immutable attributes:

- `bookingId`: Unique identifier for the booking
- `pickupCode`: Location code for pickup point
- `dropCode`: Location code for drop-off destination
- `pickupTime`: Scheduled pickup timestamp

### 5. CabSystemConstants (Configuration)

Defines system-wide business parameters:

- `COMPANY_COST`: Operating cost per unit distance (5.0)
- `FARE`: Customer fare per unit distance (10.0)
- `DISTANCE_BETWEEN_LOCATIONS`: Distance units between location codes (2 km)
- `TIME_FOR_KM`: Time required per kilometer (2 minutes)

### 6. CabNotAvailableException (Exception Handling)

Custom checked exception thrown when no cab can fulfill a booking request due to:
- All cabs being occupied or too far away
- Insufficient profit margin for all available cabs
- Time constraints preventing any cab from reaching the pickup location

## Component Interactions

### Cab Booking Workflow

1. **System Initialization**:
   - Application creates a `CabBookingSystemImpl` instance
   - Cabs are registered via `addCab()`, initializing their location and availability

2. **Request Processing**:
   - Client submits a `CabRequest` through `requestForCab()`
   - System iterates through all available cabs in the pool

3. **Eligibility Check** (for each cab):
   - Calculate time required to reach pickup location from current position
   - Add travel time to cab's `availableFrom` timestamp
   - Compare with request's `pickupTime` minus 15-minute buffer
   - Cab is eligible only if it can arrive with sufficient spare time

4. **Profit Calculation** (for eligible cabs):
   - Compute distance from cab location to pickup point
   - Add distance from pickup to drop-off location
   - Calculate total cost incurred: `(totalDistance × COMPANY_COST)`
   - Calculate revenue: `(pickupToDropDistance × FARE)`
   - Profit percentage: `((revenue - cost) / cost) × 100`
   - Only consider cabs with profit > 20%

5. **Cab Selection**:
   - Select the eligible cab with maximum profit
   - If found, invoke `addJourney()` on selected cab
   - Update cab's location to drop-off point
   - Update cab's availability timestamp
   - Add request to cab's journey history
   - Return cab ID to client

6. **Exception Handling**:
   - If no eligible cab found, throw `CabNotAvailableException`
   - Client must handle exception appropriately

### Data Flow Diagram

```
   Client Request
        ↓
   CabBookingSystemImpl.requestForCab()
        ↓
   ┌────────────────────────────────────┐
   │  For Each Cab in availableCabs     │
   │  ┌──────────────────────────────┐  │
   │  │ Cab.gotTimeToServeThis()     │  │
   │  │   - Calculate travel time    │  │
   │  │   - Check 15-min buffer      │  │
   │  └──────────────┬───────────────┘  │
   │                 ↓                   │
   │  ┌──────────────────────────────┐  │
   │  │ Cab.getProfit()              │  │
   │  │   - Calculate costs          │  │
   │  │   - Calculate revenue        │  │
   │  │   - Compute profit margin    │  │
   │  └──────────────┬───────────────┘  │
   │                 ↓                   │
   │  Filter: profit > 20% & eligible   │
   └────────────────┬───────────────────┘
                    ↓
   Select Cab with Maximum Profit
                    ↓
        ┌──────────┴──────────┐
        │                     │
    Found?                Not Found?
        │                     │
        ↓                     ↓
   Cab.addJourney()    CabNotAvailableException
        │
        ↓
   Update Cab State:
   - location = dropCode
   - availableFrom += journey time
   - requests.add(request)
        ↓
   Return Cab ID
```

### State Management

**Cab State Transitions**:
- **Initial State**: Cab created with starting location and current timestamp
- **Available State**: Cab is in the available pool, waiting for assignment
- **Evaluation State**: System checks cab eligibility for incoming request
- **Assigned State**: Cab selected for request, state updated with new location and availability time
- **Return to Available**: Cab automatically returns to pool with updated parameters

**System State**:
- The `CabBookingSystemImpl` maintains a shared pool of all cabs
- No explicit "busy" state; availability is determined by timestamp comparison
- Thread safety is not explicitly handled (single-threaded assumption)

## Key Design Patterns

1. **Strategy Pattern**: The profit calculation and cab selection logic can be viewed as a strategy for optimal allocation
2. **Repository Pattern**: The `availableCabs` HashSet acts as an in-memory repository
3. **Service Layer Pattern**: Clear separation between business logic (`CabBookingSystemImpl`) and domain entities (`Cab`, `CabRequest`)
4. **Immutable Objects**: `CabRequest` is effectively immutable with final fields and defensive copying in getters

## Technology Stack

- **Language**: Java 7
- **Build Tool**: Maven 3.3
- **Testing Framework**: JUnit 4.12
- **Architecture**: Object-Oriented, Service-Oriented
- **Data Structures**: HashSet (for cab pool), ArrayList (for journey history)

## Business Logic Constraints

1. **Time Constraint**: Cabs must arrive at least 15 minutes before scheduled pickup time
2. **Profit Threshold**: Only bookings yielding >20% profit are accepted
3. **Sequential Processing**: Requests are processed in chronological order
4. **Location Grid System**: Locations are represented as integer codes with fixed 2 km spacing
5. **Speed Assumption**: Constant travel speed of 2 minutes per kilometer
