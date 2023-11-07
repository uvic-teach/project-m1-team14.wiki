# Incremental Construction

# Architectural Tactics
Graceful Degradation
Exception Handling / Sanity Check / Exception Detection
Logging / Retry

## Checklist

### Allocation of Responsibility
Which unit(s) need to be available (highly?)?

Who detects / prevents / repairs failures?

### Coordination Model
Who coordinates work under faulty conditions?

Who coordinates repairs / reintroductions?

### Data Model
What data needs to be available (highly?) ?

What failures may be thrown from data unavailability / incorrectness?

Can faulty data be ignored, cached, recovered ... ?

### Mapping among elements
Which artifacts may produce faults?

How can they be reconfigured? and how quickly?

### Resource Management
What resources need to be available (highly?) ?

Can we predict unavailability?

### Binding Time
Is the availability plan working for all variations to choose from?

What about bind mechanisms availability?

### Choice of Technology

# Design Patterns

# State Models

# Activity Model

# Contribution