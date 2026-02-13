```mermaid
 graph LR
    A[User] -->|Uses| B(Frontend)
    B --> C{API}
    C -->|Fetches Data| D[Database]
    C -->|Sends Data| E[External Service]
``` 
# Architecture Overview

This document provides a high-level overview of the system's architecture, depicting the main components and their interactions.