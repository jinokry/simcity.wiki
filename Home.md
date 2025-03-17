# Welcome to the simcity wiki!

**## Overview**

This project simulates the development of a city over time based on an initial configuration file and a region layout file. The simulation follows predefined rules for residential, commercial, and industrial zones, incorporating pollution spread and worker allocation dynamics.


## **System Components**

The system is composed of the following major components:

Configuration & Initialization: Reads input files and initializes simulation parameters.

Residential Zone Functionality: Manages residential zones and their growth rules.

Commercial Zone Functionality: Manages commercial zones, worker allocation, and goods supply.

Industrial Zone Functionality: Manages industrial zones, pollution generation, and goods production.

Pollution Management: Tracks pollution levels and spread.

Region Analysis & Output: Handles simulation output, regional statistics, and user-defined area analysis.


### **Data Structures**

Grids/2D Arrays: Used to store the region layout and track changes over time.

Linked Lists: May be used for dynamic storage of zone-specific information.

Hash Maps: Could be used for quick lookup of region properties.


Configuration & Initialization

Purpose

This module is responsible for reading configuration parameters and setting up the simulation.

## **Data Storage**

Stores configuration settings in structured variables.

Reads and maintains a 2D array representing the region layout.

Functionality

Parses configuration and region files.

Initializes the simulation grid with zero pollution.

Outputs the initial region state.

** ## Residential Zone Functionality**

Purpose

Handles the growth of residential areas based on adjacency rules.

Data Storage

Stores population data in a 2D array.

Tracks powerline connections.

Functionality

Determines population growth based on adjacency to powerlines or populated cells.

Updates population values per time step.

## ** Commercial Zone Functionality**

Purpose

Manages commercial zones by allocating workers and consuming goods.

Data Storage

Stores population and available goods.

Functionality

Populates commercial zones based on availability of workers and goods.

Updates population based on adjacent conditions.

## ** Industrial Zone Functionality**

Purpose

Handles industrial growth and pollution generation.

Data Storage

Stores industrial population and pollution values.

Functionality

Populates industrial zones based on worker availability.

Generates pollution that spreads to adjacent cells.

## **Pollution Management**

Purpose

Tracks and spreads pollution across the region.

Data Storage

Maintains pollution levels in a 2D array.

Functionality

Computes pollution spread.

Updates pollution levels dynamically.

## **Region Analysis & Output**

Purpose

Handles output generation and user-defined region analysis.

Data Storage

Stores output logs and statistics.

Functionality

Outputs simulation states at configured refresh rates.

Computes total population and pollution for specific areas upon request.