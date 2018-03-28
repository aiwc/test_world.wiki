- AI Soccer is held between two teams consisting of 5 AI Soccer robots each.

- Game Duration: One game is held for 5 minutes (300 seconds).

- Goal: A goal happens when the center of the ball crosses the goal area. The position of all robots and the ball are reset to the initial position.

- Deadlock: A deadlock happens when the ball is moving at speed less than 0.4 m/s for more than 2.5 seconds. When it happens, all robots located within 1.5*(ball_radius + robot_radius) m from the ball are sent out from the game until a reset happens. Furthermore, if the ball is moving at speed less than 0.4 m/s for more than 5 seconds, the position of all robots and the ball are reset to the initial position.

- Foul in the Penalty Area: If the average number of ally robots staying in the ally's penalty area for the last 1 seconds is more than or equal to 4 and there still exists at least 4 ally robots in the ally's penalty area, one ally robot staying in the ally's penalty area is selected randomly and sent out from the game until a reset happens. The penalty area consists of an area with depth equal to 0.5 m and width equal to 1.3 m near the goal and region inside the goal. The same also happens when the ally robots are staying in the opponent's penalty area.

- Foul in the Goal Area: If the average number of ally robots staying in the ally's goal area for the last 0.5 seconds is more than or equal to 3 and there still exists at least 3 ally robots in the ally's penalty area, one ally robot staying in the ally's goal area is selected randomly and sent out from the game until a reset happens. The goal area consists of an area with depth equal to 0.2 m and width equal to 0.5 m near the goal and region inside the goal. The same also happens when the ally robots are staying in the opponent's goal area.