# Nitro Cab Booking System - Documentation

## Overview

### Purpose
The Nitro Cab Booking System is a Java-based application designed to simulate and manage cab booking operations with profit optimization. The system intelligently allocates available cabs to customer requests based on profitability, distance calculations, and time constraints. It serves as a demonstration of efficient resource allocation in a transportation service context.

### Functionality
The system provides the following key functionalities:
- **Cab Fleet Management**: Register and track multiple cabs with their current locations and availability
- **Request Processing**: Handle customer cab booking requests with pickup and drop locations
- **Smart Allocation**: Automatically assign the most profitable cab to each request
- **Profit Optimization**: Calculate and maximize profit margins based on distance and operational costs
- **Availability Tracking**: Monitor cab availability and journey schedules in real-time
- **Time Management**: Ensure cabs can reach pickup locations with adequate buffer time (minimum 15 minutes)

---

## System Architecture

### Architecture Overview
The system follows a service-oriented architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│         ICabBookingSystem (Interface)           │
│         - Define system operations              │
└────────────────┬────────────────────────────────┘
                 │
                 │ implements
                 ▼
┌─────────────────────────────────────────────────┐
│      CabBookingSystemImpl (Core Engine)         │
│      - Cab fleet management                     │
│      - Request allocation logic                 │
│      - Profit optimization                      │
└────────┬────────────────────────────────────────┘
         │
         │ manages
         ▼
    ┌────────────┐         processes         ┌──────────────┐
    │    Cab     │◄─────────────────────────►│ CabRequest   │
    │  (Entity)  │                            │   (Entity)   │
    └────────────┘                            └──────────────┘
         │
         │ references
         ▼
┌─────────────────────────────────────────────────┐
│      CabSystemConstants (Configuration)         │
│      - Operational parameters                   │
│      - Cost and fare definitions                │
└─────────────────────────────────────────────────┘
```

### Main Components

#### 1. **ICabBookingSystem (Interface)**
   - **Role**: Defines the contract for cab booking operations
   - **Key Methods**:
     - `addCab(Cab cab)`: Register a new cab to the fleet
     - `requestForCab(CabRequest request)`: Process a cab booking request
     - `getNumofCabsRunning()`: Query the current fleet size
   - **Purpose**: Provides abstraction and enables multiple implementation strategies

#### 2. **CabBookingSystemImpl (Core Engine)**
   - **Role**: Implements the business logic for cab allocation
   - **Responsibilities**:
     - Maintains a pool of available cabs
     - Evaluates all available cabs for each request
     - Selects the most profitable cab that meets time constraints
     - Enforces minimum profit threshold (20% profit margin)
   - **Data Structure**: Uses `HashSet<Cab>` for efficient cab lookup

#### 3. **Cab (Entity)**
   - **Role**: Represents an individual cab with its state and behavior
   - **Attributes**:
     - `id`: Unique identifier
     - `location`: Current location code
     - `availableFrom`: Timestamp when cab becomes free
     - `requests`: Historical journey log
   - **Key Capabilities**:
     - Calculate time to reach pickup location
     - Compute profit margin for potential journeys
     - Validate availability based on time constraints
     - Track journey history and update state

#### 4. **CabRequest (Entity)**
   - **Role**: Encapsulates a customer booking request
   - **Attributes**:
     - `bookingId`: Unique request identifier
     - `pickupCode`: Pickup location code
     - `dropCode`: Drop location code
     - `pickupTime`: Scheduled pickup time
   - **Purpose**: Immutable data transfer object for booking information

#### 5. **CabSystemConstants (Configuration)**
   - **Role**: Centralizes system-wide operational parameters
   - **Constants**:
     - `COMPANY_COST`: 5.0 (cost per km for the company)
     - `FARE`: 10.0 (fare charged per km to customer)
     - `DISTANCE_BETWEEN_LOCATIONS`: 2 km (standard distance unit)
     - `TIME_FOR_KM`: 2 minutes (travel time per km)
   - **Purpose**: Single source of truth for business rules

#### 6. **CabNotAvailableException**
   - **Role**: Exception thrown when no cab can fulfill a request
   - **Triggers**: No available cab meets time or profit requirements

---

## System Interactions

### Component Interaction Flow

#### Scenario 1: Adding a Cab to the System
```
User/Client
    ↓
    │ addCab(cab)
    ▼
CabBookingSystemImpl
    │ store cab
    ▼
availableCabs (Set)
```

#### Scenario 2: Processing a Cab Request
```
User/Client
    ↓
    │ requestForCab(request)
    ▼
CabBookingSystemImpl
    │ iterate through availableCabs
    ▼
For each Cab:
    │
    ├─► gotTimeToServeThis(request)
    │   └─► Calculate travel time
    │       └─► Check if arrival + 15 min buffer < pickup time
    │
    ├─► getProfit(request)
    │   └─► Calculate distance cost (to pickup + journey)
    │       └─► Calculate fare collected
    │           └─► Compute profit percentage
    │
    └─► If profit > 20% AND profit > maxProfit
        └─► Select this cab
    
If cab selected:
    │
    ├─► addJourney(request)
    │   └─► Update cab location
    │       └─► Update availableFrom time
    │           └─► Log request in history
    │
    └─► Return cab ID to client
    
Else:
    └─► Throw CabNotAvailableException
```

### Data Flow

1. **Initialization Phase**:
   - System creates CabBookingSystemImpl instance
   - Cabs are registered with initial locations
   - System is ready to process requests

2. **Request Processing Phase**:
   - Client submits CabRequest with booking details
   - System evaluates each cab's:
     - **Time Feasibility**: Can the cab reach pickup location 15 minutes before scheduled time?
     - **Profit Calculation**: 
       ```
       Total Cost = (Distance to pickup × COMPANY_COST) + (Journey distance × COMPANY_COST)
       Revenue = Journey distance × FARE
       Profit % = ((Revenue - Total Cost) / Total Cost) × 100
       ```
   - System selects cab with highest profit margin (minimum 20% required)

3. **Allocation Phase**:
   - Selected cab updates its state:
     - Location changed to drop location
     - Availability time extended by journey duration
     - Request added to journey history
   - Cab ID returned to client

4. **Edge Cases**:
   - No cabs available → CabNotAvailableException thrown
   - All cabs fail time constraint → CabNotAvailableException thrown
   - All cabs have profit < 20% → CabNotAvailableException thrown

### Key Algorithms

#### Profit Calculation Algorithm
```
Distance to Pickup = |Cab Location - Pickup Code| × DISTANCE_BETWEEN_LOCATIONS
Journey Distance = |Pickup Code - Drop Code| × DISTANCE_BETWEEN_LOCATIONS
Cost Incurred = (Distance to Pickup + Journey Distance) × COMPANY_COST
Revenue = Journey Distance × FARE
Profit Percentage = ((Revenue - Cost Incurred) / Cost Incurred) × 100
```

#### Time Feasibility Algorithm
```
Time to Reach = Distance to Pickup × TIME_FOR_KM
Expected Arrival = Cab's Available Time + Time to Reach
Spare Time = Pickup Time - Expected Arrival
Is Feasible = Spare Time ≥ 15 minutes
```

---

## Assumptions

- Cab requests are ordered by time (request at time t2 comes after request at time t1 if t1 < t2)
- Locations are represented by integer codes
- Distance between consecutive location codes is constant (2 km)
- Travel speed is constant (2 minutes per km)
- Minimum profit margin for accepting requests is 20%
- Cabs must arrive at pickup location at least 15 minutes before scheduled pickup time
- All measurements are in standard units (km for distance, minutes for time)

---

## Technology Stack

- **Language**: Java 1.7+
- **Build Tool**: Maven 3.3
- **Testing**: JUnit 4.12
- **License**: MIT License
