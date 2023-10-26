Welcome to the Starfield- wiki!

# <font color=white> Promotional Material </font>

- ##  [poster](https://github.com/UQdeco3500/Starfield-/blob/479caad42c59d89f2fad176872b7815371930caa/poster.png)


- ##  [Trifold](https://github.com/UQdeco3500/Starfield-/blob/21940ff08a4a8bbf0bc77402e992fa32a7f807f5/Trifold1.pdf)

# Prototype

- ## [Low fidelity prototype](https://github.com/UQdeco3500/Starfield-/blob/96aba0c7cc84eeec4239cc91def7489406dac460/low-fidelity%20prototype.png)

- ## [Medium Fidelity Prototyping1.0 and First Usability Test Feedback](https://github.com/UQdeco3500/Starfield-/blob/96aba0c7cc84eeec4239cc91def7489406dac460/medium%20fidelity%20prototype1.0png.png)

- ## [Medium Fidelity Prototyping2.0 and Second Usability Test Feedback](https://github.com/UQdeco3500/Starfield-/blob/86bb04e86a2498a3791d812aedf5cca975a76a15/medium%20fidelity%20prototype2.0.png)

- ## [High Fidelity Prototyping](https://www.figma.com/proto/5kZ5GUSsLiUebwwOCuTk4X/Untitled?page-id=0%3A1&type=design&node-id=21-212&viewport=-167%2C-317%2C0.58&t=5gtptKYuGCbzriIw-1&scaling=scale-down&starting-point-node-id=32%3A389&mode=design)

- ## [Operating Instructions](https://github.com/UQdeco3500/Starfield-/wiki/8.-Operating-Instructions)
      
- ## [Flow chart](https://github.com/UQdeco3500/Starfield-/blob/467ef3accf000371eb100f2740bf3d9c7da8c8ca/Flowchart.PNG)

# Domain & Problem Space
**Problem space:**
Difficulties in food choices in construction workers with diabetes when faced with job changes.
**Target group:**
Construction workers with diabetes in Brisbane city

# Overview of research methods

**literature survey**

Since 2000, the number of Australians with diabetes has tripled to 1.3 million, with blue-collar workers making up a portion. We continued our research and found that construction workers are at high risk of developing diabetes among blue-collar workers and that diet is one of the factors affecting their health. Construction workers work outdoors for extended periods doing strenuous physical labor, and diabetes can lead to fatigue and reduced fitness.

**Observation**

To determine if the literature content could apply to our potential user group, we selected Brisbane City Center as the location for our observation sample. As the 2032 Olympics will be held in Brisbane soon, the City has a lot of new construction and renovation works, enabling us to obtain user samples more efficiently. We observed several construction sites during the midday hours and found that there were indeed a large number of workers as well as restaurants around the areas. They were tired from long hours of intense physical effort and short lunch breaks, and some chose high-calorie foods. 
[Observation method of recording](https://github.com/UQdeco3500/Starfield-/blob/4eac431b16b63482e5b1a36f0f42168c5a51d866/Observation%20method%20of%20recording.png)

**Questionnaire**

The primary purpose of the questionnaire was to obtain the following information about the City's construction workers related to the problem areas:
(1) Daily dietary status, preferred food/diet structure of construction workers
(2) working hours/meal duration, this data allows for confirmation of construction workers' eating habits as well as identification of potential diet-related problems
(3) Presence of diabetes mellitus: this data helps us to confirm whether the problems mentioned in the literature are real or not
(4) Knowledge of healthy diets.
(5) Willingness to improve their health through diet.
After analyzing the data obtained, it was found that a small percentage of construction workers have mild diabetes, that breaks usually last between 40 and 60 minutes, and that since they work in the City, they can find a lot of fast food stores and restaurants, which, combined with the distance and breaks, leads to a preference for close proximity and quick access to food (usually fast food).

**Interview**

Our team obtained basic information and willingness to interview construction workers through questionnaires. A small number of construction workers do have diabetes and health issues. We can carefully explore the design opportunities based on the diabetic problems of the construction workers. Therefore, we conduct detailed interviews with construction workers who have diabetes:
1. frequent changes in the workplace resulted in an inability to efficiently learn about stores near the workplace.
2. building location influences choices, e.g., most restaurants in the city neighborhood are fine dining, and the variety of restaurants is unsuitable for this population.
3. construction workers have limited lunch breaks and take time to select food.
4. people with diabetes have different levels of food needs, making food selection more difficult than for the general construction worker population.
5. the short lunch break and the vast amount of food information limit food selection for people with diabetes to varying degrees.
6. Respondents expressed a willingness to improve their current unhealthy diet.
7. respondents had used diabetes-related health management software but eventually gave up.


# Design Process
**Design Opportunity 1: The target group is unfamiliar with the restaurants and food in the neighborhood due to frequent changes in their workplace**


Design Solution: Utilize the map and filtering function to provide guidance to users. Users can use the map to find restaurants and food in the neighborhood that are suitable for diabetic construction workers.
[Map Guide 1.0](https://github.com/UQdeco3500/Starfield-/blob/f39f5c58c48fcf662e000c2cb6a5109158da1b2f/Map%20Guide%201.0.png)



User test feedback: Visualizing the guidelines could be more precise, making it difficult for users to get more practical information.

Iterative solution: a route navigation feature was added, where the selected restaurant would display a different color to provide visual guidance. [Map Guide 2.0](https://github.com/UQdeco3500/Starfield-/blob/a72bb27bd7c985620b23f2ff0704d423cd5eef4f/Map%20Guide%202.0.png)


**Design Opportunity 2: Construction workers have short lunch breaks, take time to select food, and have requirements for the glycemic content of the food.**

Design solution: The design randomly suggests suitable food combinations to the user, and the user can click "Refresh" to get a new food set.[Food Recommendations 1.0](https://github.com/UQdeco3500/Starfield-/blob/94b14dfac8f534d160b52166cb4c96c96fbd4d4a/Food%20Recommendations%201.0.png)


Feedback from the first usability test: the random refresh feature will make users more difficult to choose; the information about the food is complex to view.

Iteration 1: Eliminate the food refresh function. Added a daily recommended menu bar, which will shelve the right food according to its popularity, and users can check the restaurant menu to pick it. When the user drags the food to the cart, there will be a numerical progress bar to visualize the food's glycemic index. Users can drag and drop foods to add or remove them at will. In addition, users can click on the food to view specific ingredients and data. [Food Recommendations 2.0](https://github.com/UQdeco3500/Starfield-/blob/94b14dfac8f534d160b52166cb4c96c96fbd4d4a/Food%20Recommendations%202.0.png)


Feedback from the second usability test:
- The numerical progress bar cannot visualize the current sugar content.
- Users can only view the specific information about the food by clicking on the food icon.
- Once users know enough about the food around them through the app, they may not need to continue using it.

Iterative solution: Enhance the visual effect of the progress bar.
- The glycemic index is in the reasonable range: the progress bar is green and shows a smiley face;
- Mildly over the limit: the progress bar is yellow and displays a bland emoticon;
- Severely over the limit: the progress bar is red and displays an angry expression; 
[Visualization of the glycemic index](https://github.com/UQdeco3500/Starfield-/blob/85a4dfecbaeffa4545bc28121995f66440270417/Visualization%20of%20the%20glycemic%20index.png)

In addition to clicking to view the food information, the small icon also displays the name, glycemic index, and current food price.
[Food Recommendations 3.0](https://github.com/UQdeco3500/Starfield-/blob/85a4dfecbaeffa4545bc28121995f66440270417/Food%20Recommendations%203.0.png)

We have introduced an incentive mechanism where users can get an exclusive coupon for placing an order after clocking in for six consecutive days.
[Coupon](https://github.com/UQdeco3500/Starfield-/blob/ec554a4633c3318a05efaf72c209a1f586b41c73/Coupon.png)


**Design Opportunity 3: Willingness to learn about health to improve physical condition**

Design solution: We designed the reading board function, which allows users to view articles on managing diabetes management and rate the applicability of the articles. In addition, to enhance user stickiness, we designed a board to show the reading ranking of other users.
[Reading column and Leader board 1.0](https://github.com/UQdeco3500/Starfield-/blob/524145a918a9b01a8d02de822c37eaabb224aa33/Reading%20column%20and%20Leader%20board%201.0.png)

Usability testing feedback: The board's design may offend users' privacy.

Iteration solution: Eliminate the design of readership ranking and design the leader board as a ranking of popular food in the neighborhood to provide user reference.[Leader board 2.0](https://github.com/UQdeco3500/Starfield-/blob/524145a918a9b01a8d02de822c37eaabb224aa33/Leader%20board%202.0.png)


# Contribution

**Jiale Yu:** Second observation; Low, medium and high fidelity prototyping and iteration; Poster design;

**Dongdong Lai:** Literature study; Two usability tests.

**Anqi Liao:** First observation; interview; Front-end development; Back-end development.

**Mingkai Liu:** Competitive analysis; Front-end development.

**Ye Liu:** First observation; Questionnaire; Back-end development.


