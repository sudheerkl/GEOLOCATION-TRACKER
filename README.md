# GEOLOCATION-TRACKER
Project Title: IP-Based Geolocation & Map Visualization

Description:
This Python project demonstrates how to retrieve and visualize the geographical location of an IP address. It leverages the ipapi.co service to fetch geolocation data such as IP, city, region, country, latitude, longitude, timezone, and organization.

The script then generates an interactive map using Folium with a marker at the detected location. The map is saved as an HTML file and automatically opened in the user’s default browser.

Key Features:

Auto-detects your current public IP and its location.

Optionally, you can specify any IP address to look up.

Displays detailed results in the console (IP, location, timezone, org).

Generates a custom-styled popup with location info on the map.

Saves the map to an HTML file (ip_geolocation_map.html by default).

Option to skip opening the browser with --no-open.

Practical Uses:

Visualizing your own geolocation.

Investigating where a given IP belongs.

Simple demonstration of combining APIs with map visualization in Python.
