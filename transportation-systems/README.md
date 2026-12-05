# TransitOps — transportation simulation

A public engineering prototype combining a Python operational model for passenger queues and dispatch with a microscopic SUMO/TraCI traffic simulation. FastAPI WebSockets stream vehicle and signal state to a browser map.

The documented Waterloo-inspired corridor contains three simulated transit buses and three signalized intersections. Street paths in the operational visualization derive from GRT GTFS data. The documented CI smoke-test protocol advances 180 simulated seconds and checks for road traffic, transit vehicles and intersections.

The corridor is not a calibrated reproduction of GRT operations. No measured travel-time improvement or real-world deployment is claimed here. Future work includes fixed-control versus priority comparisons, dwell modelling and passenger-demand synchronization.

[Public implementation](https://github.com/Tophacks/TransitOps) · [Simulation documentation](https://github.com/Tophacks/TransitOps/blob/main/simulation/README.md)
