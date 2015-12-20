Welcome to the gluon wiki!

Gluon is a key/value rules engine design to be efficient and lightweight. Using dépendencies between rules, Gluon runs within a postgresql database and provides the ability to enrich hstores with calculated data with lua on the server side.

The system is able to fire thousands of rules per second and can be used directly with standard SQL.
Further releases will provide a way to execute rules independently (server side) in many environment.

This page intends to provide general documentation on Gluon and its usage.

# Install Gluon

# Use Gluon
## General philosophy

## Example

# Rule structure.
A gluon rule is a way to compute a value from n values. Before executing rules, Gluon solves 
## Rule data
## Rule metadata
## Solver logic
### Minimal
#### Dynamic solver
#### Static solver
Not implemented for the moment.
### Best Effort

# Gluon architecture
## Database.
## Functions.
## Execution logic.