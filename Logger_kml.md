# KML_Logger attributes:

* stage
* StringBuilder - to concat all the game info.
 # KML_Logger operations:
* public KML_Logger(int scenario) - Constructor, initialize the object and concat the standard start of a KML file.
* public void PlaceMark(location, id):placemark to the KML file, each game element has a placemark id
* public void kmlEnd() - Concat the closing string for the KML file and create a kml file name=scenario.kml and save it to the data folder in this project.


# example:

![5](https://user-images.githubusercontent.com/57863182/72689671-9699b400-3b1c-11ea-8ec7-5f4ce1cac389.jpeg)