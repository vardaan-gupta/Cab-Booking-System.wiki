# Nitro Cab Booking System - Technical Documentation

## Overview

The Nitro Cab Booking System is a Java-based application designed to efficiently manage cab bookings by optimizing cab allocation based on profitability and availability. The system implements an intelligent matching algorithm that assigns cabs to customer requests while maximizing profit margins and ensuring service quality constraints are met.

### Purpose and Functionality

This system serves as a backend engine for cab booking operations with the following key functionalities:

- **Cab Fleet Management**: Add and track multiple cabs in the system
- **Request Processing**: Handle customer booking requests with pickup and drop locations
- **Intelligent Cab Allocation**: Select the most profitable available cab for each request
- **Availability Tracking**: Monitor cab locations and availability times dynamically
- **Profit Optimization**: Calculate and maximize profit margins on each trip

The system ensures that only profitable rides (>20% profit margin) are accepted and that cabs can reach pickup locations at least 15 minutes before the scheduled pickup time.

## System Architecture

The system follows a service-oriented architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────┐
│          ICabBookingSystem (Interface)              │
│  - addCab()                                         │
│  - requestForCab()                                  │
│  - getNumofCabsRunning()                           │
└──────────────────┬──────────────────────────────────┘
                   │
                   │ implements
                   │
┌──────────────────▼──────────────────────────────────┐
│      CabBookingSystemImpl (Core Engine)             │
│  - Manages pool of available cabs                   │
│  - Processes booking requests                       │
│  - Applies allocation algorithm                     │
└───────────────────────┬─────────────────────────────┘
                        │
                        │ uses
                        │
        ┌───────────────┴───────────────┐
        │                               │
┌───────▼────────┐              ┌──────▼───────┐
│  Cab Entity    │              │ CabRequest   │
│  - id          │              │  - bookingId │
│  - location    │              │  - pickupCode│
│  - availableFrom│             │  - dropCode  │
│  - requests[]  │              │  - pickupTime│
│                │              │              │
│  Methods:      │              └──────────────┘
│  - gotTimeToServeThis()       │
│  - getProfit()  │              │
│  - addJourney() │              │
└─────────────────┘              │
        │                        │
        └────────────────────────┘
                 │
                 │ uses
                 │
        ┌────────▼────────┐
        │ CabSystemConstants│
        │  - COMPANY_COST  │
        │  - FARE          │
        │  - DISTANCE_BETWEEN_LOCATIONS│
        │  - TIME_FOR_KM   │
        └──────────────────┘
```

## Main Components

### 1. ICabBookingSystem (Interface)
**Purpose**: Defines the contract for cab booking operations

**Key Methods**:
- `addCab(Cab cab)`: Register a new cab in the system
- `requestForCab(CabRequest request)`: Process a booking request and return assigned cab ID
- `getNumofCabsRunning()`: Get the count of active cabs

### 2. CabBookingSystemImpl (Core Implementation)
**Purpose**: Implements the booking logic and cab allocation algorithm

**Responsibilities**:
- Maintains a set of available cabs
- Evaluates all available cabs for incoming requests
- Selects the most profitable cab that meets service constraints
- Throws `CabNotAvailableException` when no suitable cab is found

**Allocation Algorithm**:
1. Iterate through all available cabs
2. Check if cab can reach pickup location on time (15-minute buffer required)
3. Calculate profit percentage for the trip
4. Select cab with maximum profit if profit > 20%
5. Update selected cab's location and availability

### 3. Cab (Entity)
**Purpose**: Represents a cab with its state and behavior

**Attributes**:
- `id`: Unique identifier for the cab
- `location`: Current location code
- `availableFrom`: Date/time when cab becomes available
- `requests`: History of served requests

**Key Methods**:
- `gotTimeToServeThis(CabRequest)`: Validates if cab can reach pickup location 15 minutes early
- `getProfit(CabRequest)`: Calculates profit percentage for a potential trip
- `addJourney(CabRequest)`: Updates cab state after assignment (location, availability, request history)
- `getTimeToReach(CabRequest)`: Computes travel time from current location to pickup point

### 4. CabRequest (Value Object)
**Purpose**: Encapsulates customer booking information

**Attributes**:
- `bookingId`: Unique identifier for the booking
- `pickupCode`: Location code for pickup point
- `dropCode`: Location code for drop-off point
- `pickupTime`: Scheduled pickup date and time

### 5. CabSystemConstants (Configuration)
**Purpose**: Centralizes system configuration parameters

**Constants**:
- `COMPANY_COST = 5.0`: Cost per unit distance for the company
- `FARE = 10.0`: Fare charged to customer per unit distance
- `DISTANCE_BETWEEN_LOCATIONS = 2`: Distance in km between adjacent location codes
- `TIME_FOR_KM = 2`: Time in minutes to travel 1 km

### 6. CabNotAvailableException (Exception)
**Purpose**: Signals that no cab could be allocated for a request

## Component Interactions

### Booking Request Flow

1. **Request Initiation**: Client creates a `CabRequest` object with booking details and calls `requestForCab()`

2. **Request Processing**: `CabBookingSystemImpl` receives the request and initiates cab evaluation

3. **Cab Evaluation Loop**: For each cab in `availableCabs`:
   - **Time Check**: Cab calls `gotTimeToServeThis()` to verify if it can reach pickup location 15 minutes before scheduled time
   - **Profit Calculation**: If time check passes, cab calculates profit using `getProfit()` method
   - **Selection Logic**: System tracks cab with maximum profit (if profit > 20%)

4. **Cab Assignment**: If suitable cab found:
   - System calls `addJourney()` on selected cab
   - Cab updates its location to drop location
   - Cab updates availability time based on trip duration
   - Cab adds request to its service history
   - System returns cab ID to client

5. **Exception Handling**: If no cab found, system throws `CabNotAvailableException`

### Distance and Time Calculations

**Distance Calculation**:
```
distance = |location1 - location2| × DISTANCE_BETWEEN_LOCATIONS
```

**Travel Time Calculation**:
```
travel_time = distance × TIME_FOR_KM
```

**Profit Calculation**:
```
cost_incurred = (distance_to_pickup + trip_distance) × COMPANY_COST
cost_collected = trip_distance × FARE
profit_percentage = ((cost_collected - cost_incurred) / cost_incurred) × 100
```

### Data Flow

```
Client Request → CabBookingSystemImpl → Iterates Cab Pool
                                              ↓
                                    Cab.gotTimeToServeThis()
                                              ↓
                                       Cab.getProfit()
                                              ↓
                                    Select Best Cab
                                              ↓
                                    Cab.addJourney()
                                              ↓
                                   Update Cab State
                                              ↓
                                  Return Cab ID / Exception
```

## Key Assumptions and Constraints

1. **Request Ordering**: Cab requests are processed in chronological order (time-ordered)
2. **Minimum Profit**: Only rides with >20% profit margin are accepted
3. **Service Buffer**: Cabs must reach pickup location at least 15 minutes before scheduled time
4. **Location Model**: Locations are represented as integer codes with fixed distances between adjacent codes
5. **Single Assignment**: Once assigned, a cab is committed to the journey (no cancellations modeled)
6. **Availability**: Cabs are tracked in a single pool; no geographic partitioning

## Technology Stack

- **Language**: Java 1.7+
- **Build Tool**: Maven
- **Testing**: JUnit 4.12
- **Project Structure**: Standard Maven project layout
