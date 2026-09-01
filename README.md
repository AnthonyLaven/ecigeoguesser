# ECI GeoGuessr: A Location-Guessing Game Around ECI

#### Video Demo: <[ClickMe](https://drive.google.com/file/d/1gsmMJjQxfs-vPNMrs9nMwdf5o6JNA81S/view?usp=sharing)>

## Description

ECI GeoGuessr is an interactive location-guessing game inspired by the popular game GeoGuessr, but set entirely within the boundaries of Etobicoke Collegiate Institute (ECI). The goal of the game is to explore the school in a fun and interactive way while testing how well players know the location of different rooms, hallways, and other areas of the building.

At the beginning of each round, the player is shown a randomly selected photograph taken somewhere around ECI. The player must examine the photograph and use the school's floorplans to determine where they believe the photograph was taken. The player can select between the different floors of the school and then click on the map to place their guess. The closer the guess is to the actual location, the more points the player receives.

Each game consists of **five rounds**, with a new photograph and location selected for each round. After submitting a guess, the game provides visual feedback by showing both the player's guess and the actual location on the map. The game also displays the distance between the guess and the correct location, as well as the number of points earned during the round.

One of the main challenges of adapting GeoGuessr to ECI is that the school has multiple floors. Because of this, each floor has its own map, and players can switch between the four available floorplans using the floor-selection buttons. Players must therefore determine not only the location of the photograph but also which floor it was taken on. If a player makes a guess on the wrong floor, they receive **0 points**, even if their selected position would otherwise have been close to the correct location.

The scoring system is based on the distance between the player's guess and the actual location. The positions of the photographs are stored as percentages relative to the dimensions of their corresponding floorplan. When the player clicks on the map, JavaScript calculates the position of the click and converts it into the same coordinate system as the stored locations. The program then calculates the straight-line distance between the two points and uses that distance to determine the player's score. A guess within one meter of the correct location receives the maximum score of 5,000 points, while points decrease as the distance increases.

The game is built entirely with **HTML, CSS, and JavaScript** and runs directly in a modern web browser. HTML is used to structure the different pages and game elements, while CSS controls the layout, appearance, animations, and visual feedback. JavaScript handles the main game logic, including selecting random photographs, keeping track of rounds and scores, processing map clicks, calculating distances, determining points, switching between floors, and moving between pages.

The project uses an array of JavaScript objects as a database containing the information for each photograph. Each entry stores the photograph's filename, its location on the map, and the floor on which it was taken. When a new round begins, the program randomly selects one of these entries and uses its information to set up the round. This allows new rounds to be generated automatically without requiring a separate page or manually creating each possible combination.

Our target audience is primarily students in **Grades 9–12 at ECI**. The game is intended both as a source of entertainment and as a way for students to become more familiar with the layout of their school. Since students spend a large amount of time navigating the building, we thought it would be interesting to turn that familiarity into a game and see how accurately people can identify different locations. The project also reflects our interests in game development, programming, problem solving, and GeoGuessr itself. Creating a GeoGuessr-style game based on our own school allowed us to combine all of these interests into one project.

## Navigation / Additional Documentation

Our project consists of three main pages, each supported by its own HTML, CSS, and/or JavaScript files.

### The Homepage

* `homepage.html`
* `style-homepage.css`

The homepage introduces ECI GeoGuessr and provides the starting point for the player. It explains the basic concept of the game and allows users to begin playing.

### The Main Game Page

* `index.html`
* `script.js`
* `style.css`

The main game page contains the actual gameplay. Players view a randomly selected photograph, select the floor they believe the photograph was taken on, and click on the map to place their guess.

The `script.js` file contains the majority of the game's functionality. It stores the photograph database, randomly selects locations, tracks the current round and total score, processes map clicks, calculates distances, and determines the number of points earned. It also creates visual markers on the map to show both the player's guess and the correct location.

The game uses a custom `pointOnMap` class to convert a player's mouse click into coordinates relative to the map. These coordinates are converted into percentages and then into approximate distances so that the program can calculate how far the player's guess was from the correct location.

### The Results Page

* `endscreen.html`
* `endscreen.js`
* `endscreen.css`

The results page is displayed after the player completes all five rounds. The final score from the game is stored in the browser's `localStorage`, allowing it to be transferred from the main game page to the results page. The `endscreen.js` file retrieves this stored score and displays it to the player.

### Images and Other Assets

In addition to the webpage files, the project contains two important folders:

* `images/` — Contains the floorplans and maps of ECI used during gameplay.
* `schoolPics/` — Contains the photographs taken around ECI that are used as the locations players must identify.

The photographs and maps were collected specifically for this project so that the game could accurately represent the actual layout and appearance of ECI.

## Design and Implementation

A major design goal of ECI GeoGuessr was to make the game easy to understand while still providing enough challenge to make each round interesting. The interface focuses on the photograph, map, floor-selection controls, and score rather than using unnecessary menus or complicated controls.

JavaScript is the core of the game's interactivity. The program keeps track of the current game state and responds to the player's actions in real time. For example, clicking on the map immediately creates a marker showing the player's selected location. Submitting a guess then calculates the result, displays the distance and points earned, and reveals the correct location.

The project also required us to think about how a real-world building could be represented digitally. Instead of using a traditional geographic map like GeoGuessr, ECI GeoGuessr uses custom floorplans and coordinates to represent the inside of a school. This allowed us to create a location-based game specifically designed around a place that we know.

Overall, ECI GeoGuessr combines programming, game design, photography, and problem solving into a single interactive project. It was created both as a demonstration of our programming skills and as a game that students at ECI can actually enjoy playing.
