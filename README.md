# Signalized Intersection Simulation – Poznań (Hetmańska/Dmowskiego)

## Overview
A microscopic traffic simulation of a real signalized intersection in Poznań, Poland, 
built with PTV VISSIM as the final project for the Traffic and Transportation Modelling 
course — IT4SSM Master's program, INSA Hauts-de-France (2025–2026).

## Intersection & Model Details
| Parameter | Value |
|---|---|
| Location | Hetmańska / Dmowskiego, Poznań, Poland |
| Software | PTV VISSIM 2026 |
| Controller type | Fixed-time |
| Cycle time | 180 seconds |
| Signal groups | 7 |

## Signal Groups
| ID | Name |
|---|---|
| SG1 | East–West Straight |
| SG2 | East–West Left Turns |
| SG3 | North–South Straight |
| SG4 | North–South Left |
| SG5 | Tram |
| SG6 | Pedestrians East–West |
| SG7 | Pedestrians North–South |

## What's Modelled
- Multi-modal traffic: cars, HGVs, buses, trams, cyclists, pedestrians
- Vehicle inputs and routing decisions per approach
- Fixed-time signal program with intergreen matrix
- Pedestrian crossing areas (north, south, east, west)

## Files
| File | Description |
|---|---|
| `*.inpx` | Main VISSIM network file |
| `*.layx` | Layout configuration |

## Skills Demonstrated
- Microscopic traffic simulation
- Signalized intersection design
- Fixed-time signal control programming
- Intergreen matrix calculation
- Multi-modal transport modelling
- Real-world data application

## Context
Academic project · Traffic and Transportation Modelling  
Master IT4SSM · INSA Hauts-de-France · 2025–2026
